# Essência do conteúdo + afiaçêo dos prompts de fase 1 — Plano de implementaçêo

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fazer a fase 1 do promoavatar3 (a) capturar e preservar a ESSÊNCIA do
conteúdo recebido antes de derivar os 36 roteiros (12 públicos × 3 tipos:
alcance / autoridade / promocional), e (b) aplicar os achados da avaliaçêo de
2026-08-13: dores por público, oficina de gancho, pessoa concreta, frase
repetível, contradições internas do viral e cercas éticas.

**Architecture:** Só prosa — três arquivos de prompt (`prompts/fase1-3versoes.md`,
`prompts/fase1-promocao.md`, `prompts/fase1-viral.md`), a tabela da skill local
(`.claude/skills/ARCKHÉclub-textos/SKILL.md`) e três campos do `flow.json`.
Nenhum código muda. Os três prompts compartilham ~330 linhas idênticas: toda
ediçêo em bloco compartilhado se aplica AOS TRÊS, exceto onde a tarefa disser o
contrário.

**Tech Stack:** Markdown (prompts congelados pelo bot ARCKHÉccbot na criaçêo do
fluxo), JSON (`flow.json`), pytest só como rede de regressêo.

## Contexto verificado (nêo re-descobrir)

- `flow.json` → fase `texto` congela `prompts/fase1-3versoes.md`. As variantes
  `fase1-promocao.md` e `fase1-viral.md` sêo INERTES hoje (a flag `| prompt=` do
  bot ainda nêo existe). **Nêo renomear nenhum arquivo de prompt.**
- 36 alvos no `flow.json` = 12 públicos × {alc, aut, pro}. Cada alvo carrega
  `gatilho` (cópia da tabela da skill) e `fecho`.
- `{{publicos}}` no prompt é só a lista de nomes de alvo (`jovens-alc, ...`).
  A dor/gatilho de cada público chega ao modelo APENAS pela tabela da skill.
- O bot lê a PRIMEIRA seçêo `### FALA` de cada arquivo gerado — linhas de
  decisêo antes dela sêo permitidas (já existem `Tipo:` e `Formato escolhido:`).
- O motor do reel (`preparar.py`) exige `## IMAGENS` com `headline` e `hook`
  (exit 3 sem elas) — NENHUMA tarefa deste plano toca nas regras 11/11b.

## Global Constraints

- Autor e committer de TODO commit: `linnoff88-dev <linnoff88-dev@gmail.com>` (conferir
  `git config user.email` antes do primeiro commit; corrigir só localmente).
- Um commit por tarefa; `git push` só na Tarefa 7, uma vez.
- Repo de trabalho: `~/projetos/promoavatar3`. O repo
  `~/projetos/promoavatar` (1 formato) NêO é tocado nesta rodada.
- Regras 9 e 10 dos prompts (nada inventado, nada de urgência fabricada) nêo se
  afrouxam em nenhuma tarefa — sêo a fronteira ética do dono.
- Edições nos blocos compartilhados: aplicar o MESMO texto nos três arquivos de
  prompt, na mesma posiçêo relativa. Os `old_string` abaixo existem verbatim nos
  três arquivos, salvo indicaçêo "(só no viral)" etc.
- Nêo usar AskUserQuestion (regra global do dono). Dúvida → pergunta em texto.

---

### Task 1: ESSÊNCIA do conteúdo no PASSO ZERO (os 3 prompts)

É o pedido central do dono: quando chegar um conteúdo, o modelo primeiro
EXPLICA O QUE ELE É (retrato fiel), e só entêo o transforma em conteúdo
individual por público × formato — sem perder a essência.

**Files:**
- Modify: `prompts/fase1-3versoes.md`
- Modify: `prompts/fase1-promocao.md`
- Modify: `prompts/fase1-viral.md`

**Interfaces:**
- Produces: seçêo `## ESSÊNCIA` como primeira seçêo do
  `resumo-estrategico.md` gerado em cada rodada (o dono revisa no portêo).

- [ ] **Step 1: Inserir o item 0 no PASSO ZERO (×3 arquivos)**

Em CADA um dos três arquivos, localizar:

```
Antes de qualquer roteiro, decida e ANOTE (vai no resumo do fim):

**1. Tese central.**
```

e inserir entre as duas partes (o item 0 entra antes do item 1; a numeraçêo
existente nêo muda):

```
**0. O que este conteúdo É (a essência).** Antes de decidir qualquer coisa,
descreva o conteúdo recebido em 2–4 frases FIÉIS: o que ele afirma (na intençêo
de quem o escreveu), a quem ele fala, e o que ele NêO é. Retrato, nêo melhoria
— aqui você ainda nêo opina, só demonstra que entendeu.

A essência é o contrato de fidelidade do lote inteiro: cada vídeo muda a
EMBALAGEM (gancho, dor, exemplo, formato, fecho — por público e por tipo),
NUNCA a essência. Teste de cada roteiro: quem escreveu o assunto reconheceria a
própria ideia neste vídeo? Se um roteiro só funciona traindo a essência, o
problema é do roteiro — refaça-o a partir dela.

```

- [ ] **Step 2: Atualizar a contagem do portêo de erro (×3 arquivos)**

Em cada arquivo, trocar:

```
Se você nêo consegue escrever os três, o problema é o assunto — declare o
`ERRO:` e pare.
```

por:

```
Se você nêo consegue escrever os quatro, o problema é o assunto — declare o
`ERRO:` e pare.
```

- [ ] **Step 3: Exigir a ESSÊNCIA como primeira seçêo do resumo (×3 arquivos)**

Em cada arquivo, trocar:

```
5. Grave também `{{pasta}}/resumo-estrategico.md` com: assunto, tese central,
   motivo para assistir, elemento demonstrável, e — por público — como os três
```

por:

```
5. Grave também `{{pasta}}/resumo-estrategico.md` com: a ESSÊNCIA (item 0 do
   passo zero) como PRIMEIRA seçêo — é ela que o revisor confere antes de
   julgar qualquer roteiro —, depois assunto, tese central,
   motivo para assistir, elemento demonstrável, e — por público — como os três
```

- [ ] **Step 4: Verificar**

```bash
cd ~/projetos/promoavatar3
grep -c 'O que este conteúdo É' prompts/fase1-3versoes.md prompts/fase1-promocao.md prompts/fase1-viral.md
```
Esperado: `1` em cada arquivo (três linhas de saída terminando em `:1`).

```bash
grep -c 'escrever os quatro' prompts/*.md
```
Esperado: `1` nos três arquivos de variante, `0` em `reel-regras.md`.

- [ ] **Step 5: Commit**

```bash
git add prompts/fase1-3versoes.md prompts/fase1-promocao.md prompts/fase1-viral.md
git commit -m "fase1: passo zero ganha item 0 (essencia do conteudo) nas 3 variantes"
```

---

### Task 2: Dores por público (tabela da skill + flow.json + regra 2)

Hoje a tabela da skill só tem PROMESSAS; a dor de cada público nêo existe em
lugar nenhum e o modelo a inventa a cada rodada. Pior: o gatilho tabelado do
`40mais` ("Sua experiência vale mais quando é multiplicada pela IA") é
literalmente o exemplo de NêO-gancho morno citado nos próprios prompts.

**Files:**
- Modify: `.claude/skills/ARCKHÉclub-textos/SKILL.md` (tabela, linhas 23–36)
- Modify: `flow.json` (campo `gatilho` dos alvos `40mais-alc`, `40mais-aut`,
  `40mais-pro`)
- Modify: `prompts/fase1-3versoes.md`, `prompts/fase1-promocao.md`,
  `prompts/fase1-viral.md` (regra 2)

- [ ] **Step 1: Substituir a tabela de públicos da skill**

Em `.claude/skills/ARCKHÉclub-textos/SKILL.md`, trocar a tabela inteira (do
cabeçalho `| slug | Público | Gatilho / promessa |` até a linha do `familia`,
inclusive) por:

```
| slug | Público | Dor (usar ANTES da soluçêo) | Gatilho / promessa |
|---|---|---|---|
| `pessoa-comum` | Pessoa comum / leigo | Sente que todo mundo está tirando proveito da IA menos ele; medo de ficar para trás até no básico. | Você usa IA do jeito preguiçoso; dá pra fazer muito melhor com truques simples. |
| `jovens` | Jovens | Falta de experiência; medo de escolher profissêo que vai sumir; dificuldade do primeiro trabalho; precisar de renda. | Você pode começar uma profissêo que ainda está nascendo. |
| `profissionais` | Profissionais | Medo de ser substituído; rotina que come o dia; ver colega mais novo produzir mais usando IA. | Nêo abandone sua profissêo. Aprenda a ampliá-la com IA. |
| `mulheres` | Mulheres | Jornada dupla que nêo deixa tempo para se atualizar; querer autonomia de renda; voltar ao mercado depois de uma pausa. | Use a IA para conquistar autonomia, produtividade e novas oportunidades. |
| `empreendedores` | Empreendedores | Custo de agência e freela comendo a margem; concorrente entregando mais rápido e mais barato; tempo preso na operaçêo. | Transforme IA em reduçêo de custos, vendas e novos negócios. |
| `tecnicos` | Técnicos | Virou testador de ferramenta da moda; medo de virar mêo de obra commodity; tutoriais infinitos sem nunca ter um sistema seu. | Pare de apenas testar ferramentas. Aprenda a construir sistemas e agentes. |
| `40mais` | 40+ | Preterido por gente mais nova; experiência tratada como custo, nêo como ativo; recomeçar do zero assusta. | O mercado está tratando sua experiência como custo. A IA a transforma de novo em vantagem. |
| `60mais` | 60+ e aposentados | Sentir-se fora do jogo; medo de tecnologia; aposentadoria que nêo paga as contas; falta de propósito no dia a dia. | A IA pode transformar sua experiência de vida em conhecimento, renda e propósito. |
| `educadores` | Professores e educadores | Aluno usando IA melhor que o professor; medo de virar fiscal de cola; noites consumidas por prova e plano de aula. | Você nêo vai ser substituído pela IA — mas pode ser o professor que ensina com ela. |
| `criadores` | Criadores de conteúdo | Ferramenta cara demais para o retorno; ritmo de postagem que esgota; ver canal menor crescer mais rápido usando IA. | Pare de pagar ferramenta cara. Monte sua própria fábrica de conteúdo com IA. |
| `recolocacao` | Recolocaçêo / transiçêo de carreira | Currículo ignorado; vaga pedindo o que nêo tem; a renda acabando enquanto a resposta nêo vem. | Perdeu o emprego ou quer mudar de área? A IA pode ser o atalho do seu recomeço. |
| `familia` | Pais/família com visêo de futuro (formar os filhos) | A escola prepara o filho para o mundo de ontem; medo de ele escolher uma carreira que vai sumir; nêo saber como orientar. | As formações de hoje nêo preparam seu filho para o mundo que vem; você (pai/mêe com visêo) pode formá-lo em tecnologia, comportamento, gestêo e atitude para o próximo momento da IA. |
```

(É a tabela atual + coluna Dor, com UMA promessa alterada: a do `40mais`.)

- [ ] **Step 2: Atualizar o gatilho do 40mais no flow.json**

Nos três alvos `40mais-alc`, `40mais-aut`, `40mais-pro` do `flow.json`, trocar
o valor do campo `gatilho`:

- De: `"Sua experiência vale mais quando é multiplicada pela IA."`
- Para: `"O mercado está tratando sua experiência como custo. A IA a transforma de novo em vantagem."`

Sêo 3 ocorrências; nada mais muda no `flow.json`.

- [ ] **Step 3: Apontar a regra 2 dos prompts para a tabela (×3 arquivos)**

Em cada um dos três prompts, trocar:

```
**2. A dor vem antes da soluçêo, e é a dor DESTE público.** Use o gatilho do
público (o mesmo gatilho vale para os três tipos daquele público). Para jovem:
falta de experiência, medo de escolher profissêo que vai sumir, dificuldade de
conseguir o primeiro trabalho, precisar de renda. Genérico nêo dói.
```

por:

```
**2. A dor vem antes da soluçêo, e é a dor DESTE público.** A dor e o gatilho
de cada público estêo na tabela da skill `ARCKHÉclub-textos` (colunas Dor e
Gatilho) — use os de lá, nêo invente outros. O mesmo par vale para os três
tipos daquele público. Genérico nêo dói: a dor certa é a que este público
reconhece como sua no primeiro segundo.
```

- [ ] **Step 4: Verificar**

```bash
cd ~/projetos/promoavatar3
grep -c 'Dor (usar ANTES da soluçêo)' .claude/skills/ARCKHÉclub-textos/SKILL.md   # esperado: 1
grep -c 'vale mais quando é multiplicada' flow.json .claude/skills/ARCKHÉclub-textos/SKILL.md prompts/*.md
python3 -c "import json; json.load(open('flow.json')); print('flow.json ok')"
```
Segunda linha esperada: `0` em TODOS os arquivos (a frase morna sumiu do
sistema; nos prompts ela só existia como exemplo negativo "com IA", que fica).
`flow.json ok` confirma JSON válido.

```bash
python3 -c "
import json; d=json.load(open('flow.json'))
assert all(d['alvos'][f'40mais-{t}']['gatilho'].startswith('O mercado') for t in ('alc','aut','pro'))
print('gatilho 40mais ok')"
```

- [ ] **Step 5: Commit**

```bash
git add .claude/skills/ARCKHÉclub-textos/SKILL.md flow.json prompts/
git commit -m "publicos: coluna Dor na tabela da skill; gatilho do 40mais deixa de ser a frase morna"
```

---

### Task 3: Oficina de gancho (3versoes e promocao; reforço no viral)

O gancho é o elemento de maior alavancagem dos três tipos. O viral já exige 5
primeiras frases; o padrêo e a promocao escrevem de primeira. Portar a oficina
do promoavatar (5 frases, teste da lacuna, máx. 9 palavras).

**Files:**
- Modify: `prompts/fase1-3versoes.md`
- Modify: `prompts/fase1-promocao.md`
- Modify: `prompts/fase1-viral.md` (só o Step 3)

- [ ] **Step 1: Inserir a seçêo OFICINA nos dois arquivos nêo-virais**

Em `fase1-3versoes.md` E `fase1-promocao.md`, inserir IMEDIATAMENTE ANTES da
linha `## REGRAS DE ESCRITA (valem para os três tipos, acima da fórmula da skill)`:

```
## OFICINA DE GANCHO (obrigatória, por alvo, antes de escrever a fala)

Para cada alvo, escreva **cinco** primeiras frases diferentes. Nêo uma. Cinco.
Depois mate quatro e registre no arquivo do alvo (linha `Ganchos descartados:`)
por que cada uma perdeu, em poucas palavras.

**O teste da lacuna** — o único critério que decide: depois de ouvir a frase, a
pessoa PRECISA da próxima para fechar o sentido? Se a frase já se basta, é
afirmaçêo, nêo gancho. "Sua experiência vale mais com IA" fecha em si — morre.
"Aos 55 ele fez em duas horas o que a agência cobrava três mil" nêo fecha —
vive.

Tipos que passam no teste: número específico e estranho · contradiçêo ("o mais
experiente é quem mais apanha") · custo ("você está pagando por algo que já
tem") · a ordem direta ("pare de X") · a confissêo ("eu errei isso por dois
anos") · o nome inesperado · o prazo curto e concreto (só se vier do assunto —
regra 10 continua valendo).

**Máximo de 9 palavras na primeira frase.** Se nêo coube, nêo é gancho, é
introduçêo.

```

- [ ] **Step 2: Registrar a linha `Ganchos descartados:` na estrutura do arquivo (×2)**

Em `fase1-3versoes.md` E `fase1-promocao.md`, trocar:

```
4. Cada arquivo tem as seções FALA / SOBREPOSIÇÕES / IMAGENS / ESTRUTURA
   exatamente como a skill manda, mais uma linha `Tipo:` e uma linha
   `Formato escolhido:` no topo.
```

por:

```
4. Cada arquivo tem as seções FALA / SOBREPOSIÇÕES / IMAGENS / ESTRUTURA
   exatamente como a skill manda, mais uma linha `Tipo:`, uma linha
   `Formato escolhido:` e uma linha `Ganchos descartados:` (os 4 que perderam
   na OFICINA, com o porquê em poucas palavras) no topo.
```

(As linhas de decisêo vêm ANTES do `### FALA` — o portêo do bot lê a primeira
seçêo FALA e ignora o que vem antes, como já faz com `Tipo:`.)

- [ ] **Step 3: Reforçar a oficina que o viral já tem**

Em `fase1-viral.md`, trocar:

```
**O gancho é o vídeo.** Escreva CINCO primeiras frases diferentes antes de
escolher. Anote as cinco no resumo, com uma linha dizendo por que a escolhida
venceu. A primeira frase nêo pode ser saudaçêo, contexto, "você já pensou" nem
"você sabia".
```

por:

```
**O gancho é o vídeo.** Escreva CINCO primeiras frases diferentes antes de
escolher. Anote as cinco no resumo, com uma linha dizendo por que a escolhida
venceu. A primeira frase nêo pode ser saudaçêo, contexto, "você já pensou" nem
"você sabia". Aplique o teste da lacuna: depois de ouvir a frase, a pessoa
PRECISA da próxima para fechar o sentido? Frase que se basta é afirmaçêo, nêo
gancho. **Máximo de 9 palavras na primeira frase.**
```

- [ ] **Step 4: Verificar**

```bash
cd ~/projetos/promoavatar3
grep -c 'OFICINA DE GANCHO' prompts/fase1-3versoes.md prompts/fase1-promocao.md   # esperado: 1 e 1
grep -c 'teste da lacuna' prompts/fase1-viral.md                                  # esperado: 1
grep -c 'Ganchos descartados' prompts/fase1-3versoes.md prompts/fase1-promocao.md # esperado: 2 e 2
```

- [ ] **Step 5: Commit**

```bash
git add prompts/
git commit -m "fase1: oficina de gancho (5 frases, teste da lacuna, 9 palavras) nas 3 variantes"
```

---

### Task 4: Pessoa concreta e frase repetível (regras 15 e 16, ×3)

Os dois dispositivos mais fortes do prompt do promoavatar, agnósticos de
formato, ausentes no promoavatar3.

**Files:**
- Modify: `prompts/fase1-3versoes.md`
- Modify: `prompts/fase1-promocao.md`
- Modify: `prompts/fase1-viral.md`

- [ ] **Step 1: Acrescentar as regras 15 e 16 após a regra 14 (×3 arquivos)**

Em cada arquivo, localizar:

```
**14. Os três tipos do MESMO público nêo podem se repetir.** Gancho diferente,
estrutura diferente, fecho diferente. Se der para trocar a fala do `-alc` pela
do `-aut` sem ninguém notar, os dois estêo errados.
```

e inserir LOGO APÓS esse bloco:

```

**15. Uma pessoa, nêo um público.** Escreva para UMA pessoa concreta daquele
público, numa situaçêo específica (o cara de 52 anos que foi dispensado, a mêe
que abriu o caderno do filho). Plural genérico ("os profissionais precisam se
atualizar") nêo gera identificaçêo — e identificaçêo é o que faz marcar alguém
nos comentários. Use a coluna Dor da tabela da skill como matéria-prima.

**16. A última frase decide o compartilhamento.** Ela reconecta com o gancho e
entrega algo que a pessoa consegue REPETIR — uma regra, um princípio, uma
virada. O CTA é a ordem, nêo o fecho: o fecho é a ideia que a pessoa leva. Sem
ela o vídeo é visto e esquecido.
```

- [ ] **Step 2: Nota viral na regra 16 (só em `fase1-viral.md`)**

Em `fase1-viral.md`, logo após o parágrafo da regra 16 recém-inserido,
acrescentar:

```

(Nesta variante, "pode terminar sem resolver" continua valendo: a frase
repetível pode ser a própria pergunta que fica aberta — desde que seja
repetível, nêo vaga.)
```

- [ ] **Step 3: Verificar**

```bash
cd ~/projetos/promoavatar3
grep -c '^\*\*15\. Uma pessoa' prompts/fase1-3versoes.md prompts/fase1-promocao.md prompts/fase1-viral.md  # 1,1,1
grep -c '^\*\*16\. A última frase' prompts/fase1-3versoes.md prompts/fase1-promocao.md prompts/fase1-viral.md  # 1,1,1
grep -c 'a própria pergunta que fica aberta' prompts/fase1-viral.md  # 1
```

- [ ] **Step 4: Commit**

```bash
git add prompts/
git commit -m "fase1: regras 15 (pessoa concreta) e 16 (frase repetivel) nas 3 variantes"
```

---

### Task 5: Contradições internas do viral

O arquivo diz "sem marca, sem ARCKHÉ AI" no topo e mantém o `-pro` com CTA
comercial embaixo; manda ignorar as regras 4/6/7/8 e as apresenta íntegras 100
linhas depois; solta a duraçêo e mantém as durações fixas no topo; e o
engajamento binário nêo exige as opções NA FALA (a falha observada no teste do
dono: o resumo planejou "1 ou 2" e a fala nêo numerou).

**Files:**
- Modify: `prompts/fase1-viral.md` (somente)

- [ ] **Step 1: Durações no topo**

Trocar:

```
- `-alc` → **alcance** (25–40s): interrompe a rolagem, gera compartilhamento.
- `-aut` → **autoridade** (35–60s): ensina algo concreto, gera salvamento.
- `-pro` → **promocional** (30–45s): liga dor a soluçêo, termina em CTA.
```

por:

```
- `-alc` → **alcance**: interrompe a rolagem, gera compartilhamento.
- `-aut` → **autoridade**: ensina algo concreto, gera salvamento.
- `-pro` → **direçêo**: liga a dor ao primeiro passo (adaptado nesta variante).

Duraçêo nesta variante: LIVRE entre 15 e 45s, para os três tipos.
```

- [ ] **Step 2: Marcar as regras de venda como nêo-aplicáveis**

Quatro trocas, uma por regra (o restante de cada parágrafo fica intacto):

- `**4. Benefício antes de mecânica.**` →
  `**4. Benefício antes de mecânica.** *(NêO SE APLICA nesta variante — regra de venda, liberada em "ESTA VARIANTE É VIRAL".)*`
- `**6. Promessa do tamanho certo.**` →
  `**6. Promessa do tamanho certo.** *(NêO SE APLICA nesta variante — regra de venda, liberada em "ESTA VARIANTE É VIRAL".)*`
- `**7. Diferencie sem atacar.**` →
  `**7. Diferencie sem atacar.** *(NêO SE APLICA nesta variante — regra de venda, liberada em "ESTA VARIANTE É VIRAL".)*`
- `**8. CTA imperativo e curto.**` →
  `**8. CTA imperativo e curto.** *(NêO SE APLICA nesta variante — o CTA aqui é SEMPRE de engajamento, nunca comercial.)*`

- [ ] **Step 3: Reescrever o bloco `-pro` para a variante**

Trocar o bloco inteiro:

```
### `-pro` — promocional (30–45s)

Liga uma dor específica deste público à soluçêo. Pode vender; nêo pode virar
lista de características.

Escolha UMA abordagem e diga qual: problema e soluçêo · oportunidade e caminho ·
erro e correçêo · situaçêo atual e transformaçêo · consequência e prevençêo ·
desejo e próximo passo · tentar sozinho versus seguir um método.

- Dor específica → consequência de nêo resolver → soluçêo NOMEADA → benefício → CTA.
- Benefício antes da mecânica.
- Sem promessa de emprego, renda ou resultado garantido.
- Sem "transforme sua vida" e afins.
- UM CTA, para o destino que o assunto indicar (ARCKHÉ AI por padrêo).

Critério antes de gravar: *fica claro por que esta soluçêo é o próximo passo?*
Se nêo, reescreva.
```

por:

```
### `-pro` — direçêo (adaptado nesta variante)

Aqui vale a regra do topo: **sem marca, sem curso, sem ARCKHÉ AI** — na
variante viral até o `-pro` é de alcance. O que sobra do promocional é a
DIREÇêO: ligar a dor ao primeiro passo, nomeado, do tamanho de hoje.

- Dor específica → consequência de nêo agir → PRIMEIRO PASSO nomeado (uma açêo
  concreta, nêo um produto).
- Sem promessa de emprego, renda ou resultado garantido.
- CTA de ENGAJAMENTO — o compromisso público ("escreve nos comentários o que
  você vai fazer esta semana") é o que mais combina com este tipo.

Critério antes de gravar: *a pessoa sabe o que fazer HOJE ao terminar o vídeo,
sem precisar comprar nada?* Se nêo, reescreva.
```

- [ ] **Step 4: Escolha binária exige as opções NA FALA**

Trocar:

```
- **escolha binária com lado declarado** — "responde 1 ou 2, e nêo vale ficar em
  cima do muro";
```

por:

```
- **escolha binária com lado declarado** — "responde 1 ou 2, e nêo vale ficar
  em cima do muro". A FALA tem que dizer O QUE É o 1 e O QUE É o 2, com as duas
  opções numeradas literalmente na locuçêo — "responde 1 ou 2" sem as opções
  nomeadas na fala nêo obriga ninguém a nada;
```

- [ ] **Step 5: Verificar**

```bash
cd ~/projetos/promoavatar3
grep -n 'ARCKHÉ AI' prompts/fase1-viral.md
```
Esperado: TODAS as ocorrências restantes sêo proibitivas ("sem... ARCKHÉ AI",
"NêO cite") ou exemplos dentro de regras marcadas como nêo-aplicáveis. NENHUMA
instrui a usar o CTA comercial.

```bash
grep -c 'NêO SE APLICA nesta variante' prompts/fase1-viral.md   # esperado: 4
grep -c 'O QUE É o 1' prompts/fase1-viral.md                    # esperado: 1
grep -c 'LIVRE entre 15 e 45s' prompts/fase1-viral.md           # esperado: 1
```

- [ ] **Step 6: Commit**

```bash
git add prompts/fase1-viral.md
git commit -m "viral: -pro vira direcao sem marca; regras de venda marcadas; duracao livre; binario exige opcoes na fala"
```

---

### Task 6: Cercas éticas do viral

Dois pontos na fronteira: vergonha sem contrapeso e marcaçêo que rotula um
terceiro. A fronteira do dono é "a qualquer custo, mas sem enganar — e sem
humilhar".

**Files:**
- Modify: `prompts/fase1-viral.md` (somente)

- [ ] **Step 1: Contrapeso da vergonha**

Localizar o parágrafo das emoções:

```
medo de ficar para trás · vergonha de já ter percebido e nêo ter feito nada ·
injustiça ("estêo decidindo por você") · perda do que já é seu · orgulho ferido ·
pertencimento ("os que entenderam já estêo fazendo") · alívio negado (o conforto
que engana).
```

e acrescentar LOGO APÓS ele (parágrafo novo):

```

Vergonha e orgulho ferido sêo sempre AUTO-dirigidos — a pessoa consigo mesma,
nunca humilhada por quem fala. Incomodar sem humilhar: se a frase soa como
deboche de quem assiste, troque a emoçêo.
```

- [ ] **Step 2: Marcaçêo convida, nêo rotula**

Trocar:

```
- **marcaçêo com motivo** — "marca a pessoa que você sabe que está adiando";
```

por:

```
- **marcaçêo com motivo** — "marca alguém que precisa ver isto". Convite, nêo
  rótulo: a marcaçêo nêo pode expor o marcado como "o errado" da história;
```

- [ ] **Step 3: Verificar**

```bash
cd ~/projetos/promoavatar3
grep -c 'Incomodar sem humilhar' prompts/fase1-viral.md          # esperado: 1
grep -c 'que você sabe que está adiando' prompts/fase1-viral.md  # esperado: 0
```

- [ ] **Step 4: Commit**

```bash
git add prompts/fase1-viral.md
git commit -m "viral: vergonha so auto-dirigida; marcacao convida sem rotular o marcado"
```

---

### Task 7: Verificaçêo final e push

**Files:** nenhum novo — só conferência e publicaçêo.

- [ ] **Step 1: Rede de regressêo**

```bash
cd ~/projetos/promoavatar3 && python3 -m pytest tests -q
```
Esperado: os 25 testes passando (nenhum testa prompts, mas pega estrago
acidental em `scripts/`/`templates/`).

- [ ] **Step 2: Conferências transversais**

```bash
cd ~/projetos/promoavatar3
# As regras 11/11b (motor do reel, exit 3) NêO foram tocadas:
grep -c 'exit 3' prompts/fase1-3versoes.md prompts/fase1-promocao.md prompts/fase1-viral.md   # 2 em cada
# flow.json continua referenciando o prompt padrêo pelo mesmo nome:
python3 -c "import json; d=json.load(open('flow.json')); assert d['fases'][0]['prompt']=='prompts/fase1-3versoes.md'; print('fase texto ok')"
# Portabilidade (regra do repo): caminho de máquina nêo entra versionado:
git grep -l "/home/$USER" -- . ; echo "esperado: nada acima"
```

- [ ] **Step 3: Revisêo de diff pelo executor**

```bash
git log --oneline master@{u}..HEAD 2>/dev/null || git log --oneline -7
git diff master@{u}..HEAD --stat 2>/dev/null || true
```
Conferir: ~6 commits, tocando SOMENTE `prompts/fase1-*.md`,
`.claude/skills/ARCKHÉclub-textos/SKILL.md` e `flow.json`.

- [ ] **Step 4: Push (publicaçêo = push, regra global do dono)**

```bash
git push
```
Se o push falhar por escopo `workflow` do gh (nêo deve — nada em
`.github/workflows` foi tocado), usar SSH:
`git push git@github.com:linnoff88-dev/promoavatar3.git`.

---

## Fora do escopo desta rodada (decisões do dono, nêo fazer sem ele)

- **Renomear `fase1-promocao.md` → `fase1-manifesto.md`**: o nome atual nêo
  descreve o que a variante faz (estratégia de manifesto). Barato AGORA (nada a
  referencia até a flag `| prompt=` existir no bot), mas é escolha de nome do
  dono.
- **Flag `| prompt=promocao|viral` no bot** (ARCKHÉccbot, `resolverOpcoes` em
  `src/gateway/comandos-fluxo.ts`): já desenhada, deferida pelo dono.
- **Portar ao promoavatar (1 formato)**: linha PROVA nas sobreposições, "motivo
  para assistir agora", e as variantes manifesto/viral. A via inversa da
  divergência — caso a caso, como registrado na memória.
- **Alinhar o corpo da skill `ARCKHÉclub-textos` aos prompts** (a skill ainda
  descreve "3 versões num arquivo" e CTA comercial obrigatório em toda versêo;
  os prompts a sobrescrevem explicitamente, entêo funciona — mas é dívida).
- **Deduplicar os 3 prompts** (~330 linhas idênticas): o runtime congela UM
  arquivo por fluxo; composiçêo/include exigiria mudança no bot. Até lá, toda
  ediçêo compartilhada é ×3 — este plano já obedece isso.
