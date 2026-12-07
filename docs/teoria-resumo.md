# Mensageria e microsserviços, do jeito que vamos usar na clínica

Guia de estudo do projeto clinica-cobranca (05/12/2026). Resumo para consulta rápida. Guia completo, do zero e com simuladores: `docs/teoria.html`.

Um serviço avisa que algo aconteceu e segue em frente; quem se interessa processa quando puder.

```
Consultas.Api --consulta.finalizada--> exchange clinica.eventos (topic)
                                          |                         |
              binding consulta.finalizada |                         | bindings fatura.* e pagamento.*
                                          v                         v
                      fila cobranca.consulta-finalizada     fila notificacao.eventos
                                          |                         |
                                   Cobranca.Worker  ------>  Notificacao.Worker --> email (Mailpit)
                         publica fatura.gerada, pagamento.aprovado/recusado (de volta na exchange)
```

| Etapa | Conceito | Seção |
|---|---|---|
| 0 | Esqueleto, dono dos dados | [Microsserviços](#2-microsserviço-é-sobre-ser-dono-dos-dados) |
| 1 | Exchange, fila, ack | [Peças](#3-o-produtor-nunca-fala-com-a-fila) |
| 2 | Consumidores concorrentes | [Ack e prefetch](#5-ack-manual-impede-que-uma-queda-vire-mensagem-perdida) |
| 3 | Retry e fila de erro | [Erros](#6-recusa-de-cartão-é-resposta-timeout-é-falha) |
| 4 | Idempotência | [Duplicatas](#7-duplicata-vai-acontecer) |
| 5 | Outbox e publisher confirms | [Outbox](#outbox) |
| 6 | Testes com Testcontainers | n/a |
| 7 | Correlation-id nos logs | [Peças](#3-o-produtor-nunca-fala-com-a-fila) |
| Fase 2 | Kafka como auditoria | [RabbitMQ x Kafka](#8-rabbitmq-entrega-e-esquece-kafka-guarda-e-deixa-reler) |

---

## 1. Mensagem troca "espere minha resposta" por "fica registrado que aconteceu"

Sem mensageria, finalizar uma consulta vira uma cadeia de chamadas HTTP: a API de consultas chama a Cobrança, que chama o gateway e depois o serviço de email. O usuário espera a soma de todos os tempos, e se qualquer elo estiver fora do ar a operação inteira falha, mesmo que a consulta em si já tenha sido finalizada.

Com mensageria, a API grava a consulta, publica o evento `ConsultaFinalizada` no broker e responde. O broker guarda a mensagem até a Cobrança conseguir processar. Se a Cobrança ficar fora do ar por dez minutos, as mensagens esperam na fila e andam quando ela voltar.

```
HTTP em cadeia:  Api -> Cobrança -> Notificação (FORA)   => erro 500 volta até o usuário
Com evento:      Api -> [fila ■■■] -> Cobrança (FORA)     => Api já respondeu 200; fila anda quando voltar
```

**O que se ganha**
- Desacoplamento no tempo: produtor e consumidor não precisam estar no ar ao mesmo tempo.
- Absorção de picos: 500 consultas finalizadas às 18h viram trabalho que a Cobrança faz no ritmo dela.
- Extensão sem mexer no produtor: a Notificação passa a ouvir os eventos sem a API saber que ela existe.

**O que se paga**
- Consistência eventual: a fatura aparece segundos depois, não na mesma resposta.
- Mais uma peça para operar, e um fluxo que não cabe numa stack trace.
- Problemas novos: mensagem duplicada, fora de ordem, perdida. As etapas 3 a 5 existem por causa deles.

**Quando não usar:** quando quem chama precisa da resposta para continuar (consultar saldo, validar login). Fila nesse caso é RPC disfarçado.

### Comando ou evento
- **Comando** (`GerarFatura`): imperativo, um destinatário que deve executar, pode ser recusado.
- **Evento** (`ConsultaFinalizada`): fato no passado; o produtor não sabe quem ouve; zero ou muitos consumidores. Nomeie no passado.

No projeto todas as mensagens são eventos, e é isso que deixa a API sem saber que a Cobrança existe.

---

## 2. Microsserviço é sobre ser dono dos dados

Um microsserviço é uma unidade que pode ser alterada, publicada e escalada sozinha, e que é a única dona dos seus dados. Se dois serviços leem a mesma tabela, estão acoplados pelo esquema: mudar uma coluna quebra o outro.

| Serviço | É dono de | Recebe | Publica |
|---|---|---|---|
| Consultas.Api | schema `consultas`: pacientes, consultas, outbox | HTTP | `consulta.finalizada` |
| Cobranca.Worker | schema `cobranca`: faturas, pagamentos, mensagens processadas | `consulta.finalizada` | `fatura.gerada`, `pagamento.aprovado`, `pagamento.recusado` |
| Notificacao.Worker | schema `notificacao`: emails enviados, mensagens processadas | `fatura.*`, `pagamento.*` | nada |

- Um Postgres com um schema por serviço é atalho de laboratório; a regra "ninguém lê o schema do outro" vale igual.
- A Cobrança precisa do valor da consulta? O evento já traz (*event-carried state transfer*). Chamar a API de consultas recriaria o acoplamento.
- Para a entrevista: microsserviço custa caro (rede, observabilidade, consistência eventual, vários deploys). Monólito modular muitas vezes é a resposta certa.

---

## 3. O produtor nunca fala com a fila

```
[Produtor] --routing key--> (exchange) --binding--> [fila ■■■■] --entrega--> [Consumidor]
                                                         ^                       |
                                                         +--------- ack ---------+
```

| Peça | O que é |
|---|---|
| Connection | Conexão TCP com o broker. Cara; uma por aplicação. |
| Channel | Conexão virtual dentro da connection. Leve; por ele se publica e consome. Não compartilhar entre threads publicando ao mesmo tempo. |
| Exchange | Roteador. Não guarda nada: se nenhuma fila casar, a mensagem some. |
| Binding | Regra exchange -> fila, com binding key. |
| Routing key | Etiqueta da mensagem, comparada com as binding keys. |
| Queue | Guarda até ser consumida e confirmada. FIFO. |
| Consumer | Processo inscrito na fila; o broker empurra mensagens para ele. |

**Properties que vamos usar:** `message_id` (idempotência, etapa 4), `correlation_id` (seguir a consulta pelos 3 serviços, etapa 7), `type`, `content_type`, `delivery_mode = 2` (persistente).

**Sobreviver a restart** exige exchange durável + fila durável + mensagem persistente. Em produção, filas importantes costumam ser *quorum queues* (replicadas).

```csharp
// Esboço com RabbitMQ.Client 7 (API assíncrona)
var factory = new ConnectionFactory { HostName = "localhost" };
await using var connection = await factory.CreateConnectionAsync();
await using var channel = await connection.CreateChannelAsync();

await channel.ExchangeDeclareAsync("clinica.eventos", ExchangeType.Topic, durable: true);
await channel.QueueDeclareAsync("cobranca.consulta-finalizada", durable: true, exclusive: false, autoDelete: false);
await channel.QueueBindAsync("cobranca.consulta-finalizada", "clinica.eventos", "consulta.finalizada");

var props = new BasicProperties
{
    MessageId = Guid.NewGuid().ToString(),
    CorrelationId = consultaId.ToString(),
    Type = "ConsultaFinalizada",
    ContentType = "application/json",
    DeliveryMode = DeliveryModes.Persistent
};
var body = JsonSerializer.SerializeToUtf8Bytes(evento);
await channel.BasicPublishAsync("clinica.eventos", "consulta.finalizada", mandatory: true, basicProperties: props, body: body);
```

---

## 4. A exchange topic deixa cada serviço escolher o que ouvir

- **direct:** binding key igual à routing key.
- **fanout:** ignora a routing key, copia para todas as filas ligadas.
- **topic:** palavras separadas por ponto; `*` = exatamente uma palavra, `#` = zero ou mais.
- **headers:** roteia por headers. Raro.
- **default exchange** (nome vazio): toda fila ligada pelo próprio nome. Não usamos: amarra o produtor ao nome da fila.

| Routing key | cobranca (`consulta.finalizada`) | notificacao (`fatura.*`, `pagamento.*`) |
|---|---|---|
| `consulta.finalizada` | casa | não |
| `fatura.gerada` | não | casa |
| `pagamento.recusado` | não | casa |
| `consulta.cancelada` | não | não (descartada) |
| `pagamento.estorno.parcial` | não | não (`*` é uma palavra só) |

Mensagem que não casa com nenhum binding é descartada em silêncio, a não ser com `mandatory=true` ou alternate exchange. Uma fila recebe no máximo uma cópia por mensagem.

---

## 5. Ack manual impede que uma queda vire mensagem perdida

Entregue, a mensagem fica *unacked*, reservada ao consumidor:
- **ack:** processou, o broker apaga.
- **nack/reject requeue=true:** volta na hora (risco de loop).
- **nack/reject requeue=false:** descarta, ou vai para a dead-letter exchange.

Conexão caiu antes do ack → mensagem volta com `redelivered`. `consumer_timeout` (padrão 30 min) fecha o channel de quem segura demais. Com **autoAck** a mensagem conta como entregue no envio: rápido, e perde o buffer se o processo cair.

**Prefetch** (`BasicQos`): máximo de mensagens sem ack por consumidor. Baixo = justo e lento; alto = vazão, mas concentra trabalho e aumenta reentrega. Começar com 10 e medir.

**Consumidores concorrentes:** vários na mesma fila dividem as mensagens (`docker compose up --scale cobranca=2`). Preço: ordem não é mais garantida.

**Garantias**
- At-most-once (autoAck): nunca duplica, pode perder.
- At-least-once (ack manual + publisher confirms): nunca perde, pode duplicar.
- Exactly-once de ponta a ponta não existe. At-least-once + consumidor idempotente = efeito de uma vez.

**Publisher confirms:** ack do lado do produtor; o broker avisa quando assumiu a mensagem. Etapa 5.

```csharp
await channel.BasicQosAsync(prefetchSize: 0, prefetchCount: 10, global: false);

var consumer = new AsyncEventingBasicConsumer(channel);
consumer.ReceivedAsync += async (_, ea) =>
{
    try
    {
        var evento = JsonSerializer.Deserialize<ConsultaFinalizada>(ea.Body.Span);
        await GerarFaturaAsync(evento);                                  // grava no Postgres
        await channel.BasicAckAsync(ea.DeliveryTag, multiple: false);    // só depois do commit
    }
    catch (Exception)
    {
        // etapa 3 troca isto por retry com atraso
        await channel.BasicNackAsync(ea.DeliveryTag, multiple: false, requeue: false);
    }
};
await channel.BasicConsumeAsync("cobranca.consulta-finalizada", autoAck: false, consumer: consumer);
```

---

## 6. Recusa de cartão é resposta, timeout é falha

| Situação | Tipo | O que fazer |
|---|---|---|
| Gateway responde "cartão recusado" | Resultado de negócio | ack e publicar `pagamento.recusado` |
| Gateway dá timeout ou 503 | Falha transitória | tentar de novo com atraso crescente |
| JSON inválido, consulta inexistente | Falha permanente (poison message) | direto para a fila de erro |
| Bug no nosso código | Permanente até o deploy | fila de erro, reprocessar depois |

Requeue=true volta na hora e vira loop. Retry com atraso via TTL + dead-letter:

```
                 +------ TTL vence: dead-letter devolve à fila principal ------+
                 v                                                             |
[cobranca.consulta-finalizada] -> Cobranca.Worker --falha técnica--> [espera.1s | espera.5s | espera.30s]
                                      |      \
                                 ack (ok)     \--3ª falha ou erro permanente--> [cobranca.erro]
```

1. Consumidor falha: publica cópia na fila de espera do nível atual com `x-tentativa` + 1 e dá ack na original.
2. Fila de espera tem `x-message-ttl` (1000/5000/30000) e `x-dead-letter-exchange` apontando de volta. Sem consumidor.
3. TTL vence → dead letter → volta à fila principal.
4. Esgotadas as tentativas → `cobranca.erro`, para investigar e reprocessar.

- Uma fila por intervalo: TTL só expira mensagens na cabeça da fila.
- Dead letter acontece quando: reject com requeue=false, TTL vence, fila estoura tamanho máximo, quorum queue passa do `delivery-limit`.
- Cair entre publicar a cópia e dar ack = duplicata → idempotência.
- Plugin `rabbitmq-delayed-message-exchange` faria isso pronto; aqui queremos ver o mecanismo cru.

---

## 7. Duplicata vai acontecer

At-least-once implica duplicata ocasional: o worker gravou e caiu antes do ack, ou o publicador reenviou sem confirm.

**Idempotência:** processar duas vezes tem o mesmo efeito que uma. Tabela `cobranca.mensagens_processadas` (PK `message_id`), na **mesma transação** da fatura. Reforço: uma fatura por `consulta_id` (restrição única).

```sql
BEGIN;
INSERT INTO cobranca.mensagens_processadas (message_id, processada_em)
VALUES (@messageId, now());          -- duplicata: viola a PK aqui

INSERT INTO cobranca.faturas (id, consulta_id, valor, status)
VALUES (@id, @consultaId, @valor, 'aberta');
COMMIT;
-- só depois do COMMIT: BasicAck
```

### Outbox

Dual write: gravar no Postgres e publicar no RabbitMQ não cabem numa transação.
- Grava e cai antes de publicar → ninguém cobra (perda silenciosa).
- Publica antes do commit e o commit falha → fatura de consulta inexistente.

```
Sem outbox:  Api -> 1. commit Postgres   ✕ cai aqui ✕   2. publica RabbitMQ   => evento perdido
Com outbox:  Api -> [Postgres: consultas + outbox, uma transação]
             Publicador (BackgroundService) -> lê pendentes -> publica com confirm -> marca enviado_em
```

Outbox no produtor + idempotência no consumidor (*inbox*) = efeito de uma vez só.

---

## 8. RabbitMQ entrega e esquece; Kafka guarda e deixa reler

| | RabbitMQ | Kafka |
|---|---|---|
| Modelo | Fila: broker empurra e acompanha cada mensagem | Log particionado: consumidor puxa e guarda o offset |
| Depois do consumo | Apagada após ack | Fica até a retenção vencer |
| Reler o passado | Não | Sim, voltando o offset |
| Ordem | Por fila, com um consumidor | Por partição; mesma chave, mesma partição |
| Escalar consumo | Mais consumidores na fila | Até um consumidor por partição no grupo |
| Roteamento | Rico (exchanges, bindings) | Por tópico; filtro no consumidor |
| Retry / fila de erro | Nativo via dead-letter | Por conta da aplicação |
| Bom para | Tarefas, comandos, workflows | Histórico, auditoria, streaming, vários leitores |
| No projeto | Fase 1: fluxo de cobrança | Fase 2: auditoria, relendo do início |

Resposta curta: "RabbitMQ quando a mensagem é trabalho a fazer; Kafka quando o evento é um registro que mais de um sistema vai querer ler, inclusive no futuro."

Na nuvem: Azure Service Bus e AWS SQS/SNS cumprem o papel do RabbitMQ (Service Bus é bem comum no mercado .NET). RabbitMQ também tem *Streams* (fila em log).

---

## 9. Perguntas de entrevista

**Por que mensageria em vez de chamar a API do outro serviço?**
Desacoplar no tempo: produtor não depende do consumidor no ar, picos ficam na fila, novos consumidores entram sem mudar o produtor. Em troca: consistência eventual, duplicata, ordem, falha. Se o chamador precisa da resposta, HTTP.

**O que acontece se o consumidor cair no meio do processamento?**
Com ack manual a mensagem está unacked; caiu a conexão, o broker devolve com redelivered=true. Se já tinha gravado, é duplicata → consumidor idempotente. Com autoAck, perde.

**Diferença entre exchange e fila?**
Exchange roteia e não guarda; fila guarda até o ack. Produtor publica na exchange com routing key e não conhece as filas.

**Direct, topic e fanout?**
Direct = chave exata; fanout = todos; topic = padrão (`pagamento.*`). Usei topic com `entidade.acao`.

**O que é prefetch e como escolher?**
Limite de mensagens sem ack por consumidor. Baixo distribui bem e perde vazão; alto ganha vazão, concentra trabalho e aumenta reentrega. Começo moderado e meço.

**Como não processar duas vezes?**
Não dá para impedir a chegada dupla; garanto o efeito único. message_id numa tabela de processadas, mesma transação da regra de negócio. Restrição única natural como reforço.

**RabbitMQ garante exactly-once?**
Não, nenhum broker garante de ponta a ponta. At-least-once (ack manual + confirms + outbox) com consumidor idempotente.

**Retry com atraso? Por que não requeue?**
Requeue volta na hora e vira loop. Filas de espera 1 s/5 s/30 s com TTL + dead-letter de volta; cópia com contador e ack na original; esgotou → fila de erro. Erro permanente vai direto.

**O que é dead-letter queue?**
Recebe mensagens rejeitadas sem requeue, com TTL vencido, que estouraram a fila ou o delivery-limit. `x-dead-letter-exchange` na fila de origem.

**Padrão outbox?**
Resolve o dual write. Evento gravado na tabela outbox na mesma transação do dado; processo em segundo plano publica com confirm e marca enviado. Pode duplicar; consumidor idempotente absorve.

**Ordem com vários consumidores?**
A fila não mantém. Desenhar para não depender (versão no evento), single active consumer, ou particionar por chave.

**RabbitMQ ou Kafka?**
RabbitMQ para trabalho a fazer e roteamento rico; Kafka para log com retenção, vários leitores e replay. Usei os dois.

**Por que não MassTransit?**
Quis aprender o que fica por baixo (topologia, ack, retry, outbox). MassTransit v9 tem licença comercial. Num time eu avaliaria; sabendo o mecanismo, configuro e depuro melhor.

---

## Para ir além

1. Vídeo: "RabbitMQ in 100 Seconds" (Fireship), no YouTube.
2. Tutoriais oficiais, versão .NET: https://www.rabbitmq.com/tutorials (1 a 5 = etapas 1 e 2; 7 = publisher confirms).
3. Confiabilidade: https://www.rabbitmq.com/docs/reliability
4. Outbox: https://microservices.io/patterns/data/transactional-outbox.html
5. Kafka (fase 2): https://kafka.apache.org/intro
