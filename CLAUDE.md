# CLAUDE.md

Este arquivo orienta o Claude Code (claude.ai/code) ao trabalhar neste repositório.

## O que é este repositório

Um repositório pessoal de estudo para as habilitações de amador da Marinha do Brasil
(NORMAM-03/DPC), com foco atual na prova escrita de **Arrais-Amador**. É conteúdo Markdown
puro — não há comandos de build, lint ou teste.

O racional completo, o roadmap e as decisões de formato dos arquivos estão em
`docs/superpowers/specs/2026-07-08-arrais-amador-study-design.md`. Leia esse spec antes de
fazer mudanças estruturais — ele documenta *por que* o repositório está organizado assim,
incluindo o roadmap mais amplo de habilitações em `ROADMAP.md` (Arrais-Amador → Veleiro →
Mestre-Amador → Capitão-Amador).

## Estrutura e convenções

- Uma pasta por tema da prova, numerada na ordem do edital oficial (NORMAM-03/DPC, Anexo
  5-A, item 3.1) — ex.: `01-luzes-regras-de-governo/`, `02-balizamento-maritimo/`.
- Cada pasta de tema tem exatamente dois arquivos:
  - `notas.md` — notas de estudo em Markdown livre sobre o tema. Cita a fonte (NORMAM-03,
    RIPEAM-72, etc.) quando o conteúdo vem de uma referência específica.
  - `questoes.md` — questões de múltipla escolha no topo do arquivo; gabarito com
    explicações numa seção `## Gabarito` no *final* do mesmo arquivo (assim dá pra tentar
    responder antes de conferir).
- `README.md` mantém o checklist de progresso por tema — atualizar quando as notas e
  questões de um tema forem concluídas.
- `ROADMAP.md` mantém a trilha maior de habilitações e "onde o usuário está hoje" —
  atualizar quando um marco mudar (ex.: Arrais-Amador obtido, curso de Veleiro concluído).

## Fluxo de trabalho

O conteúdo é construído tema por tema, partindo do zero (sem apostila-fonte): pesquisa do
conteúdo oficial, redação de `notas.md` com revisão do usuário, depois `questoes.md`. Cada
tema concluído vira um commit separado (ex.: `add: notas e questões — 01 luzes e regras de
governo`), de forma que o histórico do git documente o avanço do estudo.

## Fora de escopo

- Categoria Veleiro: é prática, obtida via curso credenciado em clube náutico — não cabe em
  notas/questões escritas.
- Mestre-Amador e Capitão-Amador: acompanhados só no `ROADMAP.md`, sem conteúdo detalhado
  até que o Arrais-Amador esteja completo.
- Sem ferramenta de quiz interativo ou código — conteúdo puro por decisão de design.
