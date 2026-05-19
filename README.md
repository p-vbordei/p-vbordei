# Vlad Bordei

Tiny, focused TypeScript packages with zero (or near-zero) dependencies. All Apache-2.0, all dual ESM+CJS, all enforced ≥80% coverage in CI.

## Packages

### ⏰ Time toolkit

| Package | What |
|---|---|
| [nl-cron](https://github.com/p-vbordei/nl-cron) | Parse natural-language schedule phrases (`"every monday at 9am"`) into 5-field cron expressions. |
| [cron-describe](https://github.com/p-vbordei/cron-describe) | Validate cron expressions and produce human-readable English descriptions. |
| [cron-next](https://github.com/p-vbordei/cron-next) | Compute the next/previous occurrence of a cron expression. Local or UTC. |
| [human-duration](https://github.com/p-vbordei/human-duration) | Parse and format human durations (`"1h30m"` ↔ `5_400_000ms`). |
| [relative-time](https://github.com/p-vbordei/relative-time) | Smart relative-time formatting (`"2 hours ago"`, `"in 3 days"`). |
| [business-days](https://github.com/p-vbordei/business-days) | Add/subtract working days, with configurable weekends and holidays. |
| [tz-clock](https://github.com/p-vbordei/tz-clock) | Project moments into IANA timezones — wall-clock fields, UTC offset. Built on `Intl`. |

### 🌐 HTTP / network toolkit

| Package | What |
|---|---|
| [pretry](https://github.com/p-vbordei/pretry) | Promise retry with exponential backoff, jitter, AbortSignal. |
| [circuit-breaker](https://github.com/p-vbordei/circuit-breaker) | Closed/open/half-open state machine for async ops. |
| [cookies-tiny](https://github.com/p-vbordei/cookies-tiny) | Tiny RFC 6265 cookie parser/serializer. |
| [etag](https://github.com/p-vbordei/etag) | Compute strong/weak ETags + If-Match/If-None-Match helpers. |
| [content-negotiation](https://github.com/p-vbordei/content-negotiation) | Parse `Accept`/`Accept-Language`/`Accept-Encoding` and pick the best. |
| [ws-reconnect](https://github.com/p-vbordei/ws-reconnect) | WebSocket reconnect helpers — backoff, sequence gaps, close codes. |
| [hmac-sign](https://github.com/p-vbordei/hmac-sign) | HMAC-SHA256 webhook signing with timing-safe verification. |

### 🤖 LLM-ops

| Package | What |
|---|---|
| [llm-stream-parser](https://github.com/p-vbordei/llm-stream-parser) | Parse SSE streams from OpenAI / Anthropic / compatible APIs. |
| [token-est](https://github.com/p-vbordei/token-est) | Heuristic LLM token estimator. No tokenizer downloads. |
| [pii-detect](https://github.com/p-vbordei/pii-detect) | Detect PII (emails, phones, SSNs, credit cards w/ Luhn, IBANs w/ checksum). |
| [secret-sniff](https://github.com/p-vbordei/secret-sniff) | Scan text for credentials (AWS, GH, Stripe, Anthropic, JWT, PEM). |
| [prompt-shield](https://github.com/p-vbordei/prompt-shield) | Pattern-based prompt-injection detector. |
| [tool-call-validator](https://github.com/p-vbordei/tool-call-validator) | Parse + validate LLM tool-call JSON, with lenient repair. |
| [markdown-streaming](https://github.com/p-vbordei/markdown-streaming) | Render Markdown incrementally as tokens stream in. |

### ⚙️ Control flow / concurrency

| Package | What |
|---|---|
| [pqueue-tiny](https://github.com/p-vbordei/pqueue-tiny) | Concurrency-limited promise queue with priorities, AbortSignal. |
| [async-mutex](https://github.com/p-vbordei/async-mutex) | Mutex, RWLock (writer-preference), Semaphore. |
| [pmap-bounded](https://github.com/p-vbordei/pmap-bounded) | Promise.all/allSettled with concurrency limit. |
| [cancellable](https://github.com/p-vbordei/cancellable) | AbortSignal utilities: wrappers, withTimeout, anySignal. |
| [token-bucket](https://github.com/p-vbordei/token-bucket) | Token-bucket rate limiter with per-key registry. |
| [typed-event-bus](https://github.com/p-vbordei/typed-event-bus) | Type-safe pub/sub for Node, browser, Deno, Bun. |

### 🛠️ Data & utilities

| Package | What |
|---|---|
| [lru-tiny](https://github.com/p-vbordei/lru-tiny) | LRU cache with optional TTL. |
| [slug](https://github.com/p-vbordei/slug) | URL-safe slugifier with transliteration for 8+ languages. |
| [parse-args](https://github.com/p-vbordei/parse-args) | Tiny argv parser. |
| [tiny-validator](https://github.com/p-vbordei/tiny-validator) | Zod-like schema validator in ~250 LoC. |
| [dotenv-tiny](https://github.com/p-vbordei/dotenv-tiny) | Tiny `.env` parser with optional `${VAR}` expansion. |

---

## Design principles

- **Tiny.** Each package fits in a few hundred lines you can read in one sitting.
- **Zero (or near-zero) runtime deps.** No transitive bloat.
- **Dual ESM + CJS.** Use them from anywhere modern JS runs.
- **Strict TypeScript.** Generics where they matter, narrow inference, exported types.
- **High test coverage.** ≥80% lines/functions enforced in CI; many packages are 100%.
- **Composable.** They work well together (e.g. `pretry` + `circuit-breaker` + `token-bucket` for resilient HTTP clients).

---

*All packages published under `p-vbordei` on GitHub and `vlad1987654123` on npm (often under the `@p-vbordei` scope).*
