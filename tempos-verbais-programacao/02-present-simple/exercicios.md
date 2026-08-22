# Exercícios — Present simple

10 questões. Gabarito comentado no fim do arquivo. Não olhe antes de tentar.

---

## 1. Múltipla escolha — comportamento de sistema em docs

Você está escrevendo a referência de uma API. Qual frase entra na documentação?

- a) *The endpoint is returning `429` when the rate limit is exceeded.*
- b) *The endpoint return `429` when the rate limit is exceeded.*
- c) *The endpoint returns `429` when the rate limit is exceeded.*
- d) *The endpoint returned `429` when the rate limit is exceeded.*

## 2. Complete as lacunas — sequência de passos numa RFC

Use o present simple dos verbos entre parênteses.

> First the client ______ (send) the request to the gateway. The gateway ______ (verify) the signature, then the dispatcher ______ (push) the job onto the queue, and the worker ______ (process) it asynchronously. If the handler ______ (throw), the job ______ (go) to the dead-letter queue.

## 3. Corrija a frase — code review

> `This helper don't validate the input, and it doesn't returns an error either.`

## 4. Complete com `do` ou `does` (ou, se não couber auxiliar, conjugue o verbo entre parênteses) — Slack

- a) ______ the worker retry on 5xx?
- b) Who ______ (own) the payments service?
- c) ______ you know why the build ______ not fail locally?
- d) Why ______ the migration take so long on staging?

## 5. Múltipla escolha — pergunta em code review

- a) *Does this function mutates the input array?*
- b) *Does this function mutate the input array?*
- c) *Do this function mutate the input array?*
- d) *Is this function mutate the input array?*

## 6. Ordene as palavras — advérbio de frequência

Monte a frase, todas as palavras exatamente uma vez:

- a) `retries / worker / failed / the / always / jobs`
- b) `retry / it / on / always / 4xx / doesn't`
- c) `green / by / is / pipeline / usually / noon / the`

## 7. Corrija a frase — post-mortem descrevendo o sistema atual

> `Under load, the connection pool is saturating and every new request is waiting for a free connection. The pool is containing 20 connections by default.`

(Considere que você está descrevendo o **comportamento permanente** do sistema, não o incidente em curso.)

## 8. Traduza PT → EN — comentário de código

> "Essa função altera o array de entrada. Ela não cria uma cópia, então passe um clone se você precisar do original."

## 9. Traduza PT → EN — standup

> "Eu geralmente reviso PRs depois da daily. Esse ticket depende da mudança de schema, então eu não começo até aquele PR ser mergeado."

## 10. Escolha e justifique — simple x continuous

Qual das duas cabe em cada situação?

- a) Mensagem no canal de incidente, agora, 14h07: *Checkout `returns` / `is returning` 500 for every request.*
- b) Docs da API: *This endpoint `returns` / `is returning` a paginated list.*
- c) Standup, sobre a sua semana: *I `work` / `'m working` on the retry logic this sprint.*
- d) Resposta em entrevista técnica sobre sua stack: *I `work` / `'m working` mainly with Go.*

---
---

# Gabarito comentado

## 1. Resposta: **c** — *The endpoint **returns** `429`…*

Contrato de API é fato permanente, e fato permanente é present simple ([Cambridge: general truths and facts](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).

- **a** está errada de registro, não de gramática: `is returning` marca algo **temporário**, que se espera que mude — Cambridge contrasta exatamente assim (`She lives` permanente × `She's living` temporário). Numa doc, isso sugere "está devolvendo 429 agora, por acaso".
- **b** esqueceu o `-s` de terceira pessoa: `the endpoint` = `it`.
- **d** joga o contrato para o passado; serve para post-mortem (*the endpoint returned 429 during the incident*), não para referência.

## 2. Respostas: **sends, verifies, pushes, processes, throws, goes**

Uso: série de ações uma depois da outra, com `first… then…` ([Cambridge: stories and commentaries](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).
Ortografia ([Cambridge: present simple spelling](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)):

- `verify` → consoante + `y` → `verif` + `ies` = **verifies** (não *verifys*).
- `push` → termina em `-sh` → **pushes**.
- `process` → termina em `-ss` → **processes**.
- `throw` → regular → **throws**.
- `go` → irregular → **goes** (não *gos*).
- `the client / the gateway / the dispatcher / the worker / the handler / the job` são todos singulares: todos levam `-s`.

## 3. Correção: **`This helper doesn't validate the input, and it doesn't return an error either.`**

Dois erros clássicos numa frase:

- `don't` → **`doesn't`**: o sujeito é `this helper` (= `it`), terceira pessoa do singular ([British Council](https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/present-simple)).
- `doesn't returns` → **`doesn't return`**: depois de `do/does`, o verbo principal fica na forma base. O `-s` já está no auxiliar (`does`); marcá-lo duas vezes é erro.

## 4. Respostas: **a) Does · b) owns (sem auxiliar) · c) Do … does · d) does**

- **a)** `the worker` = `it` → **Does** the worker **retry**…? (verbo na forma base).
- **b)** `who` é o **sujeito** da pergunta, então não se usa `do/does` e o verbo leva `-s`: **Who owns the payments service?** British Council: *Who **lives** in London?*. Escrever *Who does own…* só é aceitável como ênfase enfática, não como pergunta neutra.
- **c)** **Do** you know why the build **does** not fail locally? — `you` → `do`; `the build` → `does`. Note que a segunda parte é uma oração subordinada, então a ordem é `sujeito + does not + verbo`, não `does the build not…`.
- **d)** `the migration` = `it` → **does**.

## 5. Resposta: **b** — *Does this function mutate the input array?*

- **a** repete a marca de terceira pessoa em `does` **e** em `mutates`. Só o auxiliar leva a marca.
- **c** usa `do` com sujeito de terceira pessoa singular (`this function`).
- **d** usa `be` como se fosse auxiliar de pergunta do present simple. `Is this function mutating…?` seria gramatical, mas mudaria o sentido para "está fazendo isso agora"; para perguntar sobre o comportamento do código, o simple é o certo.

## 6. Respostas

- **a) `The worker always retries failed jobs.`** — advérbio de frequência em mid position, entre sujeito e verbo principal ([Cambridge: adverbs position](https://dictionary.cambridge.org/us/grammar/british-grammar/adverbs-and-adverb-phrases-position)). *Always the worker retries…* está errado: `always`, `ever` e `never` normalmente não vão em posição inicial (Cambridge: **Not:** *Never I could swim fast*).
- **b) `It doesn't always retry on 4xx.`** — havendo auxiliar, o advérbio vem **depois** do primeiro auxiliar. *It always doesn't retry* inverte a negação e soa errado.
- **c) `The pipeline is usually green by noon.`** — com `be` como verbo principal, o advérbio vem **depois** do `be`. *The pipeline usually is green* só se usa com ênfase.

## 7. Correção: **`Under load, the connection pool saturates and every new request waits for a free connection. The pool contains 20 connections by default.`**

- `is saturating` / `is waiting` → **`saturates`** / **`waits`**: o enunciado pede o comportamento permanente do sistema sob carga, ou seja, fato geral. O continuous descreveria o incidente acontecendo naquele minuto — legítimo no canal de incidente (*the pool is saturating right now*), não na seção "how the system behaves" do post-mortem.
- `is containing` → **`contains`**: `contain` é verbo de estado e normalmente não vai para o continuous — Cambridge marca *Each chapter is containing…* como errado ([present simple or present continuous?](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-or-present-continuous)).
- `every new request` é singular (`every + substantivo singular`) → `waits`, com `-s`.

## 8. Tradução: **`This function mutates the input array. It doesn't create a copy, so pass a clone if you need the original.`**

- `mutates` e `doesn't create`: comportamento permanente da função → present simple.
- `doesn't create`, não *doesn't creates*.
- `pass` no **imperativo**, forma base sem `to` ([Cambridge: imperative clauses](https://dictionary.cambridge.org/grammar/british-grammar/imperative-clauses-be-quiet)) — em comentário de código o imperativo é o registro esperado, como em instruções.
- `if you need`: present simple depois de `if`, mesmo se referindo a algo futuro.
- Errado: *This function is mutating the input array* (sugere temporário); *Please to pass a clone* (imperativo não leva `to`).

## 9. Tradução: **`I usually review PRs after standup. This ticket depends on the schema change, so I don't start until that PR is merged.`**

- `usually` em mid position: `I usually review`, não *I review usually*.
- `depends`: `this ticket` = `it`, terceira pessoa do singular. Esquecer o `-s` em `depend` é um dos erros mais frequentes.
- `I don't start`: `I` → `don't`, nunca *doesn't*.
- `until that PR is merged`: present simple em oração subordinada com valor futuro (mesma regra de `when`, `as soon as`, `before` — Cambridge: *I'll call you when I **get** there*, **not** *when I'll get there*).

## 10. Respostas

- **a) `is returning`** — evento em progresso no momento da fala, e anômalo/temporário; Cambridge lista "events at the time of speaking" e "temporary states" como usos do present continuous.
- **b) `returns`** — contrato documentado, fato permanente.
- **c) `'m working`** — "nesta sprint" é um recorte temporário; Cambridge: continuous para estados temporários e eventos repetidos que consideramos temporários (*She's working a lot in London at the moment*).
- **d) `work`** — sua stack habitual é um fato geral considerado verdadeiro e permanente no presente (Cambridge: *I really **love** my job*). *I'm working mainly with Go* daria a entender "só neste momento da minha vida", que não é o que você quer dizer numa entrevista sobre seu perfil.
