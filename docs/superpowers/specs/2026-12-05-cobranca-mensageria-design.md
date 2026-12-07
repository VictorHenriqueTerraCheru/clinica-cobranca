# Clínica Cobrança: projeto de mensageria (.NET 10 + RabbitMQ)

Status: **rascunho, aguardando aprovação do Victor** (conversa de 05/12/2026).
Próximo passo depois de aprovado: plano de implementação (superpowers:writing-plans), depois Etapa 0.

## Por que existe

Projeto de estudo de mensageria e sistemas distribuídos em .NET. Existe pra o Victor **fazer de verdade** e conseguir
**defender em entrevista** cada decisão.

Sucesso = repositório público no GitHub dele que:
1. sobe com `docker compose up` e mostra as filas trabalhando no painel do RabbitMQ;
2. cobre os temas que caem em entrevista de pleno: ack, prefetch, consumidores concorrentes, reenvio com atraso, fila de erro, idempotência, outbox;
3. Victor sabe explicar tudo sem consultar.

## Forma de trabalho (decidida por ele)

- **Claude escreve o código aos poucos; Victor acompanha cada etapa em detalhe.**
- Uma etapa por vez. No fim de cada uma: commit + arquivo `docs/etapas/NN-nome.md` com:
  o que foi feito, por que foi feito assim, o que daria errado de outro jeito, e 3-5 perguntas de entrevista com resposta.
- Claude para, explica, responde dúvidas. **Só segue pra próxima etapa quando o Victor disser.**
- Mostrar rodando (painel do RabbitMQ, Mailpit, logs) a cada etapa, não só código.

## Objetivos / não-objetivos / anti-objetivos

**Objetivos**: mensageria com RabbitMQ bem feita e explicada; projeto pequeno o bastante pra um fim de semana (fase 1).

**Não-objetivos**: frontend; autenticação; gateway de pagamento real; deploy em nuvem; DDD pesado.

**Anti-objetivos** (seria fracasso mesmo funcionando):
- código que o Victor não sabe explicar;
- biblioteca escondendo os conceitos que ele precisa aprender;
- projeto tão grande que não termina.

## Decisões

| Decisão | Escolha | Quem decidiu |
|---|---|---|
| Tema | Cobrança de consultas de uma clínica | proposta Claude, Victor seguiu |
| Mensageria fase 1 | **RabbitMQ** | Victor |
| Biblioteca | **`RabbitMQ.Client` oficial, sem MassTransit** (MassTransit v9 é pago; v8 sai do suporte em 31/12/2026; e esconderia os conceitos) | Victor (opção A) |
| Fase 2 | **Kafka** como histórico de auditoria dos eventos, num 2º fim de semana | Victor |
| Opcional | Etapa comparando com MassTransit | proposta Claude |
| Stack | .NET 10, PostgreSQL, Docker Compose, Mailpit, Testcontainers, Bruno, padrão do `vertical-slice-template` (slnx, Directory.Packages.props, .editorconfig) | Claude |
| Pasta / nome | `clinica-cobranca` | Claude (Victor pode trocar) |

## Como funciona (visão geral)

```
[Consultas.Api] --ConsultaFinalizada--> exchange "clinica.eventos" (topic)
                                            |                       |
                          fila cobranca.consulta-finalizada   fila notificacao.eventos
                                            |                       |
                                  [Cobranca.Worker]          [Notificacao.Worker]
                           gera fatura, chama gateway        manda email (Mailpit):
                           falso (falha 30%, configurável)   "fatura gerada", "pagamento
                                            |                 aprovado/recusado"
                       FaturaGerada / PagamentoAprovado / PagamentoRecusado --> clinica.eventos
```

Projetos (proposta):
- `Clinica.Contratos`: records dos eventos + envelope (message-id, tipo, correlation-id, data).
- `Clinica.Mensageria`: código compartilhado fino: conexão, publicar, consumir com ack manual, declarar topologia. Escrito à mão pra ser estudado.
- `Consultas.Api`: criar consulta, finalizar consulta, ver faturas/status.
- `Cobranca.Worker`: consome ConsultaFinalizada, cria fatura, chama gateway falso, publica resultado.
- `Notificacao.Worker`: consome eventos e manda email pro Mailpit.
- Um PostgreSQL com um schema por serviço (`consultas`, `cobranca`, `notificacao`): cada serviço dono dos seus dados.

Ponto importante pra entrevista: **"cartão recusado" ≠ "gateway fora do ar"**.
Recusa é resultado de negócio → vira evento `PagamentoRecusado`. Timeout/500 é falha técnica → tenta de novo.

## Etapas (fase 1)

0. **Esqueleto**: solução, docker compose (Postgres, RabbitMQ com painel, Mailpit), contratos. Sobe vazio.
1. **Primeira mensagem**: API publica `ConsultaFinalizada`; worker consome com ack manual. Exchange, fila, binding, routing key, ack, prefetch.
2. **Cobrança + Notificação**: dois serviços ouvindo o mesmo evento; gateway falso; eventos de resultado. Consumidores concorrentes com `docker compose up --scale cobranca=2`.
3. **Quando dá erro**: reenvio com atraso (filas de espera com TTL + dead-letter: 1 s, 5 s, 30 s), fila de erro final, comando pra reprocessar.
4. **Mensagem duplicada**: idempotência (tabela de mensagens processadas, mesma transação da regra de negócio).
5. **Não perder evento**: outbox na API (evento salvo na mesma transação do dado) + publicador em segundo plano com publisher confirms.
6. **Fechamento**: testes de integração com Testcontainers (RabbitMQ + Postgres), README com diagrama e roteiro "como ver funcionando", coleção Bruno.
7. (opcional) correlation-id nos logs pra seguir uma consulta pelos 3 serviços.

**Fase 2 (outro fim de semana)**: Kafka recebendo todos os eventos como histórico de auditoria; um consumidor relendo do começo. README explicando quando usar RabbitMQ e quando usar Kafka.

## Deixado pra quem implementar
Nomes de classes, formato exato do envelope, valores de TTL, como simular falha no gateway (config), seed de pacientes/médicos.

## Em aberto pro Victor
- Aprovar este documento (amanhã).
- Nome do repositório e quando deixar público (sugestão: público desde o início, commits por etapa contam a história).
