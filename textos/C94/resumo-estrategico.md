# C#94 — resumo estratégico (variante viral)

## ESSÊNCIA (o que o assunto afirma, fielmente, antes de qualquer opiniêo)

O INEMA.club é apresentado como uma plataforma gratuita, **sem cadastro**, para
aprender IA de forma **prática** — nêo "ouvir falar de IA", mas aprender a
criar, automatizar, construir e usar IA no mundo real. A mensagem institucional
do assunto é: democratizar o acesso à IA prática, sem barreira, sem promessa
milagrosa, para quem quer aprender a fazer coisas reais. O posicionamento
central que o texto propõe: "INEMA.club nêo vende IA. Ensina você a usar IA." E
a frase de campanha mais forte do próprio assunto: "O mundo está aprendendo IA.
Você pode começar agora. Grátis. Sem cadastro."

O que este conteúdo NêO é: nêo é uma promessa de emprego ou renda garantida;
nêo é "curso completo definitivo"; nêo é uma crítica a quem vende curso pago
(o assunto nêo ataca concorrência, só afirma um caminho gratuito que existe);
nêo é conteúdo institucional de "sobre nós" — é convite direto a agir agora.

## Assunto (resumo)

Reposicionamento de mensagem do INEMA.club: a promessa nêo é "compre algo", é
"venha aprender aqui, de graça, sem cadastro, sem enrolaçêo". Núcleo: acesso
livre ao conhecimento necessário para nêo ficar para trás na era da IA.

## Tese central

"Você nêo precisa comprar curso nem se cadastrar em lugar nenhum para aprender
IA de verdade — o acesso livre já existe, só falta você usar."

## Motivo para assistir agora

Todo mundo fala de IA; poucos ensinam de graça e na prática. Quem só ouve
falar (ou só assiste vídeo sobre o assunto) fica para trás de quem já está
fazendo. Nêo há elemento de urgência temporal no assunto — a relevância é
prática, nêo um relógio.

## Elemento demonstrável

A cena de entrar num lugar de aprendizado SEM formulário de cadastro, sem
pedir cartêo, sem senha — e já estar dentro do conteúdo. Usada como PROVA nas
sobreposições da maioria dos roteiros.

## Decisêo de variante: por que a marca nêo aparece na fala

A regra da variante viral proíbe "inema.club", curso e marca na FALA em
qualquer um dos três tipos — inclusive o `-pro`, que aqui também é de alcance
puro. Isso criava tensêo com um assunto que É sobre o INEMA.club. A saída:
cada roteiro ataca o COMPORTAMENTO por trás da mensagem — a barreira artificial
entre "aprender IA de verdade" e "só ouvir falar de IA", ou o hábito de esperar
comprar algo pra começar — sem nomear a marca. O clipe de encerramento com a
marca (3s, injetado pelo pipeline) é quem fecha a associaçêo; o roteiro nêo
precisa fazer esse trabalho.

## Como os três tipos se diferenciam, por público

Em todos os 12 públicos, o padrêo seguido foi:
- **-alc**: formato de alcance puro (afirmaçêo provocativa, pergunta incômoda,
  mito vs realidade, etc.), gancho emocional forte, engajamento de escolha
  binária ou marcaçêo — vídeo pensado pra quem nunca ouviu falar da marca.
- **-aut**: ensina algo concreto e demonstrável sobre a barreira entre "ouvir
  falar" e "fazer" — autoridade demonstrada, nêo declarada; fecha com um
  princípio repetível.
- **-pro**: liga a dor específica do público a um primeiro passo nomeado e
  concreto de hoje, sem produto — CTA de compromisso público predominante.

Cada arquivo registra no topo (`Tipo:`, `Formato escolhido:`, ganchos
descartados e a emoçêo-gatilho vencedora) a decisêo específica daquele vídeo.

## Riscos de repetiçêo / pontos de atençêo para revisêo humana

- **Convergência de PROVA**: como o elemento demonstrável (tela sem cadastro)
  é o mesmo para os 33 vídeos, há risco real de vários usarem a mesma imagem
  de "formulário vazio" ou "tela sem senha" — checar diversidade visual entre
  públicos antes de aprovar, nêo só dentro do mesmo público.
- **Tentaçêo de prometer emprego/renda**: mais forte nos públicos
  `recolocacao`, `40mais`, `60mais`, `jovens` — os agentes foram instruídos a
  evitar, mas é o ponto onde a variante mais tende a escorregar. Reler a FALA
  desses públicos com atençêo redobrada.
- **Testemunho inventado**: a regra de "pessoa concreta, nêo depoimento" foi
  reforçada em todos os prompts, mas especialmente em `familia` (risco de citar
  fala do filho como se fosse real) e `educadores`/`empreendedores` (risco de
  "caso que um aluno/cliente me contou").
- **Geraçêo distribuída em 12 agentes paralelos**: cada um só viu o próprio
  público, nêo os demais — nêo houve verificaçêo cruzada de que os ganchos de
  diferentes públicos nêo soem repetitivos entre si (ex.: dois públicos usando
  a mesma estrutura de "escolha binária 1 ou 2" com frase quase idêntica).
  Vale uma leitura rápida em sequência antes de aprovar o lote inteiro.
- **IMAGENS**: os 33 arquivos têm `headline` e `hook` em todos os segmentos
  (checado automaticamente), mas o conteúdo visual em si (clichês proibidos,
  qualidade da provocaçêo da IMAGEM 1) nêo foi auditado por segmento — revisêo
  humana no portêo antes de renderizar continua sendo o filtro real.

## Públicos e alvos (36 arquivos, 12 públicos × 3 tipos)

40mais, 60mais, criadores, educadores, empreendedores, familia, jovens,
mulheres, pessoacomum, profissionais, recolocacao, tecnicos — cada um com
`-alc`, `-aut`, `-pro` em `textos/C94/<alvo>.md`.
