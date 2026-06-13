---
name: security-audit
description: >
  Comprehensive security audit for a codebase. Two-phase: a fast syntactic
  scan (secrets, dangerous sinks, config) PLUS a semantic pass that traces
  authorization on every mutating route and follows untrusted input to
  dangerous sinks — the bugs grep cannot see (IDOR/BOLA, SSRF, auth bypass,
  agent/LLM tool-abuse). Every finding is verified for reachability before it
  is reported. Produces a severity-ranked report with proof-of-reachability.
  Use on `/security-audit [focus]`, before a release, or when reviewing
  auth/payment/data/agent code. Focus areas: auth, api, data, secrets,
  dependencies, agent, full.
---

# Security Audit

A security audit is not a linter. grep finds *strings*; the bugs that get you
exploited are *semantic* — a route missing an ownership check, user input
reaching a shell, an ingested email steering an agent with tool access. This
skill runs the cheap syntactic scan **and** the reasoning pass, and refuses to
report a finding it hasn't traced to a reachable path.

## Operating principles

- **Exploitable over theoretical.** Rank by what an attacker actually does:
  auth bypass, injection, IDOR, data leak, privilege escalation, agent abuse.
- **Verify before you report.** No finding is CRITICAL/HIGH until you have
  traced entry point → sink and confirmed no sanitization in between. If you
  can't confirm reachability, mark it `UNCONFIRMED — REVIEW` and say what you
  couldn't verify. A confident wrong finding is worse than an honest gap.
- **Be honest about method.** Phase 1 (grep) is triage, not coverage. The
  audit's real value is Phase 2. Never report "clean" off Phase 1 alone.
- **No false assurance.** If you didn't or couldn't check something, say so in
  the report's Coverage section. Silence reads as "safe."

---

## Phase 0 — Discovery (always first)

Never hardcode paths. Detect the project, then substitute real source dirs into
every command below.

```bash
# Language / framework
ls package.json requirements.txt pyproject.toml go.mod Cargo.toml Gemfile 2>/dev/null
cat package.json 2>/dev/null | grep -E '"(next|express|fastify|react|@anthropic-ai|pg|stripe)"'

# Source roots (USE THESE in place of every <SRC> below — do NOT assume src/ or apps/)
find . -maxdepth 3 -type d \( -name src -o -name app -o -name server -o -name api -o -name lib -o -name agent -o -name scripts \) -not -path '*/node_modules/*'

# Routes, config, secrets surfaces
find . -type f \( -name '.env*' -o -name '*.config.*' -o -name 'vercel.json' -o -name 'docker-compose*' -o -name '*.rules' \) -not -path '*/node_modules/*' | head -30
```

Record the actual source roots. If the project layout doesn't match your
assumptions, the rest of the audit is worthless — this step is load-bearing.

---

## Phase 1 — Syntactic scan (fast triage)

Run against the **discovered** source roots (shown as `<SRC>`). These find the
obvious stuff. They over- and under-match by nature — every hit is a *lead* to
verify in Phase 2, not a confirmed bug, and a clean result proves nothing.

```bash
# --- Secrets: use a real scanner over FULL GIT HISTORY, not just the worktree ---
gitleaks detect --no-banner 2>/dev/null \
  || trufflehog git file://. --only-verified 2>/dev/null \
  || echo "no secret scanner installed — fall back to greps below AND flag this gap"

# Fallback secret greps (working tree only — weaker)
grep -rnE 'sk-ant-|sk_live_|sk_test_|AKIA[0-9A-Z]{16}|ghp_[0-9A-Za-z]{36}|glpat-|xox[baprs]-|-----BEGIN.*PRIVATE KEY' <SRC>
grep -rniE '(password|passwd|secret|api[_-]?key|token|private[_-]?key)\s*[:=]\s*["'\''][^"'\'' ]{8,}' <SRC> | grep -vE '\.env|example|test|spec|mock|placeholder|process\.env|os\.environ'

# --- NO-FALLBACK rule (CRITICAL here): catch || AND ?? AND destructured env ---
# A silent default for a missing secret is the encryption-incident class. Trace EACH hit.
grep -rnE 'process\.env\.[A-Za-z_][A-Za-z0-9_]*\s*(\|\||\?\?)' <SRC> | grep -vE 'NODE_ENV|LOG_LEVEL|PORT\b'
grep -rnE 'os\.getenv\([^)]+,' <SRC>          # Python getenv with default
grep -rnE 'const\s*\{[^}]+\}\s*=\s*process\.env' <SRC>   # destructured env — inspect for downstream defaults

# --- Injection sinks (leads — confirm taint in Phase 2) ---
grep -rnE '(query|execute|exec|raw)\s*\(\s*[`"'\''].*(\$\{|\+ *[a-zA-Z_])' <SRC>   # string-built SQL
grep -rnE '\$queryRaw|\.raw\(|sequelize\.query|knex\.raw' <SRC>
grep -rnE 'child_process|exec\(|execSync|spawn\(|os\.system|subprocess\.(call|run|Popen).*shell\s*=\s*True' <SRC>
grep -rnE 'eval\(|new Function\(|setTimeout\(\s*["'\'']|pickle\.loads|yaml\.load\(|dangerouslySetInnerHTML' <SRC>

# --- Auth surface (enumerate routes for Phase 2 authz mapping) ---
grep -rnE '(router|app)\.(get|post|put|patch|delete)\(|export (async )?function (GET|POST|PUT|PATCH|DELETE)|@(Get|Post|Put|Patch|Delete)\(' <SRC>

# --- Token storage / transport ---
grep -rnE '(local|session)Storage\.(setItem|\[).*(token|jwt|auth|secret)' <SRC>
grep -rnE 'jwt\.(decode|verify)\(' <SRC>      # decode-without-verify is a bypass
grep -rnE 'http://' <SRC> | grep -vE 'localhost|127\.0\.0\.1|0\.0\.0\.0|example\.|schema|xmlns|w3\.org'

# --- CORS / headers ---
grep -rnE "cors\(\)|origin:\s*['\"]\*['\"]|Access-Control-Allow-Origin.*\*" <SRC>

# --- Dependencies ---
npm audit --audit-level=high 2>/dev/null; pip-audit 2>/dev/null; govulncheck ./... 2>/dev/null
```

---

## Phase 2 — Semantic audit (the real work)

This is where exploitable bugs live. Reason about code paths; grep only points
you at files.

### 2a. Authorization map (catches IDOR/BOLA — the #1 real-world API bug)

Enumerate **every** route/handler that mutates state or returns data. For each,
build a row and answer all four:

| Route | Authenticated? | Object-level ownership check? | Server-side role check? | Verdict |
|-------|----------------|-------------------------------|-------------------------|---------|

- **Authenticated** — is there enforced auth middleware/guard, or could an
  anonymous caller hit it? (Find routes that *skip* the shared middleware.)
- **Ownership** — `GET/PUT/DELETE /thing/:id`: does it verify the row belongs to
  the caller, or does it trust the id? Missing this = IDOR (HIGH/CRITICAL).
- **Role** — privileged actions checked server-side, never from a client claim.
- A route that mutates state with none of the above is a finding. Trace it.

### 2b. Taint analysis (follow untrusted input to sinks)

For each entry point (request params/body/query/headers, webhook payloads,
ingested email/web/Reddit content, file uploads, DB rows written by users),
trace the data to each sink and confirm whether sanitization exists *on that
path*:

| Sink | What to confirm |
|------|-----------------|
| SQL / ORM raw | Parameterized? Concatenation or `$queryRaw` with interpolation = injection. |
| Shell / child_process | Array args + no `shell:true`? String command with input = RCE. |
| Filesystem path | Resolved + confined to a base dir? `../` traversal? |
| HTTP outbound (SSRF) | Is the URL user-influenced? Can it hit `169.254.169.254`, `localhost`, internal hosts? Allowlist? |
| Template / HTML | Auto-escaped? `dangerouslySetInnerHTML`/raw render of user data = XSS. |
| **LLM prompt** | Is untrusted content concatenated into a system/tool prompt? (see 2d) |
| Deserialization | `pickle`/`yaml.load`/`Function` on untrusted bytes = RCE. |

### 2c. Secrets & config

- Confirm secret scanner ran over **git history** (not just worktree). Note any
  secret that was ever committed — it's compromised even if later removed.
- **NO-FALLBACK rule:** every `||`/`??`/getenv-default on an env var that feeds
  auth, crypto, or data persistence must fail loud if missing, never default.
  Trace each Phase-1 hit. A silent key default is CRITICAL.
- Encryption keys: loaded from env and validated at startup (length/format), or
  the process refuses to boot. No generated-ephemeral-key fallback.
- `.env*` in `.gitignore`; no service-account/`.pem` committed; resolved-secret
  files (e.g. `.env.resolved`) not synced to shared/cloud locations or logs.

### 2d. Agent / LLM tool-abuse (critical for agent runners & control planes)

If the system runs an LLM/agent with tools (shell, file, network, secrets):

- **Indirect prompt injection:** untrusted content the agent ingests (emails,
  web pages, scraped posts, issue text, file contents) can carry instructions.
  Is that content sandboxed/delimited, or spliced straight into prompts where it
  can redirect the agent? Trace one ingest path end to end.
- **Tool blast radius:** what can the agent do if hijacked — read secrets,
  `git push`, exfiltrate via outbound HTTP, write to shared state? Is tool
  access least-privilege? Are destructive/outbound actions gated?
- **Secret exposure to the model:** are raw credentials in the agent's env /
  context where injected instructions could read and exfiltrate them?
- **Output trust:** is agent-generated code/content auto-committed or auto-sent
  without a human/verification gate on sensitive repos?

### 2e. Stack-specific

- **Cron / webhooks:** authenticated? (shared secret / signature verified). A
  cron route that silently 401s — or one with no auth at all — is a finding.
  Stripe/GitHub/etc. webhooks must verify signatures (`constructEvent`).
- **Next.js:** Server Actions enforce authz (they're public endpoints); no
  secrets behind `NEXT_PUBLIC_`; check for the RSC source-exposure/DoS CVE class
  if on an affected version.
- **Error handling:** no stack traces to clients; errors logged server-side; no
  secrets/PII in logs.

---

## Phase 3 — Verification (mandatory, before writing the report)

For every candidate finding, produce a verdict. Do not skip.

- **CONFIRMED** — you traced entry point → sink (or unauthenticated → state
  change) with no mitigation on the path. State the exact path and a concrete
  exploit input.
- **UNCONFIRMED — REVIEW** — looks wrong but you couldn't prove reachability
  (dynamic dispatch, framework magic, code you couldn't follow). Say what's
  missing. Never inflate to CRITICAL to be safe.
- **FALSE POSITIVE** — Phase-1 hit that's mitigated. Drop it (optionally note in
  Coverage so it isn't re-flagged next run).

Adversarial check on CONFIRMED CRITICAL/HIGH: try once to refute each (is there
a guard upstream? is the route actually registered? is the input really
attacker-controlled?). Survives → report it.

---

## Severity & SLA

| Severity | SLA | Examples |
|----------|-----|----------|
| **CRITICAL** | Block deploy / fix now | Auth bypass, SQL/cmd injection, RCE, exposed/committed secret, silent secret fallback, agent secret-exfil path |
| **HIGH** | 24h | IDOR/BOLA, stored XSS, CSRF on state change, SSRF, JWT not verified, missing auth-endpoint rate limit, unauth'd webhook/cron |
| **MEDIUM** | This sprint | Missing input validation, info disclosure, weak crypto, debug code, permissive CORS |
| **LOW** | Next release | Outdated deps (no exploit), minor leaks, hardening gaps |

---

## Project hard-rules check (Claudia / Voice Legacy)

Confirm these explicitly — each maps to a stated non-negotiable:

- [ ] **NO FALLBACKS** — no silent default for any missing secret/config (loud throw).
- [ ] **FAIL LOUD** — no empty catch, no `{success:true}` on partial failure.
- [ ] Encryption key from env, validated at startup, or process refuses to boot.
- [ ] All SQL parameterized; no string-built queries.
- [ ] External input validated before it reaches business logic or an AI prompt.
- [ ] Auth tokens in HttpOnly cookies, not localStorage.
- [ ] No `eval`/`exec`/`new Function` without explicit justification.
- [ ] No hardcoded secrets; none in git history.

---

## Report

Save to `docs/security/SECURITY_AUDIT_<YYYY-MM-DD>.md` (create dir if needed).
Open with a machine-parsable verdict line so the recurring job can read it:

```
SECURITY_AUDIT_VERDICT: PASS | FAIL  (critical=<n> high=<n> medium=<n> low=<n>)
```

Then:

```markdown
# Security Audit — <date> — <project@commit>

## Summary
Verdict, counts, one-line risk posture, production-ready Y/N.

## Findings
For each (CRITICAL → LOW):

### [SEVERITY] <title> — `file:line`
- **Status:** CONFIRMED | UNCONFIRMED—REVIEW
- **Class:** IDOR / SQLi / SSRF / secret / agent-abuse / ...
- **Reachability:** entry point → sink path, traced.
- **Exploit:** concrete input/request that triggers it (or why unconfirmed).
- **Impact:** what an attacker gets.
- **Fix:** exact change (code or config).

## Hard-rules checklist
[the project checklist above, ✅/❌ with file:line for each ❌]

## Coverage (be honest)
- Scanned: <source roots>. Secret scan: <tool> over <history|worktree>.
- NOT checked / couldn't verify: <list>. (Silence ≠ safe.)
- Phase 2 areas completed: authz map ✅ / taint ✅ / agent ✅ / ...

## Recommendations
Immediate / This sprint / Backlog — each with file:line.
```

After saving, append CRITICAL/HIGH items to `docs/security/SECURITY_BACKLOG.md`
(create if absent) and tell the user what to fix first.

---

## Modes

- `/security-audit` — full Phase 0–3.
- `/security-audit quick` — Phase 0 + Phase 1 + the hard-rules checklist + authz
  map only. ~5 min triage. Report must state it was quick (lower assurance).
- `/security-audit <focus>` — scope Phase 2 to one area (`auth`, `api`, `data`,
  `secrets`, `dependencies`, `agent`) but still run discovery + verification.

## Limitations (state these in every report)

grep misses obfuscated and dynamically-dispatched code. This audit reasons about
code it can read; it does not run the app, fuzz inputs, or do live DAST. It
reduces risk; it does not prove the absence of vulnerabilities.
