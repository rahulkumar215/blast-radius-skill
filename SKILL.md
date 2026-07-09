---
name: blast-radius
description: Traces the full upstream/downstream blast radius of changing a shared concept — a DB column, a derived/aggregated value (totals, cost/kg, rollups), or a CONTEXT.md term — before editing: every read/write site, the DB ripple (views, RPCs, triggers, FKs), and each derived value it affects, then emits a structured Impact section. Use when planning or grilling a change, before altering a column, field, or migration, or whenever asking where something is used or what a change could break across the app — impact analysis, ripple effects, downstream consumers.
---

# /blast-radius

Find everywhere a concept lives **before** you change it, so a narrowly-scoped edit
never silently desyncs something upstream or downstream. This is the single source of
truth for the impact-trace **procedure** and the **Impact section template**. Other
places (the grill step, the policy doc, the ExitPlanMode hook) point here; they never
restate it.

## When to run

- **Always, at plan time**, when a change touches a *shared concept* (see recognition below) — woven into `/grill-with-docs` and any planning.
- **On demand**, invoked directly, just to see where something is used and how it connects.

Run it **before** committing to an approach — not after editing. The whole point is that
the plan accounts for the blast radius up front.

## Recognition — what counts as a "shared concept" (trace by default)

The operating rule is **heuristic, not a maintained list**: a change is "shared" — and
must be traced — if it touches any of:

- a **DB column / table / enum** (or a migration that alters one),
- a **derived or aggregated value** (totals, cost/kg, rollups, summaries, matching logic),
- a **term defined in `CONTEXT.md`**.

When in doubt, **it is shared — trace it.** Only pure styling / copy / layout with no data
or derived-value involvement is exempt.

`CONTEXT.md` is a **seed, not a gate**: it lists already-known overloaded terms (Freight,
Expense Group, location, …) so they get a head start, but the heuristic above catches
concepts that aren't in it yet. Never treat the glossary as an allowlist — a concept's
absence from it is not permission to skip the trace.

## Procedure

1. **Name the concept(s) and every identifier.** The column name, field, function,
   route, and the user-facing term. Pull synonyms/aliases from the concept's `_Avoid_`
   list in `CONTEXT.md` (e.g. freight is also entered historically as a line *item*) — old
   names are exactly what a naive grep misses.

2. **Live search is the source of truth.** `grep` the codebase for every identifier and
   alias — reads *and* writes. This is re-run **every time**; never read a prior Impact
   section as a shortcut (a snapshot is history, not a cache). Cover: components/pages,
   `src/lib/**` rollups/helpers, API routes, and `src/types/database.ts`.

3. **DB ripple.** Check the schema for everything else that reads the changed column:
   **views, RPCs/functions, triggers, FK references, and other tables**. A migration that
   alters a column must list every DB object that consumes it. Use the Supabase MCP
   (`list_tables`, `execute_sql` against `information_schema`) on **dev** to confirm.

4. **Consult graphify as a date-stamped hint — never trusted alone.** Check
   `graphify-out/graph.json`'s mtime first and state it. The post-commit hook keeps the
   *structural* layer fresh per commit (zero API cost); the `GRAPH_REPORT.md` narrative
   (god nodes, "surprising connections") only refreshes on a full LLM rebuild, so treat it
   as possibly-stale. Use `graphify query "…"`, `graphify path "A" "B"`, `graphify explain
   "X"` to surface *non-obvious neighbours* a flat grep won't — then **re-grep every hit
   live** before trusting it. graphify can only add candidates; it can never confirm them.

5. **Read the "why".** `CONTEXT.md` for the canonical meaning and `docs/adr/` for any
   decision that made the field load-bearing (e.g. ADR-0008 freight, ADR-0009 expense
   grouping). If your plan contradicts an ADR, say so explicitly.

6. **Classify every touchpoint and emit the Impact section** (below). Each site gets an
   explicit **change | keep | safe** verdict — no silent omissions.

7. **Propose doc updates.** If the trace revealed a new durable link or a new overloaded
   term, propose the `CONTEXT.md`/ADR update; don't write it silently.

## Impact section template

Emit exactly this shape. Keep the heading text stable — the ExitPlanMode hook looks for it.

```markdown
## Impact / Blast Radius

**Concept(s) touched:** <column / field / term + identifiers and known aliases>
**Why load-bearing:** <one line; cite CONTEXT.md term / ADR-NNNN if any>

**Upstream (feeds this):**
- <file:line> — <how it sets/produces the value>

**Downstream (consumes/derives this):**
- <file:line> — <how it reads/derives the value>

**DB ripple:** <views / RPCs / triggers / FK references / other tables that read the
column — or "none (verified via information_schema)">

**Per-touchpoint verdict:**
| Touchpoint | Effect of change | Action |
|---|---|---|
| <site> | <what happens> | change / keep / safe |

**Verification:** grep <terms> (<N> hits, <M> files); ADR-<nn> read;
graphify graph.json dated <YYYY-MM-DD>, <fresh/stale> — re-grepped live.
**Proposed doc updates:** none / add CONTEXT term <X> / draft ADR-00NN.
```

If nothing shared is touched, the section is still required and reads exactly:
`## Impact / Blast Radius` → **"Touches no shared concept (verified)."**

**Worked example (by reference, not copy):** ADR-0008 (gate-inward freight) + ADR-0009
(expense grouping) are a real traced case — freight is matched field-to-field in bill-check,
classified for the Expense Summary, and feeds owner cost/kg. Read those rather than
restating the example here.

## Invariants (the anti-drift rules)

- **Live code is the only source of truth for "where used."** Re-grep every run.
- **Recorded Impact sections are history, never a cache** — never read an old one as truth.
- **No maintained list mirrors the schema.** Recognition is heuristic; `CONTEXT.md` seeds, never gates.
- **graphify is a date-stamped hint, never authoritative** — every hint is re-verified live.
