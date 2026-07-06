# Provider Caching Notes

General mechanics differ by provider — check which one the user's agent targets before making specific claims about pricing, TTL, or thresholds (these change over time; verify current numbers if precision matters for the user's decision).

## Anthropic (Claude)
- Supports both automatic caching (a single top-level marker, simplest default) and explicit caching (`cache_control` breakpoints placed on individual blocks, for fine-grained control).
- Cache writes cost more than normal input tokens; cache reads cost less. There's a real cost/benefit calculation, not a free win — only worth it if the same prefix is reused enough times before expiry to amortize the write cost.
- Cache has a TTL; if no request reuses it in time, it expires and the next call pays the write cost again.
- Ordering still matters regardless of mode: content after the cache point that changes doesn't invalidate content before it, but content before the cache point must still be byte-identical across calls.

## OpenAI
- Automatic prefix caching above a minimum prompt length — no explicit markers needed, but the same "identical prefix" requirement applies.

## Google Gemini
- Offers both implicit automatic caching and explicit context caching (named, reusable cache objects) for larger/longer-lived static content.

## Cross-provider constants
- All of them cache on **exact prefix match** — this skill's ordering rule applies regardless of provider.
- All of them need enough **traffic reusing the same prefix** within the cache's lifetime to pay off — low-traffic or highly bursty agents may see little benefit even with perfect structuring.
- All of them have a **practical minimum prefix size** below which caching isn't worth the overhead — very short system prompts/tool lists may not benefit much regardless of structure.

When advising a user, name which provider(s) their agent targets and adjust recommendations (e.g., "you'll need an explicit cache_control breakpoint here" vs. "this should cache automatically") rather than giving provider-agnostic advice as if it were universal.
