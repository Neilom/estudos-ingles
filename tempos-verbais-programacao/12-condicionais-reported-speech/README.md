---
topico: "Tempos verbais em if/time clauses, reported speech e modais no passado"
peso: 7
pre_requisitos:
  - "01 a 10 (todos os tempos verbais: present simple, present continuous, past simple, past continuous, present perfect, past perfect, futuros e formas contínuas)"
tempo_estimado: "4h30 (2h leitura + 1h exercícios + 1h30 de produção escrita em PR/post-mortem)"
atualizado_em: 2026-08-01
---

# Condicionais, time clauses, reported speech e modais perfeitos

## Por que isso importa

Três dos textos que você mais escreve em inglês vivem inteiramente destas quatro estruturas: a **documentação de comportamento condicional** ("if the token is expired, the gateway returns 401"), o **comentário de code review** ("if we cached this, we'd cut the latency in half") e o **post-mortem** ("if we had rolled back earlier, the outage would have been shorter"). Junte a isso o *daily* — onde você repassa o que outra pessoa disse ("he said he had already reverted it") — e o *retro*, onde a crítica só soa profissional se vier com modal perfeito ("we should have added a feature flag", e não "you forgot the feature flag"). Errar aqui não gera só um erro de gramática: muda o **significado lógico** do que você documentou e o **tom** do que você criticou.

## Conceitos-chave

### 1. Zero conditional — comportamento determinístico do sistema

**Definição.** `if + present simple` na subordinada + `present simple` na principal. Descreve o que é sempre verdade, uma regra ou uma lei: "If you freeze water, it becomes solid." (British Council). Cambridge English Grammar Today classifica esse padrão dentro dos **real conditionals** ("If you park here, they clamp your wheels" — é sempre verdade que isso acontece).

**Quando usar.** Documentação de API, docstring, README, especificação: qualquer comportamento que a máquina repete sempre. `If the token is expired, the gateway returns 401.` `If the queue is empty, the worker sleeps for 5 seconds.`

**Quando NÃO usar.** Quando o evento é um caso *futuro e específico*, não uma regra geral. "If we merge this now, the pipeline **breaks**" soa como especificação de sistema; para uma consequência pontual de uma decisão que você está tomando agora, use o 1st conditional (`will break`).

### 2. First conditional — consequência real e futura

**Definição.** `if + present simple` + modal com sentido de futuro na principal. Cambridge lista, para a principal: `shall / should / will / would / can / could / may / might`. Usa-se quando a situação imaginada é considerada bem provável: "If the taxi doesn't come soon, I'll drive you myself."

**Quando usar.** Condição de merge, risco de deploy, negociação de escopo em Slack: `If we merge this now, the pipeline will break.` `If the load test passes, we can ship on Friday.`

**Quando NÃO usar.** Quando você quer marcar distância da realidade (hipótese improvável ou sugestão delicada) — aí é 2nd conditional. E nunca coloque o modal na subordinada: *Not: If a lawyer **will read** the document…* (Cambridge).

### 3. Second conditional — hipótese e sugestão de code review

**Definição.** `if + past simple` + `would / should / might / could` + infinitivo. Cambridge é explícita: "We use a past form in the conditional clause to indicate a **distance from reality**, rather than indicating past time."

**Quando usar.** Sugerir refatoração sem soar como ordem, discutir design alternativo, responder a "what if" em entrevista: `If we cached this, we'd cut the latency in half.` `If this ran in a worker, the request wouldn't block.`

**Quando NÃO usar.** Quando o fato já aconteceu e não pode mais mudar — aí é 3rd conditional. E não use `will` na principal do 2nd: *Not: If you worked harder, you **will** earn more money* (Cambridge, "Conditionals: typical errors").

### 4. Third conditional — contrafactual de post-mortem

**Definição.** `if + past perfect` + `would / should / might / could` + `have` + participle. Imagina um passado diferente com um resultado diferente: "If I had played better, I would have won" (não joguei bem e não ganhei).

**Quando usar.** Post-mortem, RCA, retro, seção "what went wrong": `If we had rolled back earlier, the outage would have been shorter.` `If the alert had fired, we would have caught it in 5 minutes.`

**Quando NÃO usar.** Para condições que ainda são possíveis (use 1st ou 2nd). E jamais escreva `would have` na subordinada: *Not: If he **would have stayed** in the same room as Dave, it would have been a disaster.* Cambridge registra que "people do sometimes use the form with `would have` in informal speaking, but many speakers consider it incorrect".

### 5. Mixed conditionals — visão geral

**Definição.** Combinam o tempo da causa com o tempo do resultado. Duas direções documentadas:

- **Causa no passado → resultado no presente**: `if + past perfect` + `would` + infinitivo. Cambridge: "If I hadn't met Charles, I wouldn't be here now."
- **Condição no presente → resultado no passado**: `if + past simple` + `would have` + participle (British Council).

**Quando usar.** Post-mortem em que a consequência **ainda dura**: `If we hadn't skipped the migration test, we wouldn't be firefighting right now.`

**Quando NÃO usar.** Em texto curto de changelog ou release note — o custo cognitivo é alto e um 3rd conditional simples costuma bastar.

### 6. Time clauses e if clauses sem `will`

**Definição.** Depois de conjunções de tempo referindo-se ao futuro, o verbo da subordinada fica no **presente**, mesmo com sentido futuro; o `will` fica só na principal. Cambridge, "Conjunctions: time": "We don't use `will` after conjunctions referring to future time — *I will call you as soon as I **get** to the office. Not: as soon as I will get to the office.*"

**Quando usar.** Sempre que houver `when / after / before / until / since / while / once / as / as soon as / if / unless / even if` apontando para o futuro: `As soon as the tests pass, I'll merge it.`

**Quando NÃO usar (única exceção prática).** `if + will/would` é possível quando `will` significa *estar disposto a* ou "se é verdade que … como resultado": "If Clare **will** meet us at the airport, it will save us a lot of time" (= se ela estiver disposta); "If it **will** make you happy, I'll stay at home tonight" (Cambridge, "Conditionals: if"). Isso é raro em texto técnico — trate como exceção, não como licença.

### 7. `unless`

**Definição.** Introduz cláusula condicional e significa "if … not" / "except if". Verbo no present simple na cláusula com `unless`; na principal, `shall, should, will, would, can, could, may, might` (Cambridge).

**Quando usar.** Gate de merge, política, guard clause: `We can't deploy unless the security scan passes.`

**Quando NÃO usar.** (a) Em condições impossíveis / 3rd conditional — *Not: Unless the government had raised food prices…*; use `If … not`. (b) Junto com `if` — *Not: unless if it rains*. (c) Com verbo negativo, porque a negação já está em `unless` (deriva direta de "unless = if … not").

### 8. Reported speech e backshift

**Definição.** Reported speech é como representamos a fala de alguém; há **direct speech** (palavras exatas, entre aspas) e **indirect speech** (foco no conteúdo). *Backshift* é a mudança dos verbos originais "porque o tempo passou entre o momento da fala e o momento do relato" (Cambridge).

**Quando usar.** Daily repassando o que outra pessoa disse, ata de reunião, thread de Slack resumida, seção "timeline" de post-mortem: `He said he had fixed it.` `She asked whether the migration was done.`

**Quando NÃO usar (backshift opcional).** Cambridge: "We don't need to change the tense in indirect speech if what a person said is **still true or relevant or has not happened yet**" — "He told me his brother **works** for an Italian company"; "She promised she **'ll help** us".

### 9. Modais perfeitos (`should have` + participle e cia.)

**Definição.** `modal + have + -ed` indica passado: "We **should have listened** more carefully" (Cambridge, "Modality: tense"). `should have` + `-ed` fala "de coisas que eram ideais no passado mas não aconteceram" e "pode expressar arrependimento" (Cambridge, "Should"). `could have` + `-ed` = possibilidade no passado (Cambridge, "Could").

**Quando usar.** Retro, post-mortem, code review de código já mergeado: `We should have added a feature flag.` `That could have been caught by a contract test.`

**Quando NÃO usar.** Para algo que ainda pode ser feito — aí é `should` simples (`we should add a feature flag`). E cuidado com `should have` na segunda pessoa (`you should have…`), que soa acusatório; prefira `we`.

## Comparações que confundem

| Par | Diferença | Exemplo A | Exemplo B |
|---|---|---|---|
| **zero x 1st conditional** | Zero = regra sempre verdadeira (present + present). 1st = consequência de um evento futuro específico e provável (present + will/modal). | `If the token is expired, the gateway **returns** 401.` (comportamento documentado) | `If the token expires mid-deploy, the gateway **will return** 401 to every client.` (o que vai acontecer neste caso) |
| **2nd x 3rd conditional** | 2nd = hipótese sobre presente/futuro, ainda mudável (`past simple` + `would`). 3rd = passado impossível de mudar (`past perfect` + `would have`). | `If we **cached** this, we **'d cut** the latency in half.` (sugestão viável) | `If we **had cached** it, the incident **wouldn't have happened**.` (post-mortem) |
| **if x when** | `if` = a condição pode não ocorrer. `when` = vai ocorrer, só não se sabe quando. Ambos proíbem `will` na subordinada. | `**If** the retry fails, we page on-call.` (pode nunca falhar) | `**When** the migration finishes, I'll drop the old table.` (vai terminar) |
| **should have x should** | `should` = recomendação ainda executável. `should have` + participle = o ideal no passado, que não aconteceu. | `We **should add** a feature flag before we ship.` (dá tempo) | `We **should have added** a feature flag.` (já foi ao ar sem flag) |
| **unless x if not** | Equivalentes em condição real. Mas `unless` não serve para condição impossível (3rd conditional). | `We can't deploy **unless** the scan passes.` ✅ | `**If** the scan **hadn't** passed, we wouldn't have deployed.` ✅ / *Not: Unless the scan had passed…* |
| **said x told** | `say` não aceita objeto indireto direto; `tell` normalmente exige um. | `He **said** he'd revert it.` / `He **said to me** …` | `He **told me** he'd revert it.` (*Not: He said me*) |

## Números e limites

### Os tipos de condicional (forma da if-clause + forma da main clause)

| Tipo | if-clause | main clause | Sentido | Exemplo de dev | Fonte |
|---|---|---|---|---|---|
| **Zero / real** | `if` + present simple | present simple | sempre verdade, regra, lei | `If the token is expired, the gateway returns 401.` | British Council, "Conditionals: zero, first and second" (present + present, "generally true, especially for laws and rules"); Cambridge, "Conditionals: if" → seção *Real conditionals* |
| **1st** | `if` + present simple | modal com sentido de futuro: `shall / should / will / would / can / could / may / might` + infinitivo | futuro provável | `If we merge this now, the pipeline will break.` | Cambridge, "Conditionals: if" → *First conditional: form* |
| **2nd** | `if` + past simple | `should / would / might / could` + infinitivo | hipótese presente/futura, menos provável; sugestão | `If we cached this, we'd cut the latency in half.` | Cambridge, "Conditionals: if" → *Second conditional: form* |
| **3rd** | `if` + past perfect | `should / would / might / could` + `have` + `-ed` | passado impossível, contrafactual | `If we had rolled back earlier, the outage would have been shorter.` | Cambridge, "Conditionals: if" → *Third conditional: form* |
| **Mixed A** (passado → presente) | `if` + past perfect | `would` + infinitivo | causa no passado, resultado agora | `If we hadn't skipped that test, we wouldn't be firefighting now.` | Cambridge, "Conditionals: if" → *Mixed conditionals*; British Council, "Conditionals: third and mixed" |
| **Mixed B** (presente → passado) | `if` + past simple | `would have` + `-ed` | condição atual, resultado no passado | `If the service weren't multi-tenant, we wouldn't have needed that migration.` | British Council, "Conditionals: third and mixed" |

Formas formais alternativas ao `if` (Cambridge, "Conditionals: other expressions"):

| Forma | Substitui | Exemplo |
|---|---|---|
| `Should you` + verbo (inversão) | `If you should …` | `Should you need to roll back, run make rollback.` |
| `Had I / Had we` + participle (inversão) | 3rd conditional com `if` | `Had we known the index was missing, we would have delayed the release.` |
| `If … were to` + infinitivo | hipótese improvável, formal | `If the primary region were to go down, traffic would shift to eu-west-1.` |
| `as long as / so long as / provided (that) / on condition that / only if` | condição com limite imposto | `You can deploy on Friday provided that the on-call rota is covered.` |

### Backshift do reported speech

| Direct | Indirect | Fonte |
|---|---|---|
| present simple | → past simple | Cambridge, "Reported speech: indirect speech" → *Backshift changes* |
| present continuous | → past continuous | idem |
| present perfect simple | → past perfect simple | idem |
| present perfect continuous | → past perfect continuous | idem |
| past simple | → past perfect simple | idem |
| past continuous | → past perfect continuous | idem |
| future (`will`) | → future-in-the-past (`would`) | idem |
| past perfect | → past perfect (**não muda**) | idem |

Modais (Cambridge, mesma página, seção *Modal verbs*):

| Direct | Indirect | Observação |
|---|---|---|
| `will` | → `would` | — |
| `shall` | → `would` / `should` | `should` em pergunta relatada (`Shall I open it?` → `She asked if she should open it.`) |
| `can` | → `could` | — |
| `may` (possibilidade) | → `might` | — |
| `may` (permissão) | → `could` | — |
| `must` (obrigação) | → `had to` | — |
| `must` (especulação) | → `must` (não muda) | — |
| `could / should / would / might / need` | não mudam | — |
| `used to / ought to` | não mudam | — |

Quando o backshift **não** é necessário (Cambridge): quando o que a pessoa disse "ainda é verdade, ainda é relevante, ou ainda não aconteceu" — `He told me his brother works for an Italian company`; `She promised she'll help us`.

Pronomes e marcadores de tempo (Cambridge, mesma página, tabela *Typical changes to demonstratives, adverbs and adverbial expressions*):

| Direct | Indirect |
|---|---|
| `this` | → `that` |
| `these` | → `those` |
| `now` | → `then` |
| `today` | → ⚠️ verificar — a tabela do Cambridge não lista `today`; ela lista `now → then`. O exemplo paralelo dado é `here tomorrow → there the next/following day` |
| `yesterday` | → `the day before` |
| `tomorrow` | → `the next / following day` |
| `two weeks ago` | → `two weeks before` |
| `here` | → `there` |

Pronomes mudam conforme o relator seja ou não a mesma pessoa que falou: `'I don't want to shock people,' Tom said.` → `Tom said **he** didn't want to shock people.` Se o relator é o mesmo, não muda: `'I'll look after Toby,' I said.` → `I said **I** would look after Toby.`

Forma da subordinada em perguntas relatadas (Cambridge):
- *yes/no* question → `if` ou `whether` (+ ordem de **afirmativa**, sujeito + verbo). "`If` is more common than `whether`."
- *wh-* question → `wh-` + sujeito + verbo, **sem** ordem de pergunta e **sem** interrogação: `I asked him what he was doing.` *Not: what was he doing? / what he was doing?*
- comando → `tell` + objeto indireto + `to`-infinitive: `They told us to come back the next day.`

### Lista fechada de conjunções que proíbem `will` na subordinada

Conjunções de tempo (Cambridge, "Conjunctions: time" — "We don't use `will` after conjunctions referring to future time"):

`when` · `after` · `before` · `until` · `since` · `while` · `once` · `as` · `as soon as`

Conjunções condicionais (British Council, "Verbs in time clauses and 'if' clauses" — "We do not normally use `will` in time clauses and conditional clauses"):

`if` · `unless` · `even if`

- ⚠️ verificar: **`by the time`** se comporta como conjunção de tempo (`By the time the review lands, I'll have rebased`), mas **não aparece** na lista fechada da página "Conjunctions: time" do Cambridge nem na do British Council consultadas. Trate a regra como aplicável por analogia, não como citação.
- Exceção documentada, e só ela: `if + will/would` com sentido de disposição ou de "se é verdade que … como resultado" (Cambridge, "Conditionals: if" → *Conditional clauses with will or would*).

## Frases prontas para o trabalho

**Sugestão em code review (2nd conditional)**
1. `If we cached this response, we'd cut p95 latency roughly in half.` — *Se a gente cacheasse essa resposta, cortaria a latência p95 mais ou menos pela metade.*
2. `If this ran in a background job, the request wouldn't block for 3 seconds.` — *Se isso rodasse num job em background, a request não travaria por 3 segundos.*
3. `It might be cleaner if we extracted this into a separate module — what do you think?` — *Talvez ficasse mais limpo se extraíssemos isso para um módulo separado — o que você acha?*

**Condição de merge (1st conditional / time clause)**
4. `As soon as the tests pass, I'll merge it.` — *Assim que os testes passarem, eu faço o merge.*
5. `If we merge this now, the pipeline will break for everyone on main.` — *Se a gente fizer o merge agora, o pipeline quebra para todo mundo na main.*
6. `I'll rebase once your PR is in.` — *Eu faço o rebase assim que o seu PR entrar.*
7. `We can't deploy unless the security scan passes.` — *Não podemos fazer deploy a menos que o scan de segurança passe.*
8. `Please don't squash before I've reviewed the migration.` — *Por favor não faça squash antes de eu ter revisado a migration.*

**Documentação de comportamento condicional (zero conditional)**
9. `If the token is expired, the gateway returns 401 and logs the client ID.` — *Se o token está expirado, o gateway retorna 401 e loga o ID do cliente.*
10. `If the queue is empty, the worker sleeps for five seconds and polls again.` — *Se a fila está vazia, o worker dorme cinco segundos e faz poll de novo.*
11. `Should you need to roll back, run `make rollback` from the release branch.` — *Caso precise fazer rollback, rode `make rollback` a partir da branch de release.* (registro formal)

**Post-mortem (3rd conditional e mixed)**
12. `If we had rolled back earlier, the outage would have been about twenty minutes shorter.` — *Se tivéssemos feito rollback mais cedo, a indisponibilidade teria sido cerca de vinte minutos menor.*
13. `Had the alert been wired to the on-call rota, we would have caught it in five minutes.` — *Se o alerta estivesse ligado à escala de plantão, teríamos pegado isso em cinco minutos.*
14. `If we hadn't skipped the migration dry run, we wouldn't be restoring from backup right now.` — *Se não tivéssemos pulado o dry run da migration, não estaríamos restaurando de backup agora.*

**Retro / crítica com modal perfeito (hedging)**
15. `We should have put this behind a feature flag.` — *Deveríamos ter colocado isso atrás de uma feature flag.*
16. `That could have been caught by a contract test.` — *Isso poderia ter sido pego por um teste de contrato.*
17. `The regression might have come from the dependency bump — I'm still bisecting.` — *A regressão pode ter vindo do bump da dependência — ainda estou bissectando.*

**Daily / repassando o que alguém disse (reported speech)**
18. `He said he had already reverted the commit, so main should be green.` — *Ele disse que já tinha revertido o commit, então a main deve estar verde.*
19. `She asked whether the migration was done before the freeze.` — *Ela perguntou se a migration tinha sido feita antes do freeze.*
20. `Product told us the deadline wouldn't move, so we cut the scope.` — *O Produto nos disse que o prazo não iria mudar, então cortamos escopo.*
21. `Ana says the staging DB is still locked.` — *A Ana diz que o banco de staging ainda está travado.* (reporting verb no presente porque continua verdade)

## Pegadinhas

| ❌ ERRADO | ✅ CERTO | Por quê |
|---|---|---|
| `If it **will** fail, we roll back.` | `If it **fails**, we roll back.` | Cambridge, "Conditionals: typical errors": não se usa `will` na cláusula condicional. |
| `As soon as the tests **will pass**, I'll merge it.` | `As soon as the tests **pass**, I'll merge it.` | Cambridge, "Conjunctions: time": sem `will` depois de conjunção de tempo com sentido futuro. |
| `I'll drop the table when the migration **will finish**.` | `I'll drop the table when the migration **finishes**.` | Mesma regra: `when` é conjunção de tempo. |
| `If I **would have known** about the index, I'd have delayed the release.` | `If I **had known** about the index, I'd have delayed the release.` | `would have` vai só na principal do 3rd conditional. |
| `If we **would cache** this, we'd save 200ms.` | `If we **cached** this, we'd save 200ms.` | 2nd conditional: `if` + past simple, `would` só na principal. |
| `If you refactored this, the tests **will** be faster.` | `If you refactored this, the tests **would** be faster.` | Cambridge: não se usa `will/shall` na principal do 2nd conditional. |
| `We won't deploy **unless if** the scan passes.` | `We won't deploy **unless** the scan passes.` | Cambridge: `unless` e `if` não se combinam. |
| `We won't deploy **unless** the scan **doesn't** pass.` | `We won't deploy **unless** the scan **passes**.` | `unless` já significa "if … not"; a negação dupla inverte o sentido. |
| `**Unless** the alert **had fired**, we would have caught it.` | `**If** the alert **had** fired, we would have caught it.` | Cambridge: `unless` não é usado para condições impossíveis. |
| `He **said me** he had fixed it.` | `He **told me** he had fixed it.` / `He **said to me** …` | Cambridge, "Say or tell?": `say` não aceita objeto indireto sem `to`. |
| `He **told** he would revert it.` | `He **said** he would revert it.` / `He **told us** he would revert it.` | `tell` normalmente exige objeto indireto. |
| `She asked me **what did I change** in the config.` | `She asked me **what I had changed** in the config.` | Pergunta relatada usa ordem de afirmativa (sujeito + verbo) e sofre backshift. |
| `I asked him what he was doing**?**` | `I asked him what he was doing**.**` | Cambridge: sem sinal de interrogação em pergunta relatada. |
| `He said he **has fixed** it yesterday.` | `He said he **had fixed** it the day before.` | Backshift: present perfect → past perfect; `yesterday` → `the day before`. |
| `We **should of** added a flag.` | `We **should have** added a flag.` (contração falada: `should've`) | `should of` é grafia incorreta de `should've`. |
| `We **should added** a flag.` | `We **should have added** a flag.` | Modal perfeito exige `have` + participle (Cambridge, "Modality: tense"). |
| `**You should have** tested this.` (em review) | `**We should have** tested this` / `This could have been caught by a test.` | Não é erro de gramática, é erro de tom: `we` + modal perfeito distribui a responsabilidade. ⚠️ verificar: o efeito de "menos direto" das formas de passado modal está documentado no Cambridge ("Modality: tense"), mas a convenção específica de code review é prática de mercado, não regra gramatical. |

## Checklist de domínio

- [ ] Escrevo as quatro tabelas de condicional de cabeça (if-clause + main clause) e sei qual usar em doc, em review e em post-mortem.
- [ ] Nunca coloco `will` ou `would` depois de `if`, `unless`, `when`, `until`, `as soon as`, `before`, `after`, `once`, `while`, `as`.
- [ ] Sei a única exceção: `if + will/would` com sentido de disposição ("if you would just sign here").
- [ ] Diferencio `if` (pode não acontecer) de `when` (vai acontecer) numa condição de merge.
- [ ] Converto um 2nd em 3rd conditional sem escorregar para `if I would have`.
- [ ] Sei as duas direções de mixed conditional e para que serve cada uma.
- [ ] Recito o backshift: present simple → past simple; present perfect e past simple → past perfect; `will` → `would`; `can` → `could`; past perfect → past perfect.
- [ ] Sei os modais que **não** mudam no relato: `could, should, would, might, need, used to, ought to`.
- [ ] Sei quando o backshift é opcional (ainda verdade / ainda relevante / ainda não aconteceu).
- [ ] Relato pergunta *yes/no* com `if`/`whether` e *wh-* question com ordem de afirmativa, sem `?`.
- [ ] Ajusto pronomes e marcadores de tempo (`this → that`, `now → then`, `yesterday → the day before`, `tomorrow → the next day`, `here → there`).
- [ ] Uso `told me` / `said to me` e nunca `said me`.
- [ ] Produzo `should have / could have / might have / would have` + participle e escolho `we` em vez de `you` numa crítica.
- [ ] Distingo `we should add` (ainda dá tempo) de `we should have added` (já foi ao ar).
- [ ] Escrevo `Should you …` e `Had we …` (inversão) em documentação formal.
