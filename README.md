# assayer

**Notes give rise to ideas. An idea is tried, and its verdict is kept, even when the verdict is "we don't know".**

The code is private, so there is nothing to install. This repository holds this
page, its docs and the claims register.

![The ideas view: ideas placed by strength, with threads down to the notes they came from](assets/ideas.webp)

*The ideas view, on a demonstration vault. Its notes, ideas, verdicts and
statuses are all invented; the real results are below.*

assayer is a folder of markdown notes, a local page to look at them, and a
search that agents can call over MCP. One person uses it, on one machine.

## How an idea is tried

1. An idea starts from a few notes and stays linked to them.
2. The bar is written before the trial, in numbers: when the idea holds, when
   it falls, when nobody can tell.
3. The ordinary method goes first. If it finds everything, the trial is too easy
   and shows nothing.
4. One agent prepares the trial, another runs it, a third judges it. They are
   often the same AI model, so they can share a blind spot.

This is a written procedure, and no code enforces it. It was written on
2026-12-24, the day the first five ideas were tried, and some of the trials did
not follow every step.

## What the trials gave

By 2026-12-24, 5 of the 17 ideas on file had been tried.

| Verdict | Ideas |
|---|---:|
| It holds | 1 |
| It has fallen | 0 |
| We don't know | 4 |

The one that holds only just does: 8 documents out of 10, with the bar at 8, and
the documents were invented. For two of the others, the trial was too easy.

One of the four is in use all the same. When a figure changes, an agent looks
for every sentence that no longer holds. In old versions of this project's own
documents it found 19 of the 20 sentences to correct, where a search for the
number found 13. It also raised 4 false alarms, against 3 for the search. It
was a single pass, and no bar had been written for it.

No idea has yet been shown to save work.

## What else it does

- **Keeps the view small.** The vault has about 3,300 files and shows about 210
  notes by default. Most of the others are archived or are translations. One
  button brings the archives back, and archiving deleted no file.
- **Searches the whole note.** BM25, with no vector database to run. Archived
  notes are left out, and the answer says when some of them would have ranked.
- **Answers agents over MCP.** The tools only read, and an agent can cap how much
  text it gets back.
- **Shows what needs a hand.** On the dashboard, red means a failure. What needs
  tidying and what is stopped on purpose are listed apart.
- **Builds its page in Rust.** One Rust program builds the local page and serves
  it. A Python step still reads the news and market databases for it. With those
  left out, it makes the same page, byte for byte, as the Python code it
  replaced. The MCP server, the guards, and the code that lists
  the queue and records a verdict are in Python.

<p>
<img src="assets/map.webp" width="50%" alt="The map of the notes, grouped by theme">
<img src="assets/dashboard.webp" width="48%" alt="The dashboard: what moved this week, project by project">
</p>

*The map of the notes and the dashboard, on the same invented vault: notes, ideas,
verdicts and statuses. The real results are in the two tables of this page.*

## Search, measured

Measured 2026-12-03 on 123 questions, each with a known answer note,
over 229 notes, with no model and no network. hit@4 is the share of questions
whose note is among the first four answers; MRR@10 rewards a note ranked near
the top. The bench does not measure the archive filter added on 2026-12-25.

| | Lexical, fields only | Whole note, the default | Whole-body `grep` |
|---|---:|---:|---:|
| hit@4 | 0.650 | **0.894** | 0.854 |
| MRR@10 | 0.555 | **0.815** | 0.748 |

On hit@4 the whole note wins 34 to 4 against the lexical arm (p = 6e-7), and
8 to 3 against `grep` (p = 0.23), so this bench does not separate it from
`grep`. The questions were written by reading their answer note, and the default
was chosen on these same questions. The other limits are in
[docs/retrieval.md](docs/retrieval.md).

## Checks

[`claims.json`](claims.json) holds the 32 published claims, the ones that appear
on a page of this repository: 25 replayed against live evidence every day, 7
kept as historical records. A failing check stops the next publish.

The vault also runs 7 model-free health probes. There were twelve until
2026-12-25: five were retired because their alerts called for no action.

## Status

Not packaged for other users: one machine, one corpus, private code. Agents have
rarely called the search so far. The ingestion that called a model has been
paused since 2026-09-09.

The same maintainer builds [NDEX](https://nd-x.app), a Swiss price index for
retro games and Pokémon cards. The two share a design language, published as
[retromorphism](https://github.com/Yyunozor/retromorphism). Fixes found on the
way have been adopted upstream, across three projects:
[Graphify](https://github.com/Graphify-Labs/graphify),
[codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) and
[obsidian-mcp-plugin](https://github.com/aaronsb/obsidian-mcp-plugin). Issues
are welcome, especially on the measurements.

More: [engines, guards, corpus](docs/details.md) · [the search bench](docs/retrieval.md) ·
[the verdict funnel](docs/funnel.md) · [the reading surface](docs/brief.md)
