# Consultation Request Pack — Descriptions that sqlx 0.9 made stale: `AGENTS.md`'s tech stack and a `Cargo.toml` comment

```yaml
---
id: CRP-0060
mission: MB-0041
owner: "@juuso-kalliomaki"
target_role: platform
risk_tier: low
urgency: low
state: answered
runbook_trigger: "AGENTS.md → Lifecycle (any agent-proposed change to AGENTS.md goes through a CRP and closes in an RR; Mentorship Pack changes → owner); feature.md escalation trigger `AGENTS.md`; a `Cargo.toml` comment (platform-owner, as in CRP-0042)"
---
```

## Decision statement

Approve the exact corrections below: one line of `AGENTS.md`'s tech stack
(owner) and one comment in `crates/kauppa-core/Cargo.toml` (platform). Both
describe the dependency tree before MB-0041's sqlx 0.9 upgrade (#158).
They are corrections: no rule changes.

## Terms

- **Correction**: an edit that makes a description match the code as it is
  (CRP-0042's term). A rule's meaning doesn't change.

## Current state

With #158 (sqlx 0.9.1, `libsqlite3-sys` 0.40.0):

| Where | Says | Is |
| --- | --- | --- |
| `AGENTS.md:41` | "sqlx (SQLite, runtime-tokio-rustls)" | `runtime-tokio-rustls` no longer exists in sqlx 0.9; the workspace asks for `runtime-tokio`, `tls-rustls`, `sqlite-bundled`, `sqlite-unlock-notify` (`Cargo.toml`). SQLite is compiled in (bundled, 3.54.1). TLS is unused by SQLite; it is kept only to map 0.8's features one to one |
| `crates/kauppa-core/Cargo.toml:23-24` | "Resolves to the sha2 0.10.9 already locked through sqlx and cookie: no new package." | sha2 0.10.9 comes only through `cookie` 0.16.2 now; sqlx-core 0.9.1 uses sha2 0.11.3 (`cargo tree -i sha2`) |

The neighbours on `AGENTS.md:40-42` name a major version where one matters
(actix-web 4, handlebars 6, htmx 2); the rest of the paragraph matches the
manifests (edition 2024, Tokio 1, actix-session 0.10, actix-identity 0.8,
tracing-actix-web 0.7, argon2 0.5, thiserror 2, anyhow 1).

## Proposed text

### Q1 — `AGENTS.md` line 41 (owner)

#### Option A — the version and what matters about it (recommended)

```diff
 **Tech stack.** Rust 2024 edition · Tokio · actix-web 4 · actix-session + actix-identity ·
-sqlx (SQLite, runtime-tokio-rustls) · handlebars 6 · htmx 2 · tracing + tracing-actix-web ·
+sqlx 0.9 (bundled SQLite) · handlebars 6 · htmx 2 · tracing + tracing-actix-web ·
 argon2 (password hashing) · thiserror / anyhow.
```

- Pros: matches how the line names actix-web, handlebars and htmx; says
  the one thing a reader needs (SQLite is compiled in, not the system
  library, which RR-0039 rejected); no feature names to go stale.
- Cons: the version goes stale at the next sqlx minor (0.10), as "actix-web
  4" would at 5.

#### Option B — the smallest edit

`sqlx (SQLite, runtime-tokio)`: only the renamed runtime feature.

- Pros: one word changes.
- Cons: still a feature list, and an incomplete one (no TLS, bundling or
  unlock-notify); the next rename makes it stale again.

#### Option C — Option A plus the query cache

`sqlx 0.9 (bundled SQLite; queries checked at compile time against .sqlx/)`

- Pros: points an agent at the offline cache it must regenerate
  (`scripts/sqlx-prepare.sh`, RR-0037).
- Cons: more than a correction (it adds a description that
  `persistence.md` already carries); a longer line.

Line 3 ("Last reviewed: 2026-11-15") stays: this is a one-line correction,
not a review of the file.

### Q2 — `crates/kauppa-core/Cargo.toml` lines 23-24 (platform)

```diff
 # Invitation token hashing (MB-0023, RR-0012 sub-answer 6). Resolves to the
-# sha2 0.10.9 already locked through sqlx and cookie: no new package.
+# sha2 0.10.9 already locked through cookie (sqlx 0.9 uses 0.11): no new
+# package.
 sha2 = "0.10"
```

No version change: `sha2 = "0.10"` stays, so `Cargo.lock` doesn't change.

## Recommendation and question

Recommended: **Q1 A; Q2 as proposed.**

Because: both are corrections that make a description match the tree with
sqlx 0.9; A keeps the tech-stack line in its own style without a feature
list that the next rename would break.

Crisp questions:

1. `AGENTS.md:41`: A, B or C (or other text)?
2. The `Cargo.toml` comment as proposed?

## Blast radius and rollback

What can break: nothing at build or run time (Markdown, a TOML comment).
Who is affected: readers of `AGENTS.md` (agents and people).
Rollback plan: revert the roll-back commit.

## Minimal context

- MB-0041 / RR-0039: the sqlx 0.9 upgrade (#158), its features mapped one
  to one in `Cargo.toml`.
- CRP-0042 / RR-0042 (MB-0050): the precedent for corrections to
  `AGENTS.md` and `Cargo.toml` comments, applied as the RR's roll-back.

## Evidence bundle (Hardened)

- `Cargo.toml` on #158's branch: `sqlx = { version = "0.9", … features =
  ["runtime-tokio", "tls-rustls", "sqlite-bundled", "sqlite-unlock-notify",
  "macros", "migrate", "chrono", "uuid"] }`.
- sqlx 0.9.1's features (crates.io): no `runtime-tokio-rustls`; `sqlite`
  = `sqlite-bundled` + deserialize + load-extension + unlock-notify.
- `cargo tree -i sha2@0.10.9 --depth 1` on #158's branch: `cookie v0.16.2`,
  `kauppa-core`; `cargo tree -i sha2@0.11.3 --depth 1`: `sqlx-core v0.9.1`,
  `sqlx-macros-core v0.9.1`.
- `AGENTS.md:40-42` and the workspace manifest's versions, compared
  2026-12-05.

## Owner's answer (2026-12-05)

"Option A, Q2 ok": Q1 A (`AGENTS.md` line 41 → "sqlx 0.9 (bundled
SQLite)"); Q2 as proposed (the sha2 comment in
`crates/kauppa-core/Cargo.toml`).

Recorded in RR-0060 (scaffold; the owner signs).
