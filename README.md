# Open-Source LLM API Telemetry, Verification & Migration Suite (`amdmsz.github.io`)

Live static engineering hub: **[https://amdmsz.github.io](https://amdmsz.github.io)** (`Verified 2026-12-11`)

Zero-JS-required static HTML specifications, machine-readable JSON feeds, and zero-dependency Python stdlib tools for LLM API engineering:

## Hosted Reference Specifications

- **[Suite Overview & 46-Model Telemetry Snapshot](https://amdmsz.github.io/)** — Index of open-source CLI probes, MCP Registry server (`io.github.amdmsz/byesu-mcp`), and weekly CC BY 4.0 production `TTFT p50/p95` dataset (`https://byesu.com/benchmarks/llm-api-latency.csv`).
- **[Dec 2026 – Q1 2027 LLM API Shutdown & Silent Reroute Matrix](https://amdmsz.github.io/llm-deprecations-2026/)** — Complete migration reference for Dec 11, 2026 OpenAI `gpt-5` / `o3` / `o3-pro` -> `gpt-6.2-sol` (`max_completion_tokens` / `max_output_tokens`), Dec 15, 2026 Google `gemini-4-argon` -> `gemini-4-carbon` silent reroute (`T-4d`), Anthropic `claude-sonnet-4-5` -> `claude-sonnet-5-5`, and Jan 14, 2027 `gpt-4o` / `gpt-4.1` retirement.
  - Machine-readable JSON feed (CC BY 4.0): [`/llm-deprecations-2026/deprecations-2026.json`](https://amdmsz.github.io/llm-deprecations-2026/deprecations-2026.json)
- **[The 5-Probe LLM API Gateway Authenticity Protocol](https://amdmsz.github.io/llm-gateway-verification/)** — Runnable `curl` and Python 3 stdlib probes verifying `/v1/messages` cryptographic `thinking.signature` round-trip, stateful `0.1x` `cache_read_input_tokens`, SSE chunk arrival variance vs fake-streaming proxies, `strict: true` JSON Schema enforcement, and concurrent `TTFT p50/p95`.
- **[Claude Code Dual-Protocol Reference & Batch `0.5x` vs Cache `0.1x` Matrix](https://amdmsz.github.io/claude-code-dual-protocol/)** — Running Claude Code (`ANTHROPIC_BASE_URL` without `/v1`), Codex CLI (`/v1/responses`), and Cursor (`/v1/chat/completions`) simultaneously without `/v1/v1/messages` 404s or dual-header 401s, plus relative-multiplier break-even modeling for `0.5x` Async Batch vs `0.1x` Prompt Caching.

## Companion Open-Source Repositories

- **[amdmsz/llm-latency](https://github.com/amdmsz/llm-latency)** (`v0.4.1`) — Zero-dependency streaming `TTFT p50/p95`, `--verify-cache`, and `--detect-fake-stream` CLI across `/v1/chat/completions`, `/v1/responses`, and `/v1/messages`.
- **[amdmsz/byesu-mcp](https://github.com/amdmsz/byesu-mcp)** (`v0.5.0`, Official MCP Registry `io.github.amdmsz/byesu-mcp`) — 14-tool read-only MCP server, Composite GitHub Action (`uses: amdmsz/byesu-mcp@v0.5.0`), and Coding Agent Skill (`npx skills add amdmsz/byesu-mcp`).
- **[amdmsz/ai-api-china-guide](https://github.com/amdmsz/ai-api-china-guide)** — Bilingual dual-protocol client configuration & gateway architecture comparison matrix.

---

*Open-source tools & benchmarks maintained by infrastructure engineers building the byesu AI API gateway ([https://byesu.com](https://byesu.com) · [https://docs.byesu.com](https://docs.byesu.com)).*
