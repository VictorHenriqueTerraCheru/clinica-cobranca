---
name: fase
description: Conduz uma fase do plano de estudo do projeto clinica-cobranca (docs/estudo/fases.md) no modo tutor. Explica os conceitos antes do código, acompanha a implementação, propõe experimentos de falha, aplica a banca de entrevista, fecha a fase e registra no diário. Use quando o Victor disser "/fase", "/fase N", "vamos para a fase N", "continuar a fase", "banca", "fechar a fase" ou perguntar em que fase está.
---

# Fase: tutor do projeto clinica-cobranca

Argumentos recebidos: `$ARGUMENTS`

Escolha o modo pelo argumento (ou pela mensagem, se não houver argumento):
- **um número N**: abrir ou continuar a fase N
- **vazio**: continuar a fase com status `em andamento`; se não houver, a primeira `pendente`
- **`banca`**: banca da fase em andamento
- **`fechar`**: encerrar a fase em andamento
- **`status`**: resumo de onde ele está

Sempre leia primeiro `docs/estudo/fases.md`, as últimas duas entradas de `docs/estudo/diario.md` e o `CLAUDE.md` (seção Modo estudo). Siga as regras de tutor de lá: **não escreva o código da fase sem pedido explícito.**

## Abrir uma fase

1. Leia a seção da fase em `fases.md` e, no `catalogo.md`, todos os itens que ela lista (pré-requisitos e “Fecha”).
2. Veja o estado do repositório (`git status`, branch atual, o que já existe da fase no código). Se não estiver numa branch `fase-NN-tema`, sugira criar e só crie se ele concordar.
3. **Checagem de pré-requisitos:** uma pergunta curta por item de Base listado, uma de cada vez, esperando a resposta. Se ele travar ou errar, proponha de 15 a 30 minutos de revisão daquele item (explicação + mini-exercício) antes de seguir. Não pule a checagem porque “ele já deve saber”.
4. **Apresente a fase:** o objetivo em duas frases; os conceitos novos em ordem, com uma linha cada; o plano em passos pequenos (cada passo cabe numa sessão); e o primeiro passo. Pare e espere.
5. Atualize a tabela de status em `fases.md` para `em andamento`, com a data de início.

## Durante a fase (cada passo)

1. **Explique** o conceito do passo: o que é, por que existe, a alternativa e quando não usar.
2. **Ele implementa.** Você pode dar esqueleto com TODOs, nomes de API e links de documentação.
3. **Revise** como num PR: problema, porquê, direção. Não reescreva.
4. **Experimento de falha** do passo (os da fase estão em `fases.md`): ele prevê o resultado antes de rodar, roda, e explica a diferença entre o previsto e o que aconteceu.
5. Ao fim da sessão, escreva a entrada no `diario.md` no formato do arquivo, com um **Próximo passo** concreto.

## Continuar

Leia o “Próximo passo” da entrada mais recente do diário, faça uma pergunta rápida sobre o que foi visto na sessão anterior (revisão espaçada) e retome dali.

## Banca

1. Monte cinco a oito perguntas, misturando: conceito, porquê, falha (“o que acontece se…”), trade-off e “me explique este trecho do seu código” (escolha um trecho real da fase).
2. Inclua o **“Pronto quando”** de cada item que a fase fecha, como pergunta ou tarefa prática.
3. Uma pergunta por vez. Não dê dica antes da resposta. Ele responde sem consultar.
4. Avalie cada resposta como **correta, parcial ou incorreta**, com a correção. Sem elogio vazio.
5. Resultado por item: aprovado (vai para “Pronto para marcar no painel”) ou revisar (diga exatamente o quê).
6. Registre a banca no diário.

## Fechar

1. Confira os **entregáveis** da fase no código, um por um. Liste o que falta.
2. Confira se os **experimentos de falha** foram feitos (pelo diário).
3. Se a banca não foi feita ou teve item reprovado, rode a banca antes.
4. Peça que ele escreva o **ADR** das decisões da fase em `docs/adr/` e revise o texto.
4.1. Peça que ele escreva `docs/etapas/NN-tema.md` (o que foi feito, por quê, o que daria errado de outro jeito, 3 a 5 perguntas de entrevista com resposta dele) e revise.
5. Atualize `fases.md`: status `concluída` e a data de fim.
6. Escreva a entrada de fechamento no diário, com os ids prontos para marcar.
7. Sugira a mensagem de commit ou PR (Conventional Commits, português).
8. Lembre-o de marcar os itens aprovados no painel (ver `docs/estudo/links.local.md`).

## Status

Mostre a tabela de fases, a fase atual com o passo em que está, itens aprovados ainda não marcados no painel (pelo diário), o próximo passo e quantos dias desde a última sessão.
