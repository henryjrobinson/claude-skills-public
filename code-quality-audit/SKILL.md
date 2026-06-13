---
name: code-quality-audit
description: >
  Comprehensive code-quality audit across four lenses — dead code/files,
  over-engineering & simplification, engineering methodology/best-practice, and
  AI code-slop. Two-phase like the security audit: a fast syntactic scan finds
  leads, then a semantic pass verifies each before reporting (no deleting code
  that's reached dynamically). Produces a prioritized, file:line action list
  with estimated lines removable — it does NOT apply changes. Use on
  `/code-quality-audit [focus]`, before a refactor, or as the recurring
  "code review with simplification in mind". Focus: dead, simplify, methodology,
  slop, deps, full. For PROSE slop use stop-slop/humanizer instead.
---

# Code Quality Audit

A counterpart to the security audit. The threat here isn't an attacker — it's
complexity, dead weight, and AI-generated slop eating your future velocity. Same
discipline: grep finds *leads*, reasoning finds *findings*, and nothing is
declared dead or wrong until it's been verified.

## Operating principles

- **Verify before you cut.** Static analysis is fooled by dynamic imports,
  string-resolved routes, reflection, DI, and framework magic. Every "dead"
  candidate is traced before it's reported deletable. Mark `CONFIRMED-dead` or
  `REVIEW` — never inflate.
- **Audit only, by default.** This skill produces a prioritized list; it does
  not edit. To apply fixes use `/simplify` (quality cleanups) or `/code-review
  --fix` (bugs). Deletion is a separate, reviewed step.
- **Surgical, not a lecture.** Every finding is `file:line` + what + why +
  effort (S/M/L). No style sermons.
- **Honest coverage.** State what you scanned and what you couldn't verify.

---

## Phase 0 — Discovery (always first)

Never hardcode paths — detect them and substitute real roots into every command.

```bash
ls package.json tsconfig.json pyproject.toml go.mod 2>/dev/null
# Real source roots — USE THESE as <SRC>, do not assume src/ or apps/
find . -maxdepth 3 -type d \( -name src -o -name app -o -name server -o -name api -o -name lib -o -name agent -o -name scripts -o -name functions \) -not -path '*/node_modules/*'
# Route + schema surfaces
find . -path '*/api/*route.*' -o -name '*.sql' -o -name 'schema.*' 2>/dev/null | grep -v node_modules | head -30
```

---

## Phase 1 — Syntactic scan (leads, not findings)

Prefer real tools over greps; fall back to greps and flag the gap.

```bash
# Dead exports / unused files (best signal — use the tool if present)
npx knip 2>/dev/null || npx ts-unused-exports tsconfig.json 2>/dev/null \
  || echo "install knip/ts-unused-exports for reliable dead-export detection — greps below are weaker"

# Unused dependencies
npx depcheck 2>/dev/null | head -40

# Routes defined vs called (substitute <SRC>; adapt to Express vs Next.js)
grep -rnE "(router|app)\.(get|post|put|patch|delete)\(|export (async )?function (GET|POST|PUT|PATCH|DELETE)" <SRC> | grep -oE "/[a-zA-Z0-9/_:.-]+" | sort -u   # defined
grep -rnoE "/api/[a-zA-Z0-9/_.-]+" <SRC> | sort -u                                                                                              # called
# Routes defined but never referenced = candidates (verify dynamic dispatch in Phase 2)

# Env orphans: referenced in code vs declared in example/op.env
grep -rohE "process\.env\.[A-Z0-9_]+|os\.environ\[?['\"][A-Z0-9_]+" <SRC> | grep -oE "[A-Z0-9_]+$" | sort -u
grep -ohE "^[A-Z0-9_]+" .env.example agent/op.env 2>/dev/null | sort -u   # diff the two

# Code-slop leads
grep -rnE "catch \([a-z]*\) \{\s*\}|except.*:\s*pass" <SRC>                       # swallowed errors
grep -rnE "\b(data|info|result|temp|obj|handle|process|manager|helper|util)[0-9]?\b\s*[:=]" <SRC> | head   # generic names
grep -rnE "//\s*(Get|Set|Return|Loop|Increment|Create|Call|Check) " <SRC>        # comments narrating the next line
```

---

## Phase 2 — Semantic audit (the four lenses)

### Lens A — Dead code & files
- Exports/functions/consts with zero importers; files imported by nothing.
  **Verify**: dynamic `import()`, `require(variable)`, string route registration,
  DI containers, framework auto-loading (Next.js file routing, decorators) before
  declaring dead.
- Dead routes: defined but no caller in frontend/agent. Verify no dynamic path build.
- Unused DB tables/columns: in schema, never queried. Verify no raw SQL / ORM
  string access.
- Dead feature flags / env vars: referenced but never set, or hardcoded to one
  branch (the other branch is dead code).
- Net-zero migrations, commented-out blocks, `*.bak`/scratch files.

### Lens B — Over-engineering & simplification (the ponytail ladder)
- Abstractions with one implementation (interface/factory/HOC/hook used once) → inline.
- Hand-rolled code the stdlib/platform/an installed dep already does → replace.
- Duplicate functionality: two date libs, two HTTP clients, two validators → consolidate.
- Wrappers that only forward args; config for values that never change.
- Deeper nesting / longer functions than the logic needs → flatten, split.

### Lens C — Engineering methodology / best-practice
Check against the project's own standards (CLAUDE.md). Flag, with file:line:
- Functions >50 lines or doing >1 thing; nesting >3; >4 params (use config object).
- **Fail-loud violations**: empty catch, swallowed errors, `{success:true}` on
  partial failure, silent env fallbacks (cross-refs the security audit).
- Inputs not validated at boundaries; resources not cleaned up.
- Generic names (`data`, `handle`, `manager`); magic numbers; mutable global state.
- Copy-pasted blocks (DRY); missing test for non-trivial logic.
- Separation-of-concerns breaks (route handler doing DB + business logic + formatting).
- Async: callbacks mixed with promises; unhandled rejections; sequential awaits that
  could be `Promise.all`.

### Lens D — AI code-slop (distinct from prose slop)
The tells that LLM-generated code leaves behind:
- Comments that restate the code (`// increment counter` above `counter++`).
- Defensive boilerplate for impossible cases; try/catch that only re-throws.
- Re-implementing what the language ships (manual `dict(zip())`, hand-rolled debounce).
- Over-genericized single-use code ("flexibility" nobody asked for).
- Redundant intermediate variables; ceremony around a one-liner.
- Speculative TODOs, scaffolding "for later", config that's never read.
> Prose slop (docs, UI copy, READMEs) → use `stop-slop` / `humanizer`, not this.

---

## Phase 3 — Verification

For each candidate: **CONFIRMED-dead/safe-to-cut** (you traced zero live
references incl. dynamic) or **REVIEW** (couldn't prove; say why). Anything
behind dynamic dispatch, reflection, or external/runtime callers → REVIEW, not
delete. A wrong "safe to delete" is how you break prod.

---

## Report

Save to `docs/code-quality-audit-<YYYY-MM-DD>.md`. Open with a parsable line for
the recurring job:

```
CODE_QUALITY_VERDICT: <findings> findings, ~<N> lines removable, <D> deps removable
```

Then:

```markdown
# Code Quality Audit — <date> — <project@commit>

## Summary
Files analyzed, findings by lens (dead/simplify/methodology/slop), est. lines &
deps removable, one-line health read.

## P1 — Delete now (CONFIRMED, zero risk)
`file:line` — what — why dead — effort S/M/L

## P2 — Delete after verification (REVIEW)
`file:line` — what — what to check first (dynamic caller? external consumer?)

## P3 — Refactor / simplify
`file:line` — over-abstraction/duplication/stdlib-replaceable — proposed shorter form

## P4 — Methodology & slop
`file:line` — rule violated (CLAUDE.md ref) or slop pattern — fix

## Do Not Touch
Looked dead, is actually used — and why (so next run doesn't re-flag).

## Coverage
Scanned <roots>; tools used (knip/depcheck/...); what was NOT checked.
```

After saving, give a 5-line summary and the single highest-leverage cut.

---

## Modes

- `/code-quality-audit` — full Phase 0–3, all four lenses.
- `/code-quality-audit --quick` — Phase 0–1 + obvious dead code only (~10 min, lower assurance; say so).
- `/code-quality-audit <focus>` — one lens: `dead`, `simplify`, `methodology`, `slop`, `deps`.

## Limitations (state in every report)
Static analysis under-detects dynamic references and over-flags single-use code
that's intentionally split. This audit lists candidates with a confidence level;
it does not delete. Confirm REVIEW items before cutting.
