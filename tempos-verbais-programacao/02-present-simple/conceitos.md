# Conceitos e glossário — Present simple

Termo em inglês · termo gramatical em português · definição · exemplo de programação.

---

**present simple** · *presente simples*
Tempo verbal formado pela forma base do verbo, com `-s` na terceira pessoa do singular; usado para fatos gerais, rotinas, comportamento permanente de sistemas, instruções e agendas fixas ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).
> *The scheduler **runs** every five minutes.*

**base form** · *forma base (infinitivo sem `to`)*
A forma do verbo sem terminação nenhuma; é o que se usa em todas as pessoas exceto `she/he/it`, e depois de `do/does` e de modais.
> *The workers **retry**. It doesn't **retry**. It can **retry**.*

**third person singular `-s`** · *`-s` de terceira pessoa do singular*
A terminação `-s`/`-es` acrescentada ao verbo quando o sujeito é `she`, `he`, `it` ou um substantivo singular.
> *The client **caches** the token; each request **reuses** it.*

**subject–verb agreement (concord)** · *concordância entre sujeito e verbo*
A obrigação de o verbo combinar com o número do sujeito. O que engana em código é sujeito longo: quem manda é o núcleo, não a palavra mais próxima.
> *The list of retryable status codes **includes** 429.* (núcleo = `list`, singular)

**auxiliary `do` / `does`** · *auxiliar `do`/`does`*
Verbo auxiliar que forma negativa e interrogativa do present simple; `does` para `she/he/it`, `do` para os demais ([British Council](https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/present-simple)).
> ***Does** the endpoint **accept** gzip?* / *The flag **doesn't** **affect** the read path.*

**contraction (`don't` / `doesn't`)** · *forma contraída*
Redução de `do not` / `does not`; padrão em fala, Slack, comentário de código e code review. A forma plena (`does not`) é mais formal e comum em spec, RFC e documentação normativa.
> *docs: `--dry-run` **does not** write to disk.* / *Slack: it **doesn't** write to disk.*

**yes/no question** · *pergunta fechada*
Pergunta que se responde com sim/não; no present simple começa com `Do`/`Does`.
> ***Do** you **deploy** on Fridays?*

**wh- question** · *pergunta com palavra interrogativa*
Pergunta iniciada por `where, what, when, why, how`, seguida de `do/does` + sujeito + forma base.
> *Where **does** the config **live**?*

**subject question** · *pergunta em que a palavra interrogativa é o sujeito*
Quando `who`/`what` é o próprio sujeito, não se usa `do/does` e o verbo leva o `-s` normalmente ([British Council](https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/present-simple)).
> *Who **owns** the payments service?* / *What **triggers** the rebuild?*

**general truth / fact** · *verdade geral / fato*
Uso do present simple para o que é sempre verdadeiro e permanente ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).
> *UTF-8 **encodes** every ASCII character in a single byte.*

**habitual event** · *evento habitual / rotina*
Uso do present simple para o que acontece com regularidade, frequentemente acompanhado de advérbio de frequência.
> *We **cut** a release every Tuesday.*

**adverb of frequency** · *advérbio de frequência*
Advérbio que indica com que frequência algo ocorre: `always, usually, often, sometimes, never, ever, rarely, hardly ever, seldom, occasionally`.
> *This test **rarely** fails locally.*

**mid position** · *posição média*
Posição do advérbio entre o sujeito e o verbo principal; com auxiliar ou modal, depois do primeiro auxiliar/modal; com `be` como verbo principal, depois do `be` ([Cambridge](https://dictionary.cambridge.org/us/grammar/british-grammar/adverbs-and-adverb-phrases-position)).
> *The job has **occasionally** timed out.* / *The pipeline **is** **usually** green.*

**front position / end position** · *posição inicial / posição final*
Primeiro e último item da oração. `sometimes` e `often` aceitam posição inicial; `always`, `ever` e `never` normalmente **não**.
> ***Sometimes** the cache returns stale data.* / *We don't hit this path **very often**.*

**state verb (stative verb)** · *verbo de estado*
Verbo que descreve estado, não ação, e normalmente não aparece no continuous: `know, suppose, think, understand, like, hate, respect, smell, taste, consist, contain, last, promise, swear` ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-or-present-continuous)).
> *The payload **contains** two required fields.* (não *is containing*)

**dynamic verb** · *verbo dinâmico (de ação)*
Verbo que descreve ação e aceita tanto simple quanto continuous, com sentidos diferentes.
> *The worker **processes** jobs.* (contrato) vs. *The worker **is processing** job 412.* (agora)

**speech act verb** · *verbo de ato de fala*
Verbo que realiza a ação que descreve; usado no present simple, inclusive em comunicação formal e jurídica ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).
> *I **agree** with the approach.* / *I **attach** the migration plan for reference.*

**imperative clause** · *oração imperativa*
Oração com a forma base do verbo e sem sujeito explícito, usada para instruções, pedidos e ordens; negativa com `don't` ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/imperative-clauses-be-quiet)).
> ***Run** the migration before starting the server. **Don't** **skip** the backup step.*

**instructions / demonstration** · *instruções / demonstração*
Contexto em que o imperativo não soa direto demais, e em que o present simple com `you` também é usado para narrar o procedimento ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/commands-and-instructions)).
> *You **open** the tunnel first, then you **point** the client at `localhost:5432`.*

**sequence of actions (narrative present)** · *sequência de ações / presente narrativo*
Uso do present simple para descrever uma ação depois da outra, com marcadores como `first`, `then`, `and` ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).
> ***First** the client **sends** the request, **then** the gateway **signs** it and **forwards** it to the service.*

**timetable future** · *presente com valor de futuro programado*
Present simple para eventos que fazem parte de um plano ou agenda futura.
> *The API v1 **shuts down** on 30 September.*

**present simple after `when`, `if`, `before`** · *presente em oração subordinada com valor futuro*
Depois de `when, before, as soon as, if, unless, whether`, usa-se present simple mesmo falando do futuro ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).
> *I'll deploy as soon as CI **turns** green.* (não *as soon as CI will turn green*)
