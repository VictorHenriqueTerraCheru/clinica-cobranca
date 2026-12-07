# ADRs: registro de decisões técnicas

ADR (Architecture Decision Record) é um texto curto que registra **uma** decisão técnica relevante: o que foi decidido, por quê e o que se perde com isso. Serve para o eu de daqui a seis meses (e para o entrevistador) entender a escolha sem depender de memória.

Quem escreve é o Victor; o Claude revisa.

## Arquivos

- Um arquivo por decisão: `NNNN-titulo-curto.md`, numeração sequencial com quatro dígitos (`0001-rabbitmq-client-sem-masstransit.md`).
- ADR não se edita depois de aceito. Se a decisão mudar, escreva um ADR novo e marque o antigo como `substituído por NNNN`.

## Formato

```markdown
# NNNN · Título da decisão

- Data: AAAA-MM-DD
- Status: proposto | aceito | substituído por NNNN
- Fase: N

## Contexto
O problema e as forças em jogo (prazo, conhecimento, custo, restrições). Fatos, não opinião.

## Decisão
O que foi escolhido, numa ou duas frases afirmativas ("Usamos X para Y").

## Alternativas
Cada opção considerada e por que não foi a escolhida.

## Consequências
O que fica mais fácil, o que fica mais difícil, e o que precisa ser vigiado daqui pra frente.
```

Cabe numa tela. Se passou disso, provavelmente são duas decisões.
