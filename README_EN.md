# OpenAI Compatible API Check: Methodology and Report Schema

[中文](README.md) · [English](README_EN.md) · [Run the online check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=source-en-language-nav)

This repository publishes selected protocol checks, report schemas, examples, and regression tests used to review the browser-based AIFast model quality checker. Regular users do not need to download a program or install Node.js.

> The checker is maintained by AIFast, but its scoring rules are provider-neutral. It is not an OpenAI, Anthropic, Google, DeepSeek, or model-vendor certification. A result describes protocol behavior, visible metadata, token fields, and sampled responses at one point in time. It cannot independently prove model identity or rule out capability degradation, impersonation, or dynamic routing.

## Gemini 4 Hydrogen / Carbon setup update (2026-11-17)

HK [announcements](https://www.aifast.hk/api/announcements) list `gemini-4-hydrogen` (November 13) and `gemini-4-carbon` (November 11). The [public catalog](https://www.aifast.hk/api/pricing), checked on 2026-11-17, marks both as `available=true` with `gemini` and `openai` endpoint types. OpenAI-compatible Base URL: `https://www.aifast.hk/v1`.

To check gemini-4-hydrogen or gemini-4-carbon, select an OpenAI Chat Completions-compatible endpoint. This tool does not directly test native Gemini generateContent; scoring and default models are unchanged. No paid inference was run; catalog records do not prove generation, SSE, tool-call support or underlying model identity.

[Hydrogen / Carbon groups and setup](https://docs.aifast.hk/en/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=aifast-model-check-kit-gemini-en) · [Current catalog and pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=aifast-model-check-kit-gemini-pricing-en)

## Choose the fastest path

- **First API call:** [Create an AIFast account](https://www.aifast.hk/register?channel=c_uoqg7aoy&utm_source=github&utm_medium=repository&utm_campaign=overseas_acquisition&utm_content=api-check-readme-register), create a low-limit key, query `/v1/models`, and send one short request.
- **Gateway verification:** [Run the browser-based check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model_check_conversion&utm_content=api-check-readme-primary) before trusting a provider with production traffic.
- **Tool integration:** Read the [Codex setup guide](https://docs.aifast.hk/en/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=api-check-readme-codex) or the [OpenAI-compatible migration guide](https://docs.aifast.hk/en/guides/openai-compatible-api/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=api-check-readme-migration).

The checker is deliberately vendor-neutral. A passing report is a compatibility and risk signal, not proof of model identity, uptime, pricing, or a vendor certification.

## Use the Website

[Run the browser-based LLM API gateway check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=source-en-primary)

The website accepts public HTTPS OpenAI Compatible APIs and checks model declarations, token fields, randomized tasks, output behavior, knowledge-boundary signals, SSE, and tool calls. Use a temporary, low-limit API key and revoke it after testing.

The CLI and GitHub Action also support an explicit `thorough` profile. It keeps the nine core gates, then adds three bounded probes: SSE chunk framing and `[DONE]`, a no-side-effect function tool schema, and a deliberately invalid model request that must return a structured 4xx error. It reports sampled first-event, p50, and p95 latency without presenting them as an SLA. Tool-call support is reported as additional evidence and is not required for the core Chat Completions verdict.

[Read the report interpretation guide](https://docs.aifast.hk/en/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=source-en-report-guide)

Codex custom providers use the Responses API and are outside the current Chat Completions browser test. Use the [Codex custom provider guide](https://docs.aifast.hk/en/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=source-en-codex) and [Codex gateway validation checklist](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=source-en-codex-checklist) instead.

## Evidence Covered by the Repository

| Check | Evidence retained |
| --- | --- |
| Model list | `GET /models` status and target model discovery |
| Chat Completions | Status, latency, and response structure |
| Protocol compliance | `id`, `object`, `created`, `choices`, `message`, and `finish_reason` |
| Instruction following | Exact randomized nonce return |
| Metadata fingerprint | Visible model, request ID, and system fingerprint fields |
| Model declaration | Requested and returned model text comparison |
| Token accounting | Non-negative integer fields and arithmetic consistency |
| Dynamic challenge | Randomized multi-step calculation and nonce match |

The online website performs additional checks, including output-style observations, knowledge-boundary prompts, SSE, and tool calls. Neither mode is a vendor identity certificate.

## Versioned GitHub Action

Use `KKWANG4444/openai-compatible-api-check@v1.1.0` for a fixed patch release, or pin the full commit SHA. The `v1` alias follows verified patch releases. Quick mode fixes private IPv4-mapped IPv6 validation and checks protocol, model declarations and token arithmetic in both generation responses; thorough mode adds SSE, tool-call schema, error-contract, and latency evidence. Any core required failure produces a failed verdict; invalid or overflowing token counts are not aggregated. See the [workflow example](README.md#在-github-actions-持续验收) and keep API keys in GitHub Secrets.

## Reproducible Artifacts

- [Methodology](docs/methodology.md)
- [JSON Schema v2](schema/report.schema.json)
- [Example JSON report](examples/report.example.json)
- [Report field reference](docs/report-schema.md)
- [Machine-readable summary](llms.txt)
- [Full machine-readable notes](llms-full.txt)

Model declarations, system fingerprints, and request IDs may be rewritten by a gateway. Treat them as cross-check signals rather than identity credentials. Remove business prompts, user data, and internal request IDs before publishing a report.

## Security Boundary

- Public targets must use HTTPS and resolve to public network addresses.
- The CLI validates IPv4-mapped IPv6 addresses and passes only validated DNS results to each connection. Redirects are not followed, TLS certificate verification stays enabled, and responses are limited to 8 MiB each.
- URLs containing embedded credentials, query strings, or fragments are rejected.
- Never paste an API key into an Issue, screenshot, public log, or report.
- The checker does not bypass authentication, rate limits, or access controls.
- A passing test does not establish production reliability; test concurrency, sample size, error distribution, billing, and contractual terms separately.

## AIFast Technical Resources

- [Online model quality check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=source-en-resource-check)
- [Base URL checker](https://docs.aifast.hk/en/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=source-en-base-url)
- [AIFast Developer Hub](https://github.com/KKWANG4444/aifast-developer-hub)
- [API integration guide](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/README_EN.md)
- [Production troubleshooting guide](https://github.com/KKWANG4444/llm-api-proxy-china/blob/main/README_EN.md)
- [International payment and account setup](https://docs.aifast.hk/en/payment/?utm_source=github&utm_medium=repository&utm_campaign=international-payment&utm_content=source-en-payment)

This repository is maintained by the operator of AIFast. Product statements, point-in-time test results, and contractual service levels are kept separate.

## .hk catalog sync and checker boundary (2026-11-23)

This snapshot was checked against https://www.aifast.hk/api/pricing and https://www.aifast.hk/api/announcements. The public catalog contains about 322 records and changes over time; the count is not a passing-test count.

**Examples that can be checked directly:** gpt-6.3-astra, claude-opus-5-6, claude-sonnet-5-6, gemini-4-neon, deepseek-v4.1-flash, glm-5.4, kimi-k2.7-code, qwen3.5-plus, qwen4-max, gpt-6.2-astra, gpt-6.2-sol, hy4-flash, gemini-4-hydrogen, gemini-4-carbon, and claude-fable-5-2. The account must return the exact ID and the user must select an OpenAI-compatible Chat Completions endpoint. This checker does not rewrite Gemini-native, Anthropic-native, or Responses requests.

**Specialized endpoints outside this Chat Completions checker:** scribe_v2, scribe_v3 (speech-to-text), doubao-seedance-2-5-flash-261115 (video), and doubao-seedream-5-5-261028 (image). Validate these with their dedicated endpoint and request schema instead of treating a Chat Completions failure as model unavailability.

**Availability note:** recent notices temporarily removed gemini-3.8-flash and gemini-4-argon. Re-read the current catalog, notices, and account permissions before testing. A catalog entry does not prove generation, SSE, tool-call support, or model identity.
