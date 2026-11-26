ï»¿# promoavatar3

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

TrêÂªs vêÂ­deos por pêÂºblico, em vez de um. O bot escreve os textos e PARA;
`/aprovar C#N` libera avatar, download e reel.

**Este projeto êÂ© AUTêâNOMO** (desde 2026-08-06). Ele jêÂ¡ foi descrito como "igual
ao promoavatar": nêÂ£o êÂ© mais. O motor do reel (`scripts/`), os layouts
(`templates/`) e a skill de ediêÂ§êÂ£o vivem AQUI. Mexer nos alvos, prompts ou
templates de lêÂ¡ **nêÂ£o afeta nada aqui**.

O `promoavatar` esteve congelado de 2026-08-06 a 2026-08-09 e **voltou a evoluir**.
Isso nêÂ£o junta os dois: continuam sistemas separados, cada um com seu motor e seus
alvos. A diferenêÂ§a de propêÂ³sito êÂ© a de sempre ê¢â¬â lêÂ¡ êÂ© **um** vêÂ­deo por pêÂºblico, aqui
sêÂ£o **trêÂªs** (alcance, autoridade, promocional).

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

ReferêÂªncia: `C#7`. O `promoavatar` êÂ© `A#`, o `promoclub` êÂ© `P#` ê¢â¬â o bot recusa
referêÂªncia com prefixo trocado.

Uso, opêÂ§êÂµes e a tabela dos trêÂªs tipos: `HELP.md` (ou `/promoavatar3 help` no
chat). As decisêÂµes de engenharia e o porquêÂª de cada uma: `CLAUDE.md`.

## O que êÂ© deste repo, e o que êÂ© do bot

A divisêÂ£o vale para os dois lados e evita a documentaêÂ§êÂ£o em dobro que envelhece
desencontrada:

| aqui (domêÂ­nio) | no [`ARCKHÉccbot`](https://github.com/linnoff88-dev/ARCKHÉccbot) (motor) |
|---|---|
| **quem** êÂ© o pêÂºblico (`alvos` no `flow.json`), o gatilho e o fecho de cada um | como uma fila funciona, lease, retomada, portêÂ£o |
| para **qual canal** vai (`lives2`, `lives22`ê¢â¬Â¦) ê¢â¬â pelo NOME, nunca o caminho | onde esse nome mora no disco |
| o **prompt** da fase de texto (`prompts/`) | como um prompt de fase êÂ© executado |
| o **template** de reel (`templates/`) e o motor (`scripts/`) | como a fase `reel.montar` dispara o motor |
| o `TEMPLATE-AVATAR` e o motor de voz (`engine`, `voice_id`) | as rotas `\| api`, `\| creditos`, `\| estudio` e de que bolso cada uma sai ê¢â â [`docs/rotas-de-avatar.md`](https://github.com/linnoff88-dev/ARCKHÉccbot/blob/master/docs/rotas-de-avatar.md) |
| o CTA (`cta/cta-9x16.mp4`) | instalaêÂ§êÂ£o, `.env`, systemd, comandos do chat |

Regra curta: **se muda com o pêÂºblico, êÂ© daqui; se muda com a mêÂ¡quina, êÂ© de lêÂ¡.**

## Onde mudar o quêÂª

| quero mudar | arquivo |
|---|---|
| pêÂºblico, gatilho, fecho, canal | `flow.json` ê¢â â `alvos` |
| **acrescentar** um pêÂºblico novo | `docs/adicionar-publico.md` (5 arquivos, sem restart) |
| como o texto êÂ© escrito (as 3 versêÂµes, as `## IMAGENS`) | `prompts/fase1-3versoes.md` |
| avatar, voz, motor, template do estêÂºdio | `flow.json` ê¢â â `avatar_id`, `voice_id`, `engine`, `template` |
| o layout do reel | `templates/` (e `template` na raiz do `flow.json`) |
| o motor do reel | `scripts/montar-reel.py` e vizinhos |
| a ajuda que o chat responde | `HELP.md` |
| o vêÂ­deo de CTA | `cta/cta-9x16.mp4` (versionado desde 2026-08-08) |

**Nada aqui tem caminho de mêÂ¡quina.** O que dependia (`localhost:8000` do
ARCKHÉimg, a chave do Groq) virou variêÂ¡vel de ambiente com o mesmo default de
antes ê¢â¬â `ARCKHÉIMG_HOST`, `ARCKHÉIMG_MODEL`, `GROQ_ENV_PATH`, documentadas no
`.env.example` do bot. O teste que pega regressêÂ£o êÂ©
`git grep /home/ -- .` dar zero em arquivo versionado.

## As imagens: aqui GPU, fora API

`scripts/gen-imagem.py` fala com mais de um provedor. **O default nêÂ£o mudou** ê¢â¬â
quem roda em casa continua na GPU local, sem configurar nada:

| `IMG_PROVEDOR` | quem gera | custo | seed |
|---|---|---|---|
| `ARCKHÉimg` *(default)* | a GPU local, `flux2-klein` | zero | **respeitado** |
| `agnes` | API da Agnes AI, `agnes-image-2.1-flash` | **US$ 0**, ~10 s/imagem | **nêÂ£o existe** |
| `kie`, `fal` | ê¢â¬â | ê¢â¬â | **nêÂ£o implementados**: o script recusa em vez de fingir |

Na VPS: `IMG_PROVEDOR=agnes` e a chave em `IMG_ENV_PATH` (arquivo com
`AGNES_API_KEY=`, `chmod 600`) ê¢â¬â ou `AGNES_API_KEY` direto no ambiente.

**Duas coisas mudam ao sair da GPU, e nenhuma tem conserto aqui:**

1. **O determinismo cai.** A Agnes nêÂ£o aceita seed, entêÂ£o a mesma `--seed-key`
   gera imagem diferente a cada render. SêÂ³ o ARCKHÉimg cumpre "mesmo reel, mesma
   imagem" ê¢â¬â inclusive por têÂºnel (`ssh -R 8000:localhost:8000 <vps>`), que êÂ© a
   opêÂ§êÂ£o a considerar se a reprodutibilidade importar mais que a independêÂªncia.
2. **O tamanho pedido vira sugestêÂ£o.** Medido: pedimos 1088x736 e voltou
   1248x832. O adaptador **normaliza** cortando pelo centro (nunca esticando,
   que deformaria rosto) ê¢â¬â sem isso o `preparar.py` regeraria a imagem toda vez,
   porque ele compara dimensêÂ£o para decidir reaproveitar.

Detalhe por provedor, com o que foi medido em cada um:
[`ARCKHÉimg/docs/prompt-por-provedor.md`](https://github.com/linnoff88-dev/ARCKHÉimg/blob/main/docs/prompt-por-provedor.md).

## Os trêÂªs tipos, e por que nêÂ£o sêÂ£o trêÂªs variaêÂ§êÂµes

| sufixo | tipo | duraêÂ§êÂ£o | o que o pêÂºblico faz depois |
|---|---|---|---|
| `-alc` | alcance | 25ê¢â¬â40s | compartilha, comenta |
| `-aut` | autoridade | 35ê¢â¬â60s | salva, segue |
| `-pro` | promocional | 30ê¢â¬â45s | clica |

NêÂ£o êÂ© o mesmo roteiro com trêÂªs ganchos. SêÂ£o trêÂªs FUNêâ¡êâ¢ES diferentes, e o que as
separa êÂ© o fecho: o `-alc` nêÂ£o tem CTA comercial nenhum (nem falado, nem no
reel), o `-aut` toca a marca de leve, o `-pro` converte. Um vêÂ­deo que tenta ser
os trêÂªs ao mesmo tempo êÂ© promocional com abertura simpêÂ¡tica ê¢â¬â e êÂ© o de menor
alcance dos trêÂªs.

Ordem de publicaêÂ§êÂ£o recomendada: alcance ê¢â â autoridade ê¢â â promocional.

## O prompt do texto (`prompts/fase1-3versoes.md`)

Nesta ordem: os alvos e o que cada sufixo significa êÂ· CONTEXTO FIXO (Nei e Tiza
como gestores) êÂ· NêÆO MEXA NA MêÂQUINA êÂ· PASSO ZERO (tese central, motivo para
assistir, elemento demonstrêÂ¡vel) êÂ· **assunto que êÂ© debate** êÂ· as 14 regras de
escrita êÂ· o que muda em cada tipo êÂ· o contrato de saêÂ­da.

VariêÂ¡veis que o bot injeta: `{{input}}` (o assunto), `{{publicos}}` (os alvos
REAIS do fluxo, jêÂ¡ filtrados por `| alvos=`), `{{pasta}}` (onde gravar,
absoluto), `{{ref}}`, `{{saida}}`.

### Assunto que êÂ© DEBATE: o prompt crava uma posiêÂ§êÂ£o

Assunto que chega como pergunta em aberto ("isso êÂ© bom ou ruim?", "o que vocêÂª
acha?") tinha um resultado previsêÂ­vel: o agente explicava os dois lados e
fechava em "o importante êÂ© se preparar". Correto e morno ê¢â¬â ninguêÂ©m comenta com
equilibrista.

A causa nêÂ£o era falta de talento: sêÂ£o as regras 9 e 10 (nêÂ£o invente dado, nêÂ£o
invente urgêÂªncia) fazendo o agente recuar atêÂ© o meio-termo, que êÂ© o êÂºnico lugar
onde ele tem certeza de nêÂ£o estar afirmando nada.

Aqui isso custava mais caro que no `promoavatar`: **sem uma posiêÂ§êÂ£o na mesa, os
trêÂªs tipos colapsam num sêÂ³.** Os trêÂªs viram o mesmo resumo equilibrado com trêÂªs
embalagens, e o `-alc` fica impossêÂ­vel ê¢â¬â "opiniêÂ£o contrêÂ¡ria", o formato que mais
engaja em tema polêÂªmico, nêÂ£o existe sem alguêÂ©m tomando um lado.

EntêÂ£o o prompt manda tomar um lado e **escrever no `resumo-estrategico.md` qual
posiêÂ§êÂ£o cravou e por quêÂª**. Com a posiêÂ§êÂ£o definida os trêÂªs se separam de
verdade: o `-alc` defende, o `-aut` explica a mecêÂ¢nica que sustenta, o `-pro`
transforma em consequêÂªncia prêÂ¡tica. Isso nêÂ£o afrouxa as regras 9 e 10: opiniêÂ£o êÂ©
permitida, fato inventado nêÂ£o.

**A posiêÂ§êÂ£o que vocêÂª mandar vence a dele.** Se vocêÂª escreve a sua no assunto, ele
usa a sua; o bloco sêÂ³ existe para quando vocêÂª nêÂ£o escreveu. Escrever a sua
continua sendo o melhor caminho ê¢â¬â junto com um fato concreto (para a linha PROVA
nêÂ£o ficar vazia) e a pergunta que vocêÂª quer nos comentêÂ¡rios.

Como o resumo diz a posiêÂ§êÂ£o escolhida, vocêÂª discorda dela **no portêÂ£o**, antes de
gerar avatar nenhum. Aqui isso vale trêÂªs renders manuais por pêÂºblico, nêÂ£o um.

## Legenda: a do reel êÂ© nossa, a do estêÂºdio êÂ© herdada

Desde 2026-08-13 **o reel legenda por default** (palavra a palavra, êÂ¢mbar na
palavra-chave ê¢â¬â `docs/legenda.md`), com o mesmo motor do promoavatar. A do
estêÂºdio êÂ© outra coisa, e vem de fora:

A fase `baixar` prefere o `video_url_caption` (o MP4 com a legenda **queimada**)
quando a HeyGen o devolve preenchido, e cai no `video_url` limpo quando nêÂ£o vem
(`escolherUrl`, `ARCKHÉccbot/src/fila/tarefas/heygen.ts`). Gravou com legenda no
estêÂºdio, o reel sai com ela; gravou sem, sai sem ê¢â¬â o bot nêÂ£o escolhe.

Duas consequêÂªncias que nenhum cêÂ³digo desfaz: legenda queimada vem enquadrada
para 16:9 e no reel 9:16 pode ser cortada ou colidir com a base; e ela soma com
a legenda do REEL, que desde 2026-08-13 êÂ© **ligada por default** aqui (o motor
passou a legendar, igual ao promoavatar ê¢â¬â ver `docs/legenda.md`). Gravou com
legenda no estêÂºdio e deixou a do reel ligada? Saem **duas**. Escolher uma êÂ©
desligar a outra, e a do estêÂºdio se desliga no `TEMPLATE-AVATAR`, nêÂ£o aqui.
Neste repo isso vale por trêÂªs vêÂ­deos por pêÂºblico, nêÂ£o um.

## O que roda sem modelo

Das quatro fases, **sêÂ³ a de texto usa LLM**. As outras trêÂªs sêÂ£o funêÂ§êÂ£o:

| fase | como roda |
|---|---|
| texto | agente ê¢â¬â escreve os 3 roteiros por pêÂºblico |
| avatar (`\| estudio`) | **script** Playwright no estêÂºdio do HeyGen (~50s/pêÂºblico) |
| baixar | funêÂ§êÂ£o ê¢â¬â acha pelo TêÂTULO e baixa |
| reel | **funêÂ§êÂ£o** ê¢â¬â `scripts/montar-reel.py`, e entrega no canal |

Medido no promoavatar antes do porte: o custo por vêÂ­deo caiu de **US$ 3,09 para
US$ 0,18** quando avatar e reel deixaram de ser agente. O detalhamento estêÂ¡ em
`ARCKHÉccbot/docs/custo-por-fase-a19-a29.md`.

## O motor do reel mora aqui

`scripts/montar-reel.py` encadeia: preparar ê¢â â portêÂ£o 1 (lint + ritmo) ê¢â â render ê¢â â
revisor ê¢â â CTA ê¢â â QC. Nomes fixos (`motion/corpo.mp4`, `final/reel.mp4`,
`qc/mosaico.png`), exit 3 quando um portêÂ£o reprova.

**O portêÂ£o de entrada êÂ© a seêÂ§êÂ£o `## IMAGENS` do texto** (regra 11b do prompt da
fase 1): uma linha por SEGMENTO da fala, com `headline:` e `hook:`. Sem ela o
`preparar.py` sai com exit 3 e o reel nêÂ£o êÂ© montado ê¢â¬â nêÂ£o êÂ© preferêÂªncia de
estilo, êÂ© o que impede o reel de sair com painel vazio ou headline inventada.

Os layouts estêÂ£o em `templates/` e o padrêÂ£o êÂ© o `template` da raiz do
`flow.json`; um alvo pode cravar o seu.

## AtenêÂ§êÂ£o: tudo aqui êÂ© congelado na criaêÂ§êÂ£o

`flow.json` e o prompt sêÂ£o copiados para dentro do fluxo no momento em que ele
nasce. Editar aqui sêÂ³ afeta fluxos NOVOS ê¢â¬â um fluxo em andamento nêÂ£o muda de
regra no meio. Para valer no que jêÂ¡ existe, crie outro.

---

Projeto  - ARCKHÉe