# OpenAI Provider Routing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add explicit provider-based routing so the Worker can proxy true OpenAI requests.

**Architecture:** Keep Gemini behavior as the default. Add a small provider resolver and an OpenAI forwarding branch inside `LoadBalancer` for OpenAI-compatible paths.

**Tech Stack:** Cloudflare Workers, Durable Objects, TypeScript, Hono.

---

### Task 1: Provider Routing Helpers

**Files:**
- Modify: `src/handler.ts`

- [ ] Add provider constants and parsing helpers.
- [ ] Route OpenAI-compatible paths with `provider=openai` to a new OpenAI forwarding handler.
- [ ] Keep default provider as Gemini.

### Task 2: OpenAI Forwarding

**Files:**
- Modify: `src/handler.ts`
- Modify: `src/index.ts`
- Modify: `worker-configuration.d.ts`

- [ ] Add `OPENAI_API_KEY` and `OPENAI_BASE_URL` bindings.
- [ ] Forward method, path, query string, body, and content type to the OpenAI-compatible upstream.
- [ ] Replace client `Authorization` with upstream OpenAI key after Worker auth passes.
- [ ] Preserve CORS response headers.

### Task 3: Documentation And Verification

**Files:**
- Modify: `README.md`

- [ ] Document `provider=openai` / `provider=gemini`.
- [ ] Document `OPENAI_API_KEY` and `OPENAI_BASE_URL`.
- [ ] Run `npx tsc --noEmit`.
