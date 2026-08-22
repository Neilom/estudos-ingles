# Exercícios — Futuro I (`will`, `be going to`, presente com valor futuro)

10 questões. Gabarito comentado no fim do arquivo. Não olhe antes de responder.

---

## 1. Múltipla escolha — resposta em code review

Você abriu um PR. O revisor comenta: *"This `for` loop does an N+1 query."* Você lê o comentário e, naquele momento, decide corrigir. Qual resposta é a natural?

- **a)** `Good catch. I'm going to fix it.`
- **b)** `Good catch. I'll fix it.`
- **c)** `Good catch. I fix it.`
- **d)** `Good catch. I shall fix it.`

---

## 2. Múltipla escolha — previsão com evidência

Você está em pair programming olhando o `EXPLAIN ANALYZE` de uma query: full table scan em 40 milhões de linhas, timeout do pool configurado em 5 segundos. Você diz:

- **a)** `This query is timing out on prod.`
- **b)** `This query times out on prod.`
- **c)** `This query is going to time out on prod.`
- **d)** `This query shall time out on prod.`

---

## 3. Completar a lacuna — anúncio de deploy no Slack

A janela de deploy já foi negociada com SRE e produto: quinta, 10:00 UTC, todos avisados. Complete com a forma mais natural de `deploy`:

> `Heads-up, team: we ______ the new pricing service on Thursday at 10:00 UTC.`

---

## 4. Completar a lacuna — cronograma de sprint

Complete com a forma correta de `start` e de `be`:

> `The next sprint ______ on Monday, and sprint planning ______ at 14:00 in the usual room.`

---

## 5. Completar a lacuna — subordinada de tempo

Complete as duas lacunas (verbos `merge` e `pass`):

> `I ______ (merge) the branch as soon as CI ______ (pass).`

---

## 6. Corrigir a frase errada — dois modais

> ❌ `Once the read replica is in place, we will can move the reporting queries off the primary.`

Reescreva corretamente.

---

## 7. Corrigir a frase errada — negativa e pergunta com `will`

> ❌ `The pipeline doesn't will run on tags. Does it will run on release branches?`

Reescreva as duas frases.

---

## 8. Corrigir a frase errada — previsão com present continuous + `gonna` na escrita

Trecho de descrição de PR:

> ❌ `The disk is at 94% and it's crashing tonight if we don't rotate the logs. I'm gonna add a cron job for that.`

Reescreva em inglês adequado para uma descrição de PR.

---

## 9. Traduzir PT → EN — roadmap + agenda

Traduza as três frases, escolhendo a forma de futuro apropriada para cada uma:

1. "Vamos migrar o cluster para o Kubernetes 1.32 no próximo trimestre." (decidido na reunião de planejamento)
2. "Amanhã de manhã eu pareio com a Ana no refactor de autenticação." (já combinado com a Ana)
3. "O suporte ao Node 18 termina em abril." (fato de calendário publicado pelo projeto)

---

## 10. Traduzir PT → EN — post-mortem e spec

Traduza:

1. "Não vou mergear isso até a migration ser revisada." (comentário em PR)
2. "Quer que eu abra um ticket de follow-up para o teste instável?" (sugestão em code review, registro um pouco mais formal)
3. "As implementações devem obrigatoriamente rejeitar requisições sem um `Idempotency-Key` válido." (linha normativa de uma spec interna no estilo RFC 2119)

---
---

# Gabarito comentado

## 1. Resposta: **b)** `Good catch. I'll fix it.`

A decisão nasceu **no momento da fala**, ao ler o comentário. Cambridge, [Will](https://dictionary.cambridge.org/grammar/british-grammar/will): "We use `will` when the decision is immediate and `be going to` when we have already made a plan."

- **a)** `I'm going to fix it` não é agramatical, mas comunica outra coisa: que você **já tinha** esse plano antes de ler o comentário — o que soa como "eu já sabia, obrigado por nada".
- **c)** `I fix it` é present simple, reservado para hábito/fato ou cronograma. Aqui vira "eu conserto isso (habitualmente)".
- **d)** `I shall fix it` está gramaticalmente possível (`shall` com `I`), mas o registro é formal/arcaico. Cambridge marca `shall` como "much less common than `will`"; Oxford, como "becoming old-fashioned" e pouco usado, especialmente em inglês norte-americano. Em Slack, chama atenção pelo motivo errado.

## 2. Resposta: **c)** `This query is going to time out on prod.`

Previsão **baseada em evidência que você está vendo agora** (o plano de execução) — o gatilho canônico de `be going to`. Cambridge, [Future: be going to](https://dictionary.cambridge.org/grammar/british-grammar/be-going-to): "We use `be going to` to predict something that we think is certain to happen or which we have evidence for now."

- **a)** Present continuous **não serve para previsão**. Cambridge marca isso como erro explícito ("We don't use the present continuous when we predict something"). Além disso, `is timing out` sem marcador de tempo é lido como "está dando timeout agora".
- **b)** `times out` é present simple: descreve comportamento habitual/fato estabelecido, não previsão sobre este caso.
- **d)** `shall` com terceira pessoa para futuro é erro registrado por Cambridge (❌ *The new business cards shall be ready…*). Aqui só caberia como obrigação normativa, o que é absurdo no contexto.

## 3. Resposta: **`we're deploying`** (present continuous)

Data, hora e pessoas já confirmadas = **arrangement**. British Council, [Future forms](https://learnenglish.britishcouncil.org/grammar/b1-b2-grammar/future-forms-will-be-going-present-continuous): "We usually use the present continuous when the plan is an arrangement – already confirmed with at least one other person and we know the time and place."

`We're going to deploy…` é aceitável, mas enfatiza a intenção em vez do agendamento. `We will deploy…` soa como decisão tomada no momento da mensagem — exatamente o oposto do que um aviso de deploy quer transmitir.

## 4. Resposta: **`starts`** … **`is`** (present simple)

Cronograma fixo, que existe independentemente do falante. Cambridge, [Future: present simple to talk about the future](https://dictionary.cambridge.org/grammar/british-grammar/future-present-simple-to-talk-about-the-future-i-work-tomorrow): present simple para eventos futuros certos "because there is a clear or fixed schedule or timetable".

Nota de fonte: Cambridge ([Present simple](https://dictionary.cambridge.org/grammar/british-grammar/present-simple), *Timetables and plans*) registra que nesses casos `will` também é possível "with no change in meaning" — `The next sprint will start on Monday`. Já `is starting` / `is going to start` desloca o sentido para arranjo/intenção e soa estranho para uma cerimônia recorrente.

## 5. Resposta: **`I'll merge`** … **`CI passes`**

Oração principal com `will` (decisão/compromisso); oração subordinada de tempo com **present simple**. Cambridge, [Present simple](https://dictionary.cambridge.org/grammar/british-grammar/present-simple): "We use the present simple for future reference in subordinate clauses after words like `when`, `before`, `as soon as`, `if` and `whether`."

Erros a evitar: ❌ `as soon as CI will pass`, ❌ `as soon as CI is going to pass`. Detalhe: `CI` é tratado como singular, então `passes`. Aprofundamento no tópico 12.

## 6. Resposta: `Once the read replica is in place, we **will be able to** move the reporting queries off the primary.`

`will` **não pode** ser seguido de outro verbo modal. Cambridge, [Will](https://dictionary.cambridge.org/grammar/british-grammar/will): "`Will` cannot be used with another modal verb" — ❌ *You will must sign a contract*. A saída é a perífrase: `will be able to` (capacidade) e `will have to` (obrigação).

Note também `Once the read replica **is** in place` — subordinada de tempo em present simple, como na questão 5.

## 7. Resposta: `The pipeline **won't** run on tags. **Will** it run on release branches?`

Duas regras de forma, ambas em Cambridge, [Will](https://dictionary.cambridge.org/grammar/british-grammar/will):

- Negativa de `will` é `won't` / `will not`; **não** se usa `don't`/`doesn't`/`didn't` (❌ *They don't will tell us*).
- Pergunta com modal é por **inversão** sujeito–modal; não se usa `do/does/did` (❌ *Does the number will be in the phone book?*).

`will not run` também está correto, mas a forma plena é reservada a contexto formal ou a ênfase.

## 8. Resposta sugerida: `The disk is at 94% and it'**s going to** crash tonight if we don't rotate the logs. I'**m going to** add a cron job for that.` — ou, melhor ainda para PR: `…**This PR adds** a cron job for that.`

Dois problemas:

1. `it's crashing tonight` usa present continuous para **previsão**, o que Cambridge veta ("It's going to rain again soon. Not: *It's raining again soon*"). Com evidência presente (disco a 94%), a forma é `is going to crash`. `will crash` também é possível, mas apaga a evidência.
2. `gonna` não se escreve. Oxford, [gonna](https://www.oxfordlearnersdictionaries.com/definition/english/gonna): "informal, non-standard… You should not write this form unless you are copying somebody's speech." Cambridge o restringe a contextos informais, sobretudo fala e letra de música.

Observe que `if we don't rotate the logs` está certo: condicional em present simple, não `if we won't rotate`.

## 9. Respostas

1. `We're going to migrate the cluster to Kubernetes 1.32 next quarter.`
   Plano **já decidido antes** da fala → `be going to`. `We will migrate…` não está errado, mas soa como decisão anunciada agora; `We're migrating…` só funcionaria se a janela já estivesse marcada com data.
2. `I'm pairing with Ana on the auth refactor tomorrow morning.`
   Arranjo confirmado com outra pessoa, com hora → present continuous. ❌ `I pair with Ana tomorrow` (present simple não serve para arranjo pessoal); `I'm going to pair with Ana` seria intenção, sem o combinado.
3. `Node 18 support ends in April.`
   Fato de calendário publicado → present simple. `will end` é igualmente aceitável (ver nota da questão 4). ❌ `Node 18 support is ending in April` como declaração de cronograma oficial — desloca para arranjo; ❌ `is going to end` sugere previsão sua, não fato publicado.

## 10. Respostas

1. `I won't merge this until the migration is reviewed.`
   Negativa com `won't` na principal; `until` puxa **present simple** (`is reviewed`, passiva no presente) — não `until the migration will be reviewed`.
2. `Shall I open a follow-up ticket for the flaky test?`
   `Shall I…?` é o uso vivo de `shall`: pergunta com `I`/`we` para oferta/sugestão. Cambridge, [Future: will and shall](https://dictionary.cambridge.org/grammar/british-grammar/future-will-and-shall): "When we use `shall I` and `shall we` in questions it is usually to make suggestions rather than to refer to future time." Alternativas neutras: `Do you want me to open…?` / `Should I open…?` / `I can open a follow-up ticket if you prefer.` ❌ `Shall you open…?` — `shall` não vai com `you`.
3. `Implementations SHALL reject requests without a valid Idempotency-Key.`
   Aqui `SHALL` é **obrigação**, não futuro: [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.txt) define `SHALL` como sinônimo de `MUST` — "an absolute requirement of the specification". Esse uso prescritivo tem respaldo em gramática: Cambridge, [Shall](https://dictionary.cambridge.org/grammar/british-grammar/shall), registra que "in very formal contexts, we use `shall` to give commands" (*This door shall be kept closed at all times*), e Oxford descreve `shall` "old-fashioned or formal… to give an order or instruction". ❌ `Implementations will reject…` descreveria uma previsão, não um requisito — em spec, isso muda o significado normativo.
