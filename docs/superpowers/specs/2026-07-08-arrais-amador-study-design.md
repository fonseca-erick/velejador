# Design: Organização do estudo para habilitação de amador (Marinha do Brasil)

Data: 2026-07-08

## Contexto e objetivo

O usuário já faz aulas de dingue e quer evoluir até conseguir velejar (e eventualmente
possuir ou ser skipper de) um veleiro oceânico. No sistema brasileiro de habilitação de
amadores (NORMAM-03/DPC, Marinha do Brasil), isso passa por uma trilha de categorias, e o
**Arrais-Amador é o primeiro passo obrigatório**: é pré-requisito para as categorias
seguintes (Mestre-Amador e Capitão-Amador).

Este repositório serve para:
1. Documentar essa trilha completa (roadmap), para dar visão de onde o estudo se encaixa
   no objetivo maior.
2. Organizar o material de estudo (notas + banco de questões próprio) para a prova escrita
   de **Arrais-Amador**, primeira etapa ativa.

Todo o conteúdo é versionado em git, evoluindo tema por tema em commits incrementais.

## Roadmap da habilitação de amador

Baseado no Capítulo 5 e Anexo 5-A da NORMAM-03/DPC.

| Categoria | Habilita para | Pré-requisito | Idade mín. |
|---|---|---|---|
| **Arrais-Amador (ARA)** | Navegação interior | 6h de treinamento prático (Anexo 5-F) + prova escrita (40 questões, 2h, nota mín. 5,0) | 18 anos |
| **Veleiro (VLA)** | Embarcações a vela sem motor, navegação interior | Curso de vela certificado em clube/marina credenciada (Anexo 5-B) — categoria independente, não exige ARA prévio | 8 anos |
| **Mestre-Amador (MSA)** | Navegação costeira (entre portos nacionais/estrangeiros, dentro do limite costeiro) | Já ser habilitado ARA | 18 anos |
| **Capitão-Amador (CPA)** | Sem limite de afastamento da costa (alto-mar / internacional) | Já ser habilitado MSA | 18 anos |

Observações:
- Motonauta (MTA) existe como categoria separada para moto aquática; fora do escopo deste
  projeto (não faz parte da trilha de veleiro).
- Veleiro (VLA) é independente e provavelmente já está sendo coberto pelas aulas de dingue
  do usuário — vale confirmar depois se a escola emite a declaração do Anexo 5-B.
- A ambição final (veleiro oceânico) corresponde à categoria **Capitão-Amador**, que exige
  primeiro Arrais-Amador e depois Mestre-Amador.

Este roadmap vive em `ROADMAP.md` na raiz do repositório, com uma marcação de progresso
(onde o usuário está hoje e qual o próximo passo).

## Escopo ativo: material de estudo do Arrais-Amador

Conteúdo oficial da prova (Anexo 5-A, item 3.1), usado para definir os temas:
1. Luzes de navegação, luzes especiais e regras de governo
2. Sistema de Balizamento Marítimo da IALA região "B", sinais de perigo e sinais diversos
3. Manobra de embarcação: atracar, desatracar, pegar a boia, manobra em espaço limitado
   com um e dois hélices, identificação/classificação/nomenclatura de embarcações miúdas,
   leme e seus efeitos
4. Conhecimentos gerais: combate a incêndio (identificação e manuseio de extintores),
   primeiros socorros, noções de sobrevivência e segurança no mar/rios/lagos/lagoas
5. RLESTA (Decreto nº 2.596/98) e NORMAM-03/DPC
6. Noções de comunicações na navegação interior (equipamentos, procedimentos, frequências
   de socorro/chamada/trânsito)
7. Noções de sobrevivência no mar

Formato da prova real: 40 questões de múltipla escolha, duração máxima de 2 horas,
aprovação com nota mínima 5,0 (equivalente a 50% de acertos).

Bibliografia oficial recomendada:
- RIPEAM-72 (Regulamento Internacional para Evitar Abalroamento no Mar)
- *Navegar é Fácil*, Geraldo Luiz Miranda de Barros
- *Navegue Tranquilo*, Hilvir W. Catanhede
- *Sobrevivência no Mar*, Celso A.J. de Rezende

## Estrutura do repositório

```
velejador/
├── README.md
├── ROADMAP.md
├── docs/
│   └── superpowers/specs/
│       └── 2026-07-08-arrais-amador-study-design.md
├── 01-luzes-regras-de-governo/
│   ├── notas.md
│   └── questoes.md
├── 02-balizamento-maritimo/
│   ├── notas.md
│   └── questoes.md
├── 03-manobra-e-nomenclatura/
│   ├── notas.md
│   └── questoes.md
├── 04-seguranca-incendio-primeiros-socorros/
│   ├── notas.md
│   └── questoes.md
├── 05-rlesta-normam03/
│   ├── notas.md
│   └── questoes.md
├── 06-comunicacoes/
│   ├── notas.md
│   └── questoes.md
└── 07-sobrevivencia-no-mar/
    ├── notas.md
    └── questoes.md
```

As pastas são numeradas na ordem do edital oficial (Anexo 5-A, item 3.1).

### Formato de `notas.md`

Markdown livre por tema: conceitos, listas, tabelas quando fizer sentido (ex.: tabela de
luzes de navegação por tipo de embarcação). Cada nota cita a fonte (NORMAM-03, RIPEAM-72,
etc.) quando vier de uma referência específica.

### Formato de `questoes.md`

Questões de múltipla escolha no topo do arquivo. Gabarito com explicação numa seção
`## Gabarito` ao final do mesmo arquivo, permitindo tentar responder antes de conferir.

### `README.md` (raiz)

Contém:
- Contexto do projeto e objetivo (por que existe, ligação com o roadmap)
- Link para `ROADMAP.md`
- Formato oficial da prova de Arrais-Amador (40 questões, 2h, nota mín. 5,0)
- Checklist de progresso por tema (`- [ ] 01 Luzes e regras de governo`, etc.)
- Bibliografia oficial recomendada, com links quando existirem

### `ROADMAP.md` (raiz)

Contém a tabela de trilha (seção "Roadmap da habilitação de amador" acima), com uma
indicação de onde o usuário está hoje (aulas de dingue, ainda sem CHA) e qual o próximo
passo (Arrais-Amador).

## Fluxo de trabalho

Como o material parte do zero (sem apostila pronta), o avanço é tema por tema:
1. Pesquisa do conteúdo oficial/fontes confiáveis para o tema.
2. Redação das notas em `notas.md`, com revisão e ajustes do usuário.
3. Criação das questões em `questoes.md` para aquele tema.
4. Commit ao final de cada tema completo (ex.: `add: notas e questões — 01 luzes e regras
   de governo`), de forma que o histórico do git também documente o avanço do estudo.

## Fora de escopo (por enquanto)

- Categoria Veleiro (VLA): é prática, obtida via curso credenciado em clube náutico, não
  cabe em notas/questões escritas.
- Mestre-Amador e Capitão-Amador: ficam documentados no roadmap, mas sem material
  detalhado até que o Arrais-Amador esteja concluído.
- Ferramenta/quiz interativo: por ora é só conteúdo em arquivos Markdown, sem código.
- Cronograma com data fixa: sem prazo definido, ritmo livre.
- Trilha internacional (RYA/ICC etc.): fora de escopo, foco no sistema brasileiro.

## Fontes consultadas

- [NORMAM-03/DPC, Anexo 5-A (conteúdo programático e formato das provas)](https://assets.marinha.mil.br/cpsp/sites/www.marinha.mil.br.cpsp/files/Anx5-A-Mod-27.pdf)
- [NORMAM-03/DPC, Capítulo 5 (categorias, pré-requisitos, idades mínimas)](https://assets.marinha.mil.br/cprs/sites/www.marinha.mil.br.cprs/files/HABILITACAO_%20DA_%20CATEGORIA_%20DE_%20AMADORES_%20Cap-5-Mod-27.pdf)
