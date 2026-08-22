---
topico: "Futuro I — will, be going to e formas do presente com valor futuro"
peso: 10%
pre_requisitos:
  - "02 Present simple"
  - "03 Present continuous"
tempo_estimado: "90 min"
atualizado_em: 2026-08-01
---

# Futuro I — `will`, `be going to` e formas do presente com valor futuro

## Por que isso importa

Boa parte do que você escreve no trabalho é sobre coisas que **ainda não aconteceram**: um compromisso no code review ("eu rebaso hoje"), um plano de sprint ("vamos migrar o cluster no próximo trimestre"), um aviso de deploy ("subimos na quinta"), um horário fixo ("a daily é 9:30"). Em português tudo isso cabe no futuro do presente ou no "vou + verbo". Em inglês, cada um desses quatro casos usa **uma forma diferente**, e escolher a errada muda a mensagem: `I'll deploy on Thursday` soa como "acabei de decidir agora", enquanto `We're deploying on Thursday` soa como "já está agendado, o time já sabe". Em canal público de Slack, essa diferença é a diferença entre parecer improvisado e parecer organizado.

## Conceitos-chave

### 0. O fato central: inglês não tem tempo futuro

> "There is no future tense in English. We use several different ways to talk about the future."
> — Cambridge, *English Grammar Today*, [Future](https://dictionary.cambridge.org/grammar/british-grammar/future)

> "There is no future tense form of verbs in English. We refer to future time in several different ways for different functions, for example, using the present tense or `be going to` or `will`."
> — Cambridge, *English Grammar Today*, [Tenses and time](https://dictionary.cambridge.org/grammar/british-grammar/tenses-and-time)

O verbo inglês tem **duas** formas de tempo (tense) marcadas na própria palavra: presente (`work` / `works`) e passado (`worked`). Não existe uma terceira terminação de futuro, como o `-rei` de "trabalharei". O futuro é expresso por **outros recursos**: verbo modal (`will`), construções com `be` (`be going to`, `be about to`, `be due to`), ou pelas formas do presente com referência futura.

**Consequência prática:** "qual é o tempo futuro do inglês?" é uma pergunta mal formulada. A pergunta certa é "qual **forma** eu uso para esta função?". Este tópico responde exatamente isso.

---

### 1. `will` (+ forma base do verbo)

**Definição:** verbo modal (modal verb) seguido da forma base do verbo, sem `to`: `I will check`, `it will fail`. Contração `'ll`; negativa `won't`.

**Quando usar:**
- **Decisão tomada na hora** (immediate decision), no momento da fala. É o uso mais comum em Slack e code review: você lê o comentário e decide ali. `Good catch — I'll fix it.`
- **Previsão / afirmação de fato futuro** (prediction). `This migration will take about two hours.`
- **Promessa** (promise). `I'll keep you posted.`
- **Oferta / disposição** (offer, willingness), tipicamente com `I`. `I'll take a look after lunch.`
- **Pedido** (request). `Will you review this before EOD?`
- **Objeto que não coopera**, quase sempre no negativo: `The build won't start.` (Cambridge, [Will](https://dictionary.cambridge.org/grammar/british-grammar/will), seção *Inanimate objects*)

**Quando NÃO usar:**
- Quando o plano **já estava decidido antes** de você falar → use `be going to` ou present continuous.
- Quando existe **horário fixo / cronograma** → use present simple (`Standup is at 9:30`, não `Standup will be at 9:30` como forma padrão de anunciar a agenda).
- Depois de `if`, `when`, `before`, `as soon as`, `until`, `whether` na **oração subordinada**: ali vai present simple. `I'll review it when I get back.` — ver tópico 12.
- Junto de outro verbo modal. `will` não combina com `can`/`must`/`may`: use `will be able to`, `will have to`. (Cambridge, [Will](https://dictionary.cambridge.org/grammar/british-grammar/will): "*`Will` cannot be used with another modal verb*")

---

### 2. `be going to` (+ forma base do verbo)

**Definição:** `am / is / are + going to +` forma base. Cambridge registra que é "commonly used in informal styles".

**Quando usar:**
- **Plano ou intenção já decidida** antes do momento da fala (intention). `We're going to migrate the cluster next quarter.` — a decisão saiu da reunião de planejamento, não da minha cabeça agora.
- **Previsão com evidência presente** (prediction based on evidence you can see now). `This query is going to time out.` (estou olhando o `EXPLAIN`) / `Look at the memory graph — the pod is going to get OOM-killed.`

> "We use `be going to` to predict something that we think is certain to happen or which we have evidence for now."
> — Cambridge, [Future: be going to](https://dictionary.cambridge.org/grammar/british-grammar/be-going-to)

**Quando NÃO usar:**
- Para decisão que você acabou de tomar naquele instante → `will`. Responder a um comentário de review com `I'm going to fix it` sugere que você já tinha esse plano antes de ler o comentário; `I'll fix it` é a resposta natural.
- Para **arranjo com data, hora e pessoas confirmadas** → present continuous soa mais natural (`We're deploying on Thursday at 10`).
- Em documento formal (RFC interno, spec, contrato): registro informal demais. Prefira `will` ou `be to` / `be due to`.
- `gonna` **não se escreve** em texto de trabalho — ver "Números e limites".

---

### 3. Present continuous com valor futuro (`we're deploying on Thursday`)

**Definição:** `be + -ing` referindo-se ao futuro. Marca **arranjo já combinado** (arrangement): já decidido e, tipicamente, já acertado com outras pessoas, com hora e lugar.

> "The present continuous can refer to the future. It shows that we have already decided something and usually that we have already made a plan or arrangements."
> — Cambridge, [Future: present continuous to talk about the future](https://dictionary.cambridge.org/grammar/british-grammar/future-present-continuous-to-talk-about-the-future-im-working-tomorrow)

> "We usually use the present continuous when the plan is an arrangement – already confirmed with at least one other person and we know the time and place."
> — British Council, [Future forms](https://learnenglish.britishcouncil.org/grammar/b1-b2-grammar/future-forms-will-be-going-present-continuous)

**Quando usar:** anúncio de deploy, janela de manutenção, reunião marcada, pareamento agendado. `I'm pairing with Ana tomorrow morning.`

**Quando NÃO usar:**
- Para **previsão**. Cambridge marca isso como erro explícito: use `going to` ou `will`.
  - ❌ `The disk is filling up and it's crashing tonight.` → ✅ `...it's going to crash tonight.`
- Para intenção vaga, sem data nem combinado: `We're going to look into it` (não `We're looking into it` se você quer dizer "no futuro"; sem marcador de tempo isso é lido como presente, "estamos investigando agora").

---

### 4. Present simple com valor futuro (`the sprint starts on Monday`)

**Definição:** forma do presente simples referindo-se ao futuro. Marca **fato futuro certo, cronograma, timetable, calendário**.

> "The present simple is used to refer to events in the future which are certain because they are facts, or because there is a clear or fixed schedule or timetable."
> — Cambridge, [Future: present simple to talk about the future](https://dictionary.cambridge.org/grammar/british-grammar/future-present-simple-to-talk-about-the-future-i-work-tomorrow)

**Quando usar:** sprint, release train, freeze, cerimônias, expiração de token, horário de CI agendado, fim de suporte de versão. `The sprint starts on Monday.` / `Standup is at 9:30.` / `Code freeze begins on the 14th.` / `Node 20 support ends in April.`

**Quando NÃO usar:**
- Para o **seu** plano ou intenção pessoal: `I fix it tomorrow` ✗. Plano é `I'm going to fix it` / arranjo é `I'm fixing it tomorrow` / decisão agora é `I'll fix it`.
- Para previsão: `The query times out` descreve comportamento habitual, não previsão. Previsão é `will` / `be going to`.

Observação de Cambridge (página [Present simple](https://dictionary.cambridge.org/grammar/british-grammar/present-simple), *Timetables and plans*): nesses casos de cronograma **também é possível usar `will` sem mudança de significado** — "The lesson will start at 9.30 tomorrow instead of 10.30."

---

### 5. `shall` — uso restrito

**Definição:** verbo modal. Duas realidades muito diferentes:

**(a) Inglês corrente:** `shall` só aparece com `I` e `we`, é mais formal que `will` e está em desuso.

> "`Shall` is only used for future time reference with `I` and `we`, and is more formal than `will`."
> — Cambridge, [Future: will and shall](https://dictionary.cambridge.org/grammar/british-grammar/future-will-and-shall)

> "We use `shall` instead of `will` with `I` and `we` in rather formal contexts to make predictions and to talk about intentions or decisions. It is much less common than `will`."
> — Cambridge, [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall)

> "In modern English the traditional difference between `shall` and `will` has almost disappeared, and `shall` is not used very much at all, especially in North American English."
> — Oxford Learner's Dictionaries, [shall](https://www.oxfordlearnersdictionaries.com/definition/english/shall)

O uso vivo de `shall` é em **pergunta com `I`/`we`**, para oferta/sugestão — e aí **não é referência a tempo futuro**: `Shall I open a follow-up ticket?` / `Shall we split this PR?` Cambridge: "When we use `shall I` and `shall we` in questions it is usually to make suggestions rather than to refer to future time."

**(b) `shall` normativo (spec, RFC, contrato):** em contexto muito formal, `shall` expressa **ordem / obrigação**, não futuro. Isso está confirmado em fonte de gramática:

> "In very formal contexts, we use `shall` to give commands: [public notice] *This door shall be kept closed at all times.*" — Cambridge, [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall)

> "(old-fashioned or formal) used to show that you are determined, or to give an order or instruction: *Candidates shall remain in their seats until all the papers have been collected.*" — Oxford Learner's Dictionaries, [shall](https://www.oxfordlearnersdictionaries.com/definition/english/shall)

Na engenharia esse é o `SHALL` de especificação. [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.txt) define o vocabulário normativo: *"MUST — This word, or the terms 'REQUIRED' or 'SHALL', mean that the definition is an absolute requirement of the specification."* Ou seja: em RFC/spec, `SHALL` = `MUST` = requisito absoluto, **não** "vai acontecer no futuro".

**Quando NÃO usar `shall`:**
- Com `he/she/it/you/they` para falar de futuro. Cambridge marca como erro: ❌ `The new business cards shall be ready at the end of the month.` → ✅ `...will be ready...`
- Como equivalente de "deveria" (advice). Erro típico registrado por Cambridge: ❌ `In my opinion, we shall book another hotel.` → ✅ `...we should book...`
- Em Slack, PR, changelog, daily: soa arcaico ou jurídico. Use `will` / `'ll`.

---

## Comparações que confundem

### `will` × `be going to`

| Critério | `will` | `be going to` |
|---|---|---|
| Quando a decisão foi tomada | **agora**, no momento da fala | **antes** da fala; já estava planejado |
| Base da previsão | afirmação de fato, certeza | **evidência presente** que você está vendo |
| Registro | neutro; serve para texto formal | Cambridge: "commonly used in informal styles" |
| Exemplo de dev | `I'll rebase it now.` | `We're going to migrate the cluster next quarter.` |
| Exemplo de previsão | `The migration will take two hours.` | `This query is going to time out.` (olhando o plano de execução) |

Fonte para o contraste: Cambridge, [Future: be going to](https://dictionary.cambridge.org/grammar/british-grammar/be-going-to) — "`Will` is used when we are talking about something with absolute certainty. `Be going to` is used when we want to emphasise our decision or the evidence in the present"; e Cambridge, [Will](https://dictionary.cambridge.org/grammar/british-grammar/will) — "We use `will` when the decision is immediate and `be going to` when we have already made a plan."

### `be going to` × present continuous futuro

| Critério | `be going to` | Present continuous |
|---|---|---|
| O que marca | intenção / plano (pode ser só meu) | **arranjo** confirmado, com hora e lugar |
| Precisa de outras pessoas envolvidas? | não | tipicamente sim (British Council: "already confirmed with at least one other person") |
| Serve para previsão? | **sim**, com evidência | **não** — Cambridge marca como erro |
| Exemplo | `We're going to drop the legacy endpoint at some point.` | `We're dropping the legacy endpoint on Thursday.` |
| Erro | — | ❌ `It's raining again soon` → ✅ `It's going to rain again soon` |

### Present simple futuro × present continuous futuro

| Critério | Present simple | Present continuous |
|---|---|---|
| O que marca | cronograma / timetable / fato de calendário | arranjo pessoal ou do time |
| Sujeito típico | evento, cerimônia, sistema (`the sprint`, `standup`, `the token`) | pessoas (`I`, `we`, `the team`) |
| Exemplo | `The sprint starts on Monday.` / `Standup is at 9:30.` | `I'm presenting the RFC on Monday.` / `We're deploying on Thursday.` |
| Troca indevida | ❌ `I fix the flaky test tomorrow.` | ❌ `The sprint is starting on Monday` para anunciar a agenda oficial |

Regra prática: **cronograma que existe independente de você → present simple. Compromisso de agenda de gente → present continuous.**

---

## Números e limites

| Item | Detalhe | Fonte |
|---|---|---|
| Tempos verbais marcados na forma do verbo | **2** (presente e passado). Não existe forma de futuro. | Cambridge [Tenses and time](https://dictionary.cambridge.org/grammar/british-grammar/tenses-and-time): "There is no future tense form of verbs in English" |
| Lista fechada de formas para falar do futuro (Cambridge) | `be going to`; present continuous; modal `will`; present simple; future continuous (`will be running`); future perfect (`will have started`); `be about to`; `be to`; `be due to`; `be on the point of`; future in the past (`would`, past continuous) — **11 entradas** | Cambridge [Future](https://dictionary.cambridge.org/grammar/british-grammar/future) |
| Forma de `will` / `shall` | modal + **forma base** do verbo (`will go`, `I shall ask`) | Cambridge [Future: will and shall](https://dictionary.cambridge.org/grammar/british-grammar/future-will-and-shall) |
| Contração afirmativa | `'ll` para **`will` e `shall`**, especialmente depois de pronome sujeito (`I'll`, `we'll`, `it'll`) | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will) |
| Contração negativa | `won't` (de `will not`); `shan't` (de `shall not`) | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will), [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall) |
| Negativa não usa `do/does/did` | ❌ `They don't will tell us` → ✅ `They won't tell us` | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will) |
| Pergunta por inversão, sem `do` | ❌ `Does the number will be...` → ✅ `Will the number be...` | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will) |
| `will` + outro modal | **proibido**. ❌ `will must`, ❌ `will can`. Use `will have to`, `will be able to` | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will): "`Will` cannot be used with another modal verb" |
| `'ll` depois de substantivo | **não aceitável em escrita**. ❌ `Jan's father'll fetch you` → ✅ `Jan's father will fetch you` | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will) |
| `'ll` em tag / short answer | não se usa. ❌ `Yeah, they'll.` → ✅ `Yeah, they will.` | Cambridge [Will](https://dictionary.cambridge.org/grammar/british-grammar/will) |
| `gonna` | pronúncia informal de `going to`. Oxford classifica como **informal, non-standard**: "You should not write this form unless you are copying somebody's speech." Cambridge: usado "in informal contexts, especially in speaking and in song lyrics" | Oxford [gonna](https://www.oxfordlearnersdictionaries.com/definition/english/gonna), Cambridge [Future: be going to](https://dictionary.cambridge.org/grammar/british-grammar/be-going-to) |
| `shall` — pessoa | só com `I` e `we` para referência futura | Cambridge [Future: will and shall](https://dictionary.cambridge.org/grammar/british-grammar/future-will-and-shall), [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall) |
| `shall` — frequência | "much less common than `will`"; "not used very much at all, especially in North American English" | Cambridge [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall), Oxford [shall](https://www.oxfordlearnersdictionaries.com/definition/english/shall) |
| `shall` normativo (ordem/obrigação) | uso de contexto "very formal" / "old-fashioned or formal"; em RFC/spec, `SHALL` = `MUST` = requisito absoluto | Cambridge [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall), Oxford [shall](https://www.oxfordlearnersdictionaries.com/definition/english/shall), [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.txt) |

⚠️ verificar: não encontrei em fonte oficial de gramática nenhuma estatística de frequência relativa entre `will`, `be going to` e present continuous futuro no inglês escrito de trabalho. A afirmação de que `will`/`'ll` é a forma dominante em Slack e code review é observação de uso, **não** um dado de corpus citável.

---

## Frases prontas para o trabalho

| # | Frase | Contexto | Tradução |
|---|---|---|---|
| 1 | **I'll rebase it** on top of `main` and re-run CI. | Code review — decisão na hora | Vou rebasear em cima da `main` e rodar o CI de novo. |
| 2 | Good catch — **I'll fix it** in the next commit. | Code review — resposta a comentário | Boa observação — corrijo no próximo commit. |
| 3 | **I'll take a look** after standup. | Slack — oferta/disposição | Dou uma olhada depois da daily. |
| 4 | **I'll ship it today**, the tests are already green. | Slack — compromisso | Subo isso hoje, os testes já estão verdes. |
| 5 | **I'll keep you posted** in this thread. | Slack — promessa | Vou mantendo você atualizado nesta thread. |
| 6 | **I won't** merge this **until** the migration **is** reviewed. | PR — negativa + subordinada (present simple depois de `until`) | Não vou mergear isso até a migration ser revisada. |
| 7 | We **'re going to migrate** the cluster next quarter. | Planejamento de sprint / roadmap — plano decidido | Vamos migrar o cluster no próximo trimestre. |
| 8 | This query **is going to time out** on the prod dataset. | Code review — previsão com evidência | Essa query vai dar timeout no dataset de produção. |
| 9 | Heads-up: **we're deploying** on Thursday at 10:00 UTC. | Slack `#deploys` — arranjo agendado | Aviso: subimos na quinta às 10:00 UTC. |
| 10 | **I'm pairing** with Ana on the auth refactor tomorrow morning. | Daily — arranjo agendado | Amanhã de manhã eu pareio com a Ana no refactor de auth. |
| 11 | The sprint **starts** on Monday and **ends** on the 19th. | Planejamento — cronograma fixo | A sprint começa na segunda e termina no dia 19. |
| 12 | Standup **is** at 9:30, the retro **is** right after. | Slack — agenda fixa | A daily é 9:30, a retro é logo depois. |
| 13 | Code freeze **begins** on the 14th, so this **won't** make the release. | Comunicação de release | O code freeze começa no dia 14, então isso não entra nessa release. |
| 14 | **Shall I** open a follow-up ticket for the flaky test? | Code review — sugestão/oferta (registro mais formal) | Quer que eu abra um ticket de follow-up para o teste instável? |
| 15 | Once the flag **is** rolled out, we **'ll be able to** drop the old path. | RFC / post-mortem — `will be able to`, nunca `will can` | Quando a flag estiver liberada, vamos poder remover o caminho antigo. |
| 16 | Implementations **SHALL** reject requests without a valid `Idempotency-Key`. | Spec / RFC interno — `shall` normativo (RFC 2119) | As implementações devem obrigatoriamente rejeitar requisições sem `Idempotency-Key` válido. |

---

## Pegadinhas

| Situação | ❌ ERRADO / não natural | ✅ CERTO | Por quê |
|---|---|---|---|
| Arranjo já agendado, anunciado como se fosse decisão de agora | `I will deploy tomorrow at 10.` | `I'm deploying tomorrow at 10.` | Data, hora e time envolvido = arranjo → present continuous. `will` sugere que você decidiu neste segundo. |
| Plano decidido na reunião de planning | `We will migrate the cluster next quarter.` (não é errado, mas apaga o "já foi decidido") | `We're going to migrate the cluster next quarter.` | `be going to` enfatiza que a decisão já existe. |
| `will` depois de `if` / `when` / `as soon as` / `until` | `I'll review it when I will get back.` | `I'll review it when I **get** back.` | Na subordinada de tempo/condição vai present simple. Cambridge, [Present simple](https://dictionary.cambridge.org/grammar/british-grammar/present-simple): "We use the present simple for future reference in subordinate clauses after words like `when`, `before`, `as soon as`, `if` and `whether`". → ver tópico 12. |
| Dois modais juntos | `We will can drop the old path.` | `We **will be able to** drop the old path.` | `will` não combina com outro modal. |
| Dois modais juntos (obrigação) | `You will must sign the CLA.` | `You **will have to** sign the CLA.` | Mesma regra. |
| Negativa com `do` | `It don't will build.` / `It doesn't will build.` | `It **won't** build.` | `will` não usa `do/does/did`. |
| Pergunta com `do` | `Does the pipeline will run on tags?` | `**Will** the pipeline run on tags?` | Pergunta com modal é por inversão. |
| Previsão com present continuous | `The disk is full — it's crashing tonight.` | `...it'**s going to** crash tonight.` | Cambridge proíbe present continuous para previsão. |
| Cronograma tratado como plano pessoal | `I fix the flaky test tomorrow.` | `I'**ll** fix the flaky test tomorrow.` / `I'**m fixing** it tomorrow.` | Present simple futuro é para cronograma/timetable, não para intenção pessoal. |
| `shall` com terceira pessoa para futuro | `The release shall be ready on Friday.` | `The release **will** be ready on Friday.` | `shall` para futuro só com `I`/`we`. |
| `shall` como "deveria" | `In my opinion we shall split this PR.` | `In my opinion we **should** split this PR.` | Erro típico registrado por Cambridge. |
| `gonna` em texto escrito | `I'm gonna refactor this later.` (em PR/changelog) | `I'm **going to** refactor this later.` | Oxford: informal, non-standard, não escrever fora de transcrição de fala. |
| `'ll` depois de substantivo, na escrita | `The pipeline'll retry automatically.` | `The pipeline **will** retry automatically.` | Cambridge: substantivo + `'ll` não é aceitável em escrita. |
| `'ll` em resposta curta | A: *Will the job retry?* B: `Yes, it'll.` | B: `Yes, it **will**.` | `'ll` não aparece em short answer nem em tag. |
| "Vou fazer" traduzido mecanicamente | `I go to check the logs.` | `I'**ll** check the logs.` | Português usa "ir + infinitivo"; inglês não usa `go to + verbo` com esse sentido. |

---

## Checklist de domínio

- [ ] Sei explicar, com fonte, por que "inglês não tem tempo futuro" e citar pelo menos 4 formas que expressam futuro.
- [ ] Sei enumerar a lista de formas de futuro da Cambridge (as 4 principais deste tópico + `be about to`, `be to`, `be due to`, future continuous, future perfect).
- [ ] Escolho entre `will` e `be going to` pela pergunta "a decisão foi tomada agora ou antes?" e "a previsão tem evidência presente?".
- [ ] Escolho present continuous quando há **hora, lugar e gente combinada**; não uso present continuous para previsão.
- [ ] Escolho present simple para cronograma (sprint, standup, code freeze, fim de suporte) e não para minha intenção pessoal.
- [ ] Conjugo `will` sem `do/does/did` na negativa e na pergunta: `won't`, `Will you...?`.
- [ ] Nunca escrevo `will can` / `will must`; uso `will be able to` / `will have to`.
- [ ] Sei que depois de `if / when / as soon as / until / before` a subordinada vai em present simple.
- [ ] Sei quando `shall` é aceitável (pergunta `Shall I / Shall we`, registro formal com `I`/`we`) e que o `SHALL` de RFC 2119 é obrigação, não futuro.
- [ ] Não escrevo `gonna` em PR, changelog, doc ou RFC.
- [ ] Consigo escrever, de cabeça, uma resposta de code review com compromisso (`I'll ...`), um aviso de deploy (`We're deploying ...`) e uma linha de roadmap (`We're going to ...`).
