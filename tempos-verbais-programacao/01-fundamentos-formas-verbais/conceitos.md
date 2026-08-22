# Glossário — Fundamentos: formas verbais e aspecto

Ordem: dos blocos de construção (formas) para as combinações (auxiliares, aspecto) e depois para as classes de verbo.

---

## Formas do verbo

**verb form** — *forma verbal*
Cada uma das cinco maneiras de escrever um mesmo verbo. Não é tempo verbal: é a matéria-prima com que os tempos são montados.
`deploy / deploys / deploying / deployed / deployed`

**base form** (também **infinitive**) — *forma base / infinitivo*
A forma que aparece no dicionário, sem terminação. Usada no infinitivo (com ou sem `to`), no present simple exceto 3ª pessoa, no imperativo e depois de auxiliar `do` e de modais.
`We need to **refactor** the parser.` / `Does the worker **retry**?`

**bare infinitive** — *infinitivo sem `to`*
Base form usada sem `to`, tipicamente depois de modal ou de auxiliar `do`.
`The retry policy will **back off** exponentially.`

**`-s` form** (third person singular present simple) — *3ª pessoa do singular do presente*
Base form + `-s`/`-es`, usada só com `he`, `she`, `it` e sujeitos equivalentes no present simple.
`The scheduler **runs** every hour.`

**`-ing` form** (também **present participle**) — *particípio presente / gerúndio*
Base form + `-ing`. Depois de `be` forma o aspecto continuous; sozinha funciona como nome de atividade.
`CI **is building** the image.` / `**Caching** the response cut p99 in half.`

**past form** (também **past simple form**) — *pretérito / passado simples*
Forma que expressa passado por conta própria, sem auxiliar. Regular: base + `-ed`. Irregular: imprevisível.
`The query **took** four seconds.`

**past participle** (também **`-ed form`**) — *particípio passado*
Terceira forma. Só aparece colada a um auxiliar: com `have` faz aspecto perfect, com `be` faz voz passiva. Nunca sozinha como verbo da frase.
`I **have merged** the branch.` / `The branch **was merged** by Ana.`

**regular verb** — *verbo regular*
Verbo cujo past form e past participle são iguais e feitos com `-ed`. Cobre quase todo o vocabulário técnico moderno.
`refactor / refactored / refactored`

**irregular verb** — *verbo irregular*
Verbo com past form e/ou past participle imprevisíveis. Segue as regras normais no present simple.
`write / wrote / written`

**finite verb / non-finite verb** — *verbo finito / não finito*
Finito é o verbo que carrega tempo e concorda com o sujeito (`runs`, `ran`); não finito é infinitivo, `-ing` form e past participle isolados, que não carregam tempo.
`The job **runs** hourly` (finito) vs. `**running** the job manually` (não finito).

---

## Auxiliares

**auxiliary verb** — *verbo auxiliar*
Um dos três verbos (`be`, `do`, `have`) que vêm antes do verbo principal para construir aspecto, voz, pergunta, negativa ou ênfase. Não têm significado próprio nessa função.
`The migration **has** finished.`

**main verb** — *verbo principal*
O verbo que carrega o significado da frase. `be`, `do` e `have` podem ser principais também.
`What **does** the service **do**?` — o primeiro `do` é auxiliar, o segundo é principal.

**auxiliary `be`** — *auxiliar `be`*
Constrói duas coisas: continuous (`be` + `-ing`) e voz passiva (`be` + past participle).
`It **is deploying**` (continuous) vs. `It **is deployed**` (passiva).

**auxiliary `do`** — *auxiliar `do`*
Constrói interrogativas, negativas e ênfase. Exige base form depois. Obrigatório também quando `do`/`have` são verbos principais.
`It **doesn't fail** locally, but it **does fail** on CI.`

**auxiliary `have`** — *auxiliar `have`*
Constrói o aspecto perfect: `have`/`has`/`had` + past participle.
`We **had already rolled back** when the alert fired.`

**modal verb** — *verbo modal*
`can, could, may, might, must, shall, should, will, would`. Expressam grau de certeza ou necessidade e são seguidos de base form. Também são o mecanismo do futuro (`will`).
`This **might break** the mobile client.`

**contracted form / short form** — *forma contraída*
Redução do auxiliar, dominante na fala e normal em Slack e descrição de PR: `I've`, `it's`, `we're`, `hasn't`, `didn't`.
`I**'ve** pushed a fix; it **hasn't** landed in prod yet.`

---

## Tempo e aspecto

**tense** — *tempo verbal*
A forma do verbo que situa o evento no eixo presente/passado. Inglês tem apenas duas flexões de tempo: present e past. Não existe flexão de futuro.
`it deploys` (present) vs. `it deployed` (past).

**aspect** — *aspecto*
Como o evento é enquadrado, independentemente de quando ocorre: fechado (simple), em progresso (continuous), com resultado ligado a um ponto de referência (perfect), ou duração até um ponto (perfect continuous).
`it ran` / `it was running` / `it had run` / `it had been running`.

**simple aspect** — *aspecto simples*
Apenas o verbo, sem auxiliar de aspecto. Apresenta o evento como fato, rotina ou bloco fechado.
`The cron job **runs** at 02:00 UTC.`

**continuous aspect** (também **progressive**) — *aspecto contínuo / progressivo*
`be` + `-ing` form. Evento em progresso, estado temporário, mudança gradual ou arranjo futuro já combinado.
`Latency **is climbing** on the checkout endpoint.`

**perfect aspect** — *aspecto perfeito*
`have` + past participle. Liga um evento anterior a um ponto de referência, sem datar o evento.
`I **have opened** a follow-up ticket.`

**perfect continuous aspect** — *aspecto perfeito contínuo*
`have` + `been` + `-ing` form, nessa ordem exata. Duração de uma atividade até o ponto de referência.
`The pod **has been restarting** for twenty minutes.`

**passive voice** — *voz passiva*
`be` + past participle. O sujeito recebe a ação. Muito usada em changelog, documentação e post-mortem, porque desloca o foco do "quem" para o "o quê".
`The hotfix **was merged** without review.`

**active voice** — *voz ativa*
O sujeito pratica a ação. Preferida em code review, onde é importante dizer quem faz o quê.
`The release workflow **pushes** the image to ECR.`

---

## Classes semânticas de verbo

**action verb** (também **dynamic verb**) — *verbo de ação / dinâmico*
Descreve algo que acontece e tem duração ou etapas. Aceita simple e continuous.
`I **cleaned up** the dead code.` / `I**'m cleaning up** the dead code.`

**event verb** — *verbo de evento*
Descreve uma ocorrência pontual. Também aceita simple e continuous.
`Three pods **crashed**.` / `It**'s raining** 500s in checkout.`

**state verb** / **stative verb** — *verbo de estado*
Descreve um estado, não uma ação. Normalmente só na forma simple; recusa continuous.
`I **know** the root cause.` — não `*I am knowing the root cause.`

**verbs with state and action meanings** — *verbos com sentido de estado e de ação*
Verbos que mudam de significado conforme o aspecto: no sentido de estado ficam no simple, no sentido de ação aceitam continuous.
`Do you **see** what I mean?` (entender, estado) vs. `Jane **is seeing** her boss today.` (encontrar-se, ação).

**linking verb** (também **copular verb**) — *verbo de ligação*
`appear, be, become, feel, get, look, remain, seem, smell, sound, taste`. Não tomam objeto: são seguidos de algo que descreve o sujeito. Boa parte deles é stative.
`This API **feels** inconsistent.` / `The build **became** flaky after the upgrade.`

**subject–verb agreement** — *concordância verbo-sujeito*
A obrigação de o verbo concordar em pessoa e número com o sujeito. Em inglês, na prática, o único ponto de atrito é o `-s` da 3ª pessoa do singular no present simple.
`The **worker retries** three times.` — não `*The worker retry three times.`
