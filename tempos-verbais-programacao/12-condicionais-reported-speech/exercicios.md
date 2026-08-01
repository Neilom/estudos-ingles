# Exercícios — condicionais, time clauses, reported speech e modais perfeitos

Responda sem olhar o gabarito. O gabarito comentado está no fim do arquivo.

---

## 1. Múltipla escolha — documentação de API

Você está escrevendo a seção "Error handling" do README de um gateway. Qual frase documenta corretamente o comportamento **determinístico** do sistema?

- **A)** If the token will be expired, the gateway returns 401.
- **B)** If the token is expired, the gateway returns 401.
- **C)** If the token was expired, the gateway would return 401.
- **D)** If the token had been expired, the gateway would have returned 401.

---

## 2. Completar a lacuna — condição de merge no Slack

> "Nice work. ______ the tests ______ (pass), I ______ (merge) it and cut the release."

Complete com **as soon as / when / if** e as formas verbais corretas, considerando que os testes com certeza vão terminar de rodar e você tem confiança que vão passar.

---

## 3. Corrigir a frase errada — comentário de code review

> `If we would cache this response, we will save around 200ms per request.`

Reescreva como uma **sugestão hipotética** (2nd conditional) e explique as duas correções.

---

## 4. Múltipla escolha — post-mortem

Seção "What would have helped" de um RCA. Qual está correta?

- **A)** If we would have rolled back at 14:05, the outage would have been shorter.
- **B)** If we had rolled back at 14:05, the outage would have been shorter.
- **C)** If we rolled back at 14:05, the outage would be shorter.
- **D)** Unless we had rolled back at 14:05, the outage would have been shorter.

---

## 5. Completar a lacuna — time clauses num plano de deploy

Complete com a forma correta do verbo entre parênteses:

a) `I'll drop the legacy table once the migration ______ (finish).`
b) `Don't squash the commits until I ______ (review) the migration.`
c) `By the time the review lands, I ______ (already / rebase) onto main.`
d) `We won't cut the release unless the security scan ______ (pass).`
e) `The bot will retry the job after the circuit breaker ______ (close).`

---

## 6. Passar para discurso indireto — daily

Direct speech, dito ontem por Rafael:

> Rafael: **"I've already reverted the commit. I can't reproduce the bug locally, but I will pair with Ana tomorrow. What did you change in the config yesterday?"**

Relate tudo hoje, no daily, para o time (você é a pessoa a quem ele fez a pergunta). Use backshift completo e ajuste pronomes e marcadores de tempo.

---

## 7. Passar para discurso indireto — reported question

Direct speech:

> QA lead: **"Is the migration done?"** e **"Shall I open a ticket?"**

Relate as duas perguntas em indirect speech.

---

## 8. Corrigir a frase errada — reported speech

Há **três** erros nesta frase de uma ata de reunião. Corrija-os:

> `Product said us that the deadline will not move, and they asked us what did we plan to cut?`

---

## 9. Traduzir PT→EN — retro com modais perfeitos

a) "Deveríamos ter colocado isso atrás de uma feature flag."
b) "Isso poderia ter sido pego por um teste de contrato."
c) "A regressão pode ter vindo do bump da dependência — ainda estou investigando."
d) "Se o alerta tivesse disparado, teríamos pegado o problema em cinco minutos." (use inversão formal com `Had`)

---

## 10. Múltipla escolha — `should` x `should have`

O PR **já foi mergeado e já está em produção** sem feature flag. Qual é o comentário correto na retro?

- **A)** We should add a feature flag.
- **B)** We should have added a feature flag.
- **C)** We should added a feature flag.
- **D)** We should of added a feature flag.

---
---

# Gabarito comentado

## 1. Resposta: **B** — `If the token is expired, the gateway returns 401.`

Zero conditional / real conditional: `if` + present simple + present simple, porque o comportamento é sempre verdade. É o padrão da documentação técnica.

- **A** errada: `will` não entra na cláusula com `if`. Cambridge, "Conditionals: typical errors": *Not: If you will book before April 30th…*
- **C** errada: 2nd conditional (`past simple` + `would`) marca **distância da realidade** — sugere que o token normalmente não expira e que você está imaginando. Isso enfraquece a documentação.
- **D** errada: 3rd conditional descreve um passado impossível e específico; não descreve o comportamento permanente de um sistema.

## 2. Resposta: **`As soon as the tests pass, I'll merge it and cut the release.`**

- `as soon as` é a conjunção de tempo adequada quando o gatilho é imediato e certo de ocorrer. `when` também é aceitável (`When the tests pass, I'll merge it`) — `when` marca que vai acontecer, só não se sabe quando.
- `if` seria pior aqui: implicaria dúvida sobre a passagem dos testes ("se por acaso passarem").
- `pass`, não `will pass`: Cambridge, "Conjunctions: time" — "We don't use `will` after conjunctions referring to future time". *Not: as soon as the tests will pass.*
- `I'll merge` na **principal** — é exatamente onde o `will` deve ficar.

## 3. Resposta: **`If we cached this response, we would save around 200ms per request.`** (ou `we'd save`)

Duas correções:
1. `would cache` → `cached`. O `would` não entra na cláusula condicional. Cambridge: *Not: If you would decide to take the exam…*
2. `will save` → `would save`. Em 2nd conditional a principal leva `would/could/might/should`, nunca `will`. Cambridge, "Conditionals: typical errors": *Not: If you worked harder, you will earn more money.*

Se você quisesse afirmar que isso é o que vai acontecer de fato, a frase inteira viraria 1st conditional: `If we cache this response, we'll save around 200ms per request.` — note que aí **as duas** formas mudam juntas. Misturar os dois níveis é o erro mais comum.

## 4. Resposta: **B** — `If we had rolled back at 14:05, the outage would have been shorter.`

3rd conditional: `if` + past perfect na subordinada, `would have` + participle na principal.

- **A** errada: `would have` na subordinada. Cambridge registra que a forma aparece na fala informal, "but many speakers consider it incorrect" — em RCA escrito, é erro.
- **C** errada: mistura 2nd conditional (`rolled` + `would be`), o que sugere que o rollback ainda é possível. Num post-mortem, o evento já passou e é impossível de mudar.
- **D** errada por duas razões: o sentido fica invertido (`unless` = "if … not"), e Cambridge é explícito de que **não se usa `unless` para condições impossíveis** — *Not: Unless the government had raised food prices…*

## 5. Respostas

a) `once the migration **finishes**` — `once` é conjunção de tempo; sem `will`.
b) `until I **have reviewed**` (ou `until I review`) — `until` é conjunção de tempo; a forma perfeita do presente marca "já ter revisado antes de você fazer squash". O erro a evitar é `until I will review`.
c) `I **will already have rebased**` (ou `I'll have already rebased`) — aqui o `will` está na **principal**, o que é correto: future perfect. ⚠️ verificar: `by the time` funciona como conjunção de tempo (e portanto não aceita `will` na subordinada — `the review lands`, não `will land`), mas não consta na lista fechada de conjunções de tempo da página do Cambridge consultada; a regra se aplica por analogia.
d) `unless the security scan **passes**` — `unless` = "if … not", present simple na sua cláusula (Cambridge). Erro a evitar: `unless the scan doesn't pass` (negação dupla) e `unless if the scan passes`.
e) `after the circuit breaker **closes**` — `after` é conjunção de tempo; sem `will`.

## 6. Resposta modelo

> `Rafael said he had already reverted the commit. He said he couldn't reproduce the bug locally, but that he would pair with Ana today. He also asked me what I had changed in the config the day before.`

Comentários:
- `I've already reverted` → `he had already reverted`: present perfect → past perfect (backshift).
- `I can't reproduce` → `he couldn't reproduce`: `can` → `could`.
- `I will pair` → `he would pair`: `will` → `would` (future-in-the-past).
- `tomorrow` → `the next day` / `the following day`. Como o relato é hoje e "amanhã" dele é hoje, `today` também é natural e preciso — a mudança de marcador é ajuste de referência, não substituição mecânica.
- `What did you change … yesterday?` → `what I had changed … the day before`: past simple → past perfect; `you` → `I` (porque a pergunta foi dirigida a você, o relator); `yesterday` → `the day before`; **ordem de afirmativa** (`what I had changed`, não `what had I changed`) e **sem sinal de interrogação**.
- Se algo dito por Rafael continua válido agora, o backshift é opcional: `Rafael says he can't reproduce it locally` é legítimo (Cambridge: sem backshift quando ainda é verdade / relevante / ainda não aconteceu).

## 7. Respostas

> `The QA lead asked if / whether the migration was done.`
> `She asked whether she should open a ticket.`

- Pergunta *yes/no* → `if` ou `whether`; Cambridge nota que `if` é mais comum. A subordinada fica em **ordem de afirmativa**: `the migration was done`, não `was the migration done`.
- `is` → `was` (present simple → past simple).
- `Shall I…?` em pergunta relatada vira **`should`**, não `would` (Cambridge, tabela de modais: `Shall I open it?` → `She asked if she should open it.`). Esta é a pegadinha da questão — quem decora "shall → would" erra aqui.
- Sem sinal de interrogação em nenhuma das duas.

## 8. Resposta: **`Product told us that the deadline would not move, and they asked us what we planned to cut.`**

Os três erros:
1. `said us` → `told us` (ou `said to us`). Cambridge, "Say or tell?": *Not: he said me* — `say` não aceita objeto indireto sem `to`.
2. `will not move` → `would not move`: backshift `will` → `would`. (Se o prazo **ainda** não mudou e o assunto continua em aberto, `will not move` é defensável pela regra de backshift opcional — mas em ata de reunião registrando o que foi dito, o padrão é `would`.)
3. `what did we plan to cut?` → `what we planned to cut.`: pergunta relatada usa ordem de afirmativa, sem auxiliar `did`, com backshift (`plan` → `planned`) e **sem** sinal de interrogação.

## 9. Respostas

a) `We should have put this behind a feature flag.` — `should have` + participle: era o ideal no passado e não aconteceu (Cambridge, "Should"). Errado: *We should of / We should added.*
b) `That could have been caught by a contract test.` — `could have` + participle = possibilidade no passado (Cambridge, "Could"), aqui na voz passiva, que remove o culpado da frase.
c) `The regression might have come from the dependency bump — I'm still investigating.` — `might have` + participle, porque a causa não está provada. Usar `must have come` afirmaria certeza que você não tem.
d) `Had the alert fired, we would have caught it in five minutes.` — inversão `Had` + sujeito + participle substitui `If the alert had fired` em registro formal (Cambridge, "Conditionals: other expressions"). Note que a inversão **não** leva `if`: *Not: If had the alert fired.*

## 10. Resposta: **B** — `We should have added a feature flag.`

- **A** errada no contexto: `should` simples aponta uma ação ainda executável. Como o código já está em produção sem flag, a recomendação chega tarde e a frase soa como se nada tivesse acontecido.
- **C** errada: modal perfeito exige `have` + participle (Cambridge, "Modality: tense": `modal verb + have + -ed`). `should added` não existe.
- **D** errada: `should of` é grafia incorreta da contração falada `should've`.
- Bônus de tom: `We should have added…` distribui a responsabilidade. `You should have added…` está gramaticalmente correto mas aponta o dedo — em retro, prefira `we` ou a passiva (`a feature flag should have been added`).
