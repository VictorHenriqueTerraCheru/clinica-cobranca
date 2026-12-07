# Estudo: como este sistema funciona

Três peças, cada uma com um papel:

| Peça | Papel | Quem atualiza |
|---|---|---|
| `docs/estudo/fases.md` + `catalogo.md` | O plano: o que fazer e o critério de pronto | Fixo (só muda se o plano mudar) |
| `docs/estudo/diario.md` | O histórico: o que foi feito, entendido e travado | O Claude, ao fim de cada sessão |
| Painel do roadmap (ver `docs/estudo/links.local.md`) | O progresso: Domino / Com IA / Falta | Só o Victor, com o dedo |

## O ritual de uma fase

1. `/fase N`: o Claude lê a fase, checa os pré-requisitos com perguntas rápidas e explica os conceitos antes de qualquer código.
2. Branch `fase-NN-tema`.
3. O Victor implementa e o Claude revisa como num PR.
4. Os experimentos de falha da fase: quebrar de propósito e explicar o que aconteceu.
5. `/fase banca`: perguntas de entrevista, sem consulta.
6. `/fase fechar`: checklist, ADR, diário e mensagem de commit.
7. O Victor marca no painel os itens aprovados.

## Trilha paralela

Um dia por semana: `/estudar-item <id>`, seguindo a ordem do fim de `fases.md`. Mini-labs vão em `labs/`.

## Regra de ouro

Um item só vira **Domino** quando o “Pronto quando” do catálogo é cumprido sem consulta e sem a IA escrever o código. Ter feito com ajuda não conta.
