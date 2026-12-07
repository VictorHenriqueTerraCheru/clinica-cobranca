# Andamento do projeto

Diário do que já foi feito e do que vem a seguir. Atualizar no fim de cada sessão.

## 05/12/2026: design e teoria

**Feito**
- Design do projeto escrito: `docs/superpowers/specs/2026-12-05-cobranca-mensageria-design.md`.
  Status: **rascunho, aguardando aprovação do Victor**. Nada de código ainda.
- Guia de teoria, versão 1 (densa, para quem já sabe o básico). Victor achou difícil: leu só o começo.
- Guia de teoria, versão 2, **do zero, para iniciante**: `docs/teoria.html`.
  - Publicado como artifact privado: link, slug e como republicar em `docs/estudo/links.local.md` (não versionado).
  - 14 capítulos em 4 partes (básico → organizando mensagens → quando dá errado → juntando tudo),
    glossário com 47 termos, teste rápido por parte, 13 perguntas de entrevista.
  - Analogia única do restaurante: garçom = produtor (Consultas.Api), comanda = mensagem,
    trilho = fila, expedidor = exchange, cozinheiro = consumidor (Cobranca.Worker),
    caderno de comandas feitas = idempotência, página "comandas a pendurar" = outbox, diário = Kafka.
  - Simuladores: fila com consumidor liga/desliga (topo), routing key topic (cap. 5),
    ack manual x autoAck com prefetch (cap. 8), fluxo completo animado (cap. 13).
- Resumo técnico para consulta rápida: `docs/teoria-resumo.md` (conteúdo da versão 1).

**Entendimento do Victor até agora**
- Leu o começo da versão 1. Entendeu "o RabbitMQ fica guardando as coisas".
  Ajuste explicado (está no cap. 2 da versão 2): ele é intermediário, guarda só até o consumidor
  confirmar (ack) e depois apaga; com fila durável + mensagem persistente, guarda em disco.

**Próximos passos**
1. Victor lê a Parte 1 do guia (capítulos 1 a 4) e traz as dúvidas.
2. Victor aprova (ou corrige) o design. Em aberto: nome do repositório e se fica público desde o início
   (sugestão: público já, um commit por etapa).
3. Plano de implementação (superpowers:writing-plans).
4. Etapa 0: esqueleto (solução .NET 10, docker compose com Postgres, RabbitMQ com painel e Mailpit, contratos).

## 06/12/2026: leitura e material complementar
- Victor lendo o guia (`teoria.html`); ainda sem dúvidas trazidas. Próximos passos de cima continuam valendo.
- Pasta ainda não é repositório git (criar na Etapa 0, depois de decidir nome/visibilidade).

## Material complementar (balta.io)
Explorado em 06/12/2026. Não tem curso de RabbitMQ; o guia + o projeto continuam sendo a base.
- Curso "Fundamentos dos Microsserviços" (2h): aulas Armazenamento, Transações, Comunicação, Protocolos,
  Circuit Breaker e Retry → caps. 2, 7, 10 e 12 do guia.
- Curso "Fundamentos do Event-Driven Architecture" (1h56): módulo 1 (Messages, Events, Commands; prós/contras)
  → caps. 6 e 7. Módulo 2 (Kafka) só na fase 2; usa Zookeeper, que o Kafka 4 não usa mais (KRaft).
- Artigos: "Quando o código idempotente mente para você" (Etapa 4), "Background Services em C# e .NET"
  (Workers e outbox), "Queue-based load leveling" (cap. 2/9).

## Como trabalhamos (decidido pelo Victor)
- Claude escreve o código aos poucos; Victor acompanha cada etapa em detalhe.
- Uma etapa por vez. No fim de cada uma: commit + `docs/etapas/NN-nome.md` (o que foi feito, por quê,
  o que daria errado de outro jeito, 3 a 5 perguntas de entrevista com resposta).
- Só segue para a próxima etapa quando o Victor mandar.
- Mostrar rodando (painel do RabbitMQ, Mailpit, logs), não só o código.
- Victor é iniciante em mensageria: explicar do básico, definir cada termo na primeira vez,
  usar a analogia do restaurante e ligar ao exemplo da clínica.

## 07/12/2026: plano de estudo (kit-estudo)
- Instalado o plano de estudo do roadmap júnior → sênior: `docs/estudo/` (fases, catálogo, diário, README),
  skills `/fase` e `/estudar-item` em `.claude/skills/`, `docs/adr/README.md`, `labs/README.md`.
  Seção “Modo estudo” acrescentada ao `CLAUDE.md`.
- **Mudou a forma de trabalho:** agora o Victor implementa e o Claude explica, dá esqueleto e revisa como PR
  (regra 2 do Modo estudo). O item “Claude escreve o código aos poucos” de “Como trabalhamos” acima e do design
  não vale mais.
- Registro: este arquivo continua como estado do projeto; sessões de estudo vão em `docs/estudo/diario.md`.
- `docs/etapas/NN-tema.md` continua, agora um por **fase** do plano novo, escrito pelo Victor ao fechar a fase.
- “Fase” agora = as 13 fases de `docs/estudo/fases.md` (etapas 0–3 → Fase 1; etapas 4–5 → Fase 2; Kafka → Fase 9).

- Repositório publicado: https://github.com/VictorHenriqueTerraCheru/clinica-cobranca (público, branch `main`).
  Antes do push, os arquivos versionados ficaram sem menção a empresas, assuntos profissionais pessoais, projetos do trabalho
  e links pessoais (regra “Privacidade” no `CLAUDE.md`; links pessoais em `docs/estudo/links.local.md`, não versionado).
- ADRs: escritos no fechamento da fase que implementa cada decisão (lista no “Concluída quando” das Fases 1, 2 e 9).

**Próximos passos**
1. Victor lê o design e traz as dúvidas; depois aprova (ou corrige), agora sabendo que ele implementa.
2. `/fase 1`: checagem de pré-requisitos e Etapa 0 (esqueleto: solução .NET 10 + compose com RabbitMQ, Postgres e Mailpit).
