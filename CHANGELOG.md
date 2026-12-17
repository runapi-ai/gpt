# Changelog

## [v0.2.22](https://github.com/runapi-ai/gpt/releases/tag/v0.2.22) - 2026-12-17

### Added
- Add GPT-6.3 Astra model discovery with Chat Completions and Responses support.


## [v0.2.21](https://github.com/runapi-ai/gpt/releases/tag/v0.2.21) - 2026-12-08

### Changed
- Document POST /v1/moderations with omni-moderation-latest, clarify gpt-5.2 and gpt-5-pro protocol support, note text-embedding-ada-002 maintenance status, and fill in GPT model descriptions.
- Clarify that gpt-6.2-astra and gpt-6.2-sol support function tools across conversational protocols while hosted tools require Responses and temperature/top_p are omitted.


## [v0.2.20](https://github.com/runapi-ai/gpt/releases/tag/v0.2.20) - 2026-11-30

### Added
- Add GPT-6.1 Terra to the Chat Completions, Responses, Anthropic Messages and Gemini model lists.
- Add GPT-6.2 Astra and Sol model discovery with Chat Completions and Responses support.


## [v0.2.19](https://github.com/runapi-ai/gpt/releases/tag/v0.2.19) - 2026-11-04

### Added
- Add GPT-6.1 Terra to the Chat Completions, Responses, Anthropic Messages and Gemini model lists.


## [v0.2.18](https://github.com/runapi-ai/gpt/releases/tag/v0.2.18) - 2026-10-15

### Added
- The supported model table now lists gpt-4.1 and gpt-4.1-mini, served through Chat Completions, Responses, Anthropic Messages and Gemini contents, with image input on Chat Completions only.


## [v0.2.17](https://github.com/runapi-ai/gpt/releases/tag/v0.2.17) - 2026-09-30

### Added
- List gpt-5-pro for text-only Responses requests.
- Add GPT-6.1 Sol with the same protocol and function-tool support as the other GPT models.

### Fixed
- Keep model compatibility guidance separate from the generated model roster.


## [v0.2.16](https://github.com/runapi-ai/gpt/releases/tag/v0.2.16) - 2026-09-29

### Removed
- gpt-5.2-pro (retired 2026-08-11), gpt-5.4-pro and gpt-5.5-pro (both retired 2026-09-28) are no longer listed; requests for them return 410 model_retired.
  Migration: Use gpt-5.5 instead of gpt-5.2-pro, gpt-5.4-pro or gpt-5.5-pro.


## [v0.2.15](https://github.com/runapi-ai/gpt/releases/tag/v0.2.15) - 2026-09-29

### Added
- codex-auto-review and gpt-5.2-pro are listed among the supported GPT models; gpt-5.2-pro currently accepts OpenAI Responses only.
- GPT-6 Sol (gpt-6-sol) and GPT-6 Luna (gpt-6-luna) are now listed as available GPT models.

### Changed
- Document that GPT-Live Responses delegation accepts function tools on WebSocket, with delegated events wrapped in response.event and function results returned through response.item.create and response.create.

### Removed
- gpt-5.3-codex (retired 2026-09-28) and gpt-5.3-codex-spark (retired 2026-09-14) are no longer listed; requests for them return 410 model_retired.
  Migration: Use gpt-5.6-sol instead of gpt-5.3-codex or gpt-5.3-codex-spark.


## [v0.2.14](https://github.com/runapi-ai/gpt/releases/tag/v0.2.14) - 2026-09-28

### Changed
- GPT-Live-1 is no longer listed among the GPT LLM models because Live sessions are their own transport; the skill keeps documenting Live usage and nothing about Live requests changed.


## [v0.2.13](https://github.com/runapi-ai/gpt/releases/tag/v0.2.13) - 2026-09-16

### Added
- Add GPT-Live-1 realtime audio sessions to the supported model guidance.

### Changed
- Publish the verified GPT-Live-1 WebRTC and WebSocket contract and delegation boundaries.
- Document gpt-4o-mini as an available GPT model and synchronize generated contract metadata.


## [v0.2.12](https://github.com/runapi-ai/gpt/releases/tag/v0.2.12) - 2026-08-12

### Changed
- Document GPT authentication, request, result verification, and stop boundaries in the primary recipe, with compatibility protocols loaded only when required.

### Removed
- Stop advertising the retired gpt-5.2-pro model.
  Migration: Use a currently advertised GPT model instead; gpt-5.2 remains available through Chat Completions but no longer supports Responses.
- Stop advertising Responses support for gpt-5.2.
  Migration: Send gpt-5.2 requests to Chat Completions, Anthropic Messages, or Gemini contents; choose another advertised GPT model when Responses is required.


## [v0.2.11](https://github.com/runapi-ai/gpt/releases/tag/v0.2.11) - 2026-08-10

### Changed
- Complete marketplace distribution for the RunAPI GPT skill.


## [v0.2.10](https://github.com/runapi-ai/gpt/releases/tag/v0.2.10) - 2026-07-22

### Added
- Document text, streaming, custom function, and automatic prompt caching support for GPT 5.6 and Codex Spark.

### Changed
- Clarify advanced Responses capabilities that may return `request_conflict` before usage is reserved, plus the terminal SSE Usage and `[DONE]` contract.


## [v0.2.9](https://github.com/runapi-ai/gpt/releases/tag/v0.2.9) - 2026-07-02

### Changed
- Supported models table simplified; every chat/reasoning/Codex model is callable via Chat Completions, Responses, Anthropic Messages, and Gemini contents (embeddings via /v1/embeddings only). Removed the misleading per-model endpoint split.

## [v0.2.8](https://github.com/runapi-ai/gpt/releases/tag/v0.2.8) - 2026-07-02

### Changed
- Supported models and endpoint tables are now generated from the RunAPI catalog.
- Description no longer enumerates a fixed model subset; the tables are the authoritative roster.

## [v0.2.7](https://github.com/runapi-ai/gpt/releases/tag/v0.2.7) - 2026-06-24

### Changed
- Clarify GPT generation compatibility across OpenAI-compatible, Anthropic Messages, and Gemini contents clients.

## [v0.2.6](https://github.com/runapi-ai/gpt/releases/tag/v0.2.6) - 2026-06-18

### Changed
- Sync skill content with the latest API surface

## [v0.2.5](https://github.com/runapi-ai/gpt/releases/tag/v0.2.5) - 2026-06-01

### Changed
- Align skill with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints
