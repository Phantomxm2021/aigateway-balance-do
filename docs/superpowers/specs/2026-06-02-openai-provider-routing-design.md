# OpenAI Provider Routing Design

## Goal

Add true OpenAI proxy support while preserving the current Gemini proxy and Gemini-backed OpenAI-compatible behavior.

## Routing

Clients can select the upstream provider explicitly:

- Query parameter: `provider=openai` or `provider=gemini`
- Header: `X-Provider: openai` or `X-Provider: gemini`

The query parameter wins over the header. If neither is present, the default provider is `gemini` to preserve existing behavior.

## OpenAI Upstream

When provider is `openai`, the Worker forwards OpenAI-compatible routes directly to an OpenAI-compatible upstream:

- `/v1/chat/completions`
- `/v1/completions`
- `/v1/embeddings`
- `/v1/models`

The default upstream base URL is `https://api.openai.com`. It can be overridden with `OPENAI_BASE_URL`.

## Authentication

Clients continue to authenticate to this Worker with `AUTH_KEY`. The OpenAI upstream key is read from `OPENAI_API_KEY`.

If `FORWARD_CLIENT_KEY_ENABLED` is enabled, the client `Authorization: Bearer ...` token is forwarded as the upstream OpenAI key.

## Errors

If provider is unknown, return `400`. If provider is `openai` but no upstream key is available, return `500` in normal AUTH_KEY mode or `400` in client-key forwarding mode.

## Verification

Run TypeScript type checking with `npx tsc --noEmit`.
