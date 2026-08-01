# Glossário — condicionais, time clauses, reported speech e modais perfeitos

Formato: **termo em inglês** — *termo gramatical em português* — definição — exemplo de programação.

## Condicionais e cláusulas

**conditional sentence** — *período condicional* — Frase composta de uma **conditional clause** e uma **main clause**; o verbo da condicional reflete o quanto o falante considera a situação provável ou impossível (Cambridge).
> `If the build fails, the bot posts to #ci-alerts.`

**conditional clause / if-clause** — *oração subordinada condicional* — A parte que carrega a condição. Normalmente vem antes da principal (com vírgula na escrita); quando vem depois, não se usa vírgula.
> `I'll deploy tomorrow **if the canary looks clean**.`

**main clause** — *oração principal* — A parte que carrega o resultado e onde mora o modal (`will`, `would`, `would have`).
> `If we drop the index, **queries will slow down**.`

**zero conditional** — *condicional zero* — `if` + present simple + present simple; verdade geral, regra, lei (British Council). Cambridge trata esse padrão dentro dos **real conditionals**.
> `If the token is expired, the gateway returns 401.`

**real conditional** — *condicional real* — Termo do Cambridge para condições que são verdadeiras, aconteceram ou são muito prováveis; admite present simple/continuous nas duas cláusulas (situações presentes) ou past simple/continuous nas duas (situações passadas).
> `If the worker is processing a batch, the health check reports "busy".`

**first conditional** — *primeira condicional* — `if` + present simple + modal com sentido futuro (`will/can/may/might/should/would/shall/could`); futuro imaginado considerado provável.
> `If we merge this now, the pipeline will break.`

**second conditional** — *segunda condicional* — `if` + past simple + `would/could/might/should` + infinitivo; resultado possível de uma situação imaginada no presente/futuro. O passado marca **distância da realidade**, não tempo passado.
> `If we cached this, we'd cut the latency in half.`

**third conditional** — *terceira condicional* — `if` + past perfect + `would/could/might/should` + `have` + participle; passado diferente, resultado diferente, condição impossível.
> `If we had rolled back earlier, the outage would have been shorter.`

**mixed conditional** — *condicional mista* — Mistura o tempo da causa e do resultado: passado perfeito + `would` (resultado no presente) ou past simple + `would have` (resultado no passado).
> `If we hadn't skipped the dry run, we wouldn't be restoring from backup now.`

**counterfactual** — *contrafactual* — Enunciado sobre algo que não aconteceu; em inglês, é o terreno natural do third conditional e dos modais perfeitos. Termo de lógica, muito usado em post-mortem.
> `A rollback at 14:05 would have contained the blast radius.`

**unless** — *a menos que / se não* — Conjunção condicional equivalente a "if … not" / "except if"; present simple na sua cláusula. Não se usa em condição impossível nem junto de `if`.
> `We can't deploy unless the security scan passes.`

**as long as / so long as / provided (that) / on condition that / only if** — *desde que / com a condição de que* — Locuções que impõem um limite ou condição específica; `so long as` e `on condition that` são mais formais e mais comuns na escrita (Cambridge).
> `You can deploy on Friday provided that on-call is covered.`

**inversion (`Should you` / `Had we` / `Were we to`)** — *inversão condicional* — Alternativa formal ao `if`: `Should you wish to cancel…` (= `If you should wish…`), `Had I known…` (= `If I had known…`), `Were the economy to slow down…` (Cambridge).
> `Had we known the index was missing, we would have delayed the release.`

## Time clauses

**time clause** — *oração subordinada temporal* — Subordinada que ancora a ação num ponto no tempo. Com sentido futuro, o verbo vai no **presente** — o `will` fica só na principal.
> `I'll merge it as soon as the tests pass.`

**subordinating conjunction (time)** — *conjunção subordinativa temporal* — `when, after, before, until, since, while, once, as, as soon as` (Cambridge, "Conjunctions: time"). Nenhuma delas aceita `will` quando aponta para o futuro.
> `Once your PR is in, I'll rebase.`

**future-in-the-past** — *futuro do pretérito* — Nome que o Cambridge dá a `would` como forma "recuada" de `will`: aparece na principal do 2nd/3rd conditional e no reported speech.
> `He said the migration would run overnight.`

## Reported speech

**reported speech** — *discurso relatado* — Como representamos a fala de alguém (ou a nossa própria). Divide-se em direct e indirect speech (Cambridge).

**direct speech** — *discurso direto* — Palavras exatas, entre aspas, com um reporting verb.
> `"The deploy is stuck," she said.`

**indirect speech** — *discurso indireto* — Foco no conteúdo, não nas palavras exatas; a subordinada muda de forma conforme seja afirmação, pergunta ou ordem.
> `She said the deploy was stuck.`

**reporting clause** — *oração citante* — A parte com o verbo de relato (`he said`, `she asked`, `product told us`).
> `**The tech lead said** the freeze started on Monday.`

**reported clause** — *oração citada* — O conteúdo relatado: `that`-clause (afirmação), `if`/`whether`-clause ou `wh`-clause (pergunta), `to`-infinitive clause (ordem).
> `She asked **whether the migration was done**.`

**that-clause** — *oração com "that"* — Forma da afirmação relatada; `that` costuma ser omitido, sobretudo em registro informal.
> `He said (that) he had already reverted the commit.`

**reporting verb** — *verbo de relato* — `say, tell, ask, wonder, warn, advise, promise, order, encourage`. Alguns exigem objeto indireto (`tell`), outros não o aceitam sem `to` (`say`).
> `The guard warned us not to enter.` → `QA warned us not to touch staging.`

**backshift** — *recuo temporal* — As mudanças nos verbos originais no discurso indireto "porque passou tempo entre o momento da fala e o momento do relato" (Cambridge).
> `"I've fixed it."` → `He said he had fixed it.`

**no backshift** — *ausência de recuo* — Opção legítima quando o que foi dito ainda é verdade, ainda é relevante ou ainda não aconteceu.
> `Ana says the staging DB is still locked.`

**say or tell** — *dizer x contar* — `say` foca nas palavras e não aceita objeto indireto direto (`said to me`, nunca `said me`); `tell` foca na informação e normalmente pede objeto indireto (`told me`).
> `He told me the build was green.` / `He said the build was green.`

## Modais no passado

**perfect modal / modal + `have` + `-ed`** — *modal perfeito* — Construção que joga o modal para o passado: `should have done`, `could have done`, `might have done`, `would have done` (Cambridge, "Modality: tense").
> `The regression might have come from the dependency bump.`

**`should have` + participle** — *deveria ter + particípio* — Fala do que era ideal no passado mas não aconteceu; pode expressar arrependimento (Cambridge, "Should").
> `We should have added a feature flag.`

**`could have` + participle** — *poderia ter + particípio* — Possibilidade no passado (Cambridge, "Could"). Em review, aponta uma alternativa que existia.
> `That could have been caught by a contract test.`

**`would have` + participle** — *teria + particípio* — Resultado imaginado de um passado diferente; principal do 3rd conditional.
> `A rollback at 14:05 would have kept the SLO intact.`

**`might have` + participle** — *pode ter / poderia ter + particípio* — Possibilidade incerta no passado, útil quando você ainda não provou a causa.
> `The timeout might have been a DNS issue — still investigating.`

**hedging** — *atenuação / modalização* — Uso deliberado de formas menos diretas para suavizar uma afirmação ou crítica. Cambridge documenta que as formas de passado dos modais servem "to be more polite or formal, or less direct" ("Modality: tense"); a aplicação a code review é convenção profissional. ⚠️ verificar se você precisar de fonte gramatical para a convenção de review em si.
> `It might be worth extracting this into a helper.`
