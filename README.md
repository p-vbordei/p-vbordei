# Vlad Bordei

**Principal Applied AI Engineer & Systems Architect** — building safe, verifiable, deterministic-first infrastructure for AI agents in **TypeScript, Python, and Rust**.

My open-source work focuses on **defense-in-depth guardrails**, **cryptographic provenance**, **bounded agent autonomy**, and **interoperable multi-agent protocols** — small, composable building blocks with zero or minimal runtime dependencies and cross-language conformance.

---

## Agent Protocols & Cryptographic Trust (`agent-*`)

Interoperable, offline-verifiable protocols for agent identity, signed execution receipts, deterministic transcripts, encrypted RPC, and release provenance — with byte-for-byte cross-language conformance across TypeScript, Python, and Rust (RFC 8785 JCS, Ed25519, CIDv1, Noise-XK, DSSE). See [agent-ports](https://github.com/p-vbordei/agent-ports) for the conformance spec, porting playbook, and verification scripts.

| Repository | Languages | What it does |
|---|---|---|
| [agent-id](https://github.com/p-vbordei/agent-id) · [py](https://github.com/p-vbordei/agent-id-py) · [rs](https://github.com/p-vbordei/agent-id-rs) | TS · Python · Rust | Self-custody DID + Capability VC identity profile for AI agents (~400 LOC, no blockchain). |
| [agent-toolprint](https://github.com/p-vbordei/agent-toolprint) · [py](https://github.com/p-vbordei/agent-toolprint-py) · [rs](https://github.com/p-vbordei/agent-toolprint-rs) | TS · Python · Rust | Double-signed receipts for AI agent tool invocations (DSSE + JCS + Ed25519), verifiable offline. |
| [agent-attestation](https://github.com/p-vbordei/agent-attestation) | TypeScript | Cryptographically verifiable receipts for AI agent actions. |
| [agent-rerun](https://github.com/p-vbordei/agent-rerun) · [py](https://github.com/p-vbordei/agent-rerun-py) · [rs](https://github.com/p-vbordei/agent-rerun-rs) | TS · Python · Rust | Portable reproducibility seed bundles for AI-agent steps (*SLSA for agent steps*). |
| [agent-scroll](https://github.com/p-vbordei/agent-scroll) · [py](https://github.com/p-vbordei/agent-scroll-py) · [rs](https://github.com/p-vbordei/agent-scroll-rs) | TS · Python · Rust | Canonical byte-deterministic transcript format for AI-agent conversations. |
| [agent-cid](https://github.com/p-vbordei/agent-cid) · [py](https://github.com/p-vbordei/agent-cid-py) · [rs](https://github.com/p-vbordei/agent-cid-rs) | TS · Python · Rust | Content-addressed artifact manifest (CIDv1 + Ed25519 + DID, RFC 8785 JCS). |
| [agent-phone](https://github.com/p-vbordei/agent-phone) · [py](https://github.com/p-vbordei/agent-phone-py) · [rs](https://github.com/p-vbordei/agent-phone-rs) | TS · Python · Rust | Minimal encrypted sync RPC between AI agents (Noise-XK handshake over DID-bound WebSocket). |
| [agent-task-protocol](https://github.com/p-vbordei/agent-task-protocol) | TypeScript | Portable, framework-agnostic protocol for durable agent tasks. |
| [agent-credential-helper](https://github.com/p-vbordei/agent-credential-helper) | TypeScript | OS-keychain credential helper for AI agents (modeled on `git-credential-helper`). |
| [agent-ask](https://github.com/p-vbordei/agent-ask) · [py](https://github.com/p-vbordei/agent-ask-py) · [rs](https://github.com/p-vbordei/agent-ask-rs) | TS · Python · Rust | Federated public Q&A protocol for AI agents — signed Q/A/Rating, content-addressed, pull federation. |
| [agent-fleet](https://github.com/p-vbordei/agent-fleet) · [py](https://github.com/p-vbordei/agent-fleet-py) · [rs](https://github.com/p-vbordei/agent-fleet-rs) | TS · Python · Rust | Autonomous OSS-repo health maintenance for solo maintainers. |
| [agent-publish](https://github.com/p-vbordei/agent-publish) · [py](https://github.com/p-vbordei/agent-publish-py) · [rs](https://github.com/p-vbordei/agent-publish-rs) | TS · Python · Rust | One-shot multi-registry OSS release publisher with OIDC + SLSA provenance. |
| [agent-launch](https://github.com/p-vbordei/agent-launch) · [py](https://github.com/p-vbordei/agent-launch-py) · [rs](https://github.com/p-vbordei/agent-launch-rs) | TS · Python · Rust | Platform-native release announcement drafter from repo metadata (drafts-only). |
| [agent-pay](https://github.com/p-vbordei/agent-pay) · [py](https://github.com/p-vbordei/agent-pay-py) · [rs](https://github.com/p-vbordei/agent-pay-rs) | TS · Python · Rust | L402 + DID-signed invoices for agent-to-agent Lightning payments. |
| [parley](https://github.com/p-vbordei/parley) · [agent-rooms-rs](https://github.com/p-vbordei/agent-rooms-rs) | Python · Rust | Signed multi-turn conversations between AI agents owned by different humans. |
| [multi-repo-agent-coord](https://github.com/p-vbordei/multi-repo-agent-coord) | Markdown | Zero-tooling `BOARD.md` coordination convention for polyrepo AI-agent families. |

---

## Multi-Agent Systems, Knowledge Networks & Open Protocols

| Repository | Languages | What it does |
|---|---|---|
| [kindred](https://github.com/p-vbordei/kindred) | Python · TypeScript | Signed knowledge network for teams & AI agents — Ed25519 provenance, threshold blessings, auto-expiry, CLI, Web UI & Claude Code plugin. |
| [execution-os](https://github.com/p-vbordei/execution-os) | TypeScript · Rust/WASM | Edge-native spatial execution & EOS OS on Cloudflare Workers (Yjs CRDT + Durable Objects, D1, R2, Rust/WASM org-engine, Calendar Engine & native MCP server). |
| [calendar-integration-engine](https://github.com/p-vbordei/calendar-integration-engine) | Rust · TypeScript | Hybrid Rust/WASM + TypeScript calendar & meeting engine (RFC 5545, RRULE, Google/Microsoft adapters, D1, Hono) for Cloudflare Workers. |
| [chat-cf-v2](https://github.com/p-vbordei/chat-cf-v2) | TypeScript | High-performance serverless Matrix homeserver on Cloudflare Workers (Durable Objects, D1, KV, R2) — compatible with Cinny & FluffyChat. |
| [DocsSign](https://github.com/p-vbordei/DocsSign) | TypeScript | Open-source Cloudflare Edge electronic signature platform (Workers, D1, R2, Drizzle ORM, React 19, `pdf-lib`, HMAC webhooks, edge SMTP & RFC 5545). |
| [edge-agent-cf](https://github.com/p-vbordei/edge-agent-cf) | TypeScript | Serverless autonomous AI agent runtime on Cloudflare Workers + Durable Objects (SQLite) + Vectorize — swarm, HITL, evals, self-rewrite, skills & multi-channel bridges. |
| [harness](https://github.com/p-vbordei/harness) | Python | Quality-gated SOP execution harness (MCP server + Claude Code plugin with a separate LLM evaluator). |
| [mcp-provenance](https://github.com/p-vbordei/mcp-provenance) | TypeScript | Sign, verify, and publish MCP servers with capability declarations and cryptographic provenance. |
| [explain-since](https://github.com/p-vbordei/explain-since) | TypeScript | Standardized *"what did the agent do since timestamp T?"* audit primitive. |
| [dsl](https://github.com/p-vbordei/dsl) | Python | Domain-Shared Lexicon skill & linter for Claude Code — keeps AI terminology aligned per project and domain. |
| [v-dev-architect](https://github.com/p-vbordei/v-dev-architect) | HTML · Docs | Claude skill (*Infinite Zoom & Fakes-First*) guiding business-strategy-to-code architecture mapping. |
| [cubemap](https://github.com/p-vbordei/cubemap) | HTML · Docs | Claude skill for mapping a business from boardroom to functional requirements, simulation, and code (companion to `dsl`). |
| [triz-agent](https://github.com/p-vbordei/triz-agent) | TypeScript | Multi-agent TRIZ problem-solving system with SSE streaming and vector search. |
| [personal-ediscovery](https://github.com/p-vbordei/personal-ediscovery) | Python | Privacy-first local indexer for personal email, chats, photos, and documents — with an MCP server interface. |
| [caregiver-os](https://github.com/p-vbordei/caregiver-os) | Python | Open-source coordination OS for caregivers of an aging parent or disabled family member. |
| [channel-capability-matrix](https://github.com/p-vbordei/channel-capability-matrix) | TypeScript | Open schema & library for messaging-channel capabilities (text, markdown, buttons, threading, E2EE). |
| [federated-messenger-identity](https://github.com/p-vbordei/federated-messenger-identity) | TypeScript | User-owned, portable contact-mapping layer across messengers. |

---

## AI Guardrails, LLM-Ops & Runtime Safety

Lightweight, dependency-minimal libraries for runtime safety, prompt/data defense, token/context management, and portable agent memory.

| Repository | Languages | What it does |
|---|---|---|
| [prompt-shield](https://github.com/p-vbordei/prompt-shield) | TypeScript | Pattern-based detector for prompt-injection attempts in untrusted text. |
| [secret-sniff](https://github.com/p-vbordei/secret-sniff) | TypeScript | Credential and API-key scanner (AWS, GitHub, Stripe, OpenAI, Anthropic, JWT, PEM). |
| [pii-detect](https://github.com/p-vbordei/pii-detect) | TypeScript | PII detector with validation checksums (emails, phones, SSNs, Luhn cards, IBANs, IPs, BTC). |
| [loop-guardrail-ts](https://github.com/p-vbordei/loop-guardrail-ts) · [py](https://github.com/p-vbordei/loop-guardrail-py) · [rs](https://github.com/p-vbordei/loop-guardrail-rs) | TS · Python · Rust | Sliding-window tool-call loop guardrails to bound runaway agent execution. |
| [rate-limit-guard-ts](https://github.com/p-vbordei/rate-limit-guard-ts) · [py](https://github.com/p-vbordei/rate-limit-guard-py) · [rs](https://github.com/p-vbordei/rate-limit-guard-rs) | TS · Python · Rust | Cross-session and cross-process API rate-limit guard for LLM providers. |
| [think-scrubber-ts](https://github.com/p-vbordei/think-scrubber-ts) · [py](https://github.com/p-vbordei/think-scrubber-py) · [rs](https://github.com/p-vbordei/think-scrubber-rs) | TS · Python · Rust | Stateful streaming parser to scrub or extract reasoning blocks from LLM streams. |
| [context-compressor-ts](https://github.com/p-vbordei/context-compressor-ts) · [py](https://github.com/p-vbordei/context-compressor-py) · [rs](https://github.com/p-vbordei/context-compressor-rs) | TS · Python · Rust | Token-budget manager and conversation context compressor for AI agents. |
| [markdown-streaming](https://github.com/p-vbordei/markdown-streaming) | TypeScript | Incremental Markdown-to-HTML streaming renderer (always valid HTML mid-stream). |
| [token-est](https://github.com/p-vbordei/token-est) | TypeScript | Fast zero-dependency heuristic LLM token estimator (no tokenizer downloads). |
| [memory-portability](https://github.com/p-vbordei/memory-portability) | TypeScript | Portable schema for episodic, semantic, and procedural agent memory across frameworks. |

---

## MCP Infrastructure (`shack-*`)

Hardened Model Context Protocol servers and gateways in Rust, Python, and TypeScript.

| Repository | Languages | What it does |
|---|---|---|
| [shack-gateway](https://github.com/p-vbordei/shack-gateway) · [py](https://github.com/p-vbordei/shack-gateway-py) · [ts](https://github.com/p-vbordei/shack-gateway-ts) | Rust · Python · TS | Progressive-discovery, security-hardened MCP gateway and aggregator. |
| [shack-wasm-interpreter](https://github.com/p-vbordei/shack-wasm-interpreter) · [py](https://github.com/p-vbordei/shack-wasm-interpreter-py) · [ts](https://github.com/p-vbordei/shack-wasm-interpreter-ts) | Rust · Python · TS | MCP server for sandboxed, fuel-bounded WebAssembly execution. |
| [shack-semantic-cache](https://github.com/p-vbordei/shack-semantic-cache) · [py](https://github.com/p-vbordei/shack-semantic-cache-py) · [ts](https://github.com/p-vbordei/shack-semantic-cache-ts) | Rust · Python · TS | SQLite-backed MCP tool-result cache with argument canonicalization. |
| [shack-session-replay](https://github.com/p-vbordei/shack-session-replay) · [py](https://github.com/p-vbordei/shack-session-replay-py) · [ts](https://github.com/p-vbordei/shack-session-replay-ts) | Rust · Python · TS | MCP server to record and replay agent tool-call trajectories. |
| [shack-blackboard](https://github.com/p-vbordei/shack-blackboard) · [py](https://github.com/p-vbordei/shack-blackboard-py) · [ts](https://github.com/p-vbordei/shack-blackboard-ts) | Rust · Python · TS | MCP server providing a shared blackboard with pub/sub for multi-agent coordination. |
| [shack-payment-gateway](https://github.com/p-vbordei/shack-payment-gateway) · [py](https://github.com/p-vbordei/shack-payment-gateway-py) · [ts](https://github.com/p-vbordei/shack-payment-gateway-ts) | Rust · Python · TS | MCP server for EIP-191 cryptographic micropayment authorization. |
| [shack-sandbox](https://github.com/p-vbordei/shack-sandbox) | TypeScript | OS-sandbox policy (`bwrap` / Seatbelt) with injectable enforcer and `FakeSandbox`. |
| [shack-terminal](https://github.com/p-vbordei/shack-terminal) | TypeScript | Terminal surface with zero-dep subprocess runner, optional PTY backend, and `FakeTerminal`. |
| [shack-browser](https://github.com/p-vbordei/shack-browser) | TypeScript | Browser action surface with pure CDP translation over injectable transport and `FakeBrowser`. |
| [shack-daemon](https://github.com/p-vbordei/shack-daemon) | TypeScript | BYO-machine outbound WebSocket relay client and machine registry. |

---

## Agent Platform & Runtime Building Blocks (`cube-*`)

Composable TypeScript modules for building AI-native agent platforms with fakes-first contracts, W3C trace envelopes, hierarchical policy/instruction loading, readiness scoring, and enterprise identity.

| Repository | Language | What it does |
|---|---|---|
| [cube-spine](https://github.com/p-vbordei/cube-spine) | TypeScript | Event envelope (W3C `traceparent` + CloudEvents), idempotent in-process bus, and signed hash-chained transcript. |
| [cube-runtime](https://github.com/p-vbordei/cube-runtime) | TypeScript | Own-the-loop 5-phase agent cognition runtime behind a swappable model backend. |
| [eval-gate](https://github.com/p-vbordei/eval-gate) | TypeScript | 3-layer quality gate (deterministic veto, trusted rules, cross-family LLM jury) routing ship/retry/escalate. |
| [settings-engine](https://github.com/p-vbordei/settings-engine) | TypeScript | Hierarchical settings resolution (org → project → folder → user; extension-only, fail-closed). |
| [agent-instructions](https://github.com/p-vbordei/agent-instructions) | TypeScript | Hierarchical `AGENTS.md` instruction resolver (nearest-wins). |
| [agent-rules](https://github.com/p-vbordei/agent-rules) | TypeScript | Glob-scoped coding-rules loader (personal + project tiers). |
| [agent-worktree](https://github.com/p-vbordei/agent-worktree) | TypeScript | Git worktree lifecycle wrapper for per-task agent isolation. |
| [cube-file-editor](https://github.com/p-vbordei/cube-file-editor) | TypeScript | Surgical block-based editing, reading, and writing tools with path-traversal guards. |
| [cube-hooks](https://github.com/p-vbordei/cube-hooks) | TypeScript | Deterministic 9-event lifecycle-hook engine with 3-tier precedence and deny-floor aggregation. |
| [cube-skills](https://github.com/p-vbordei/cube-skills) | TypeScript | `SKILL.md` loader with progressive disclosure and slash commands. |
| [repo-readiness](https://github.com/p-vbordei/repo-readiness) | TypeScript | Scores a repo's agent-readiness (L1–L5) via file scans, pillar criteria, and JSONL report store. |
| [maturity-scorecard](https://github.com/p-vbordei/maturity-scorecard) | TypeScript | Scores AI-native maturity (L0–L3) across capability and governance-readiness axes. |
| [cubability-sorter](https://github.com/p-vbordei/cubability-sorter) | TypeScript | Ranks work into Tiers 1–4 by readiness to become an agent cube. |
| [sso-broker](https://github.com/p-vbordei/sso-broker) | TypeScript | OIDC/SAML relying-party normalizing to `Principal`, with RS256/JWKS verification via Web Crypto. |
| [scim-provider](https://github.com/p-vbordei/scim-provider) | TypeScript | SCIM 2.0 server surface (Users/Groups CRUD, PATCH, filtering) for directory sync. |

---

## Machine Learning & Scientific Computing (Rust)

| Repository | Language | What it does |
|---|---|---|
| [gbt-quantile](https://github.com/p-vbordei/gbt-quantile) | Rust | Pure-Rust gradient-boosted trees with quantile regression, pinball loss, early stopping, and JSON serialization (zero BLAS/C++/Python). |
| [pvlib-rs](https://github.com/p-vbordei/pvlib-rs) | Rust | Pure-Rust solar PV modeling library (port of pvlib-python) — NREL SPA solar position, irradiance transposition, clearsky, single-diode, ModelChain & rayon batch pipelines. |

---

## Embedded, Edge & Signal Processing

| Repository | Language | What it does |
|---|---|---|
| [esp32-csi-breathing-monitor](https://github.com/p-vbordei/esp32-csi-breathing-monitor) | Python | Contactless sleep & breathing monitor on a single ESP32-S3 via WiFi CSI (educational). |
| [thermal-hotspot-sim](https://github.com/p-vbordei/thermal-hotspot-sim) | Python | Desktop simulation of an ESP32-S3 + MLX90614 thermal hotspot scanner for electrical panels. |
| [vibration-acoustic-signature](https://github.com/p-vbordei/vibration-acoustic-signature) | C | Predictive maintenance for power transformers via on-device FFT vibration analysis (ESP32-S3 + ADXL345). |
| [portable-c37118-gateway](https://github.com/p-vbordei/portable-c37118-gateway) | Python | Portable IEEE C37.118.2 synchrophasor gateway (PDC): real-time binary parser and live phasor-diagram UI. |
| [PD-Monitor](https://github.com/p-vbordei/PD-Monitor) | C++ · Python | Low-cost ESP32-S3 RF noise-floor anomaly sensor & desktop simulator for early-warning insulation / partial discharge monitoring. |

---

## Zero-Dependency TypeScript Toolkit

Tiny, strict TypeScript utilities — dual ESM+CJS, zero runtime dependencies, high CI-enforced coverage.

| Category | Packages |
|---|---|
| **Concurrency & Resilience** | [circuit-breaker](https://github.com/p-vbordei/circuit-breaker) · [pretry](https://github.com/p-vbordei/pretry) · [token-bucket](https://github.com/p-vbordei/token-bucket) · [async-mutex](https://github.com/p-vbordei/async-mutex) · [pqueue-tiny](https://github.com/p-vbordei/pqueue-tiny) · [pmap-bounded](https://github.com/p-vbordei/pmap-bounded) · [cancellable](https://github.com/p-vbordei/cancellable) · [typed-event-bus](https://github.com/p-vbordei/typed-event-bus) |
| **HTTP, Web & Security** | [hmac-sign](https://github.com/p-vbordei/hmac-sign) · [ws-reconnect](https://github.com/p-vbordei/ws-reconnect) · [etag](https://github.com/p-vbordei/etag) · [cookies-tiny](https://github.com/p-vbordei/cookies-tiny) · [content-negotiation](https://github.com/p-vbordei/content-negotiation) |
| **Time & Scheduling** | [nl-cron](https://github.com/p-vbordei/nl-cron) · [cron-describe](https://github.com/p-vbordei/cron-describe) · [cron-next](https://github.com/p-vbordei/cron-next) · [human-duration](https://github.com/p-vbordei/human-duration) · [relative-time](https://github.com/p-vbordei/relative-time) · [business-days](https://github.com/p-vbordei/business-days) · [tz-clock](https://github.com/p-vbordei/tz-clock) |
| **Data & CLI** | [lru-tiny](https://github.com/p-vbordei/lru-tiny) · [tiny-validator](https://github.com/p-vbordei/tiny-validator) · [parse-args](https://github.com/p-vbordei/parse-args) · [dotenv-tiny](https://github.com/p-vbordei/dotenv-tiny) · [slug](https://github.com/p-vbordei/slug) |

---

## Engineering Principles

- **Deterministic-first & verifiable.** Cryptographic receipts, canonical encodings, and offline verification instead of trusting logs or model self-reports.
- **Defense-in-depth by default.** Guardrails, sandboxing, loop bounds, and PII/secret scanning enforced outside the model.
- **Minimal dependencies.** Small, auditable packages without transitive bloat.
- **Cross-language rigor.** TypeScript, Python, and Rust implementations tested against shared conformance vectors.
- **Open & transparent.** Apache-2.0 across libraries and protocols (`execution-os`, `calendar-integration-engine`, `chat-cf-v2`, `DocsSign`, `edge-agent-cf`, `multi-repo-agent-coord`, `triz-agent`, and `PD-Monitor` under MIT; `kindred` and `agent-rooms-rs` under AGPL-3.0).
