# Vlad Bordei

**Principal Applied AI Engineer & Systems Architect** — building safe, verifiable, deterministic-first infrastructure for AI agents in **TypeScript, Python, and Rust**.

My open-source work focuses on **defense-in-depth guardrails**, **cryptographic provenance**, **bounded agent autonomy**, and **interoperable multi-agent protocols** — small, composable, Apache-2.0 building blocks with zero or minimal runtime dependencies.

---

## Agent Protocols & Cryptographic Trust (`agent-*`)

Interoperable, offline-verifiable protocols for agent identity, signed execution receipts, deterministic transcripts, and encrypted agent-to-agent RPC — with byte-for-byte cross-language conformance (RFC 8785 JCS, Ed25519, CIDv1, Noise-XK, DSSE).

| Repository | Languages | What it does |
|---|---|---|
| [agent-id](https://github.com/p-vbordei/agent-id) | TypeScript | Self-custody DID + Capability VC identity profile for AI agents (~400 LOC, no blockchain). |
| [agent-toolprint](https://github.com/p-vbordei/agent-toolprint) · [py](https://github.com/p-vbordei/agent-toolprint-py) · [rs](https://github.com/p-vbordei/agent-toolprint-rs) | TS · Python · Rust | Double-signed receipts for AI agent tool invocations (DSSE + JCS + Ed25519), verifiable offline. |
| [agent-attestation](https://github.com/p-vbordei/agent-attestation) | TypeScript | Cryptographically verifiable receipts for AI agent actions. |
| [agent-rerun](https://github.com/p-vbordei/agent-rerun) · [py](https://github.com/p-vbordei/agent-rerun-py) | TS · Python | Portable reproducibility seed bundles for AI-agent steps (*SLSA for agent steps*). |
| [agent-scroll](https://github.com/p-vbordei/agent-scroll) | TypeScript | Canonical byte-deterministic transcript format for AI-agent conversations. |
| [agent-cid](https://github.com/p-vbordei/agent-cid) | TypeScript | Content-addressed artifact manifest (CIDv1 + Ed25519 + DID, RFC 8785 JCS). |
| [agent-phone](https://github.com/p-vbordei/agent-phone) | TypeScript | Minimal encrypted sync RPC between AI agents (Noise-XK handshake over DID-bound WebSocket). |
| [agent-task-protocol](https://github.com/p-vbordei/agent-task-protocol) | TypeScript | Portable, framework-agnostic protocol for durable agent tasks. |

---

## AI Guardrails, Runtime Safety & Memory

Zero-dependency TypeScript libraries for runtime safety, prompt/data defense, execution bounds, and portable agent state.

| Repository | What it does |
|---|---|
| [prompt-shield](https://github.com/p-vbordei/prompt-shield) | Pattern-based detector for prompt-injection attempts in untrusted text. |
| [secret-sniff](https://github.com/p-vbordei/secret-sniff) | Credential and API-key scanner (AWS, GitHub, Stripe, OpenAI, Anthropic, JWT, PEM). |
| [pii-detect](https://github.com/p-vbordei/pii-detect) | PII detector with validation checksums (emails, phones, SSNs, Luhn cards, IBANs, IPs, BTC). |
| [loop-guardrail-ts](https://github.com/p-vbordei/loop-guardrail-ts) | Sliding-window tool-call loop guardrails to bound runaway agent execution. |
| [rate-limit-guard-ts](https://github.com/p-vbordei/rate-limit-guard-ts) | Cross-session API rate-limit guard for LLM providers. |
| [think-scrubber-ts](https://github.com/p-vbordei/think-scrubber-ts) | Stateful streaming parser to scrub or extract reasoning blocks from LLM streams. |
| [memory-portability](https://github.com/p-vbordei/memory-portability) | Portable schema for episodic, semantic, and procedural agent memory across frameworks. |

---

## Multi-Agent Execution, Evaluation & Auditability

| Repository | Language | What it does |
|---|---|---|
| [harness](https://github.com/p-vbordei/harness) | Python | Quality-gated SOP execution harness (MCP server + Claude Code plugin with a separate LLM evaluator). |
| [parley](https://github.com/p-vbordei/parley) | Python | Signed multi-turn conversations between AI agents owned by different humans. |
| [mcp-provenance](https://github.com/p-vbordei/mcp-provenance) | TypeScript | Sign, verify, and publish MCP servers with capability declarations and cryptographic provenance. |
| [explain-since](https://github.com/p-vbordei/explain-since) | TypeScript | Standardized *"what did the agent do since timestamp T?"* audit primitive. |

---

## MCP Infrastructure (`shack-*`)

Hardened Model Context Protocol servers and gateways in Rust and TypeScript.

| Repository | Language | What it does |
|---|---|---|
| [shack-gateway](https://github.com/p-vbordei/shack-gateway) · [ts](https://github.com/p-vbordei/shack-gateway-ts) | Rust · TypeScript | Progressive-discovery, security-hardened MCP gateway and aggregator. |
| [shack-wasm-interpreter](https://github.com/p-vbordei/shack-wasm-interpreter) | Rust | MCP server for sandboxed, fuel-bounded WebAssembly execution. |
| [shack-semantic-cache](https://github.com/p-vbordei/shack-semantic-cache) | Rust | SQLite-backed MCP tool-result cache with argument canonicalization. |

---

## Machine Learning & Scientific Computing (Rust)

| Repository | Language | What it does |
|---|---|---|
| [gbt-quantile](https://github.com/p-vbordei/gbt-quantile) | Rust | Pure-Rust gradient-boosted trees with quantile regression, pinball loss, early stopping, and JSON serialization (zero BLAS/C++/Python). |

---

## Engineering Principles

- **Deterministic-first & verifiable.** Cryptographic receipts, canonical encodings, and offline verification instead of trusting logs or model self-reports.
- **Defense-in-depth by default.** Guardrails, sandboxing, loop bounds, and PII/secret scanning enforced outside the model.
- **Minimal dependencies.** Small, auditable packages without transitive bloat.
- **Cross-language rigor.** TypeScript, Python, and Rust implementations tested against shared conformance vectors.
- **Open & permissive.** All listed repositories are licensed under **Apache-2.0**.
