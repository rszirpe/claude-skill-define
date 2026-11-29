---
name: define
description: Explain a term, concept, piece of code or idea in plain words, one level deeper than a quick answer — what it is, why it exists, how it works — with a small ASCII diagram and a concrete example. Use when the user types /define <thing>, or asks "what is X", "what does X mean", "explain X simply", or seems lost in jargon.
---

# Define

Give the user a real understanding of one thing, fast. The reader is visual and does not read long text, so the shape of the answer matters as much as its content: plain words first, a picture, then just enough depth to see *why* it works.

## 1. Pick the thing

- `/define <thing>` → explain `<thing>`.
- `/define` alone → explain the most recent term or idea in the conversation that the user is likely unsure about. If more than one fits, ask which one in a short numbered list.

## 2. Ground it before explaining

- If the thing appears in the current project or conversation (a function, a flag, a metric like "p95", a file), look it up first — read the code or doc — and explain it **as it is used here**, not only in general. A generic definition that misses the local meaning is the most common way this goes wrong.
- If you are unsure of a fact, say so plainly rather than smoothing over it.

## 3. Answer in this shape

```
## <Thing>

**In one line:** <a sentence a smart 12-year-old would follow; no jargon>

**Mental model**
<small ASCII diagram, about 75 chars wide max, showing the moving parts>

**How it works**
- <3–5 short bullets, cause → effect>

**Example**
<one concrete example; use the user's own project or conversation when possible>

**Why it matters**
- <when the user would actually care about this>

**Don't confuse with** (only if there is a real look-alike)
- <X> — <one-line difference>

**One level deeper** (optional)
- <1–3 bullets on the next layer: the trade-off, the edge case, the "but actually">
```

## Style rules, and why

- **Plain words.** Any jargon you must use gets defined inline in a few words the first time — otherwise the explanation just moves the confusion one word over.
- **An analogy if it clarifies**, never one that needs its own explanation.
- **Short.** Aim for one screen. Cut any bullet that restates another. Depth comes from the "how it works" and "one level deeper" parts, not from length.
- **No preamble** ("Great question…") and no closing summary that repeats the answer.
- **Diagrams in ASCII**, simple boxes and arrows, so they render everywhere.

## Follow-ups

If the user says "deeper", "why?", or names a part of the answer, go one layer further on just that part, in the same shape but shorter.
