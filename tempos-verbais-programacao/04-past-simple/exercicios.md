# Exercícios — Past simple

10 questões. Tipos: múltipla escolha (MC), completar a lacuna (LAC), corrigir a frase errada (COR) e traduzir PT→EN (TRAD). Gabarito comentado no fim.

---

## 1. (MC) Standup

Você abre o daily. Qual frase está correta?

- **a)** Yesterday I have finished the retry logic for the webhook consumer.
- **b)** Yesterday I finished the retry logic for the webhook consumer.
- **c)** Yesterday I was finishing the retry logic for the webhook consumer.
- **d)** Yesterday I did finished the retry logic for the webhook consumer.

---

## 2. (MC) Blocker no standup

- **a)** I didn't finished the migration because staging was down.
- **b)** I not finished the migration because staging was down.
- **c)** I didn't finish the migration because staging was down.
- **d)** I didn't finish the migration because staging didn't be up.

---

## 3. (LAC) Timeline de incidente

Complete com o past simple do verbo entre parênteses.

```
14:32 UTC — The pipeline ______ (promote) build 4821 to production.
14:35 UTC — Error rates ______ (go) from 0.2% to 41%.
14:37 UTC — The on-call engineer ______ (get) paged and ______ (begin) the investigation.
14:44 UTC — We ______ (find) a missing index on `orders.tenant_id`.
14:51 UTC — We ______ (roll back) to build 4820 and error rates ______ (drop) to baseline.
```

---

## 4. (LAC) Ortografia do `-ed`

Escreva o past simple de cada verbo e diga qual regra de ortografia se aplica:

1. `deploy` → ______
2. `merge` → ______
3. `retry` → ______
4. `drop` → ______
5. `commit` → ______
6. `visit` → ______

---

## 5. (COR) Irregulares no changelog

Corrija as três frases:

1. `In 2.4.0 we breaked the public API of the SDK.`
2. `CI builded the image in 90 seconds.`
3. `I setted the cache TTL to 60 seconds and readed the logs again.`

---

## 6. (MC) Pergunta no code review

Você quer perguntar por que a pessoa escolheu uma fila em vez de um cron job.

- **a)** Why did you chose a queue instead of a cron job?
- **b)** Why you chose a queue instead of a cron job?
- **c)** Why did you choose a queue instead of a cron job?
- **d)** Why did you choosed a queue instead of a cron job?

---

## 7. (COR) Present perfect x past simple

Corrija o que estiver errado. Uma das frases está **certa** — identifique qual.

1. `I have deployed the hotfix yesterday.`
2. `I haven't reviewed your PR yet.`
3. `We didn't ship the feature yet.`
4. `The alert has fired two hours ago.`

---

## 8. (MC) `used to`, `be used to` e `would`

Contexto: hoje o time faz deploy várias vezes ao dia; antes, uma vez por mês. Qual frase expressa isso corretamente?

- **a)** We are used to deploy once a month.
- **b)** We use to deploy once a month.
- **c)** We used to deploy once a month.
- **d)** We would be a monthly-release team.

---

## 9. (TRAD) Post-mortem — PT → EN

Traduza:

1. "Não detectamos o problema mais cedo porque o limiar do alerta estava em cinco minutos."
2. "O consumidor perdeu a conexão, tentou três vezes e então descartou a mensagem."
3. "A causa raiz foi um índice ausente; as duas réplicas estavam fora de sincronia."

---

## 10. (TRAD) Entrevista técnica + Slack — PT → EN

Traduza:

1. "Na minha última empresa eu construí um serviço que atendia cerca de 3.000 requisições por segundo."
2. "Você rodou a migração no staging antes de fazer o merge?"
3. "Dividi o PR em dois commits: o primeiro renomeou o módulo, o segundo adicionou o novo handler."

---
---

# Gabarito comentado

## 1. Resposta: **b)** `Yesterday I finished…`

`yesterday` é marcador de **tempo definido no passado** e, por isso, exige past simple. Cambridge é explícito nesse contraste: "*We met in January 1975.* Not: *We have met in January 1975.*"

- **a) errada** — present perfect (`have finished`) é para "tempo até agora"; não combina com `yesterday`.
- **c) errada** — past continuous descreve evento de fundo em andamento. Cambridge lista como erro típico usar past continuous para evento concluído em hora específica ("*I called her office at 4 o'clock yesterday afternoon.* Not: *I was calling…*"). No standup você reporta algo **concluído**.
- **d) errada** — `did finished` duplica a marca de passado. O `did` enfático existe (`I did finish it`), mas sempre com **base form**.

## 2. Resposta: **c)** `I didn't finish the migration because staging was down.`

Negativa = `didn't` + **base form**. E `be` faz negativa com `wasn't`, nunca com `did`.

- **a) errada** — `didn't finished`: dupla marca de passado. Este é o erro mais frequente de falante de português no standup.
- **b) errada** — verbo pleno em inglês não nega com `not` sozinho; precisa do auxiliar `did`.
- **d) errada** — `didn't be` não existe. O correto é `wasn't up` / `was down`.

## 3. Respostas

```
promoted  |  went  |  got … began  |  found  |  rolled back … dropped
```

- `promote` termina em `-e` → só `+d` = `promoted`.
- `go → went` (irregular).
- `get → got`; `begin → began` (irregulares).
- `find → found` (irregular).
- `roll back → rolled back` (regular; o `back` é partícula e não muda). `drop` é monossílabo vogal+consoante → dobra: `dropped`.

Observe que a leitura da timeline segue a ordem escrita: Cambridge — "the first one mentioned in the past simple happened first and the second one happened next".

## 4. Respostas

| Verbo | Past simple | Regra |
| --- | --- | --- |
| `deploy` | **deployed** | vogal + `-y` → só `+ -ed`. Não vira `deployd` nem `deploied`. |
| `merge` | **merged** | termina em `-e` → só `+ d`. |
| `retry` | **retried** | consoante + `-y` → `-y` vira `i` + `-ed`. |
| `drop` | **dropped** | monossílabo com uma vogal + consoante → dobra a consoante final. |
| `commit` | **committed** | polissílabo com **última sílaba tônica** (com·**mit**) → dobra. |
| `visit` | **visited** | polissílabo com tônica na **primeira** sílaba (**vis**·it) → **não** dobra. Cambridge: "Not: *visitting*". |

## 5. Respostas

1. ✅ `In 2.4.0 we broke the public API of the SDK.` — `break → broke → broken`. `breaked` não existe.
2. ✅ `CI built the image in 90 seconds.` — `build → built → built`.
3. ✅ `I set the cache TTL to 60 seconds and read the logs again.` — `set → set → set` (forma escrita não muda; `setted` não existe) e `read → read` (escrita igual, pronúncia muda de /riːd/ para /red/; `readed` não existe). Aqui `read` está no passado porque está coordenado com `set` na mesma sequência.

## 6. Resposta: **c)** `Why did you choose a queue instead of a cron job?`

`did` + **base form** — inclusive em pergunta com palavra interrogativa (`why`, `when`, `how`).

- **a) errada** — `did you chose`: dupla marca de passado.
- **b) errada** — falta o auxiliar. `Why you chose…` não é pergunta bem formada em inglês padrão.
- **d) errada** — `choosed` não existe: `choose → chose → chosen`.

## 7. Respostas

A frase **correta é a 2** (`I haven't reviewed your PR yet.`).

1. ❌ → ✅ `I deployed the hotfix yesterday.` — `yesterday` é tempo definido no passado; não aceita present perfect.
2. ✅ correta — `yet` significa "até agora", período ainda aberto → present perfect.
3. ❌ → ✅ `We haven't shipped the feature yet.` — mesmo motivo. Cambridge lista exatamente esse erro: "*I haven't paid my electricity bill yet.* Not: *I didn't pay my electricity bill yet.*"
4. ❌ → ✅ `The alert fired two hours ago.` — Cambridge, verbete *Ago*: "We normally use ago with the past simple. We don't use it with the present perfect: *I received his letter four days ago.* Not: *I have received his letter four days ago.*"

## 8. Resposta: **c)** `We used to deploy once a month.`

`used to` + base form: hábito passado que não é mais verdade — exatamente o contraste "antes uma vez por mês, hoje várias vezes ao dia".

- **a) errada** — `be used to` significa "estar acostumado a" e pede substantivo/pronome/`-ing`. Cambridge marca explicitamente como erro, para o sentido de hábito passado: "Not: *We are used to go…*". Se você quisesse dizer "estamos acostumados a fazer deploy", seria `We're used to deploying`.
- **b) errada** — a forma é invariável `used to`; Cambridge lista "*We use to go…*" entre as formas erradas.
- **d) errada** — `would` não descreve **estado**. Cambridge: "We can't use would in this way to talk about states. In these cases, we say used to instead of would." Além disso, "ser um time de release mensal" é estado, não ação repetida.

## 9. Respostas sugeridas

1. `We didn't detect the problem earlier because the alert threshold was set to five minutes.`
   - `didn't detect` (base form após `didn't`); `was set` descreve o estado da configuração.
2. `The consumer lost the connection, retried three times, and then dropped the message.`
   - Três past simples em cadeia = a ordem escrita é a ordem dos fatos. `lose → lost` (irregular), `retry → retried` (consoante + y), `drop → dropped` (dobra).
3. `The root cause was a missing index; both replicas were out of sync.`
   - `was` para sujeito singular (`the root cause`), `were` para plural (`both replicas`). Errar aqui (`was out of sync` para `replicas`) é a pegadinha clássica.

## 10. Respostas sugeridas

1. `At my last company I built a service that handled about 3,000 requests per second.`
   - `build → built` (irregular). `handled` no past simple porque a descrição se refere ao período em que você estava lá — período fechado. Alternativa aceitável: `…a service that used to handle about 3,000 requests per second`, se quiser marcar "e hoje não é mais assim".
2. `Did you run the migration on staging before you merged?`
   - `Did` + **base form** `run` (não `Did you ran`); `merged` no past simple na oração com `before`.
3. `I split the PR into two commits: the first one renamed the module, the second one added the new handler.`
   - `split → split → split`: forma escrita idêntica. `renamed` (termina em `-e` → só `+d`) e `added` (regra geral).
