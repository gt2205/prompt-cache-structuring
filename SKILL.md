---
name: prompt-cache-structuring
description: Guides structuring of LLM prompts (system prompts, few-shot examples, tool/function definitions, retrieved context, user-specific data) to maximize KV/prefix cache hit rate without changing model behavior. Use this skill whenever building or reviewing an agent, chatbot, or workflow that makes repeated LLM calls with shared credentials/system prompts across many users or many turns, especially when prompt caching is enabled or being considered. Trigger this any time the user is designing a prompt template, adding few-shot examples, injecting dynamic/session/user data into a prompt, ordering tool definitions, or asking about latency/cost optimization for an LLM-backed agent — even if they don't say "caching" or "KV cache" explicitly.
---

# Prompt Cache Structuring

Restructure prompts so the maximum possible prefix is byte-identical across calls, without changing the logic, instructions, or output behavior of the prompt. This is a pure ordering/formatting optimization — if it changes what the model does, it's done wrong.

## Why this matters

Prefix/KV caching only works when the cached portion of the prompt is byte-for-byte identical to a previous request. A single differing character anywhere in the prefix — a timestamp, a username, a reordered tool list — invalidates the cache from that point forward, and every token after the divergence is recomputed at full cost and latency. In a multi-user agent with shared system prompts, this is usually a 10x+ cost difference and a large latency difference between a well-structured and poorly-structured prompt.

## The core rule

**Static content first, dynamic content last.** Order every prompt as layers, from most-stable to least-stable:

1. **Tool / function definitions** — fixed schema, same order every call
2. **System prompt / instructions** — the agent's fixed behavior spec
3. **Few-shot examples** — fixed, curated, same order every call
4. **Static reference content** — docs, schemas, retrieved-but-stable context
5. **Conversation history** — grows over time but each past turn stays fixed once written
6. **Current dynamic input** — user's live message, session data, retrieved-per-call context, timestamps

Everything in layers 1–4 should be identical across every single call for a given agent/version. Nothing user-specific, session-specific, or time-specific belongs above layer 5.

## Workflow: reviewing or designing a prompt

When invoked, walk through the target prompt (template, system message, or agent scaffold) and check each of these in order:

1. **Find anything dynamic sitting above static content.** Common offenders:
   - Current date/time injected into the system prompt
   - User's name, ID, or preferences in the system prompt
   - Session ID or request ID anywhere before the final user turn
   - Retrieved/RAG context inserted before few-shot examples instead of after
   - Random/shuffled ordering of few-shot examples or tool lists between calls
2. **Check tool definitions are emitted in a stable, deterministic order** (not dict/hash-order-dependent, not alphabetized differently per call, not filtered differently per user in a way that changes the prefix for most users).
3. **Check few-shot examples are fixed content**, not dynamically selected/reordered per request (dynamic few-shot selection is fine functionally, but flag that it breaks caching — offer the user the tradeoff explicitly rather than silently "fixing" it).
4. **Check for incidental non-determinism**: trailing whitespace differences, non-deterministic JSON key ordering, floating timestamps in logs/metadata that get concatenated into the prompt, pretty-printing differences.
5. **Verify no behavior change.** After reordering, the semantic content and instructions the model receives must be equivalent — same facts, same instructions, same examples — just reordered/moved. This is a structural refactor, not a rewrite. Do not summarize, trim, or reword content while moving it; when in doubt, move it verbatim.
6. **Note the practical minimum**: caching typically only pays off past a token threshold (roughly ~1024 tokens of stable prefix) and only when there's enough repeated traffic against the same prefix before any TTL expires. If the static prefix is short or traffic is low/bursty, say so plainly rather than over-engineering it.

## Output format

When reviewing an existing prompt, produce:
- A short diagnosis: which parts are breaking the cache prefix, in order of impact
- A reordered version of the prompt/template with the same content, layered per the rule above
- One line each on why each moved piece was moved

When designing a new prompt/template from scratch, produce the template directly in the 6-layer structure above, with placeholders clearly marked for the dynamic layer.

## Things NOT to do

- Don't invent new instructions, guardrails, or examples the user didn't ask for.
- Don't silently drop dynamic personalization to "improve" cache hit rate — always surface that tradeoff and let the user decide (e.g., dynamic few-shot selection vs. fixed few-shot + higher cache hit rate).
- Don't assume caching is on or worth it — if traffic patterns are low/bursty or the prefix is short, say the optimization may not pay off, per `references/provider-notes.md`.

## Reference files

- `references/anti-patterns.md` — concrete before/after examples of prompts that silently break caching, with the fix for each.
- `references/provider-notes.md` — how Anthropic, OpenAI, and Gemini implement prompt/context caching differently (automatic vs. explicit breakpoints, minimum token thresholds, pricing/TTL notes), so recommendations match the actual provider being used.
