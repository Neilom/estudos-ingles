# Glossário — voz passiva (passive voice)

Formato: **termo em inglês** — *termo gramatical em português* — definição — exemplo de programação.

---

**active voice** — *voz ativa* — Ordem típica da frase, em que o sujeito é o agente (o "doer") da ação.
Cambridge: "The active voice is the typical word order."
→ `The CI pipeline deploys the service on every merge to main.`

**passive voice** — *voz passiva* — Organização da frase em que quem/o que sofre a ação passa a ser o tema;
o agente pode ser omitido ou entrar depois de `by`.
→ `The service is deployed on every merge to main.`

**be + past participle** — *`be` + particípio passado* — Fórmula da passiva: `be` conjugado no tempo desejado
mais o particípio do verbo principal (o Cambridge chama esse particípio de `-ed` form).
→ `The token **is validated** before the request **is forwarded**.`

**past participle / `-ed` form** — *particípio passado* — Terceira forma do verbo, usada depois dos auxiliares
`have` e `be`. Regular: `deploy → deployed`. Irregular: `write → written`, `run → run`, `send → sent`.
→ `The config file was **overwritten** by the last deploy.`

**agent** — *agente* — Quem ou o que executa a ação. Na passiva pode ser omitido.
→ `The signature is verified **by the API gateway**.`

**`by` + agent (by-phrase)** — *frase preposicional com `by`* — Estrutura que reintroduz o agente na passiva,
usada quando o agente é importante. Para instrumento, o Cambridge usa `with`.
→ `The rows were deleted **with a one-off script**, not **by the application**.`

**passive without an agent** — *passiva sem agente* — Passiva em que o agente é omitido porque é desconhecido,
óbvio ou irrelevante; padrão em texto técnico.
→ `The record is persisted to S3 and an event is published to the topic.`

**transitive verb** — *verbo transitivo* — Verbo que leva objeto; é o único tipo que forma passiva.
→ `We cached the response.` → `The response was cached.`

**intransitive verb** — *verbo intransitivo* — Verbo sem objeto; não tem passiva.
→ `The deploy **failed**.` (nunca `was failed`)

**state verb** — *verbo de estado* — Verbo que descreve estado/situação, normalmente sem passiva
(Cambridge: `Not: Lunch was being had.`).
→ `We **had** a retro after the incident.` → melhor: `A retro **was held** after the incident.`

**linking verb** — *verbo de ligação* — `be`, `become`, `seem` etc., cujo complemento se refere ao sujeito;
não formam passiva.
→ `The service **became** unavailable at 14:05.`

**get-passive** — *passiva com `get`* — `get + past participle`, de registro informal (fala e chat), muito usada
para eventos negativos ou indesejados.
→ `The build **got cancelled** again.` (formal: `The build **was cancelled**.`)

**have/get something done** — *construção causativa* — `have/get + objeto + particípio`: alguém faz algo para você;
tem "sabor" passivo porque o agente não é o sujeito.
→ `We **had the cluster resized** by the platform team.`

**passive infinitive** — *infinitivo passivo* — `(to) be + past participle`, usado depois de verbos, modais e
adjetivos.
→ `We want failed jobs **to be retried** automatically.`

**modal passive** — *passiva com modal* — `modal + be + past participle`; expressa obrigação, permissão ou
possibilidade sem citar quem age.
→ `Every request **must be signed**.` / `Responses **can be cached** for 60 seconds.`

**perfect passive** — *passiva no perfeito* — `have/has/had been + past participle`; resultado presente ou
anterioridade no passado.
→ `The migration **has been applied**.` / `The runbook **had not been updated**.`

**continuous (progressive) passive** — *passiva no contínuo* — `be + being + past participle`; ação em curso.
→ `The index **is being rebuilt**.` / `The cache **was being warmed** when the alert fired.`

**perfect continuous passive** — *passiva no perfeito contínuo* — `have/has been being + past participle`;
forma que o Cambridge marca como pouco usada e recomenda evitar, reescrevendo no ativo.
→ Evite `The cluster has been being migrated`; use `We have been migrating the cluster`.

**double-object passive** — *passiva de verbo bitransitivo* — Verbos com dois objetos geram duas passivas,
dependendo do foco.
→ `The team was granted read access.` / `Read access was granted to the team.`

**phrasal verb passive** — *passiva de phrasal verb* — Phrasal verbs mantêm a partícula na passiva.
→ `The release **was rolled back**.` / `The job **was kicked off** by the scheduler.`

**prepositional passive** — *passiva de verbo com preposição* — A preposição fica no fim da frase passiva
(Cambridge: `The holiday hasn’t been paid for yet.`).
→ `This edge case hasn’t been **accounted for**.`

**passive of reporting verbs** — *passiva de verbos de relato* — `believe, think, say, consider, find` na passiva
criam distância e impessoalidade.
→ `The outage **is believed to be caused** by a race condition.`

**impersonal `it` / `there` passive** — *passiva impessoal com `it`/`there`* — Estrutura para omitir totalmente
o agente numa decisão ou estimativa.
→ `**It was decided** to freeze deploys until Monday.`

**blameless (post-mortem)** — *sem culpados* — Convenção de escrita de post-mortem em que se descreve o evento,
não a pessoa; linguisticamente sustentada pela passiva sem agente.
→ `A misconfigured flag **was pushed** to production.` (em vez de nomear quem fez o push)
