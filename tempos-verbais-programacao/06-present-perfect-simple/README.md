---
topico: Present perfect simple (presente perfeito)
peso: 10%
pre_requisitos:
  - 01 Fundamentos
  - 04 Past simple
tempo_estimado: 3h30
atualizado_em: 2026-08-01
---

# Present perfect simple (presente perfeito)

## Por que isso importa

É o tempo verbal do **"está pronto"**. Quando você abre um pull request (PR), escreve
`I've pushed the fix` — a ação aconteceu no passado, mas o que importa é o **resultado
agora**: o commit está lá, o reviewer pode olhar. Quando o CI quebra, o bot diz
`the build has failed` — não interessa o minuto exato, interessa que está vermelho.
E em entrevista técnica em inglês, `I've worked with Kafka for three years` é a única
forma correta de dizer "trabalho com Kafka há três anos": past simple aqui soa como
se você tivesse parado. Errar isso muda o significado, não só o estilo.

## Conceitos-chave

### 1. Forma: have/has + past participle (particípio passado)

`I have pushed` / `she has merged` / `the build has failed`.
O verbo auxiliar (auxiliary verb) `have`/`has` carrega a pessoa; o particípio nunca muda.
Cambridge descreve a forma como `have/has` + a forma `-ed` do verbo (para regulares);
irregulares usam a terceira forma (`write → written`, `break → broken`).

- **Quando usar**: sempre que a ação passada tiver ligação com o presente.
- **Quando NÃO usar**: quando você está narrando *quando* aconteceu. Aí é past simple.

### 2. Past events, present results (ação passada com resultado agora)

Uma ação única no passado cujo efeito você ainda vê.
`I've pushed the fix.` (o commit está no branch agora)
`The build has failed.` (está vermelho agora)
`I've addressed all the review comments.` (o PR está pronto para nova revisão)

- **Quando usar**: descrição de PR, resposta a code review, status em Slack, changelog
  de "o que já está feito".
- **Quando NÃO usar**: quando você diz o momento (`I pushed the fix yesterday`) ou quando
  está contando a sequência de um post-mortem (`the pod restarted, then the queue backed up`).

### 3. Experiences (experiência de vida, sem tempo definido)

Cambridge: usamos o present perfect simple para falar de experiências até agora — **o tempo
da experiência não é importante**.
`I've worked with Kafka.` `I've never used Terraform in production.`

- **Quando usar**: entrevista técnica, seção de skills, "já mexi nisso?".
- **Quando NÃO usar**: quando a experiência está datada e encerrada
  (`I worked with Kafka at my previous company` — empresa anterior = período terminado).

### 4. Unfinished time / for e since (situação que começou no passado e continua)

`I've been on this team for two years.` `We've used this API since 2023.`
A situação **não terminou** — é isso que o present perfect marca.

- **Quando usar**: tempo de casa, tempo de experiência, quanto tempo o bug está aberto.
- **Quando NÃO usar**: se acabou. `I worked there for two years` = não trabalho mais.

### 5. Recent completed events: just / recently

Evento terminado no passado **muito recente**, sem hora especificada.
`I've just rebased on main.` `We've recently migrated to Postgres 16.`

- **Quando usar**: avisar em Slack o que você acabou de fazer.
- **Quando NÃO usar**: junto de hora exata (`I've just pushed at 3pm` ✗).

### 6. already / yet / still

- `already` = já está feito, muitas vezes antes do esperado: `I've already fixed that.`
- `yet` = esperado, mas ainda não aconteceu; **principalmente em pergunta e negativa**:
  `I haven't reviewed it yet.` / `Has the pipeline finished yet?`
- `still` + negativa = era esperado que já tivesse mudado, e não mudou:
  `The build still hasn't passed.`

- **Quando NÃO usar**: `already` em negativa é bem menos comum que `yet`/`still`
  (Cambridge). Para "ainda não", use `yet` ou `still ... not`.

### 7. ever / never

`ever` = "em algum momento", quase só em **pergunta** (e depois de superlativo):
`Have you ever debugged a race condition?` / `That's the worst outage we've ever had.`
`never` = negativa. `I've never worked with gRPC.`

- **Quando NÃO usar**: `never` já é negativo — não combine com `not`
  (`I haven't never used it` ✗).

### 8. Negativa e interrogativa

Negativa: `have/has` + `not` + particípio → `I haven't merged it.` / `It hasn't deployed.`
Pergunta: `Have/Has` + sujeito + particípio → `Have you deployed it?` / `Has the job run?`
Pergunta negativa: `Haven't you pushed it yet?`

### 9. Incompatibilidade com marcador de tempo terminado

British Council é explícito: **não** usamos present perfect com advérbios de tempo passado
terminado — `yesterday`, `last week/month/year`, `in 2017`, `when I was younger`.
`I have seen that film yesterday` está errado.
Motivo: o present perfect liga o passado ao **agora**; um marcador fechado (`last sprint`)
fecha a janela de tempo e obriga o past simple.
Mas funciona com janelas **não terminadas**: `today`, `this week`, `this sprint`, `this year`.

### 10. Diferença britânico x americano

Cambridge: "The present perfect is less common in AmE than BrE" — falantes de inglês
americano frequentemente usam past simple onde o britânico usa present perfect,
**especialmente com `already` e `yet`**: `Did they pick the golf team yet?` (AmE) vs
`Have they picked the golf team yet?` (BrE).
Oxford acrescenta: isso é muito mais comum na fala do que na escrita, e **parte dos
americanos não considera aceitável nem na fala**. E `just`: BrE usa com perfect
(`I've just had some bad news`), AmE frequentemente com past simple (`I just got some bad news`).
Também: em negativa, AmE usa `in + período` onde BrE prefere `for`
(`I haven't talked to my brother in three years`).

> **Recomendação prática**: em texto escrito de trabalho (PR, changelog, RFC, doc),
> use present perfect. É aceito nas duas variantes.

## Comparações que confundem

| Par | Regra | Certo | Errado / muda o sentido |
|---|---|---|---|
| **present perfect x past simple** | past simple = tempo definido no passado; present perfect = tempo até agora, resultado no presente | `I've fixed the leak.` (está corrigido) / `I fixed the leak last Friday.` | `I have fixed the leak last Friday.` ✗ |
| **present perfect x past simple (experiência)** | present perfect = experiência sem data; past simple = episódio datado | `I've worked with Kafka.` / `I worked with Kafka in 2023.` | `I have worked with Kafka in 2023.` ✗ |
| **for x since** | `for` = **período** de tempo; `since` = **ponto** de partida no tempo | `for three years`, `for two sprints` / `since 2023`, `since Monday`, `since I joined` | `since three years` ✗ / `for 2023` ✗ |
| **already x yet** | `already` = aconteceu (às vezes antes do esperado); `yet` = esperado mas não aconteceu | `I've already deployed it.` / `I haven't deployed it yet.` | `I've deployed it yet.` ✗ (afirmativa com `yet` não funciona nesse sentido) |
| **yet x still** | `yet` = ainda não, neutro; `still` + negativa = já devia ter mudado (impaciência) | `The CI hasn't finished yet.` / `The CI still hasn't finished.` | — |
| **already x still** | `already` = já ocorreu; `still` = continua sendo verdade | `The bug has already been fixed.` / `The bug is still open.` | `The bug has still been fixed.` ✗ |
| **ever x never** | `ever` = pergunta / superlativo; `never` = negativa | `Have you ever used it?` / `I've never used it.` | `I've ever used it.` ✗ |
| **have been x have gone** | `have been to` = foi e voltou; `have gone to` = foi e não voltou | `I've been to the datacenter twice.` / `She's gone to the client's office.` | — |

## Números e limites

| Item | Detalhe | Fonte |
|---|---|---|
| Formas do auxiliar | **2**: `have` (I, you, we, they) e `has` (she, he, it) | Cambridge, *Present perfect simple: form* |
| Contrações afirmativas | `’ve` (I've, you've, we've, they've) e `’s` (she's, he's, it's) | Cambridge, *Present perfect simple: form* |
| Contrações negativas | `haven’t` e `hasn’t` (formas longas: `have not`, `has not`) | Cambridge, *Present perfect simple: form* |
| Pergunta | `Have/Has` + sujeito + particípio; negativa: `Haven’t/Hasn’t` + sujeito + particípio | Cambridge, *Present perfect simple: form* |
| Posição de `already` | mid position: entre sujeito e verbo principal, ou **depois do primeiro auxiliar** → `I've already made the coffee`. Nunca entre verbo e objeto direto (`I've made already the coffee` ✗). Pode ir ao fim para ênfase | Cambridge, *Already* |
| Posição de `yet` | depois do verbo principal / no fim: `I haven't finished yet` | Cambridge, *Already, still or yet?* |
| Posição de `still` | **depois do sujeito**, antes do auxiliar: `I still haven't finished` | Cambridge, *Already, still or yet?* |
| Posição de `never` | entre `have` e o verbo principal: `I have never travelled alone` (não `I never have travelled` ✗) | Cambridge, *Word order: never* |
| Posição de `just` | entre o auxiliar e o particípio: `I've just decided…` | Cambridge, *Just* |
| Marcadores **compatíveis** | `just`, `only just`, `recently`, `already`, `yet` (pergunta/negativa), `ever` (pergunta), `never`, `before`, `in my life`, `so far`, `up to now`, `until now`, `since`, `for`, `How long…?`, `the first time`, `today`, `this week/month/year` | Cambridge, *Present perfect simple: uses*; British Council, *Present perfect* |
| Marcadores **incompatíveis** | `yesterday`, `last week/month/year`, `in 2017` (qualquer ano fechado), `when I was younger`, `two weeks ago` (qualquer `… ago`), `in January 1975` | British Council, *Present perfect*; Cambridge, *Past simple or present perfect?* |
| `since` + oração | depois de `since` cabe past simple **ou** present perfect: `They haven't received any junk mail since they moved house` / `… since they've moved house` | Cambridge, *Since* |
| BrE x AmE | present perfect é **menos comum** em AmE; AmE usa past simple com `already`/`yet`/`just`. ⚠️ verificar: sem número oficial de frequência — Cambridge e Oxford descrevem qualitativamente | Cambridge, *British and American English*; Oxford, *yet* (nota British/American) |

## Frases prontas para o trabalho

| Contexto | Inglês | Português |
|---|---|---|
| Descrição de PR | **I've pushed the fix for the null-pointer crash on checkout.** | Subi a correção do crash de null pointer no checkout. |
| Descrição de PR | **I've added integration tests for the retry logic.** | Adicionei testes de integração para a lógica de retry. |
| Descrição de PR | **I've bumped the SDK to 4.2 and updated the lockfile.** | Atualizei o SDK para 4.2 e atualizei o lockfile. |
| Descrição de PR | **I haven't touched the migration files yet — that's coming in a follow-up PR.** | Ainda não mexi nos arquivos de migration — isso vem num PR separado. |
| Resposta a code review | **I've addressed all the review comments.** | Resolvi todos os comentários da revisão. |
| Resposta a code review | **Good catch — I've extracted that into a helper.** | Boa observação — extraí isso para um helper. |
| Resposta a code review | **I've already refactored that block, could you take another look?** | Já refatorei esse bloco, pode dar outra olhada? |
| Resposta a code review | **I haven't renamed the variable yet, I'll do it in the next commit.** | Ainda não renomeei a variável, faço no próximo commit. |
| Status em Slack | **Heads up: the build has failed on main.** | Atenção: o build quebrou na main. |
| Status em Slack | **I've just deployed to staging — please don't push for the next 10 minutes.** | Acabei de fazer deploy em staging — por favor não subam nada nos próximos 10 minutos. |
| Status em Slack | **The pipeline still hasn't finished, I'll ping you when it's green.** | O pipeline ainda não terminou, te chamo quando ficar verde. |
| Status em Slack | **Has anyone reviewed my PR yet?** | Alguém já revisou meu PR? |
| Status em Slack | **I've been blocked on this since Monday — I need access to the staging DB.** | Estou travado nisso desde segunda — preciso de acesso ao banco de staging. |
| Standup / daily | **I've finished the auth refactor and I've started on the rate limiter.** | Terminei o refactor de auth e comecei o rate limiter. |
| Entrevista técnica | **I've worked with Kafka for three years.** | Trabalho com Kafka há três anos. |
| Entrevista técnica | **I've never used Terraform in production, but I've read the docs.** | Nunca usei Terraform em produção, mas li a documentação. |
| Entrevista técnica | **Have you ever led a migration this large?** | Você já liderou uma migração desse tamanho? |
| Post-mortem | **We've since added an alert on queue depth.** | Desde então adicionamos um alerta na profundidade da fila. |
| Documentação / RFC | **This endpoint has been deprecated. Use `/v2/orders` instead.** | Este endpoint foi descontinuado. Use `/v2/orders`. |

## Pegadinhas

| # | ERRADO | CERTO | Por quê |
|---|---|---|---|
| 1 | `I have fixed it yesterday.` | `I fixed it yesterday.` (ou `I've fixed it.`) | `yesterday` é tempo terminado — obriga past simple. |
| 2 | `I have deployed it last sprint.` | `I deployed it last sprint.` | `last sprint` = janela fechada. |
| 3 | `We have migrated to Postgres in 2023.` | `We migrated to Postgres in 2023.` | Ano fechado = past simple. |
| 4 | `I have finished it since Monday.` | `I finished it on Monday.` / `I've been done since Monday.` | `since` marca uma situação que **continua**; "terminar" é pontual. |
| 5 | `I work with Kafka for three years.` | `I've worked with Kafka for three years.` | Português usa presente ("trabalho há 3 anos"); inglês exige present perfect. |
| 6 | `I worked here for two years.` (querendo dizer que ainda trabalha) | `I've worked here for two years.` | Past simple = acabou. Muda o sentido na entrevista. |
| 7 | `I'm here since 2023.` | `I've been here since 2023.` | Mesmo erro do presente do português ("estou aqui desde 2023"). |
| 8 | `I've worked here since three years.` | `I've worked here for three years.` | `since` = ponto; `for` = período. |
| 9 | `The build has failed since 10 minutes.` | `The build has been failing for 10 minutes.` / `The build failed 10 minutes ago.` | `since` não aceita período. |
| 10 | `I've made already the changes.` | `I've already made the changes.` | `already` não entra entre verbo e objeto direto. |
| 11 | `I never have used gRPC.` | `I've never used gRPC.` | `never` vai entre `have` e o particípio. |
| 12 | `I haven't never used it.` | `I've never used it.` / `I haven't ever used it.` | Dupla negativa. |
| 13 | `I've reviewed it yet.` | `I've already reviewed it.` / `I haven't reviewed it yet.` | `yet` nesse sentido é de pergunta/negativa. |
| 14 | `Did you already merged it?` | `Have you already merged it?` (BrE/neutro) | Depois de `Have/Has` vem o particípio; depois de `did`, o infinitivo. |
| 15 | `He have pushed the fix.` | `He has pushed the fix.` | Terceira pessoa do singular = `has`. |
| 16 | `I've wrote the tests.` | `I've written the tests.` | Depois de `have` vem o **particípio**, não o past simple. |
| 17 | `How long do you work here?` | `How long have you worked here?` | `How long …?` sobre situação que continua = present perfect. |

## Checklist de domínio

- [ ] Sei montar afirmativa, negativa, pergunta e pergunta negativa sem pensar
      (`I've merged` / `I haven't merged` / `Have you merged?` / `Haven't you merged yet?`).
- [ ] Uso `has` para he/she/it e `have` para o resto, e sei as 4 contrações (`’ve`, `’s`, `haven’t`, `hasn’t`).
- [ ] Uso **particípio** depois de have/has, nunca past simple (`written`, não `wrote`).
- [ ] Sei dizer em 1 segundo por que `I have fixed it yesterday` está errado.
- [ ] Consigo listar 5 marcadores compatíveis e 5 incompatíveis com o present perfect.
- [ ] Escolho `for` x `since` sem hesitar (período x ponto).
- [ ] Traduzo "trabalho com X há N anos" como `I've worked with X for N years`.
- [ ] Coloco `already` / `just` / `never` entre auxiliar e particípio, e `yet` no fim.
- [ ] Uso `still` depois do sujeito, antes do auxiliar, em negativa.
- [ ] Uso `ever` em pergunta e `never` em negativa, sem misturar com `not`.
- [ ] Sei escrever uma descrição de PR de 3 linhas só com present perfect.
- [ ] Sei explicar por que `Did you eat yet?` é ouvido em inglês americano mas eu ainda escrevo `Have you eaten yet?` em texto de trabalho.
