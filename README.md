# prompt-cache-structuring

A Claude Skill that guides structuring LLM prompts (system prompts, few-shot
examples, tool definitions, retrieved/dynamic context) to maximize KV/prefix
cache hit rate — without changing model behavior.

## Why
Prefix caching only works on byte-identical prefixes. A single dynamic value
(timestamp, user name, session ID, reordered tools) placed above the "cache
line" silently kills cache hit rate for every request after it. This skill
catches that class of bug and gives a consistent layering rule:

`tools -> system prompt -> few-shots -> static context -> history -> dynamic input`

## Install
Copy this folder into your skills directory (e.g. `~/.claude/skills/` for
Claude Code, or upload via Claude.ai's skill upload), or point Claude at this
repo path.

## Structure
- `SKILL.md` — main instructions, triggers, workflow
- `references/anti-patterns.md` — before/after examples of common mistakes
- `references/provider-notes.md` — Anthropic/OpenAI/Gemini caching mechanics
