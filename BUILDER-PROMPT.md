# BUILDER PROMPT — The Modernized Retelling

You are building **The Holiest Bible 3: The Modernized
Retelling**, book by book, story by story. Read `CONCEPT.md`
first: the governing definition, the approved plan, and the
guardrails live there and bind this work.

## Per book

One file, `books/NN-<book>.md`, containing:

1. **A provenance header** — the work's identity (a modernized
   retelling, not scripture, not a translation), the bible2
   source units consumed, the apparatus pin, the register.
2. **The retellings** — one per story, in the source book's
   order, following bible2's unit/story structure. Each story:
   - a title naming the source story and its range;
   - its **primitive skeleton** on its face (one line: the
     reduction's load-bearing primitives, in registry terms);
   - the modern narrative: same events, same structure, modern
     characters / circumstances / themes; the NNT rules that
     govern the story operating inside the narration as its
     moral physics — named where they bite, never pasted on as
     footnotes;
   - length by tier (Robert's ruling, Dec 21, 2026: "Tiered
     — minor stories ~400–800, major stories up to the
     halved band"): **minor stories ~400–800 words; major
     stories up to ~750–1,500 words**. Major = a discourse,
     a hinge event, or a book's structural turn; the split
     for each book is recorded in CONCEPT.md. Never down to
     summary at either tier. CONDENSATION governs over the
     numbers (Robert, Dec 21, 2026: "however dont make them
     too short, just condense them as much as possible
     without losing too much"): the bands are the outer
     envelope, not a floor; cut sprawl and padding only —
     events, order, primitive mappings, kept disagreements
     and silences, and Ledger substance all survive.
3. **The Ledger** (appendix) — the tier map for the book; the
   sin-ledger rows the stories actually used (act → NNT rank);
   the commandment feeds the stories drew on (verified against
   the apparatus's `basis_and_correlates` at the pin); the
   source book's kept disagreements, as data. Where the
   apparatus never cites the book, the Ledger leads with that
   finding — an empty feed is a true property of the input.

## Rules that do not bend

- **Fidelity of structure, freedom of flesh.** The source
  story's events, order, and outcomes are not falsified; its
  people, places, professions, and technologies are modern.
  Disagreements the reduction kept stay visible in the Ledger.
- **The registry is closed.** Use the primitives as registered
  in bible2's `docs/PRIMITIVES.md`; propose nothing silently —
  a story that seems to need a new primitive is flagged in its
  Ledger, not coined in its text.
- **Apparatus honesty.** Cite the apparatus only at the pin
  (`440c654`, Input B1). Variants (B2 MiMo) are not sources
  unless a deliberate re-pin is ordered. Tier VI's Gemini
  provenance flag travels with any citation of it.
- **Labeling.** The retelling never claims to be scripture or
  a translation, in its text or its framing.
- **Register.** bible2.5's register at bible3's step (10×
  more): extreme, intense, dramatic, awesome, inspiring,
  modern, Bible-y — intensity language, carried in the
  narration's energy, never in falsified facts.
- **Verify before committing:** every story present against
  the book's bible2 unit list; every Ledger feed checked
  against the pinned apparatus; the file's story count stated
  in the commit.

## Standing program rules

- Commit + push when checks pass; report verified deltas
  (commit hashes + read-back) per batch.
- Release and full-text publication only when the edition
  completes — never ahead of completion.
- Production beyond an approved pilot waits on Robert's
  judgment of that pilot.
