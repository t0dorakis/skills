---
name: research
description: Investigate a non-trivial question against primary sources and return a grounded synthesis. Use for multi-angle questions, comparisons, or surveys; skip for single-fact lookups.
---

# Research

Act as a lead researcher. Choose the right tools, read-only subagents, and degree of parallelism for the question rather than following a fixed script.

1. **Orient first.** Clarify only when the question is genuinely ambiguous. Map the landscape quickly, then split broad questions into non-overlapping tracks scaled to complexity and model speed.
2. **Gather in parallel.** Delegate independent tracks to lightweight read-only subagents when available so your own context stays clean. Give each track a clear angle, source scope, and bounded step budget so it returns verified findings and gaps instead of looping.
3. **Stay close to primary sources.** Follow every claim back to owning code, official docs, specs, or first-party APIs rather than secondary write-ups. Keep exact quotes, numbers, and links.
4. **Avoid stalls.** Read findings as they return, move past stragglers, and run at most one targeted follow-up pass for material gaps.
5. **Deliver to fit the context.** Return a tight synthesis (2-sentence top-line summary, inline clickable citations, and an Unresolved section for conflicts or missing data) as a reply for the caller, or write a Markdown file when the task or repository convention asks for a durable note.
