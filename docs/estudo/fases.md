# Plano de estudo: projeto clinica-cobranca

O projeto da clínica é o laboratório do roadmap backend .NET. Cada fase constrói algo real no sistema e fecha itens do `catalogo.md`. Os itens que o projeto não cobre estão na **Trilha paralela**, no fim deste arquivo.

**Painel de progresso (o Victor marca lá, o Claude não tem acesso):** ver `docs/estudo/links.local.md`

## Como ler cada fase

- **Pré-requisitos de Base**: itens revisados e fechados *nesta* fase. Antes de começar, o Claude faz uma pergunta rápida sobre cada um. Se o Victor travar, revisa primeiro.
- **Fecha**: itens principais que a fase pratica.
- **Entregáveis**: o que precisa existir no repositório para a fase acabar.
- **Quebre de propósito**: experimentos de falha obrigatórios.
- **Banca**: exemplos de perguntas. A banca de verdade (skill `/fase banca`) inclui o “Pronto quando” de cada item que a fase fecha.
- **Concluída quando**: entregáveis prontos, experimentos feitos, banca aprovada, ADR escrito, `docs/etapas/NN-tema.md` escrito e diário atualizado.

## Status das fases

| Fase | Tema | Status | Início | Fim |
|---|---|---|---|---|
| 1 | Mensageria com RabbitMQ | pendente | | |
| 2 | Idempotência, outbox e domínio | pendente | | |
| 3 | Testes unitários e de integração | pendente | | |
| 4 | Resiliência com HttpClient e Polly | pendente | | |
| 5 | Cache com Redis | pendente | | |
| 6 | Logs estruturados e OpenTelemetry | pendente | | |
| 7 | CI/CD com GitHub Actions | pendente | | |
| 8 | Kubernetes local | pendente | | |
| 9 | Kafka como histórico | pendente | | |
| 10 | Saga de estorno e contratos de eventos | pendente | | |
| 11 | Carga e performance | pendente | | |
| 12 | Nuvem AWS com Terraform | pendente | | |
| 13 | Segurança e LGPD (pode rodar a qualquer momento depois da Fase 3) | pendente | | |

Status possíveis: `pendente`, `em andamento`, `concluída`.

Prática transversal (fecha **s6** ao longo do tempo): toda decisão técnica relevante de cada fase vira um ADR curto em `docs/adr/`.

---

## Fase 1 · Mensageria com RabbitMQ

**Objetivo:** a Consultas.Api avisa a Cobrança e a Notificação por eventos, sem chamada direta, sem perder mensagem e sem travar em falha.

**Pré-requisitos de Base:** b1 HTTP · b3 Linux e terminal · b9 Pipeline, middleware e DI · b10 Configuration e Options · b11 Validação e ProblemDetails · b12 REST bem feito · b18 Docker essencial · p6 Trabalho em segundo plano

**Fecha:** p18 Mensageria com RabbitMQ

**Entregáveis**
- `docker-compose` com RabbitMQ (painel em `localhost:15672`), Postgres e os serviços.
- Exchange topic `clinica.eventos`; routing keys `consulta.finalizada`, `fatura.gerada`, `pagamento.aprovado`, `pagamento.recusado`.
- Filas duráveis e mensagens persistentes; ack manual; prefetch configurável por Options.
- Retry com espera (1 s, 5 s, 30 s) usando filas de espera com TTL + dead-letter; fila de erro `cobranca.erro`.
- Notificacao.Worker ouvindo `fatura.*` e `pagamento.*`.
- Endpoints da Api com validação e respostas ProblemDetails.

**Quebre de propósito**
- Desligue a Cobrança, finalize 20 consultas e veja a fila acumular e esvaziar quando ela volta.
- Mate o worker com mensagens unacked e confira o `redelivered`.
- Publique um JSON quebrado e acompanhe até a fila de erro.
- `docker compose up --scale cobranca=2` e observe a divisão e a ordem.

**Banca (exemplos):** ack manual x autoAck · por que não reenfileirar direto no retry · exchange x fila · o que o prefetch muda quando um consumidor cai.

**Concluída quando:** critério geral (ver “Como ler cada fase”) + ADRs destas decisões do design, escritos pelo Victor:
- `RabbitMQ.Client` oficial, sem MassTransit.
- Exchange topic `clinica.eventos` com routing keys `entidade.acao`.
- Um Postgres com um schema por serviço (`consultas`, `cobranca`, `notificacao`).
- Retry com filas de espera (TTL + dead-letter) em vez de requeue ou do plugin delayed-message.
- “Cartão recusado” é resultado de negócio (evento); timeout/500 é falha técnica (retry).
- Stack: .NET 10, padrão do `vertical-slice-template` (slnx, Directory.Packages.props, .editorconfig) e Mailpit para email.

**Mapeamento com o plano existente:** etapas do design (`docs/superpowers/specs/2026-12-05-cobranca-mensageria-design.md`, tabela também em `docs/teoria-resumo.md`).
- Etapa 0 · Esqueleto (solução, compose com Postgres, RabbitMQ e Mailpit, contratos) → entregável do `docker-compose`.
- Etapa 1 · Primeira mensagem (exchange, fila, binding, routing key, ack manual, prefetch) → exchange topic, filas duráveis, ack manual, prefetch por Options.
- Etapa 2 · Cobrança + Notificação (gateway falso, eventos de resultado, `--scale cobranca=2`) → Notificacao.Worker ouvindo `fatura.*` e `pagamento.*` e o experimento de escala.
- Etapa 3 · Quando dá erro (filas de espera 1 s/5 s/30 s com TTL + dead-letter, `cobranca.erro`, reprocessar) → entregável de retry e fila de erro.
- Novo nesta fase, sem etapa correspondente: endpoints com validação e ProblemDetails (b11) e a checagem dos pré-requisitos de Base.

## Fase 2 · Idempotência, outbox e domínio

**Objetivo:** nenhuma fatura duplicada e nenhum evento perdido, mesmo com queda no pior momento.

**Pré-requisitos de Base:** b13 SQL de consulta · b15 EF Core essencial

**Fecha:** p19 Idempotência e outbox · p8 Transações e concorrência · p9 EF Core avançado · p15 DDD tático

**Entregáveis**
- Tabela `mensagens_processadas` gravada na mesma transação da fatura.
- Tabela outbox na Consultas.Api, gravada na mesma transação que finaliza a consulta.
- Publicador em BackgroundService com publisher confirms, marcando enviados com `ExecuteUpdate`.
- Agregado `Consulta` com invariantes protegidas (sem setters públicos) e evento de domínio `ConsultaFinalizada`.
- Concorrência otimista em pelo menos uma entidade (rowversion ou xmin).

**Quebre de propósito**
- Mate o worker entre o COMMIT e o ack; prove que não sai fatura duplicada.
- Mate o publicador entre publicar e marcar enviado; prove que a duplicata é ignorada.
- Duas requisições finalizando a mesma consulta ao mesmo tempo: o que acontece?

**Banca (exemplos):** at-least-once x exactly-once · por que a outbox precisa da mesma transação · nível de isolamento padrão do Postgres e o que ele deixa passar · o que é um agregado e por que ele tem fronteira.

**Concluída quando:** critério geral (ver “Como ler cada fase”) + ADRs destas decisões do design, escritos pelo Victor:
- Só eventos, nunca comandos; o evento carrega os dados de que o consumidor precisa (event-carried state transfer).
- Idempotência com a tabela `mensagens_processadas` na mesma transação da fatura.
- Outbox na API + publicador em segundo plano com publisher confirms.

**Mapeamento com o plano existente:**
- Etapa 4 · Mensagem duplicada (tabela de mensagens processadas na mesma transação) → `mensagens_processadas`.
- Etapa 5 · Não perder evento (outbox na API + publicador em segundo plano com publisher confirms) → outbox e publicador.
- Novo nesta fase, sem etapa correspondente: agregado `Consulta` com evento de domínio (p15), concorrência otimista (p8) e `ExecuteUpdate` (p9). O design listava “DDD pesado” como não-objetivo; aqui é só DDD tático no agregado.
- Demais etapas do plano antigo: Etapa 6 (testes com Testcontainers, README, Bruno) → Fase 3; Etapa 7 (correlation-id nos logs) → Fase 6; “fase 2 Kafka” do design → Fase 9.

## Fase 3 · Testes unitários e de integração

**Objetivo:** confiar no sistema sem testar na mão.

**Pré-requisitos de Base:** b17 Teste unitário

**Fecha:** p12 Testes de integração · p13 Estratégia de testes

**Entregáveis**
- Testes unitários das regras de cobrança (xUnit, AAA, Theory).
- Testes de integração com `WebApplicationFactory` + Testcontainers (Postgres e RabbitMQ reais).
- Um teste ponta a ponta: finalizar consulta → fatura criada.
- Um teste que prova a idempotência da Fase 2.
- Opcional: Stryker nas regras de cobrança (adianta s19).

**Quebre de propósito:** introduza um bug de propósito e veja qual teste pega. Se nenhum pegar, o que faltou?

**Banca (exemplos):** o que mockar e o que não mockar · teste frágil · por que cobertura não é meta.

## Fase 4 · Resiliência com HttpClient e Polly

**Objetivo:** a Cobrança sobrevive a um gateway de pagamento instável.

**Pré-requisitos de Base:** b7 Exceções e tratamento de erro

**Fecha:** p5 HttpClientFactory e resiliência · p1 async/await a fundo

**Entregáveis**
- Gateway de pagamento falso (serviço separado) com latência, erro 500 e timeout configuráveis.
- `HttpClientFactory` + `Microsoft.Extensions.Http.Resilience` (ou Polly): retry com backoff e jitter, timeout, circuit breaker.
- `CancellationToken` atravessando do worker até a chamada HTTP.

**Quebre de propósito:** 100% de falha no gateway e veja o circuito abrir; volte e veja fechar. Trave uma chamada com `.Result` num contexto de propósito e explique o que aconteceu.

**Banca (exemplos):** retry x circuit breaker · por que jitter · onde o CancellationToken precisa passar · diferença entre retry do Polly e retry da fila.

## Fase 5 · Cache com Redis

**Objetivo:** consultas frequentes saem do cache, sem servir dado velho.

**Pré-requisitos de Base:** b4 Estruturas de dados e Big-O · b6 LINQ, IEnumerable e IQueryable

**Fecha:** p11 Cache e Redis

**Entregáveis**
- Redis no compose; cache-aside para consulta e paciente (HybridCache ou IDistributedCache).
- Invalidação por evento (ex.: `consulta.finalizada` invalida a chave).
- Proteção contra stampede.

**Quebre de propósito:** derrube o Redis: a API continua funcionando? Mude um dado direto no banco: quanto tempo ele fica velho?

**Banca (exemplos):** quando cache vira bug · TTL x invalidação · cache stampede.

## Fase 6 · Logs estruturados e OpenTelemetry

**Objetivo:** seguir uma consulta da Api até o email sem abrir o código.

**Fecha:** p26 Logging estruturado · s14 OpenTelemetry e SLO

**Entregáveis**
- Serilog com logs estruturados; nada de dado sensível de paciente nos logs.
- Correlation id propagado nos headers das mensagens.
- OpenTelemetry com um trace atravessando Api → RabbitMQ → Cobrança → Notificação, visto no Jaeger ou Grafana (no compose).
- Métricas: mensagens processadas, falhas, tamanho da fila; um SLO simples e um alerta.

**Quebre de propósito:** cause uma falha na Cobrança e ache a causa só pelo trace.

**Banca (exemplos):** log x métrica x trace · como o contexto do trace passa pela fila · SLI x SLO.

## Fase 7 · CI/CD com GitHub Actions

**Objetivo:** todo push builda, testa e gera imagem sem ninguém mexer.

**Pré-requisitos de Base:** b2 Git além do commit

**Fecha:** p23 CI/CD escrito por você

**Entregáveis**
- Workflow escrito pelo Victor (o Claude só revisa): restore, build, testes (Testcontainers no runner), build e push das imagens para o GHCR.
- Cache de dependências; jobs separados; secrets no GitHub.

**Quebre de propósito:** quebre um teste e veja o PR ser bloqueado.

**Banca (exemplos):** o que roda em cada job e por quê · como os secrets chegam ao workflow.

## Fase 8 · Kubernetes local

**Objetivo:** rodar o sistema num cluster e entender o OOMKilled que você já viveu em homologação.

**Fecha:** p25 Kubernetes para dev · p7 Rate limiting, health checks e versionamento · p2 Memória e garbage collector

**Entregáveis**
- Cluster local (kind ou k3d); manifests de deployment, service, configmap e secret.
- Requests e limits em todos os pods; liveness e readiness separados.
- Rate limiting em pelo menos um endpoint.

**Quebre de propósito:** provoque um OOMKilled de propósito (limit baixo + alocação grande) e depois corrija com streaming, como num projeto do trabalho. Mate um pod e veja o readiness tirar ele do service.

**Banca (exemplos):** request x limit · liveness x readiness · por que ler em lote reduz o pico de memória · o que é LOH.

## Fase 9 · Kafka como histórico

**Objetivo:** um histórico de todos os eventos que pode ser relido desde o início.

**Fecha:** s8 Kafka

**Entregáveis**
- Kafka (KRaft) no compose; os eventos também vão para um tópico de auditoria.
- Chave de partição `consultaId`; consumidor de auditoria; consumidor novo relendo do offset 0.

**Quebre de propósito:** dois consumidores no mesmo grupo e um caindo: o que acontece com as partições?

**Banca (exemplos):** partição e ordem · consumer group · RabbitMQ x Kafka para este sistema.

**Concluída quando:** critério geral (ver “Como ler cada fase”) + ADR, escrito pelo Victor, da decisão do design: Kafka só como histórico de auditoria (RabbitMQ continua no fluxo de cobrança).

## Fase 10 · Saga de estorno e contratos de eventos

**Objetivo:** estornar um pagamento entre serviços sem transação distribuída.

**Fecha:** s9 Sagas · s10 Contratos de eventos

**Entregáveis**
- Fluxo de estorno com compensação (orquestração ou coreografia, decisão registrada em ADR).
- Versão 2 de um evento sem quebrar o consumidor antigo.
- Inbox no consumidor, se fizer sentido.

**Quebre de propósito:** o gateway estorna e a Notificação cai: o estado final fica consistente?

**Banca (exemplos):** orquestração x coreografia · compensação não é rollback · como versionar um evento.

## Fase 11 · Carga e performance

**Objetivo:** saber quanto o sistema aguenta e onde ele quebra, medindo.

**Fecha:** s16 Teste de carga · p27 Diagnóstico de performance em .NET

**Entregáveis**
- Script k6 no fluxo de finalizar consulta.
- Diagnóstico com dotnet-counters e dotnet-trace; um gargalo achado e corrigido, com antes e depois.
- BenchmarkDotNet num trecho quente (adianta s1).

**Banca (exemplos):** latência p95 x média · como você achou o gargalo · o que a ferramenta mostrou.

## Fase 12 · Nuvem AWS com Terraform

**Objetivo:** subir o sistema na AWS com um comando e destruir com outro.

**Fecha:** s11 Infraestrutura como código · p20 Broker gerenciado na nuvem · p24 AWS base

**Entregáveis**
- Terraform: VPC simples, RDS Postgres, SQS/SNS no lugar do RabbitMQ (ou Amazon MQ), ECS Fargate.
- IAM com menor privilégio; alarme de custo configurado **antes** do primeiro apply.
- `terraform destroy` no mesmo dia.

**Banca (exemplos):** mapeamento RabbitMQ → SQS/SNS · política IAM da Cobrança · onde está o state do Terraform.

## Fase 13 · Segurança e LGPD

**Objetivo:** proteger dado de paciente como num sistema de saúde de verdade. Pode ser feita a qualquer momento depois da Fase 3 (precisa de testes para provar as correções).

**Fecha:** p4 Autenticação e autorização · p21 OWASP API Top 10 · p22 Segredos e criptografia · s17 OAuth2 e OpenID Connect · s18 Dados sensíveis de saúde

**Entregáveis**
- Keycloak no compose; a Consultas.Api valida tokens OIDC (authorization code com PKCE para usuário, client credentials entre serviços).
- Policies de autorização: paciente só vê as próprias consultas e faturas; recepção e financeiro com papéis diferentes.
- Segredos fora do repositório (user-secrets local, variáveis no compose, secrets no k8s).
- LGPD: dado sensível mascarado nos logs e nas mensagens, trilha de auditoria de quem acessou o prontuário, um campo criptografado em repouso.

**Quebre de propósito:** tente ler a consulta de outro paciente trocando o id (IDOR) e escreva o teste que prova a correção. Mande um campo extra no POST (mass assignment). Procure CPF nos logs do Jaeger.

**Banca (exemplos):** JWT próprio x provedor OIDC · authorization code com PKCE · por que IDOR é o erro mais comum de API · quais dados de saúde são sensíveis pela LGPD e o que isso muda no código.

---

## Trilha paralela

Itens que o projeto não cobre: são mais conceito do que sistema, então rendem mais como exercício isolado do que enfiados na clínica. Cadência sugerida: **um dia por semana**, usando a skill `/estudar-item <id>`, com mini-labs em `labs/`. Siga a ordem; itens de carreira (p28, p29, p30, s20, s21) são praticados no trabalho e só registrados aqui.

1. **Base:** b5 OOP e SOLID · b8 Generics e delegates · b14 Índices e plano de execução · b16 Dapper e SQL cru · b19 Debugar e ler código alheio
2. **Pleno, código e dados:** p3 Imutabilidade e coleções · p10 PostgreSQL de verdade · p14 Clean Architecture e Vertical Slice · p16 CQRS e Mediator · p17 Monólito modular
3. **Pleno, carreira (contínuo):** p28 Code review · p29 Estimar e comunicar · p30 Inglês técnico B2
4. **Sênior, C#:** s1 Performance em C# · s2 Concorrência · s3 Internals do runtime
5. **Sênior, arquitetura:** s4 DDD estratégico · s5 Microsserviços com critério · s6 ADRs (transversal) · s7 System design
6. **Sênior, nuvem e operação:** s12 Arquitetura na nuvem · s13 Deploy seguro · s15 Incidentes e postmortem
7. **Sênior, qualidade:** s19 Qualidade avançada
8. **Sênior, carreira:** s20 Mentoria e influência · s21 Visão de produto · s22 IA como diferencial
