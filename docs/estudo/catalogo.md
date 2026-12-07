# Catálogo de itens do roadmap

Os 71 itens do roadmap backend .NET (Base → Pleno → Sênior). Cada item diz o que é, o critério “Pronto quando” e onde estudar.

- **No projeto**: em qual fase do `fases.md` o item é praticado. “Trilha paralela” = estudado fora do projeto da clínica (ver ordem em `fases.md`).
- **Status (Domino / Com IA / Falta)** não fica aqui: o Victor marca no painel. O Claude só registra no `diario.md` quando um item está “pronto para marcar”.

## Base

Comece por aqui, na ordem. Parte disso você já sabe: passe rápido, cumpra o “Pronto quando” e marque. É o que entrevistador pergunta primeiro.

### Fundamentos

#### b1 · HTTP de verdade
- **O que é:** Verbos, status codes, headers, cache HTTP, CORS e idempotência dos verbos.
- **Pronto quando:** Explicar por que PUT é idempotente e POST não, e o que acontece num preflight de CORS.
- **Onde estudar:** MDN HTTP; desenvolvedor.io: Fundamentos de APIs em ASP.NET Core
- **No projeto:** Fase 1

#### b2 · Git além do commit
- **O que é:** Rebase x merge, cherry-pick, resolver conflito, reflog, bisect.
- **Pronto quando:** Desfazer um rebase errado pelo reflog e achar com bisect o commit que quebrou um teste.
- **Onde estudar:** desenvolvedor.io: Git e GitHub do Zero ao Avançado
- **No projeto:** Fase 7

#### b3 · Linux e terminal
- **O que é:** Arquivos, permissões, processos, variáveis de ambiente, ler logs. Todo container roda Linux.
- **Pronto quando:** Entrar num container rodando, achar o processo, ler o log e checar uma variável de ambiente sem tutorial.
- **Onde estudar:** balta.io: trilha Fundamentos da Computação (sistemas operacionais)
- **No projeto:** Fase 1

#### b4 · Estruturas de dados e Big-O
- **O que é:** Lista, dicionário (hash), fila, pilha, árvore e o custo de cada operação.
- **Pronto quando:** Explicar por que Dictionary é O(1) e quando um List.Contains dentro de um loop vira gargalo.
- **Onde estudar:** CS50; balta.io: trilha Fundamentos da Computação
- **No projeto:** Fase 5

### C# e runtime

#### b5 · Orientação a objetos e SOLID
- **O que é:** Encapsulamento, herança x composição, os cinco princípios aplicados.
- **Pronto quando:** Refatorar uma classe com três violações e justificar cada mudança.
- **Onde estudar:** balta.io: trilha Advanced .NET Developer (Fundamentos dos Design Patterns); desenvolvedor.io: Programação Profissional com Clean Code
- **No projeto:** Trilha paralela

#### b6 · LINQ, IEnumerable e IQueryable
- **O que é:** Execução adiada, múltipla enumeração, o que vira SQL e o que roda em memória.
- **Pronto quando:** Prever quantas queries um trecho com EF gera e explicar por que um ToList no lugar errado puxa a tabela inteira.
- **Onde estudar:** Microsoft Learn: LINQ; balta.io: trilha .NET Developer Fundamentals
- **No projeto:** Fase 5

#### b7 · Exceções e tratamento de erro
- **O que é:** Quando lançar, quando retornar resultado, exceções de domínio, middleware global.
- **Pronto quando:** Desenhar o fluxo de um erro de validação e de um erro inesperado até o JSON que o cliente recebe.
- **Onde estudar:** Microsoft Learn: Handle errors in ASP.NET Core
- **No projeto:** Fase 4

#### b8 · Generics, delegates e extension methods
- **O que é:** Func, Action, constraints, métodos de extensão.
- **Pronto quando:** Escrever um método genérico com constraint e explicar o que o compilador gera.
- **Onde estudar:** balta.io: trilha .NET Developer Fundamentals
- **No projeto:** Trilha paralela

### ASP.NET Core

#### b9 · Pipeline, middleware e injeção de dependência
- **O que é:** Ordem do pipeline, lifetimes (singleton, scoped, transient) e o bug de scoped dentro de singleton.
- **Pronto quando:** Explicar o que é captive dependency e corrigir um DbContext injetado num singleton.
- **Onde estudar:** balta.io: Dominando Injeção de Dependência; desenvolvedor.io: Iniciando com ASP.NET Core
- **No projeto:** Fase 1

#### b10 · Configuration e Options pattern
- **O que é:** appsettings por ambiente, variáveis de ambiente, IOptions x IOptionsSnapshot x IOptionsMonitor.
- **Pronto quando:** Trocar uma configuração em produção sem recompilar e explicar de onde o valor veio.
- **Onde estudar:** Microsoft Learn: Options pattern
- **No projeto:** Fase 1

#### b11 · Validação e erros padronizados
- **O que é:** FluentValidation, ProblemDetails, status code certo para cada caso.
- **Pronto quando:** Uma API sua devolve 400, 404, 409 e 422 nos casos certos, com corpo ProblemDetails.
- **Onde estudar:** Microsoft Learn: ProblemDetails; desenvolvedor.io: REST com ASP.NET Core WebAPI
- **No projeto:** Fase 1

#### b12 · REST bem feito
- **O que é:** Recursos, paginação, filtros, ordenação, versionamento.
- **Pronto quando:** Implementar paginação por cursor e explicar quando ela é melhor que offset.
- **Onde estudar:** desenvolvedor.io: REST com ASP.NET Core WebAPI
- **No projeto:** Fase 1

### Dados

#### b13 · SQL de consulta
- **O que é:** Joins, agregações, CTE, window functions, subqueries.
- **Pronto quando:** Resolver um ranking por grupo com ROW_NUMBER sem consultar.
- **Onde estudar:** desenvolvedor.io: SQL para Desenvolvedores
- **No projeto:** Fase 2

#### b14 · Índices e plano de execução
- **O que é:** Seek x scan, key lookup, índice composto, cobertura, estatísticas.
- **Pronto quando:** Ler um plano e explicar o caso dos 40 s para 2 ms para alguém de fora.
- **Onde estudar:** Use The Index, Luke
- **No projeto:** Trilha paralela

#### b15 · EF Core essencial
- **O que é:** Migrations, relacionamentos, tracking x AsNoTracking, Include, N+1.
- **Pronto quando:** Achar e corrigir um N+1 olhando o SQL gerado no log.
- **Onde estudar:** balta.io: trilha .NET Data Access; desenvolvedor.io: Dominando o Entity Framework Core
- **No projeto:** Fase 2

#### b16 · Dapper e SQL cru
- **O que é:** Quando sair do ORM, mapeamento, parâmetros e SQL injection.
- **Pronto quando:** Justificar por que uma consulta específica ficou em Dapper e não em EF.
- **Onde estudar:** balta.io: curso de Dapper (você já fez, revise)
- **No projeto:** Trilha paralela

### Testes

#### b17 · Teste unitário
- **O que é:** xUnit, padrão AAA, Theory, mocks com Moq ou NSubstitute, o que vale testar.
- **Pronto quando:** Escrever do zero, sem IA, os testes de uma classe de regra com três dependências.
- **Onde estudar:** balta.io: Refatorando para testes de unidade; desenvolvedor.io: Dominando os Testes de Software
- **No projeto:** Fase 3

### Cloud e DevOps

#### b18 · Docker essencial
- **O que é:** Imagem x container, Dockerfile multi-stage, camadas e cache, volumes, compose.
- **Pronto quando:** Escrever o Dockerfile de uma API .NET do zero e explicar cada linha e o tamanho final da imagem.
- **Onde estudar:** balta.io: Docker para devs .NET; desenvolvedor.io: Docker do Zero ao Avançado
- **No projeto:** Fase 1

### Carreira

#### b19 · Debugar e ler código alheio
- **O que é:** Debugger, breakpoint condicional, logs, investigar sistema legado.
- **Pronto quando:** Investigar um bug num módulo que você nunca abriu e escrever a causa raiz em um parágrafo.
- **Onde estudar:** Prática diária; docs do debugger do Rider
- **No projeto:** Trilha paralela

## Pleno

O alvo de 2027. Fechando estes itens você deixa de depender do Claude para decidir e passa a usá-lo para acelerar.

### C# e runtime

#### p1 · async/await a fundo
- **O que é:** Task, máquina de estados, deadlock com .Result, CancellationToken, WhenAll, IAsyncEnumerable.
- **Pronto quando:** Explicar por que .Result pode travar e por onde o CancellationToken precisa passar numa request.
- **Onde estudar:** Stephen Cleary: Concurrency in C# Cookbook; blog do Cleary
- **No projeto:** Fase 4

#### p2 · Memória e garbage collector
- **O que é:** Stack x heap, value x reference, gerações do GC, LOH, IDisposable, streams.
- **Pronto quando:** Contar a história do 1 GB para 250 MB explicando LOH, lotes e streaming, sem olhar o código.
- **Onde estudar:** Konrad Kokosa: Pro .NET Memory Management; Microsoft Learn: GC fundamentals
- **No projeto:** Fase 8

#### p3 · Imutabilidade e coleções
- **O que é:** records, init, coleções imutáveis, ConcurrentDictionary e quando usar cada coleção.
- **Pronto quando:** Escolher a coleção certa para cinco cenários e justificar pelo custo.
- **Onde estudar:** Microsoft Learn: Collections
- **No projeto:** Trilha paralela

### ASP.NET Core

#### p4 · Autenticação e autorização
- **O que é:** JWT (assinatura, claims, expiração), refresh token com rotação e revogação, policies.
- **Pronto quando:** Desenhar no papel o fluxo de refresh com rotação e explicar como derruba uma sessão roubada.
- **Onde estudar:** balta.io: Segurança em APIs ASP.NET com JWT e Bearer Authentication
- **No projeto:** Fase 13

#### p5 · HttpClientFactory e resiliência
- **O que é:** Polly ou Microsoft.Extensions.Http.Resilience: retry com backoff e jitter, timeout, circuit breaker.
- **Pronto quando:** Gateway falso instável no projeto âncora sobrevivendo, com o circuito abrindo e fechando no log.
- **Onde estudar:** Microsoft Learn: Build resilient HTTP apps; docs do Polly
- **No projeto:** Fase 4

#### p6 · Trabalho em segundo plano
- **O que é:** BackgroundService, Hangfire ou Quartz, desligamento gracioso.
- **Pronto quando:** Um worker que para no meio sem perder trabalho quando o container recebe SIGTERM.
- **Onde estudar:** Microsoft Learn: Hosted services
- **No projeto:** Fase 1

#### p7 · Rate limiting, health checks e versionamento
- **O que é:** Proteger a API, informar saúde ao orquestrador, evoluir contrato sem quebrar cliente.
- **Pronto quando:** API com liveness e readiness separados e limite por usuário funcionando.
- **Onde estudar:** Microsoft Learn: Rate limiting middleware; Health checks
- **No projeto:** Fase 8

### Dados

#### p8 · Transações e concorrência no banco
- **O que é:** Níveis de isolamento, locks, deadlocks, concorrência otimista com rowversion.
- **Pronto quando:** Reproduzir um deadlock em duas abas do SSMS e explicar como evitar.
- **Onde estudar:** desenvolvedor.io: SQL para Desenvolvedores; docs do SQL Server sobre isolamento
- **No projeto:** Fase 2

#### p9 · EF Core avançado
- **O que é:** ExecuteUpdate, split query, compiled queries, interceptors, concurrency tokens.
- **Pronto quando:** Trocar um loop de SaveChanges por ExecuteUpdate e medir a diferença.
- **Onde estudar:** desenvolvedor.io: Dominando o Entity Framework Core
- **No projeto:** Fase 2

#### p10 · PostgreSQL de verdade
- **O que é:** Tipos, índices GIN e BRIN, EXPLAIN ANALYZE, JSONB, pgvector.
- **Pronto quando:** Explicar o índice de uma coluna pgvector e o EXPLAIN de uma busca vetorial.
- **Onde estudar:** balta.io: Postgres para devs .NET; Dominando Postgres com Entity Framework
- **No projeto:** Trilha paralela

#### p11 · Cache e Redis
- **O que é:** Cache em memória e distribuído, cache-aside, TTL, invalidação, cache stampede, HybridCache.
- **Pronto quando:** Explicar quando o cache vira bug e invalidar uma chave a partir de um evento.
- **Onde estudar:** Microsoft Learn: HybridCache; redis.io/learn
- **No projeto:** Fase 5

### Testes

#### p12 · Testes de integração
- **O que é:** WebApplicationFactory, Testcontainers com banco e broker reais.
- **Pronto quando:** Pipeline rodando testes que sobem Postgres e RabbitMQ em container.
- **Onde estudar:** Testcontainers for .NET; desenvolvedor.io: Dominando os Testes de Software
- **No projeto:** Fase 3

#### p13 · Estratégia de testes
- **O que é:** Pirâmide, o que mockar, testes frágeis, cobertura como sintoma e não meta.
- **Pronto quando:** Explicar por que os 2.500 casos das calculadoras são testes bons ou ruins.
- **Onde estudar:** Vladimir Khorikov: Unit Testing Principles, Practices, and Patterns
- **No projeto:** Fase 3

### Arquitetura

#### p14 · Clean Architecture e Vertical Slice
- **O que é:** Camadas x fatias, custo de cada abstração.
- **Pronto quando:** Explicar por que um projeto do trabalho foi para Vertical Slice e o que se perdeu com isso.
- **Onde estudar:** balta.io: Arquitetura Limpa com .NET
- **No projeto:** Trilha paralela

#### p15 · DDD tático
- **O que é:** Entidade, value object, agregado, invariante, domain event, repositório.
- **Pronto quando:** Modelar um agregado Consulta com invariantes protegidas e sem setters públicos.
- **Onde estudar:** balta.io: Modelando Domínios Ricos; desenvolvedor.io: Modelagem de Domínios Ricos
- **No projeto:** Fase 2

#### p16 · CQRS e Mediator
- **O que é:** Separar leitura e escrita, quando o Mediator ajuda e quando só adiciona camada.
- **Pronto quando:** Defender em dois minutos quando você NÃO usaria CQRS.
- **Onde estudar:** balta.io: Dominando Mediator
- **No projeto:** Trilha paralela

#### p17 · Monólito modular
- **O que é:** Módulos com fronteira, comunicação interna, banco por módulo.
- **Pronto quando:** Explicar por que um sistema de identidade compartilhado é um monólito modular e não microsserviços.
- **Onde estudar:** desenvolvedor.io: Fundamentos de Arquitetura de Software
- **No projeto:** Trilha paralela

### Mensageria e distribuídos

#### p18 · Mensageria com RabbitMQ
- **O que é:** Exchanges, filas, ack, prefetch, DLQ, retry com espera. Você está estudando agora.
- **Pronto quando:** Terminar a etapa 1 do projeto âncora e responder as perguntas de entrevista do seu guia sem abrir.
- **Onde estudar:** Seu guia “Mensageria na clínica”; RabbitMQ tutorials
- **No projeto:** Fase 1

#### p19 · Idempotência e outbox
- **O que é:** At-least-once, consumidor idempotente, dual write, outbox, publisher confirms.
- **Pronto quando:** Derrubar o worker entre o INSERT e o ack e provar que não sai fatura duplicada.
- **Onde estudar:** Seu guia, capítulos 11 e 12; microservices.io: Transactional outbox
- **No projeto:** Fase 2

#### p20 · Broker gerenciado na nuvem
- **O que é:** SQS e SNS na AWS ou Azure Service Bus: filas, tópicos, DLQ, visibilidade.
- **Pronto quando:** Mapear cada conceito do RabbitMQ para o equivalente no SQS e no Service Bus.
- **Onde estudar:** AWS Skill Builder; Microsoft Learn: Service Bus
- **No projeto:** Fase 12

### Segurança

#### p21 · OWASP API Top 10
- **O que é:** Broken access control (IDOR), mass assignment, injeção, SSRF, exposição de dados.
- **Pronto quando:** Achar um IDOR numa API sua e corrigir com autorização por recurso.
- **Onde estudar:** OWASP API Security Top 10
- **No projeto:** Fase 13

#### p22 · Segredos e criptografia
- **O que é:** Hash de senha (PBKDF2, bcrypt, Argon2), TLS, secrets manager, nunca segredo no repositório.
- **Pronto quando:** Explicar por que hash de senha precisa ser lento e onde ficam as chaves da sua API.
- **Onde estudar:** desenvolvedor.io: Fundamentos de Criptografia e Hashing
- **No projeto:** Fase 13

### Cloud e DevOps

#### p23 · CI/CD escrito por você
- **O que é:** GitHub Actions: build, testes, imagem, deploy, ambientes, secrets.
- **Pronto quando:** Escrever o workflow do projeto âncora do zero, sem IA gerar o YAML.
- **Onde estudar:** desenvolvedor.io: Dominando o GitHub Actions; balta.io: trilha DevOps
- **No projeto:** Fase 7

#### p24 · AWS base
- **O que é:** IAM (políticas e roles), S3 (presigned URL, lifecycle), CloudFront (cache e invalidação), RDS, ECS.
- **Pronto quando:** Explicar a política IAM que deixa sua API escrever no bucket e nada além disso.
- **Onde estudar:** AWS Skill Builder (Cloud Practitioner, depois Developer Associate)
- **No projeto:** Fase 12

#### p25 · Kubernetes para dev
- **O que é:** Pod, deployment, service, configmap, secret, requests e limits, probes.
- **Pronto quando:** Explicar o estouro do pod em homologação em termos de limits e o que é OOMKilled.
- **Onde estudar:** desenvolvedor.io: Dominando o Kubernetes
- **No projeto:** Fase 8

### Observabilidade e performance

#### p26 · Logging estruturado
- **O que é:** Serilog, níveis, correlation id, não logar dado sensível (saúde e LGPD).
- **Pronto quando:** Seguir uma request por três serviços só pelo correlation id.
- **Onde estudar:** docs do Serilog; Microsoft Learn: Logging in .NET
- **No projeto:** Fase 6

#### p27 · Diagnóstico de performance em .NET
- **O que é:** dotnet-counters, dotnet-trace, dotnet-dump, BenchmarkDotNet.
- **Pronto quando:** Achar com ferramenta, e não no chute, onde está a alocação de um endpoint lento.
- **Onde estudar:** Microsoft Learn: .NET diagnostic tools; BenchmarkDotNet
- **No projeto:** Fase 11

### Carreira

#### p28 · Code review que agrega
- **O que é:** Revisar PR de colega apontando risco, não estilo.
- **Pronto quando:** Três PRs revisados por você com comentário que mudou o código.
- **Onde estudar:** Google Engineering Practices: code review
- **No projeto:** Trilha paralela

#### p29 · Estimar e comunicar
- **O que é:** Quebrar tarefa, estimar com margem, avisar atraso cedo.
- **Pronto quando:** Quebrar uma feature de um projeto do trabalho em tarefas e errar a estimativa em menos de 30%.
- **Onde estudar:** Prática no trabalho
- **No projeto:** Trilha paralela

#### p30 · Inglês técnico B2
- **O que é:** Ler docs e RFCs, escrever PR e issue em inglês, entrevista básica.
- **Pronto quando:** Fazer uma mock interview técnica de 20 minutos em inglês.
- **Onde estudar:** Escrever seus commits e PRs pessoais em inglês; mock interviews
- **No projeto:** Trilha paralela

## Sênior

Anotado desde já, como você pediu. Metade é técnica profunda; a outra metade é responsabilidade que só vem com tempo de casa.

### C# e runtime

#### s1 · Performance em C#
- **O que é:** Span, Memory, ArrayPool, ValueTask, struct x class, alocações.
- **Pronto quando:** Reduzir alocações de um parser e provar com BenchmarkDotNet.
- **Onde estudar:** Microsoft Learn: Memory and spans
- **No projeto:** Trilha paralela

#### s2 · Concorrência
- **O que é:** lock, SemaphoreSlim, Interlocked, Channels, race condition, starvation do thread pool.
- **Pronto quando:** Explicar quando usar SemaphoreSlim e implementar um produtor e consumidor com Channels.
- **Onde estudar:** Concurrency in C# Cookbook
- **No projeto:** Trilha paralela

#### s3 · Internals do runtime
- **O que é:** JIT e tiered compilation, GC server x workstation, Native AOT, trimming.
- **Pronto quando:** Explicar o que muda ao publicar uma API com Native AOT.
- **Onde estudar:** Microsoft Learn: Native AOT; GC config
- **No projeto:** Trilha paralela

### Arquitetura

#### s4 · DDD estratégico
- **O que é:** Bounded contexts, context map, linguagem ubíqua, camada anticorrupção.
- **Pronto quando:** Desenhar o mapa de contextos de dois sistemas do trabalho que conversam entre si.
- **Onde estudar:** Vaughn Vernon: Domain-Driven Design Distilled
- **No projeto:** Trilha paralela

#### s5 · Microsserviços com critério
- **O que é:** Quando dividir, dados por serviço, consistência eventual, custo operacional.
- **Pronto quando:** Defender quando você recusaria microsserviços, com exemplos reais.
- **Onde estudar:** desenvolvedor.io: Fundamentos de Microsserviços; dotnet/eShop
- **No projeto:** Trilha paralela

#### s6 · Registrar decisões
- **O que é:** ADR, C4 model, RFC técnico.
- **Pronto quando:** Escrever três ADRs reais do seu trabalho ou do projeto âncora.
- **Onde estudar:** c4model.com; adr.github.io
- **No projeto:** Trilha paralela

#### s7 · System design
- **O que é:** Escalar leitura e escrita, particionamento, cache em camadas, CDN, filas, CAP.
- **Pronto quando:** Desenhar em 45 minutos um sistema de notificações para 1 milhão de usuários e defender os trade-offs.
- **Onde estudar:** Martin Kleppmann: Designing Data-Intensive Applications; Alex Xu: System Design Interview
- **No projeto:** Trilha paralela

### Mensageria e distribuídos

#### s8 · Kafka
- **O que é:** Tópicos, partições, consumer groups, offsets, ordem por chave, retenção, replay.
- **Pronto quando:** Reler o histórico do início com um consumidor novo e explicar a ordem garantida.
- **Onde estudar:** desenvolvedor.io: Dominando o Apache Kafka
- **No projeto:** Fase 9

#### s9 · Sagas
- **O que é:** Orquestração x coreografia, compensação, transação distribuída sem 2PC.
- **Pronto quando:** Implementar o estorno com compensação no projeto âncora.
- **Onde estudar:** microservices.io: Saga
- **No projeto:** Fase 10

#### s10 · Contratos de eventos
- **O que é:** Versionamento de mensagens, eventos de domínio x integração, inbox.
- **Pronto quando:** Mudar um evento sem quebrar consumidor antigo.
- **Onde estudar:** Seu projeto âncora; Microsoft Learn: eShop event bus
- **No projeto:** Fase 10

### Cloud e DevOps

#### s11 · Infraestrutura como código
- **O que é:** Terraform (ou CDK): estado, módulos, plan e apply.
- **Pronto quando:** Subir e destruir a infra do projeto âncora com um comando.
- **Onde estudar:** docs do Terraform
- **No projeto:** Fase 12

#### s12 · Arquitetura na nuvem
- **O que é:** Alta disponibilidade, multi-AZ, custo, serverless x containers.
- **Pronto quando:** Estimar o custo mensal de uma arquitetura e justificar cada peça.
- **Onde estudar:** AWS Well-Architected Framework
- **No projeto:** Trilha paralela

#### s13 · Deploy seguro
- **O que é:** Blue-green, canary, feature flags, rollback, migration sem downtime (expand and contract).
- **Pronto quando:** Renomear uma coluna em produção sem derrubar nada.
- **Onde estudar:** Michael Nygard: Release It!
- **No projeto:** Trilha paralela

### Observabilidade e performance

#### s14 · OpenTelemetry e SLO
- **O que é:** Traces distribuídos, métricas, SLI e SLO, alerta que importa.
- **Pronto quando:** Um trace atravessando Api, fila e worker, com um alerta baseado em SLO.
- **Onde estudar:** OpenTelemetry .NET
- **No projeto:** Fase 6

#### s15 · Incidentes e postmortem
- **O que é:** On-call, triagem, comunicação, postmortem sem culpa.
- **Pronto quando:** Conduzir um incidente real e escrever o postmortem.
- **Onde estudar:** Google SRE Book (gratuito online)
- **No projeto:** Trilha paralela

#### s16 · Teste de carga
- **O que é:** k6, capacidade, gargalo, antes e depois.
- **Pronto quando:** Achar o limite do fluxo de finalizar consulta e dobrar com uma mudança medida.
- **Onde estudar:** k6 docs
- **No projeto:** Fase 11

### Segurança

#### s17 · OAuth2 e OpenID Connect
- **O que é:** Authorization code com PKCE, client credentials, scopes, um provedor (Keycloak, Cognito, Entra).
- **Pronto quando:** Explicar por que o Core de identidade poderia (ou não) usar um provedor pronto.
- **Onde estudar:** oauth.net; docs do Keycloak
- **No projeto:** Fase 13

#### s18 · Dados sensíveis de saúde
- **O que é:** LGPD, minimização, mascaramento, auditoria, criptografia em repouso.
- **Pronto quando:** Listar onde um projeto do trabalho trata dado sensível e como cada ponto é protegido.
- **Onde estudar:** Guia da ANPD; OWASP
- **No projeto:** Fase 13

### Testes

#### s19 · Qualidade avançada
- **O que é:** Testes de contrato (Pact), mutation testing (Stryker), testes de arquitetura (NetArchTest).
- **Pronto quando:** Rodar Stryker nas calculadoras e aumentar a nota de mutação.
- **Onde estudar:** Stryker.NET; NetArchTest
- **No projeto:** Trilha paralela

### Carreira

#### s20 · Mentoria e influência
- **O que é:** Guiar júnior, escrever padrão para o time, puxar decisão técnica.
- **Pronto quando:** Um júnior que você acompanhou entregando sozinho.
- **Onde estudar:** Will Larson: Staff Engineer (para depois)
- **No projeto:** Trilha paralela

#### s21 · Visão de produto
- **O que é:** Traduzir problema em solução, cortar escopo, medir impacto.
- **Pronto quando:** Propor e medir uma melhoria que ninguém pediu.
- **Onde estudar:** Prática; seus bullets já mostram isso
- **No projeto:** Trilha paralela

#### s22 · IA como diferencial
- **O que é:** RAG, avaliação de respostas, custo e latência, guardrails, tool calling.
- **Pronto quando:** Explicar sem consultar o pipeline de um assistente com RAG de um projeto do trabalho: chunking, busca, prompt, avaliação.
- **Onde estudar:** balta.io: Fundamentos da IA Generativa para devs .NET; Integrando Agentes de IA a sua solução
- **No projeto:** Trilha paralela

