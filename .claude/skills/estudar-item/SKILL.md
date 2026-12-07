---
name: estudar-item
description: Estuda um item avulso do roadmap backend .NET (ids como b5, p21, s7, em docs/estudo/catalogo.md) no modo tutor, com diagnóstico, explicação, mini-lab em labs/ e verificação do critério "Pronto quando". Use quando o Victor disser "/estudar-item <id>", "vamos estudar o <id>", "próximo item da trilha paralela" ou pedir para revisar um item do roadmap.
---

# Estudar item: trilha paralela do roadmap

Argumentos recebidos: `$ARGUMENTS`

1. **Escolha o item.** Se veio um id, use-o. Se não veio, pegue o próximo item da “Trilha paralela” (fim de `docs/estudo/fases.md`), em ordem, que ainda não aparece no `docs/estudo/diario.md` como estudado. Leia o item em `docs/estudo/catalogo.md` e as regras de tutor no `CLAUDE.md`.

2. **Diagnóstico (2 a 3 perguntas)**, uma por vez, para ver o que ele já sabe. Ele pode já dominar parte: se responder bem, vá direto ao passo 5. Não gaste tempo explicando o que ele já sabe.

3. **Explique** só o que faltou: o que é, por que existe, a alternativa e quando não usar. Use exemplos do trabalho dele quando couber (projetos do trabalho, sistemas legados de saúde).

4. **Mini-lab.** Proponha um exercício pequeno (uma a duas horas) em `labs/<id>-<tema>/` (console, xUnit ou API mínima). Ele escreve o código; você revisa como num PR. Inclua um experimento de falha quando fizer sentido. Para itens de leitura ou carreira (p28, p29, p30, s20, s21), troque o lab por uma tarefa prática no trabalho e registre o resultado.

5. **Pronto quando.** Peça que ele cumpra o critério do catálogo sem consultar. Avalie como aprovado, parcial ou reprovado, sem elogio vazio.

6. **Onde estudar.** Se ele travou, indique o recurso do catálogo e, se for curso (balta.io ou desenvolvedor.io), sugira assistir só os módulos que fecham o item.

7. **Registre** no `diario.md` (formato do arquivo, título `Item <id>`). Se aprovado, coloque o id em “Pronto para marcar no painel” e lembre do link do painel (ver `docs/estudo/links.local.md`).
