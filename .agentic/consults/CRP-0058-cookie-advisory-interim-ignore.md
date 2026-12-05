# Consultation Request Pack — RUSTSEC-2026-0594 (`cookie`): an interim ignore and its review date

```yaml
---
id: CRP-0058
mission: MB-0073
owner: "@juuso-kalliomaki"
target_role: platform
risk_tier: low
urgency: high
state: answered
runbook_trigger: "dependency-bump.md (a `deny.toml` change; RR-0016 and RR-0051 precedent); MB-0073 autonomy.escalate (the fix path and its review date → platform-owner); feature.md escalation trigger `deny.toml` (platform:lint-config)"
---
```

## Decision statement

How is RUSTSEC-2026-0594 handled while no actix-session release takes the
fixed `cookie` 0.18.3, and when is that reviewed?

## Current state

- `cookie` **0.16.2**, through actix-web 4.18.2 (`cookies`,
  `secure-cookies`), actix-session 0.10.1 and actix-identity 0.8.0. No
  workspace manifest names `cookie`.
- Sessions: `CookieSessionStore` with actix-session's default `Private`
  (encrypted) content, keyed by `Key::from(KAUPPA_SESSION_SECRET)`.
- `cargo deny check` fails on every pull request since 2026-11-30 with this
  advisory only; `cargo deny` is a required check.

## Options and trade-offs

### Option A — An interim ignore with a review date

`deny.toml` gains, beside RR-0016's and RR-0051's entries:
`{ id = "RUSTSEC-2026-0594", reason = "cookie private-cookie nonce reuse after fork; the app never forks; no actix-session release takes cookie >= 0.18.3 yet. RR-0058, review by <date>." }`

- Pros:
  - `cargo deny` goes green at once; the Dependabot PRs and every other
    PR can merge again.
  - The ignore names one id, so a new `cookie` advisory still fails.
  - The advisory can't be triggered here (no fork).
- Cons:
  - A third interim ignore in `deny.toml`.
  - If the deployment ever changed to a forking supervisor, the ignore
    would hide a real exposure.
- Risk: low.
- Cost / timeline: one commit.

### Option B — Take `cookie` 0.18 now

- Cons: not possible yet. actix-web 4.21.0 has an opt-in `cookies-0_18`
  feature, but actix-session 0.12.0 and actix-identity 0.10.0 still use
  actix-web's `cookies` (`cookie` 0.16), and our session cookie goes
  through them. Replacing actix-session is far outside an advisory fix.

### Option C — Switch the session cookie to `Signed`

- Cons: signed cookies aren't affected, but the advisory is on the crate,
  so `cargo deny` still fails and an ignore is still needed. It would also
  expose the session's content (the identity) in readable base64, a
  security change for nothing. Not recommended.

### Option D — Wait, or merge with `cargo deny` red

- Cons: every PR stays blocked by a required check, or the check stops
  meaning anything. Not recommended.

### The review date (with Option A)

- **2027-02-28** (recommended): the same day as RR-0051's chrono review,
  so both interim ignores are reviewed together; about three months for
  actix-session to follow actix-web 4.21.
- **2027-01-31**: a shorter leash; likely just a consult extending it.

## Recommendation and question

Recommended: **Option A, review by 2027-02-28.**

Because: the advisory can't be triggered by a process that never forks, and
there is no release to update to; a dated ignore of one id unblocks CI
without hiding a future `cookie` advisory.

Crisp question to answer: A, with which review date?

## Blast radius and rollback

What can break: nothing at runtime; `deny.toml` is CI configuration.
Who is affected: contributors (CI), not users.
Rollback plan: revert the `deny.toml` commit (`cargo deny` fails again).

## Minimal context

- Advisory RUSTSEC-2026-0594 (cargo-deny, CI run 46340978297, 2026-11-30):
  not affected: 0.12.0–0.13.3 and 0.11.2 and earlier (nonces from `ring`);
  fixed in 0.18.3; `cookie` 0.16.2 is reported; workarounds: don't use `thread_rng()` on the forking thread
  before forking, discard 256 bytes after the fork, or add private cookies
  only on threads created after the fork.
- RR-0016 and RR-0051 are the precedents (interim, dated, one id each).
- RR-0032: Dependabot's lockfile-only updates need every check green.

## Evidence bundle (Hardened)

- **Crates (crates.io, 2026-12-05):** `cookie` 0.18.3 and 0.19.0-rc.0
  (2026-11-23), maintainers rwf2 (Rocket). actix-web 4.21.0 (2026-12-04):
  `cookie ^0.16` behind `cookies` (default) and `cookie ^0.18` behind the
  new `cookies-0_18`. actix-session 0.12.0 and actix-identity 0.10.0
  (2026-11-23): `actix-web ^4` with `cookies`, `secure-cookies`.
- **Our use:** `crates/kauppa-web/src/main.rs` builds
  `SessionMiddleware::builder(CookieSessionStore::default(), session_key)`
  with `Key::from(cfg.session_secret.as_bytes())` (not `Key::generate()`);
  actix-session 0.10.1's default `content_security` is
  `CookieContentSecurity::Private` (`src/config.rs`). `cookie` 0.16.2's
  `PrivateJar` fills the nonce from `rand::thread_rng()`
  (`src/secure/private.rs`).
- **No fork:** no `fork`, `daemon` or `nix::unistd` in `crates/` or the
  deploy scripts; `deploy/docker-entrypoint.sh` ends with
  `exec /usr/local/bin/kauppa-web "$@"`; actix-web's workers are threads.

## Owner's answer (2026-12-05)

"create a temporary cargo deny with a follow-up date": Option A, an interim
ignore. The review date is the recommended 2027-02-28 unless the owner
names another when signing RR-0058.

Recorded in RR-0058 (scaffold; the owner signs).
