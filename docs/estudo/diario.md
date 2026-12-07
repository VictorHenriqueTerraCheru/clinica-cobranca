# Diário de estudo

Uma entrada por sessão, **a mais recente no topo**. O Claude escreve ao fim de cada sessão; o Victor corrige se algo estiver errado.

Modelo:

```
## AAAA-MM-DD · Fase N (ou item <id>)
- Fiz: o que foi construído ou estudado
- Entendi (nas palavras do Victor): 2 a 4 frases
- Travei em: dúvidas e conceitos ainda nebulosos
- Experimento de falha: o que foi quebrado e o que se viu
- Banca: aprovado / parcial / reprovado, por item
- Pronto para marcar no painel: ids (só os aprovados na banca)
- Próximo passo: a primeira coisa da próxima sessão
```

---

<!-- entradas abaixo -->

## 2026-12-07 · Setup do plano de estudo
- Fiz: instalado o kit de estudo (fases, catálogo, diário, skills `/fase` e `/estudar-item`, `docs/adr/`, `labs/`) e conciliado com o `CLAUDE.md` existente. Mapeadas as etapas 0–5 do design para as Fases 1 e 2.
- Estado do projeto: só documentação. Design de 05/12 ainda aguardando aprovação; guia `docs/teoria.html` em leitura (Parte 1). Nenhum código, nenhum `docker-compose`, pasta ainda não é repositório git. Fase 1: 0 de 6 entregáveis.
- Entendi (nas palavras do Victor): n/a (sessão de setup).
- Travei em: n/a.
- Experimento de falha: n/a.
- Banca: n/a.
- Pronto para marcar no painel: nenhum.
- Repositório: criado e publicado em https://github.com/VictorHenriqueTerraCheru/clinica-cobranca (público), com os arquivos limpos de dados pessoais e do trabalho antes do push.
- Próximo passo: Victor lê o design e traz as dúvidas antes de aprovar; depois `/fase 1` (checagem de pré-requisitos b1, b3, b9, b10, b11, b12, b18, p6) e o primeiro entregável: `docker-compose` com RabbitMQ (painel em `localhost:15672`) e Postgres (Etapa 0).
