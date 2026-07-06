# Common Cache-Busting Anti-Patterns

Each entry: the pattern, why it breaks caching, and the fix. Content is illustrative — apply the same logic to the user's actual prompt.

## 1. Timestamp in the system prompt

**Before:**
```
System: You are a support agent. Today's date is {current_datetime}. ...
```
Every request has a unique prefix from token zero. Cache hit rate: 0%.

**Fix:** Move the timestamp to the final dynamic layer, near the user's message, or pass it as a separate tool-callable value ("get_current_time") instead of inlining it into the static instructions.

## 2. User identity/preferences in the system prompt

**Before:**
```
System: You are Acme's assistant for {user_name}, who prefers {tone_preference} tone...
```
Every user gets a distinct cache entry — with shared infra and many users, this defeats the entire point of a shared static prefix.

**Fix:** Keep the system prompt identical for all users. Move personalization to the end, right before or as part of the current turn ("The user (Priya, prefers concise tone) says: ...").

## 3. Non-deterministic tool ordering

**Before:** Tools are serialized from a Python dict or a database query without an explicit `ORDER BY` / sort — order can vary run to run even though the content is the same.

**Fix:** Sort tool definitions by a stable key (e.g., name) before serializing, every time.

## 4. RAG/retrieved context inserted before few-shot examples

**Before:**
```
[System instructions] → [Retrieved doc chunk, changes per query] → [Few-shot examples] → [User question]
```
Because retrieved content changes per query and sits in the middle, it invalidates the cache for everything after it — including the few-shot examples that didn't need to change.

**Fix:** Reorder so retrieved/dynamic context sits after the static few-shots, not between static blocks:
```
[System instructions] → [Few-shot examples] → [Retrieved doc chunk] → [User question]
```

## 5. Dynamically selected/reordered few-shot examples

**Before:** Few-shot examples are picked per-request via similarity search over a bank of examples, so the set and order differ every call.

This is often functionally beneficial (better-matched examples) — it is a real tradeoff, not a bug. Surface it rather than "fixing" it silently:

**Fix options to offer the user:**
- Keep dynamic selection, accept lower cache hit rate on that layer, and structure everything else (tools, system prompt) statically so at least the layers above still cache.
- Switch to a small fixed set of general-purpose few-shots to gain caching, if quality difference is acceptable.

## 6. Incidental formatting non-determinism

**Before:** JSON serialized without a fixed key order, or with a library whose whitespace/float formatting isn't guaranteed stable across runs/versions.

**Fix:** Serialize with explicit `sort_keys=True` (or equivalent) and pin the serialization library/version so byte output is stable.

## 7. Conversation history mutated after the fact

**Before:** Earlier turns get "cleaned up," summarized, or re-formatted before being resent (e.g., to save tokens), which changes bytes that were previously cached.

**Fix:** Once a turn has been sent and cached, don't rewrite it. If summarization is needed for context-window reasons, do it in a clearly separate, explicitly dynamic layer rather than editing history in place.
