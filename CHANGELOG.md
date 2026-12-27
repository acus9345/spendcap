# Changelog

All notable changes to this project are documented here. This project follows [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-27

### Fixed

- An OpenAI stream that ends before its usage arrives, because the reader stops early or the connection drops, keeps its hold as the charge. It was charged nothing.
- `n` on OpenAI chat requests and `candidateCount` on Gemini requests count in the estimate.
- `client.withOptions()` on a wrapped client returns a client under the same cap.
- `NaN` can't switch a limit off anymore: a `NaN` limit is rejected by `createSpendCap()`, an estimate that isn't a number throws, and a commit with broken usage keeps the hold.
- `messages.stream()` gives the hold back when the request is refused before the response starts, for example with a 429.
- If the store fails halfway through a hold, the part already added is taken back.

### Changed

- Price table refreshed from models.dev as of 2026-12-21.
  - Added `claude-fable-5-2`, `gemini-4-carbon`, `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-helium`, `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.3-astra` and the `-healthcare` variants of `gpt-6-astra`, `gpt-6-luna`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6.2-astra`, `gpt-6.2-sol` and `gpt-6.3-astra`.
  - Removed models that have been shut down: `claude-sonnet-4-5`, `gemini-3.1-flash-lite-preview`, `gemini-omni-flash-preview`, `gpt-3.5-turbo`, `gpt-4`, `gpt-4-turbo`, `gpt-4.1-nano`, `gpt-4o-2024-05-13`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o1`, `o1-pro`, `o3`, `o3-mini`, `o3-pro` and `o4-mini`. `gpt-5.3-codex-spark` is no longer listed either. Calls to these models now throw `UnknownModelError` unless you price them with the `pricing` option.
  - `gpt-5.6`, `gpt-5.6-sol` and `gpt-daybreak-blue-latest` now cost $5 / $30 per million input / output tokens (was $4 / $20).
  - `gemini-3.6-flash`, `gemini-3.7-flash`, `gemini-3.8-flash` and `gemini-flash-latest` now cost $1.50 / $7.50 (was $0.75 / $3.75). These are Google's prices from January 1, 2027; until then Google charges the old ones.
  - `gemini-2.5-pro` and `gemini-4-argon` now route to newer models and are priced as those: $1.50 / $7.50 and $4 / $20.
  - Cache reads on `claude-sonnet-5-5` now cost $0.10 per million tokens (was $0.20), matching Anthropic's price list.

## [0.1.0] - 2026-10-31

### Added

- `createSpendCap(options)` with `wrap()`, `reserve()`, `spent()` and `remaining()`.
- Limits per run, per user, per day and per user per day.
- Wrappers for the OpenAI, Anthropic and Google Gen AI SDKs, including streams and prompt caching.
- An estimate held before each call, settled from the real usage in the response.
- A price table for OpenAI, Anthropic and Google text models, built from models.dev, with `npm run prices` to refresh it.
- `BudgetExceededError`, `UnknownModelError`, `costOf()`, `priceFor()`, `estimateTokens()` and `memoryStore()`.
