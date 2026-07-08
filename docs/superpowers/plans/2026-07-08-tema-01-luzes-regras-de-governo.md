# Tema 01 — Luzes de Navegação, Luzes Especiais e Regras de Governo — Plano de Implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Criar o conteúdo completo (notas + banco de questões) do primeiro tema do edital de Arrais-Amador — luzes de navegação, luzes especiais e regras de governo — e atualizar o checklist de progresso do README.

**Architecture:** Este é um repositório de conteúdo (Markdown puro, sem código). Não há build/lint/test automatizado. "Testar" aqui significa: verificar o conteúdo contra a fonte oficial (RIPEAM-72) e validar que o Markdown segue o formato definido no spec (`docs/superpowers/specs/2026-07-08-arrais-amador-study-design.md`) e no `CLAUDE.md`.

**Tech Stack:** Markdown, git. Nenhuma ferramenta ou linguagem de programação.

## Global Constraints

- Estrutura de pastas: uma pasta por tema, numerada (`01-luzes-regras-de-governo/`), conforme o spec.
- Cada tema tem exatamente dois arquivos: `notas.md` e `questoes.md`.
- `questoes.md`: questões de múltipla escolha no topo; gabarito com explicação em uma seção `## Gabarito` ao final do mesmo arquivo.
- `notas.md`: cita a fonte (RIPEAM-72, artigo/regra específica) quando o conteúdo vem de uma referência específica.
- Commit ao final do tema completo, mensagem no padrão `add: notas e questões — 01 luzes e regras de governo`.
- Nunca assinar os commits (instrução global do usuário — não incluir linha de co-autoria/assinatura).
- Fonte oficial usada nesta task: RIPEAM-72 (Convenção sobre o Regulamento Internacional para Evitar Abalroamentos no Mar, 1972), texto da Marinha do Brasil / Diretoria de Portos e Costas, Regras 5–30.

---

### Task 1: Notas e questões do Tema 01

**Files:**
- Create: `01-luzes-regras-de-governo/notas.md`
- Create: `01-luzes-regras-de-governo/questoes.md`
- Modify: `README.md` (marcar checklist do tema 01 como concluído)

**Interfaces:**
- Consumes: estrutura e convenções definidas em `docs/superpowers/specs/2026-07-08-arrais-amador-study-design.md` e `CLAUDE.md` (nomes de pasta, formato de `notas.md`/`questoes.md`, checklist do README).
- Produces: nenhuma dependência de código para tarefas futuras — cada tema é independente. O checklist atualizado em `README.md` é o único artefato que temas futuros devem preservar (não remover as outras linhas do checklist).

- [ ] **Step 1: Criar `01-luzes-regras-de-governo/notas.md` com o conteúdo abaixo**

Conteúdo verificado contra o texto oficial do RIPEAM-72 (Regras 5, 6, 7, 8, 12–30). Criar o arquivo com exatamente este conteúdo:

````markdown
# Tema 01 — Luzes de Navegação, Luzes Especiais e Regras de Governo

Fonte principal: RIPEAM-72 (Regulamento Internacional para Evitar Abalroamentos no Mar),
Marinha do Brasil / Diretoria de Portos e Costas. Regras citadas entre parênteses.

## Regras de governo

### Regras gerais — valem em qualquer condição de visibilidade

- **Vigilância (Regra 5):** toda embarcação deve manter, permanentemente, vigilância visual
  e auditiva apropriada, usando todos os meios disponíveis, para avaliar a situação e o
  risco de abalroamento.
- **Velocidade de segurança (Regra 6):** navegar sempre a uma velocidade que permita agir de
  forma eficaz para evitar colisão e parar a uma distância apropriada. Fatores a considerar:
  visibilidade, densidade de tráfego, capacidade de manobra e distância de parada da própria
  embarcação, luzes de fundo à noite, estado do vento/mar/correntes, calado x profundidade
  disponível.
- **Risco de abalroamento (Regra 7):** em caso de dúvida, deve-se presumir que o risco
  existe. Regra prática: se a marcação (direção observada) de uma embarcação que se aproxima
  não muda de forma apreciável, há risco de colisão — mesmo que a distância esteja diminuindo.
- **Manobras para evitar abalroamento (Regra 8):** a manobra deve ser positiva, feita com
  antecedência e ampla o suficiente para ser percebida claramente pela outra embarcação.
  Evitar pequenas alterações sucessivas de rumo/velocidade. Se houver espaço, alterar só o
  rumo costuma ser a manobra mais eficaz.

### Regras de rumo — bom tempo, embarcações à vista uma da outra

- **Embarcação a vela (Regra 12):** entre duas embarcações a vela:
  - vento em bordos diferentes → quem recebe o vento a **bombordo** cede caminho;
  - vento no mesmo bordo → quem está a **barlavento** cede caminho a quem está a
    **sotavento**;
  - se uma embarcação (vento a bombordo) avista outra a barlavento e não consegue determinar
    com segurança se essa outra recebe o vento por bombordo ou boreste, deve ceder caminho.
  - Bordo de barlavento = bordo oposto ao qual está carregada a vela grande.
- **Ultrapassagem (Regra 13):** quem ultrapassa deve manter-se fora do caminho da
  ultrapassada, independente de quem tem preferência nas demais regras. Considera-se
  ultrapassagem quando a embarcação se aproxima de uma posição a mais de 22,5° a ré do
  través da outra (à noite, só veria a luz de alcançado/popa, nunca as luzes de bordo). Em
  caso de dúvida, tratar como ultrapassagem.
- **Roda a roda (Regra 14):** duas embarcações a motor se aproximando em rumos opostos ou
  quase opostos, com risco de colisão: ambas guinam para **boreste**, passando bombordo com
  bombordo.
- **Rumos cruzados (Regra 15):** duas embarcações a motor em rumos que se cruzam, com risco
  de colisão: quem avista a outra **pela sua própria boreste** deve manter-se fora do
  caminho dela e, se possível, evitar cruzar-lhe a proa.
- **Ação da embarcação obrigada a manobrar (Regra 16):** deve manobrar cedo e de forma
  substancial para se manter bem afastada da outra.
- **Ação da embarcação que tem preferência (Regra 17):** em princípio mantém rumo e
  velocidade, mas pode manobrar para evitar colisão assim que ficar claro que a outra
  embarcação não está agindo corretamente. Se a colisão só puder ser evitada pela ação da
  embarcação com preferência, ela deve manobrar da melhor forma possível para ajudar a
  evitá-la.
- **Hierarquia de responsabilidade — Regra 18** (exceto em canal estreito, via de tráfego ou
  ultrapassagem, Regras 9/10/13): ordem de quem cede caminho a quem, da mais manobrável
  para a menos manobrável:
  1. Embarcação a motor cede a: sem governo, manobra restrita, pesca, vela.
  2. Embarcação a vela cede a: sem governo, manobra restrita, pesca.
  3. Embarcação de pesca cede a: sem governo, manobra restrita.
  4. Embarcação restrita pelo calado deve ser evitada por todas, quando praticável.
  - Regra mental simples: quem tem *menos* capacidade de manobrar tem preferência.
- **Visibilidade restrita (Regra 19):** navegar em velocidade segura com máquinas prontas
  para manobra imediata. Evitar guinar para bombordo em direção a uma embarcação à vante do
  través (exceto em ultrapassagem) e evitar guinar em direção a uma embarcação no través ou a
  ré do través. Se ouvir sinal de neblina de outra embarcação à vante do través, ou não puder
  evitar aproximação excessiva com uma embarcação à vante do través, reduzir a velocidade ao
  mínimo necessário para manter o rumo (e parar totalmente, se necessário).

## Luzes de navegação

### Definições (Regra 21)

| Luz | Cor | Setor horizontal | Posição |
|---|---|---|---|
| Luz de mastro | Branca contínua | 225° (da proa até 22,5° a ré do través, cada bordo) | Sobre o eixo longitudinal |
| Luzes de bordo | Verde (boreste) / Encarnada (bombordo) | 112,5° cada (da proa até 22,5° a ré do través) | Uma de cada bordo (podem ser combinadas numa só lanterna se a embarcação tiver menos de 20 m) |
| Luz de alcançado (popa) | Branca contínua | 135° (67,5° para cada bordo a partir da popa) | O mais próximo possível da popa |
| Luz de reboque | Amarela | Igual à luz de alcançado (135°) | Mesma posição da luz de alcançado |
| Luz circular | Cor variável | 360° | Onde melhor for vista |
| Luz intermitente | — | — | Lampejos ≥ 120 por minuto |

### Alcance mínimo (Regra 22)

| Comprimento da embarcação | Luz de mastro | Luzes de bordo | Luz de alcançado / reboque | Luz circular |
|---|---|---|---|---|
| ≥ 50 m | 6 milhas | 3 milhas | 3 milhas | 3 milhas |
| 12 m a 50 m | 5 milhas (3 milhas se < 20 m) | 2 milhas | 2 milhas | 2 milhas |
| < 12 m | 2 milhas | 1 milha | 2 milhas | 2 milhas |

### Luzes por tipo de embarcação

- **Embarcação a motor em movimento (Regra 23):** luz de mastro a vante + luzes de bordo +
  luz de alcançado. Acima de 50 m, uma segunda luz de mastro a ré e mais alta. Embarcações
  com menos de 12 m podem usar luz circular branca no lugar da(s) luz(es) de mastro, mantendo
  as luzes de bordo; com menos de 7 m e velocidade máxima ≤ 7 nós, pode usar só luz circular
  branca (luzes de bordo se possível).
- **Embarcação a vela em movimento / a remo (Regra 25):** luzes de bordo + luz de alcançado
  — **sem** luz de mastro (é isso que distingue à noite uma embarcação a vela de uma a
  motor). Em embarcações menores que 20 m, as luzes de bordo podem estar combinadas numa
  lanterna única no topo do mastro. Opcionalmente, pode exibir duas luzes circulares no topo
  do mastro (encarnada sobre verde) — mas nunca junto com a lanterna combinada. Embarcações a
  vela com menos de 7 m, ou a remo, se não exibirem as luzes normais, devem ter pronta uma
  lanterna (elétrica ou a óleo) de luz branca para mostrar a tempo de evitar colisão. Quando
  uma embarcação a vela também usa o motor, deve exibir de dia uma marca em forma de cone
  (vértice para baixo) — sinal de que está sob propulsão mecânica mesmo com velas içadas.
- **Embarcação de pesca (Regra 26):**
  - Arrasto: duas luzes circulares em linha vertical (verde em cima, branca embaixo); se com
    seguimento, mais luzes de bordo e luz de alcançado.
  - Outras artes de pesca: duas luzes circulares em linha vertical (encarnada em cima, branca
    embaixo); se o equipamento se estender a mais de 150 m, luz circular branca adicional na
    direção do aparelho; se com seguimento, mais luzes de bordo e luz de alcançado.
- **Sem governo (Regra 27a):** duas luzes circulares encarnadas em linha vertical (+ luzes de
  bordo e de alcançado se com seguimento).
- **Capacidade de manobra restrita (Regra 27b):** três luzes circulares em linha vertical —
  encarnada, branca, encarnada (de cima para baixo).
- **Restrita pelo calado (Regra 28):** pode exibir três luzes circulares encarnadas em linha
  vertical, além das luzes normais de embarcação a motor (ou uma marca cilíndrica de dia).
- **Praticagem (Regra 29):** duas luzes circulares no topo do mastro — branca em cima,
  encarnada embaixo; luzes de bordo e de alcançado se em movimento.
- **Fundeada (Regra 30a-b):** luz circular branca a vante e outra (mais baixa) à ré; até 50 m
  de comprimento, uma única luz circular branca basta. Embarcações com menos de 7 m fundeadas
  fora de canal/via de acesso/fundeadouro não são obrigadas a exibir luzes.
- **Encalhada (Regra 30d):** luzes de fundeada + duas luzes circulares encarnadas em linha
  vertical (ou três esferas de dia).
- **Reboque e empurra (Regra 24):** o rebocador exibe duas (ou três, se o reboque tiver mais
  de 200 m) luzes de mastro em linha vertical no lugar da luz de mastro normal, além de
  luzes de bordo, luz de alcançado e luz de reboque (amarela) acima da luz de alcançado. A
  embarcação rebocada exibe luzes de bordo e luz de alcançado (e marca em forma de losango se
  o reboque tiver mais de 200 m).

## Luzes especiais — resumo rápido para identificação noturna

| O que se vê | Situação |
|---|---|
| Luz de mastro branca + luzes de bordo (verde/encarnada) + luz de alcançado | Embarcação a motor em movimento |
| Só luzes de bordo + luz de alcançado (sem luz de mastro) | Embarcação a vela ou a remo em movimento |
| Verde sobre branca (luzes circulares) | Embarcação pescando por arrasto |
| Encarnada sobre branca (luzes circulares) | Embarcação pescando (outra arte que não arrasto) |
| Duas encarnadas em linha vertical | Embarcação sem governo |
| Encarnada-branca-encarnada em linha vertical | Capacidade de manobra restrita |
| Três encarnadas em linha vertical | Restrita pelo calado |
| Branca sobre encarnada, no topo do mastro | Embarcação de praticagem |
| Uma luz branca circular só (embarcação pequena fundeada) | Fundeada |
| Duas ou três luzes de mastro em linha vertical | Rebocando ou empurrando |
````

- [ ] **Step 2: Conferir `notas.md` contra a fonte**

Checklist de revisão (não é comando automatizado — conferência manual do conteúdo):
- [ ] Cada regra de governo citada (5, 6, 7, 8, 12–19) corresponde ao texto oficial do RIPEAM-72.
- [ ] As definições de luzes (Regra 21) batem com os setores/graus oficiais (225°, 112,5°, 135°).
- [ ] A tabela de alcances (Regra 22) bate com os valores oficiais por faixa de comprimento.
- [ ] Cada tipo de embarcação (Regras 23–30) tem a combinação de luzes correta.
- [ ] Nenhuma afirmação contradiz outra dentro do próprio arquivo.

- [ ] **Step 3: Criar `01-luzes-regras-de-governo/questoes.md` com o conteúdo abaixo**

````markdown
# Tema 01 — Questões: Luzes de Navegação, Luzes Especiais e Regras de Governo

1. Uma embarcação avista outra se aproximando e percebe que a marcação (direção observada)
   dela não muda de forma apreciável ao longo do tempo, embora a distância esteja diminuindo.
   O que isso indica, segundo o RIPEAM-72?
   a) Que não há risco de abalroamento, pois a marcação está estável
   b) Que existe risco de abalroamento e deve-se presumir sua existência
   c) Que a outra embarcação está ultrapassando
   d) Que a outra embarcação está fundeada

2. Em uma manobra para evitar abalroamento, qual das opções abaixo está de acordo com a
   Regra 8 do RIPEAM-72?
   a) Fazer pequenas alterações sucessivas de rumo, para não assustar a outra embarcação
   b) Esperar a outra embarcação manobrar primeiro
   c) Fazer uma alteração de rumo e/ou velocidade ampla e com antecedência, perceptível à
      outra embarcação
   d) Manter rumo e velocidade até o último instante possível

3. Duas embarcações a vela se aproximam, cada uma recebendo o vento por um bordo diferente.
   Qual delas deve ceder o caminho?
   a) A que estiver a barlavento
   b) A que estiver a sotavento
   c) A que recebe o vento por bombordo
   d) A que recebe o vento por boreste

4. Duas embarcações a vela navegam com o vento soprando do mesmo bordo. Qual deve se manter
   fora do caminho da outra?
   a) A que estiver a barlavento deve ceder à que estiver a sotavento
   b) A que estiver a sotavento deve ceder à que estiver a barlavento
   c) Nenhuma cede — a regra de rumos cruzados se aplica
   d) A mais lenta sempre cede

5. Uma embarcação se aproxima de outra vindo de uma direção que fica a mais de 22,5° a ré do
   través dessa última — à noite, só conseguiria ver a luz de alcançado (popa) da outra
   embarcação. Que situação é essa?
   a) Situação de roda a roda
   b) Situação de rumos cruzados
   c) Ultrapassagem
   d) Embarcação sem governo

6. Duas embarcações a motor se aproximam em rumos diretamente opostos, com risco de
   abalroamento. O que cada uma deve fazer, segundo a Regra 14?
   a) Guinar para bombordo, passando boreste com boreste
   b) Guinar para boreste, passando bombordo com bombordo
   c) Parar totalmente e aguardar instruções
   d) Manter o rumo, pois a regra não se aplica em mar aberto

7. Duas embarcações a motor navegam em rumos que se cruzam, com risco de abalroamento. Qual
   delas deve manter-se fora do caminho da outra?
   a) A que for mais lenta
   b) A que avista a outra pela sua própria bombordo
   c) A que avista a outra pela sua própria boreste
   d) A que estiver mais próxima da costa

8. Segundo a hierarquia de responsabilidade da Regra 18, uma embarcação a motor em movimento
   deve manter-se fora do caminho de todas as seguintes, EXCETO:
   a) Embarcação sem governo
   b) Embarcação com capacidade de manobra restrita
   c) Embarcação a vela
   d) Outra embarcação a motor de mesmo porte, em rumo paralelo

9. Em condições de visibilidade restrita (neblina), ao ouvir o sinal sonoro de neblina de
   outra embarcação aparentemente à vante do través, sem poder determinar que não há risco
   de abalroamento, o que a Regra 19 determina?
   a) Aumentar a velocidade para sair da área rapidamente
   b) Manter rumo e velocidade normalmente
   c) Reduzir a velocidade ao mínimo necessário para manter o rumo, parando totalmente se
      necessário
   d) Guinar imediatamente para bombordo

10. Qual é o setor horizontal de visibilidade da luz de mastro, segundo a definição da
    Regra 21?
    a) 112,5°
    b) 135°
    c) 225°
    d) 360°

11. As luzes de bordo (verde a boreste, encarnada a bombordo) podem ser combinadas em uma
    única lanterna sobre o eixo longitudinal da embarcação quando:
    a) A embarcação tiver menos de 20 metros de comprimento
    b) A embarcação estiver fundeada
    c) A embarcação for de propulsão mecânica com mais de 50 metros
    d) Nunca podem ser combinadas

12. Uma embarcação de comprimento inferior a 12 metros deve exibir a luz de mastro (ou a luz
    circular branca equivalente) visível a que distância mínima?
    a) 6 milhas
    b) 5 milhas
    c) 3 milhas
    d) 2 milhas

13. O principal sinal luminoso que diferencia, à noite, uma embarcação a vela em movimento de
    uma embarcação a motor em movimento é:
    a) A embarcação a vela não exibe luz de mastro
    b) A embarcação a vela exibe luzes de bordo mais brilhantes
    c) A embarcação a vela exibe uma luz amarela intermitente
    d) A embarcação a vela exibe apenas a luz de alcançado

14. Uma embarcação exibindo duas luzes circulares em linha vertical, sendo a superior verde e
    a inferior branca, está:
    a) Sem governo
    b) Pescando por arrasto
    c) Restrita pelo calado
    d) Fazendo serviço de praticagem

15. Uma embarcação exibindo duas luzes circulares encarnadas em linha vertical, sem outras
    luzes além das de bordo e alcançado quando com seguimento, está sinalizando que é uma
    embarcação:
    a) Sem governo
    b) Engajada em pesca
    c) De praticagem
    d) A vela

16. Uma embarcação a vela também está usando o motor (propulsão mecânica) ao mesmo tempo em
    que navega com as velas içadas. De dia, o que ela deve exibir para indicar isso às outras
    embarcações?
    a) Uma bandeira vermelha no mastro
    b) Uma marca em forma de cone, com o vértice para baixo, a vante
    c) Duas esferas pretas em linha vertical
    d) Nenhum sinal — não há obrigação nesse caso

## Gabarito

1. **b)** Em caso de dúvida ou marcação constante, deve-se presumir a existência de risco de
   abalroamento (Regra 7).
2. **c)** A Regra 8 exige manobras positivas, com antecedência e amplas o bastante para serem
   percebidas pela outra embarcação; pequenas alterações sucessivas devem ser evitadas.
3. **c)** Regra 12(a)(i): quando cada uma recebe o vento por bordo diferente, quem recebe o
   vento por bombordo cede caminho.
4. **a)** Regra 12(a)(ii): com o vento no mesmo bordo, quem está a barlavento cede à que está
   a sotavento.
5. **c)** Regra 13(b): essa é exatamente a definição de ultrapassagem — só avistar a luz de
   alcançado da outra embarcação à noite.
6. **b)** Regra 14(a): ambas guinam para boreste, passando bombordo com bombordo.
7. **c)** Regra 15: quem avista a outra pela própria boreste deve ceder caminho e evitar
   cruzar-lhe a proa.
8. **d)** A Regra 18 trata de embarcações menos manobráveis (sem governo, manobra restrita,
   pesca, vela) — não se aplica entre duas embarcações a motor de mesmo tipo (aí valem as
   Regras 13–15).
9. **c)** Regra 19(e): reduzir a velocidade ao mínimo que permita manter o rumo, e parar
   totalmente se necessário, até que o perigo de abalroamento passe.
10. **c)** Regra 21(a): 225°, da proa até 22,5° a ré do través em cada bordo.
11. **a)** Regra 21(b): a combinação só é permitida em embarcações com menos de 20 metros de
    comprimento.
12. **d)** Regra 22(c): embarcações com menos de 12 metros — luz de mastro visível a 2 milhas.
13. **a)** Regra 25(a): embarcação a vela exibe luzes de bordo e luz de alcançado, mas nunca
    luz de mastro — essa é a principal diferença visual à noite em relação a uma embarcação a
    motor (Regra 23).
14. **b)** Regra 26(b): verde sobre branca identifica embarcação pescando por arrasto.
15. **a)** Regra 27(a): duas luzes circulares encarnadas em linha vertical identificam
    embarcação sem governo.
16. **b)** Regra 25(e): uma marca em forma de cone, vértice para baixo, exibida a vante,
    indica que a embarcação a vela está também usando propulsão mecânica.
````

- [ ] **Step 4: Conferir `questoes.md` contra a fonte**

Checklist de revisão:
- [ ] Cada questão tem exatamente uma alternativa correta.
- [ ] Cada explicação no gabarito cita a regra correta do RIPEAM-72 e é consistente com
      `notas.md`.
- [ ] Nenhuma questão depende de conteúdo de outro tema (ex.: balizamento IALA, que é o
      Tema 02).

- [ ] **Step 5: Atualizar o checklist do `README.md`**

Em `README.md`, trocar a linha:

```markdown
- [ ] [01 - Luzes de navegação, luzes especiais e regras de governo](01-luzes-regras-de-governo/)
```

por:

```markdown
- [x] [01 - Luzes de navegação, luzes especiais e regras de governo](01-luzes-regras-de-governo/)
```

- [ ] **Step 6: Commit**

```bash
git add 01-luzes-regras-de-governo/ README.md
git commit -m "add: notas e questões — 01 luzes e regras de governo"
```

Não incluir linha de co-autoria/assinatura no commit (instrução global do usuário).

- [ ] **Step 7: Push**

```bash
git push
```
