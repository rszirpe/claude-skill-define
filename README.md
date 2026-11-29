# /define — plain-words explanations for Claude

A [Claude skill](https://docs.claude.com/en/docs/claude-code/skills) that makes Claude explain a term, concept, piece of code or idea **in plain words, one level deeper than a quick answer**, with a small ASCII diagram and a concrete example.

## TL;DR

### What it does

```
  /define <thing>
        |
        v
  +--------------+   is it in your project?   +--------------------+
  | pick a thing |--------------------------->| read the code/docs |
  +--------------+   yes: explain it as it    | first              |
        |            is used *there*          +--------------------+
        v
  +---------------------------------------------------+
  | one plain line -> ASCII diagram -> how it works   |
  | -> example -> why it matters -> (look-alikes)     |
  | -> (one level deeper)                             |
  +---------------------------------------------------+
        |
        v
  you: "deeper" / "why?"  ->  next layer on just that part
```

- **Plain words first:** a one-line answer with no jargon, then the picture, then the detail.
- **Explains it as your project uses it:** if the term appears in your code or docs, Claude reads them first, so the example uses your real numbers and files.
- **Short:** about one screen. The depth comes from the structure, not from length.

### When to use it

| Use `/define` when… | Example |
|---|---|
| A word in an answer lost you | `/define idempotent` |
| You want to understand something in your own code | `/define the retry budget in api/client.py` |
| A metric or acronym keeps coming up | `/define p95 latency` |
| You want the "why", not just the "what" | `/define why we debounce the button` |
| You just want the last confusing term explained | `/define` (no argument) |

Claude may also use it by itself when you ask "what is X", "what does X mean", or "explain X simply".

## Details

### Install

**Claude Code (all your projects):**

```bash
git clone https://github.com/rszirpe/claude-skill-define.git ~/.claude/skills/define
```

To update later:

```bash
git -C ~/.claude/skills/define pull
```

For one project only, clone into `<project>/.claude/skills/define` instead.

**claude.ai / Claude desktop app:** download this repo as a ZIP (green **Code** button → **Download ZIP**), then upload it in **Settings → Capabilities → Skills**.

### How to use it

1. Type `/define <thing>`. The thing can be a word, a phrase, a function name, a file, or a question.
2. Read the one-line answer and the diagram. That's often enough.
3. Want more? Reply `deeper`, `why?`, or name the part you want unpacked.

### The answer's shape

| Section | Purpose |
|---|---|
| **In one line** | The whole idea in a sentence a smart 12-year-old would follow |
| **Mental model** | A small ASCII diagram of the moving parts |
| **How it works** | 3–5 cause → effect bullets |
| **Example** | One concrete case, from your own project when possible |
| **Why it matters** | When you would actually care |
| **Don't confuse with** | Only when there is a real look-alike |
| **One level deeper** | Optional: the trade-off, edge case, or "but actually" |

### Example output (shortened)

```
## p95 latency

In one line: out of every 100 requests, 95 are this fast or faster;
only the slowest 5 are slower.

Mental model
  sort all response times, fastest -> slowest:
  [ 95% of requests                       ][5%]
                                          ^
                                    p95 = 180 ms

Don't confuse with
- Average: one slow spike barely moves it; p95 shows how bad
  the bad moments get.
```

### Files

```
define/
├── SKILL.md    the skill itself (what Claude reads)
├── README.md   this page
└── LICENSE     MIT
```

### License

[MIT](LICENSE): free to use, copy, change and share, as long as the license notice stays with it.
