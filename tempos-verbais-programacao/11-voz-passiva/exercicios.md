# Exercícios — voz passiva (passive voice)

Faça sem olhar o gabarito. O gabarito comentado está no fim do arquivo.

---

## 1. Múltipla escolha — doc de API (present simple passivo)

Você está escrevendo a seção "Authentication" da doc pública. Qual frase está correta e no registro adequado?

a) The token validates before the request forwards to the upstream service.
b) The token **is validated** before the request **is forwarded** to the upstream service.
c) The token **is validate** before the request **is forward** to the upstream service.
d) The token **got validated** before the request **got forwarded** to the upstream service.

---

## 2. Múltipla escolha — post-mortem blameless

O post-mortem do incidente de ontem precisa registrar o gatilho **sem apontar a pessoa**. Escolha a melhor frase:

a) Ana pushed a misconfigured feature flag to production at 14:02 UTC.
b) A misconfigured feature flag **was pushed** to production at 14:02 UTC.
c) A misconfigured feature flag **was push** to production at 14:02 UTC.
d) Someone **has pushed** a misconfigured feature flag to production at 14:02 UTC.

---

## 3. Complete a lacuna — changelog (present perfect + future com `will`)

> `GET /v1/orders` ______________ (deprecate) in this release and ______________ (remove) in the next major version.

Complete as duas lacunas na passiva, respeitando os tempos indicados.

---

## 4. Complete a lacuna — post-mortem (past perfect + past continuous)

> The rollback took 20 minutes because the runbook ______________ (not / update) after the previous migration.
> At the same time, the read replica ______________ (rebuild), so we could not fail over.

---

## 5. Corrija a frase errada — release notes

> Two deprecated endpoints was removed and the legacy SDK is no longer support.

Reescreva corretamente e explique as duas correções.

---

## 6. Corrija a frase errada — Slack, relato de incidente

> The deploy was failed at 03:10 and the pod was crashed three times before the alert was fired.

Reescreva. Cuidado: parte da frase está certa.

---

## 7. Converta ativa → passiva (mantendo o tempo verbal)

a) `The scheduler retries failed jobs every five minutes.`
b) `The platform team was migrating the cluster when the incident started.`
c) `We have applied the migration to all six shards.`
d) `By Friday we will have migrated all consumers to v2.`
e) `You must sign every write request with an idempotency key.`

---

## 8. Converta passiva → ativa (e diga qual versão você usaria num action item)

> `The alert routing will be reviewed and the runbook will be updated before the next release.`

---

## 9. Traduza PT → EN

a) "O registro é persistido no S3 e um evento é publicado no tópico."
b) "A migração está sendo aplicada shard por shard."
c) "O alerta não foi roteado para o canal do on-call."
d) "Faz-se deploy duas vezes por dia." (duas soluções: uma passiva, uma ativa)
e) "Acredita-se que a regressão seja causada por uma condição de corrida."

---

## 10. Múltipla escolha — forma a evitar

O time está migrando o cluster há uma semana e você precisa escrever isso no status semanal. Qual opção é a
recomendada por fonte oficial?

a) The cluster **has been being migrated** for a week.
b) The cluster **will be being migrated** for a week.
c) **We have been migrating** the cluster for a week.
d) The cluster **has been migrated** for a week.

---
---

# Gabarito comentado

## 1 — Resposta: **(b)**

`The token is validated before the request is forwarded to the upstream service.`

- **(a) errada**: usa ativa com sujeitos que não são agentes. `The token validates` diz que o *token* valida
  alguma coisa, e `the request forwards` diz que a requisição encaminha algo. Inverte o sentido.
- **(c) errada**: depois de `be` vem o **past participle**, não a base form. `is validate` / `is forward` não
  existem.
- **(d) errada gramaticalmente não é, mas o registro é errado**: get-passive é informal ("especially in
  informal speaking", Cambridge) e aqui também muda o tempo para passado. Doc de API pede
  `be + past participle` no present simple.

## 2 — Resposta: **(b)**

`A misconfigured feature flag was pushed to production at 14:02 UTC.`

- **(a) errada para o objetivo**: gramaticalmente perfeita, mas nomeia a pessoa — é exatamente o que um
  post-mortem blameless evita. Use quando quiser deixar o agente explícito, não aqui.
- **(c) errada**: `was push` — falta o particípio (`pushed`).
- **(d) errada em duas frentes**: `someone` é um agente vago que a passiva existe justamente para eliminar; e
  present perfect (`has pushed`) não combina com o tempo específico `at 14:02 UTC`, que exige past simple.

## 3 — Resposta

> `GET /v1/orders` **has been deprecated** in this release and **will be removed** in the next major version.

- `has been deprecated` = present perfect passivo (`have/has been + PP`): evento com efeito válido agora.
- `will be removed` = futuro passivo (`will be + PP`).
- Erros comuns: `has deprecated` (isso diria que o endpoint depreciou algo), `will be remove` (falta o
  particípio), `is deprecated in this release` (perde a ligação com o evento do release; `is deprecated` é
  estado atual, aceitável em outra frase, mas não com "in this release").

## 4 — Resposta

> The rollback took 20 minutes because the runbook **had not been updated** after the previous migration.
> At the same time, the read replica **was being rebuilt**, so we could not fail over.

- `had not been updated` = past perfect passivo (`had been + PP`), para o que já era verdade antes do rollback.
- `was being rebuilt` = past continuous passivo (`was/were being + PP`), ação em curso no momento passado.
- Erros comuns: `had not updated` (diria que o runbook não atualizou algo); `was rebuilt` (perde o "estava em
  curso"); `was being rebuild` (falta particípio).

## 5 — Resposta

> Two deprecated endpoints **were** removed and the legacy SDK is no longer **supported**.

1. `was` → `were`: o `be` da passiva concorda com o sujeito plural `two deprecated endpoints`.
2. `support` → `supported`: depois de `be` vem o particípio. `is no longer supported` é a forma padrão de
   changelog.

## 6 — Resposta

> The deploy **failed** at 03:10 and the pod **crashed** three times before the alert **was fired**.

- `was failed` e `was crashed` estão errados: nesse sentido `fail` e `crash` são **intransitivos** (não têm
  objeto), e Cambridge é explícito: "We can’t make passive forms from verbs which do not have objects
  (intransitive verbs)" — `Not: The parcel was arrived…`.
- `was fired` está **correto**: `fire an alert` é transitivo (algo dispara o alerta), então a passiva é
  legítima e útil aqui, porque o agente (o Alertmanager) é óbvio.

## 7 — Respostas

a) `Failed jobs are retried every five minutes.` — present simple passivo; o agente (`the scheduler`) pode ser
   omitido porque é óbvio, ou entrar como `by the scheduler` se importar.
b) `The cluster was being migrated when the incident started.` — past continuous passivo (`was being + PP`).
c) `The migration has been applied to all six shards.` — present perfect passivo (`has been + PP`).
d) `By Friday all consumers will have been migrated to v2.` — future perfect passivo (`will have been + PP`).
e) `Every write request must be signed with an idempotency key.` — modal passivo (`must be + PP`). Note o
   `with`: a chave é instrumento, não agente. Cuidado: aqui a ativa (`You must sign…`) é *melhor* em doc,
   porque diz quem tem a obrigação — a passiva é aceitável, mas apaga o "you".

## 8 — Resposta

Ativa: `We will review the alert routing and update the runbook before the next release.`

Num **action item** de post-mortem, nenhuma das duas serve como está: o item precisa de dono e prazo.
Escreva `@leo will review the alert routing (due Friday)` e `@ana will update the runbook (due Friday)`.
Esse é o caso clássico de "quando NÃO usar a passiva": ela esconde a responsabilidade que é justamente a
informação essencial do follow-up.

## 9 — Respostas

a) `The record is persisted to S3 and an event is published to the topic.`
   Erro comum: `The record persists to S3` (sem `be`, virou ativo com sentido diferente).
b) `The migration is being applied shard by shard.`
   Erro comum: `is being apply` / `is applying` (a segunda diria que a migração aplica algo).
c) `The alert was not routed to the on-call channel.`
   Erro comum: `was not route`; ou `did not route`, que muda o sentido para "o alerta não roteou".
d) Passiva: `Deploys are made twice a day.` Ativa: `We deploy twice a day.`
   Erro comum: traduzir o "se" apassivador do português como `it`: ❌ `It deploys twice a day.` — `it` fantasma
   não existe nessa função em inglês.
e) `The regression is believed to be caused by a race condition.`
   Passiva de reporting verb (`believe`) + `by + agente`. Erro comum: `It is believed that the regression is
   caused for a race condition` — o agente entra com `by`, não `for` (a versão com `It is believed that…`
   também é válida, mas mais longa).

## 10 — Resposta: **(c)**

`We have been migrating the cluster for a week.`

- **(a) errada (a evitar)**: `has been being + PP` é a passiva do perfect continuous, e o Cambridge diz
  explicitamente: "We don’t often use perfect continuous forms (have/has been being + -ed form) in a passive
  structure. We usually find a way to reword sentences like this", marcando
  `The house has been being renovated for almost a year` como *not common*.
- **(b) errada**: `will be being + PP` não consta da tabela oficial de formas passivas do Cambridge (a linha de
  contínuo passivo com modal traz só `could / may / must be being`); além disso o tempo está errado, pois a
  ação já começou.
- **(d) errada de sentido**: `has been migrated for a week` sugere migração concluída, não em andamento
  ("está migrado há uma semana").
- Alternativa passiva aceitável, se você precisa de sujeito não humano:
  `The cluster migration has been in progress for a week.`
