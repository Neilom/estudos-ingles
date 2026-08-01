# Glossário — Present perfect simple

Termo em inglês · termo gramatical em português · definição · exemplo de programação.

---

**Present perfect simple** · *presente perfeito simples*
Tempo verbal formado por `have`/`has` + particípio passado, usado para ligar um evento
passado ao momento presente.
`I've pushed the fix to the feature branch.`

**Past participle** · *particípio passado*
A terceira forma do verbo (`worked`, `written`, `broken`, `deployed`). É a única forma
que aparece depois de `have`/`has`; não muda com a pessoa.
`The migration has run successfully.` (não `has ran`)

**Auxiliary verb (have/has)** · *verbo auxiliar*
`have` ou `has` carrega a pessoa e o número; é ele que se contrai, se nega e inverte na pergunta.
`Has the deploy finished?` / `It hasn't finished.`

**Contraction** · *contração*
Forma reduzida do auxiliar: `’ve`, `’s` (afirmativas) e `haven’t`, `hasn’t` (negativas).
Normal em Slack, comentário de PR e fala; em documento muito formal prefira a forma cheia.
`I’ve rebased on main.` → formal: `I have rebased on main.`

**Present relevance / present result** · *relevância no presente / resultado presente*
Justificativa central do tempo: o passado interessa porque o efeito ainda está aí agora.
`The build has failed.` (está vermelho agora)

**Recent completed event** · *evento recente concluído*
Ação terminada num passado muito próximo, sem hora especificada; normalmente com `just`
ou `recently`.
`I've just merged your PR.`

**Experience (indefinite past)** · *experiência (passado indefinido)*
Fato da sua vida profissional sem data. É o uso típico de entrevista técnica.
`I've worked with Kafka.` / `I've never run Kubernetes in production.`

**Unfinished time** · *tempo não terminado*
Período que começou no passado e ainda está aberto (`today`, `this sprint`, `this year`),
ou situação que continua (`for`/`since`).
`We've closed twelve tickets this sprint.`

**for** · *preposição de duração ("por/há", período)*
Introduz um **período** de tempo: `for three years`, `for two sprints`, `for ten minutes`.
`I've maintained this service for two years.`

**since** · *preposição/conjunção de ponto de partida ("desde")*
Introduz um **ponto** no tempo (data, hora, evento) ou uma oração.
`I've owned this repo since 2023.` / `I've been on call since I joined the team.`

**How long …?** · *pergunta de duração*
Pergunta sobre a duração de um estado ou atividade que continua; a resposta vem com
`for` ou `since`.
`How long have you worked on this codebase?` — `Since March. So for five months.`

**already** · *advérbio "já"*
Marca que algo está feito, às vezes antes do esperado. Posição normal: entre o auxiliar
e o particípio. Raro em negativa.
`I've already updated the changelog.`

**yet** · *advérbio "ainda (não) / já"*
Algo esperado que **não** aconteceu. Usado principalmente em negativa e pergunta,
no fim da frase.
`The reviewer hasn't approved it yet.` / `Has the pipeline passed yet?`

**still** · *advérbio "ainda"*
Com negativa, indica que a situação **deveria** ter mudado e não mudou. Vem depois do
sujeito, antes do auxiliar.
`The flaky test still hasn't been fixed.`

**just** · *advérbio "acabar de"*
"Há muito pouco tempo". Entra entre o auxiliar e o particípio.
`I've just reverted the commit.`

**recently** · *advérbio "recentemente"*
Passado próximo, um pouco mais largo que `just`.
`We've recently moved the workers to a separate queue.`

**ever** · *advérbio "alguma vez"*
"Em algum momento". Aparece sobretudo em pergunta e depois de superlativo.
`Have you ever profiled this endpoint?` / `That's the worst outage we've ever had.`

**never** · *advérbio "nunca"*
Negativa da experiência. Não se combina com `not`. Fica entre `have` e o particípio.
`I've never debugged a memory leak in Go.`

**before** · *advérbio "antes / já"*
Fecha a ideia de experiência anterior indefinida.
`We haven't hit this rate limit before.`

**so far / up to now / until now** · *"até agora"*
Expressões de tempo até o presente, compatíveis com o tempo.
`We've fixed three of the five reported bugs so far.`

**have been to x have gone to** · *"ter ido (e voltado)" x "ter ido (e estar lá)"*
`have been to` = foi e voltou; `have gone to` = foi e ainda não voltou.
`I've been to their office for the integration workshop.` / `She's gone to the datacenter.`

**Finished time marker** · *marcador de tempo terminado*
Expressão que fecha a janela temporal (`yesterday`, `last sprint`, `in 2023`, `two weeks ago`)
e por isso **bloqueia** o present perfect, exigindo past simple.
`I deployed it last sprint.` (não `I've deployed it last sprint.`)

**Negative question** · *pergunta negativa*
`Haven’t/Hasn’t` + sujeito + particípio. Em code review costuma soar cobrança — cuidado com o tom.
`Haven't you rebased yet?`

**BrE / AmE** · *inglês britânico / inglês americano*
Em inglês americano o present perfect é menos comum: o past simple aparece com
`already`, `yet` e `just`. Em texto escrito de trabalho, o present perfect é a escolha segura.
`Did you deploy it yet?` (AmE falado) x `Have you deployed it yet?` (BrE / escrita neutra)
