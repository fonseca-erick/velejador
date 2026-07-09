# Tema 02 — Balizamento IALA "B", Sinais de Perigo e Sinais Diversos — Plano de Implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Criar o conteúdo completo (notas + banco de questões) do segundo tema do edital de Arrais-Amador — Sistema de Balizamento Marítimo da IALA região "B", sinais de perigo e sinais diversos — e atualizar o checklist de progresso do README.

**Architecture:** Repositório de conteúdo (Markdown puro, sem código). Não há build/lint/test automatizado. "Testar" aqui significa verificar o conteúdo contra as fontes oficiais (NORMAM-17/DHN para o balizamento; RIPEAM-72 para sinais sonoros/luminosos e sinais de perigo) e validar que o Markdown segue o formato definido no spec (`docs/superpowers/specs/2026-07-08-arrais-amador-study-design.md`) e no `CLAUDE.md`.

**Tech Stack:** Markdown, git. Nenhuma ferramenta ou linguagem de programação.

## Escopo — decisão de interpretação do edital

O item 2 do edital (Anexo 5-A, item 3.1) diz: *"Sistema de Balizamento Marítimo da IALA região 'B', sinais de perigo e sinais diversos."* Isso agrupa três sub-tópicos. A fonte oficial confirma o mapeamento:

- **Balizamento IALA "B"** → NORMAM-17/DHN, Capítulo 3, Seção I (itens 0301–0314): sinais laterais, cardinais, perigo isolado, águas seguras, especiais, novos perigos.
- **Sinais de perigo** → RIPEAM-72, Regra 37 ("Sinais de Perigo", título oficial da regra) + Anexo IV (lista de sinais de socorro/distress).
- **Sinais diversos** → RIPEAM-72, Regras 32–36 (sinais sonoros e luminosos: equipamento, manobra, visibilidade restrita, chamar atenção) — os sinais que não são nem luzes de navegação (Tema 01) nem balizamento nem sinais de perigo.

Essa é a leitura mais bem sustentada pelas fontes oficiais (a Regra 37 do RIPEAM-72 se chama literalmente "Sinais de Perigo") e cobre tudo que o edital agrupa neste item sem invadir o escopo de outros temas.

## Global Constraints

- Estrutura de pastas: uma pasta por tema, numerada (`02-balizamento-maritimo/`), conforme o spec.
- Cada tema tem exatamente dois arquivos: `notas.md` e `questoes.md`.
- `questoes.md`: questões de múltipla escolha no topo; gabarito com explicação em uma seção `## Gabarito` ao final do mesmo arquivo.
- `notas.md`: cita a fonte (NORMAM-17/DHN ou RIPEAM-72, item/regra específica) quando o conteúdo vem de uma referência específica.
- Commit ao final do tema completo, mensagem no padrão `add: notas e questões — 02 balizamento e sinais`.
- Nunca assinar os commits (instrução global do usuário — não incluir linha de co-autoria/assinatura).
- Fontes oficiais usadas nesta task: NORMAM-17/DHN (Marinha do Brasil, Diretoria de Hidrografia e Navegação), Capítulo 3, Seção I, itens 0301–0314; RIPEAM-72 (Marinha do Brasil / Diretoria de Portos e Costas), Regras 32–37 e Anexo IV.

---

### Task 1: Notas e questões do Tema 02

**Files:**
- Create: `02-balizamento-maritimo/notas.md`
- Create: `02-balizamento-maritimo/questoes.md`
- Modify: `README.md` (marcar checklist do tema 02 como concluído)

**Interfaces:**
- Consumes: estrutura e convenções definidas em `docs/superpowers/specs/2026-07-08-arrais-amador-study-design.md` e `CLAUDE.md` (nomes de pasta, formato de `notas.md`/`questoes.md`, checklist do README). Segue o mesmo padrão já estabelecido em `01-luzes-regras-de-governo/` (ver esse tema como referência de formato, não de conteúdo).
- Produces: nenhuma dependência de código para tarefas futuras — cada tema é independente. O checklist atualizado em `README.md` é o único artefato que temas futuros devem preservar (não remover as outras linhas do checklist, incluindo a do tema 01 que já está marcada `[x]`).

- [ ] **Step 1: Criar `02-balizamento-maritimo/notas.md` com o conteúdo abaixo**

Conteúdo verificado contra o texto oficial do NORMAM-17/DHN (itens 0301–0314) e RIPEAM-72 (Regras 32–37, Anexo IV). Criar o arquivo com exatamente este conteúdo:

````markdown
# Tema 02 — Sistema de Balizamento Marítimo IALA "B", Sinais de Perigo e Sinais Diversos

Fontes: NORMAM-17/DHN (Sistema de Balizamento Marítimo, Capítulo 3, Seção I) e RIPEAM-72
(Regulamento Internacional para Evitar Abalroamentos no Mar, Regras 32–37 e Anexo IV),
Marinha do Brasil.

## Sistema de Balizamento Marítimo — IALA Região "B"

O Brasil adotou o Sistema de Balizamento Marítimo Região "B" da IALA pelo Decreto nº
92.267/86 (NORMAM-17/DHN, item 0301). São cinco categorias básicas de sinais náuticos, que
podem ser usadas em conjunto ou isoladamente.

### Sinais laterais (item 0301–0305)

Definem as margens de um canal ou via navegável, segundo a direção convencional do
balizamento (rio/costa adentro).

| Sinal | Cor | Formato | Marca de tope | Numeração | Luz |
|---|---|---|---|---|---|
| Bombordo | Verde | Cilíndrico, pilar ou charuto | Cilíndrica (opcional se flutuante) | Números pares, brancos | Verde, qualquer ritmo (exceto os de canal preferencial) |
| Boreste | Encarnada | Cônico, pilar ou charuto | Cônica (opcional se flutuante) | Números ímpares, brancos | Encarnada, qualquer ritmo (exceto os de canal preferencial) |
| Canal preferencial a bombordo | Encarnada com faixa larga horizontal verde | Cônico, pilar ou charuto | Cônica, vértice para cima (obrigatória se fixo) | — | Encarnada, grupo de lampejos compostos (2+1), período ≤ 16s |
| Canal preferencial a boreste | Verde com faixa larga horizontal encarnada | Cilíndrico, pilar ou charuto | Cilíndrica (obrigatória se fixo) | — | Verde, grupo de lampejos compostos (2+1), período ≤ 16s |

Regra mnemônica: "verde par a bombordo, encarnado ímpar a boreste" — o mesmo padrão de
cores das luzes de bordo (Tema 01).

### Sinais cardinais (item 0306–0310)

Indicam o quadrante da rosa-dos-ventos (N/E/S/W) onde há águas seguras, tomado a partir da
posição do sinal. Sempre têm marca de tope (dois cones pretos).

| Sinal | Cores (de cima para baixo) | Marca de tope (dois cones pretos) | Luz branca (ritmo) |
|---|---|---|---|
| Norte | Preto sobre amarelo | Ambos com vértice para cima | Lampejos rápidos ou muito rápidos |
| Leste | Preto, faixa amarela no meio | Vértices opostos (cima / baixo) — como um losango | Grupo de 3 lampejos (muito rápidos a cada 5s, ou rápidos a cada 10s) |
| Sul | Amarelo sobre preto | Ambos com vértice para baixo | Grupo de 6 lampejos + 1 longo (a cada 15s rápidos, ou a cada 10s muito rápidos) |
| Oeste | Amarelo, faixa preta no meio | Vértices opostos (baixo / cima) — como uma ampulheta | Grupo de 9 lampejos (rápidos a cada 15s, ou muito rápidos a cada 10s) |

Regra mnemônica dos topes: Norte aponta para cima (para o norte no mapa), Sul aponta para
baixo; Leste e Oeste têm os cones opostos entre si (Leste = losango, Oeste = ampulheta).

### Sinal de perigo isolado (item 0311)

Marca um perigo isolado com águas navegáveis ao redor. Cor preta com uma ou mais faixas
horizontais encarnadas. Marca de tope obrigatória: duas esferas pretas, uma sobre a outra.
Luz branca, grupo de 2 lampejos, a cada 5 ou 10 segundos.

### Sinal de águas seguras (item 0312)

Indica águas navegáveis ao redor, o meio de um canal, um ponto de aterragem ou de espera.
Faixas verticais encarnadas e brancas. Pode ter marca de tope: uma esfera encarnada. Formato
cilíndrico, esférico, pilar ou charuto. Luz branca: isofásica, de ocultação, lampejo longo
(período de 10s), ou a letra "A" em código Morse (· —).

### Sinal especial (item 0313)

Assinala uma área ou configuração especial (áreas de dragagem, cabos submarinos, áreas de
recreação, fundeio, aquicultura, etc. — não é um sinal de navegação propriamente dito). Cor
amarela. Marca de tope opcional em forma de "X". Formato livre, desde que não conflite com
outros sinais. Luz amarela (se houver), com ritmo diferente dos sinais de navegação normais.

### Sinal para novos perigos (item 0314)

Sinaliza uma obstrução recém-descoberta e ainda não divulgada em documentos náuticos (banco
de areia, rocha, casco naufragado, etc.). Pelo menos um dos sinais usados deve ser
duplicado (idêntico ao par). A característica luminosa deve ser a de sinal cardinal ou
lateral, mas com ritmo rápido (R) ou muito rápido (MR). Pode também ser sinalizado por um
Racon transmitindo a letra "D" em código Morse.

### Resumo visual rápido

| O que se vê | Sinal |
|---|---|
| Verde, cilíndrico, número par | Lateral de bombordo |
| Encarnado, cônico, número ímpar | Lateral de boreste |
| Encarnado com faixa verde, tope cônico | Canal preferencial a bombordo |
| Verde com faixa encarnada, tope cilíndrico | Canal preferencial a boreste |
| Preto/amarelo por quadrante, dois cones pretos | Cardinal (N/E/S/W) |
| Preto com faixas encarnadas, duas esferas pretas | Perigo isolado |
| Faixas verticais encarnadas e brancas, esfera encarnada | Águas seguras |
| Amarelo, tope em X (opcional) | Especial |

## Sinais diversos — sinais sonoros e luminosos (RIPEAM-72, Regras 32–36)

### Definições (Regra 32)

- **Apito curto:** som de duração aproximada de 1 segundo.
- **Apito longo:** som de duração de 4 a 6 segundos.

### Equipamento para sinais sonoros (Regra 33)

- Embarcações ≥ 12 m: devem ter apito.
- Embarcações ≥ 20 m: apito + sino.
- Embarcações ≥ 100 m: apito + sino + gongo (som distinto do sino).
- Embarcações < 12 m: não são obrigadas a ter esses equipamentos, mas devem ter algum
  dispositivo capaz de produzir um sinal sonoro eficaz.

### Sinais de manobra e sinais de advertência — à vista uma da outra (Regra 34)

Sinais de apito (podem ser complementados por sinais luminosos com o mesmo número de
lampejos, cada um com ~1 segundo):

| Sinal | Significado |
|---|---|
| 1 apito curto | "Estou guinando para boreste" |
| 2 apitos curtos | "Estou guinando para bombordo" |
| 3 apitos curtos | "Estou dando a ré" |
| 5 (ou mais) apitos curtos e rápidos | Sinal de dúvida — não entendi a manobra da outra embarcação, ou tenho dúvida se a manobra é suficiente |
| 1 apito longo | Aproximando-se de curva ou obstrução em canal estreito/via de acesso (deve ser respondido com 1 apito longo por quem estiver do outro lado) |

Em canal estreito/via de acesso, para ultrapassagem (Regra 9(e)(i)):
- 2 apitos longos + 1 curto: "tenho a intenção de ultrapassá-lo por seu boreste";
- 2 apitos longos + 2 curtos: "tenho a intenção de ultrapassá-lo por seu bombordo";
- resposta de concordância: 1 longo, 1 curto, 1 longo, 1 curto (nesta ordem).

### Sinais sonoros em visibilidade restrita (Regra 35)

A cada intervalo não superior a 2 minutos (exceto onde indicado):

| Situação | Sinal |
|---|---|
| A motor, com seguimento | 1 apito longo |
| A motor, parada, sem seguimento | 2 apitos longos (intervalo de ~2s entre eles) |
| Sem governo, manobra restrita, calado restrito, a vela, pescando, ou rebocando/empurrando | 1 apito longo + 2 curtos |
| Rebocada (última embarcação do reboque, se guarnecida) | 1 apito longo + 3 curtos |
| Fundeada | Sino rapidamente por ~5s, a intervalos ≤ 1 min (+ gongo à ré se ≥ 100 m) |
| Encalhada | Sino (+ gongo se aplicável) + 3 badaladas distintas antes e depois |

Embarcações de 12 a 20 m podem dispensar os sinais de sino/gongo se emitirem outro sinal
sonoro eficaz. Embarcações < 12 m não são obrigadas a nenhum desses sinais específicos, mas
devem emitir algum sinal sonoro eficaz a intervalos ≤ 2 min.

### Sinais para chamar a atenção (Regra 36)

Qualquer embarcação pode emitir sinais sonoros ou luminosos que não possam ser confundidos
com os sinais já definidos, ou apontar o facho de um holofote na direção do perigo (sem
perturbar outras embarcações). Luzes intermitentes de alta intensidade ou rotativas (como
estroboscópicas) devem ser evitadas para esse fim.

## Sinais de perigo (RIPEAM-72, Regra 37 e Anexo IV)

A Regra 37 determina: uma embarcação em perigo e necessitando de auxílio deve usar ou
exibir os sinais do Anexo IV. Lista oficial (usados em conjunto ou separadamente):

a. Um tiro de canhão ou outro sinal explosivo, a intervalos de cerca de 1 minuto.
b. Um toque contínuo de qualquer aparelho de sinalização de cerração (sirene/apito).
c. Foguetes ou granadas lançando estrelas encarnadas, disparados um de cada vez, em
   intervalos curtos.
d. SOS em código Morse (···---···), por qualquer método de sinalização.
e. A palavra falada "Mayday", por radiotelefonia.
f. O sinal de perigo do Código Internacional de Sinais: N.C.
g. Uma bandeira quadrada com uma esfera (ou algo semelhante) acima ou abaixo dela.
h. Chamas a bordo (ex.: queima de um barril de alcatrão ou óleo).
i. Um foguete luminoso com paraquedas, ou uma tocha manual, exibindo luz encarnada.
j. Um sinal de fumaça de cor alaranjada.
k. Movimentos lentos e repetidos, para cima e para baixo, com os braços estendidos para os
   lados.
l. Alerta de perigo por Chamada Seletiva Digital (DSC) — VHF canal 70, ou MF/HF em
   frequências específicas.
m. Alerta de perigo navio-terra via Inmarsat ou outro serviço móvel por satélite.
n. Sinais de radiobalizas de emergência indicadoras de posição (EPIRB).
o. Sinais aprovados de sistemas de radiocomunicação, incluindo respondedores radar de
   embarcações de sobrevivência (SART).

É proibido usar qualquer um desses sinais (ou outro que possa ser confundido com eles) fora
da finalidade de indicar perigo e necessidade de auxílio.

Sinais complementares (para identificação aérea, por exemplo em buscas e salvamento):
- Um pedaço de lona cor laranja, com um círculo e um quadrado pretos (ou símbolos
  semelhantes).
- Um corante de água (mancha colorida na água, visível do ar).
````

- [ ] **Step 2: Conferir `notas.md` contra a fonte**

Checklist de revisão (conferência manual do conteúdo, não é comando automatizado):
- [ ] Cada sinal do balizamento IALA "B" (laterais, cardinais, perigo isolado, águas
      seguras, especial, novos perigos) corresponde ao texto oficial do NORMAM-17/DHN
      (itens 0301–0314): cores, formatos, marcas de tope, ritmos de luz.
- [ ] Os sinais sonoros/luminosos (Regras 32–36) batem com o texto oficial do RIPEAM-72:
      número de apitos curtos/longos, intervalos de tempo, situações que exigem cada sinal.
- [ ] A lista de sinais de perigo (Anexo IV, itens a–o) está completa e corresponde ao texto
      oficial.
- [ ] Nenhuma afirmação contradiz outra dentro do próprio arquivo.
- [ ] Nenhum conteúdo do Tema 01 (luzes de navegação, regras de governo) foi duplicado aqui.

- [ ] **Step 3: Criar `02-balizamento-maritimo/questoes.md` com o conteúdo abaixo**

````markdown
# Tema 02 — Questões: Balizamento IALA "B", Sinais de Perigo e Sinais Diversos

1. Uma boia cilíndrica, verde, com um número par pintado em branco, indica:
   a) Sinal lateral de boreste
   b) Sinal lateral de bombordo
   c) Sinal de águas seguras
   d) Sinal cardinal oeste

2. Um sinal lateral encarnado com uma faixa larga horizontal verde, e marca de tope cônica
   com o vértice para cima, indica:
   a) Canal preferencial a boreste
   b) Canal preferencial a bombordo
   c) Sinal de perigo isolado
   d) Sinal especial

3. Um sinal cardinal com a estrutura pintada de preto na metade superior e amarelo na
   metade inferior, com dois cones pretos no tope (ambos com vértice para cima), indica o
   quadrante:
   a) Sul
   b) Leste
   c) Norte
   d) Oeste

4. Um sinal de cor preta com uma ou mais faixas horizontais encarnadas, e marca de tope
   composta por duas esferas pretas uma sobre a outra, indica:
   a) Sinal de águas seguras
   b) Sinal de perigo isolado
   c) Sinal cardinal sul
   d) Sinal especial

5. Um sinal com faixas verticais encarnadas e brancas, que pode exibir uma esfera encarnada
   como marca de tope, indica:
   a) Sinal de águas seguras
   b) Sinal lateral de boreste
   c) Sinal de perigo isolado
   d) Sinal cardinal leste

6. Um sinal de cor amarela, com marca de tope opcional em forma de "X", é usado para:
   a) Marcar o meio de um canal navegável
   b) Assinalar uma área ou configuração especial (ex.: cabo submarino, área de dragagem)
   c) Indicar perigo isolado
   d) Indicar o quadrante sul de águas seguras

7. Segundo o NORMAM-17/DHN, um novo perigo à navegação, ainda não divulgado em documentos
   náuticos, deve ser sinalizado:
   a) Apenas com uma boia amarela, sem outras exigências
   b) Com pelo menos um dos sinais duplicado, e característica luminosa rápida ou muito
      rápida de sinal cardinal ou lateral
   c) Somente por comunicação rádio, sem sinal físico
   d) Com uma boia esférica branca, sem luz

8. O Sistema de Balizamento Marítimo Região "B" da IALA foi adotado no Brasil por meio de:
   a) RIPEAM-72
   b) Decreto nº 92.267/86
   c) RLESTA (Decreto nº 2.596/98)
   d) NORMAM-03/DPC

9. Segundo a Regra 34 do RIPEAM-72, dois apitos curtos, quando embarcações estão à vista
   uma da outra, significam:
   a) "Estou guinando para boreste"
   b) "Estou dando a ré"
   c) "Estou guinando para bombordo"
   d) "Tenho dúvida sobre sua manobra"

10. Cinco ou mais apitos curtos e rápidos, segundo a Regra 34, indicam:
    a) Que a embarcação está fundeando
    b) Sinal de dúvida sobre a manobra ou intenção da outra embarcação
    c) Pedido de ultrapassagem pelo bombordo
    d) Que a embarcação está sem governo

11. Em visibilidade restrita, uma embarcação a motor com seguimento deve soar, a intervalos
    não superiores a 2 minutos:
    a) Dois apitos longos sucessivos
    b) Um apito longo
    c) Um apito longo seguido de dois curtos
    d) Três apitos curtos

12. Em visibilidade restrita, uma embarcação a vela em movimento deve soar, a intervalos não
    superiores a 2 minutos:
    a) Um apito longo
    b) Dois apitos longos
    c) Um apito longo seguido de dois apitos curtos
    d) Nenhum sinal — embarcações a vela estão dispensadas

13. Uma embarcação fundeada, em visibilidade restrita, deve sinalizar sua posição
    principalmente por meio de:
    a) Um apito longo a cada 2 minutos
    b) Toque rápido de sino por cerca de 5 segundos, a intervalos não superiores a 1 minuto
    c) Três apitos curtos contínuos
    d) Silêncio, pois embarcações fundeadas não emitem sinais sonoros

14. Segundo a Regra 37 e o Anexo IV do RIPEAM-72, qual das alternativas NÃO é um sinal de
    perigo reconhecido?
    a) A palavra "Mayday" por radiotelefonia
    b) Um sinal SOS em código Morse
    c) Um apito longo isolado, soado uma única vez
    d) Foguetes lançando estrelas encarnadas em intervalos curtos

15. O sinal de perigo do Código Internacional de Sinais, mencionado no Anexo IV do
    RIPEAM-72, é indicado pelas letras:
    a) S.O.S.
    b) N.C.
    c) M.D.
    d) P.A.

16. Segundo o Anexo IV do RIPEAM-72, movimentos lentos e repetidos, para cima e para baixo,
    com os braços estendidos para os lados, indicam:
    a) Pedido de socorro (sinal de perigo)
    b) Sinal de ultrapassagem
    c) Sinal de que a embarcação vai fundear
    d) Sinal de identificação de praticagem

17. É correto afirmar sobre o uso dos sinais de perigo do Anexo IV do RIPEAM-72:
    a) Podem ser usados livremente, inclusive para chamar atenção sem motivo de perigo
    b) São proibidos, exceto com a finalidade de indicar perigo e necessidade de auxílio
    c) Só podem ser usados durante o dia
    d) Só têm validade em águas internacionais

## Gabarito

1. **b)** Regra mnemônica do balizamento: verde e número par identificam o sinal lateral de
   bombordo (NORMAM-17/DHN, item 0302).
2. **b)** Canal preferencial a bombordo: estrutura encarnada com faixa larga verde, marca de
   tope cônica com vértice para cima (item 0304).
3. **c)** Sinal cardinal norte: preto em cima, amarelo embaixo, dois cones pretos ambos com
   vértice para cima (item 0307).
4. **b)** Sinal de perigo isolado: preto com faixas encarnadas, duas esferas pretas em linha
   vertical no tope (item 0311).
5. **a)** Sinal de águas seguras: faixas verticais encarnadas e brancas, esfera encarnada
   opcional no tope (item 0312).
6. **b)** Sinal especial: cor amarela, tope em "X" opcional, usado para áreas ou
   configurações especiais, não para navegação de canal (item 0313).
7. **b)** Novos perigos exigem duplicação de pelo menos um sinal e característica luminosa
   rápida (R) ou muito rápida (MR) de sinal cardinal ou lateral (item 0314).
8. **b)** O Decreto nº 92.267/86 adotou o Sistema de Balizamento Região "B" da IALA nas
   Águas Jurisdicionais Brasileiras (NORMAM-17/DHN, item 0301).
9. **c)** Regra 34(a): dois apitos curtos = "estou guinando para bombordo".
10. **b)** Regra 34(d): cinco ou mais apitos curtos e rápidos são o sinal de dúvida sobre a
    manobra ou intenção da outra embarcação.
11. **b)** Regra 35(a): embarcação a motor com seguimento soa um apito longo a cada
    intervalo não superior a 2 minutos.
12. **c)** Regra 35(c): embarcações a vela (junto com sem governo, manobra restrita, calado
    restrito, pesca, reboque/empurra) soam um apito longo seguido de dois curtos.
13. **b)** Regra 35(g): embarcação fundeada soa rapidamente o sino por cerca de 5 segundos,
    a intervalos não superiores a 1 minuto.
14. **c)** Um apito longo isolado não consta da lista do Anexo IV — é, na verdade, o sinal de
    aproximação de curva/obstrução (Regra 34(e)), não um sinal de perigo.
15. **b)** Anexo IV, item (f): o sinal de perigo do Código Internacional de Sinais é
    indicado por N.C.
16. **a)** Anexo IV, item (k): esse movimento de braços é um sinal de perigo reconhecido.
17. **b)** Anexo IV, item 2: é proibido usar esses sinais (ou outros que possam ser
    confundidos com eles) fora da finalidade de indicar perigo e necessidade de auxílio.
````

- [ ] **Step 4: Conferir `questoes.md` contra a fonte**

Checklist de revisão:
- [ ] Cada questão tem exatamente uma alternativa correta.
- [ ] Cada explicação no gabarito cita a fonte correta (NORMAM-17/DHN item, ou RIPEAM-72
      regra/anexo) e é consistente com `notas.md`.
- [ ] Nenhuma questão depende de conteúdo do Tema 01 (luzes de navegação) ou de outros
      temas ainda não criados.

- [ ] **Step 5: Atualizar o checklist do `README.md`**

Em `README.md`, trocar a linha:

```markdown
- [ ] [02 - Balizamento marítimo (IALA região "B"), sinais de perigo e diversos](02-balizamento-maritimo/)
```

por:

```markdown
- [x] [02 - Balizamento marítimo (IALA região "B"), sinais de perigo e diversos](02-balizamento-maritimo/)
```

Não alterar nenhuma outra linha do checklist (a linha do tema 01 já está `[x]`; as linhas
dos temas 03–07 devem continuar `[ ]`).

- [ ] **Step 6: Commit**

```bash
git add 02-balizamento-maritimo/ README.md
git commit -m "add: notas e questões — 02 balizamento e sinais"
```

Não incluir linha de co-autoria/assinatura no commit (instrução global do usuário).

- [ ] **Step 7: Push**

```bash
git push
```
