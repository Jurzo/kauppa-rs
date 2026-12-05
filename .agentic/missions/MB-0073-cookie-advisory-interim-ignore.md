# Mission Brief — An interim ignore for the `cookie` advisory RUSTSEC-2026-0594

```yaml
---
id: MB-0073
owner: "@juuso-kalliomaki"
goal: "`cargo deny check` passes again on `main` and on every pull request: RUSTSEC-2026-0594 (`cookie` private-cookie nonces can repeat in processes that fork) is listed in `deny.toml`'s `ignore` with its reason and a review date, until a release of actix-session takes `cookie` 0.18.3 or later."
non_goals:
  - "Any `Cargo.toml` or `Cargo.lock` change, including actix-web 4.21's `cookies-0_18` feature or actix-session 0.12 / actix-identity 0.10 (they still use `cookie` 0.16)."
  - "Changing how sessions are stored or protected (`CookieSessionStore`, encrypted content, the session key)."
  - "Ignoring any other advisory, or this one without a review date."
acceptance:
  - id: P1
    property: "`cargo deny check` passes. `deny.toml`'s `[advisories] ignore` has one new entry, RUSTSEC-2026-0594, with a reason naming RR-0058 and the review date the RR approves, and a comment above it as RR-0016's and RR-0051's entries have."
    check: cargo deny check
  - id: P2
    property: "The pull request changes `deny.toml` only: that entry and its comment. No manifest, lockfile or source change."
    check: "git diff --stat main (deny.toml only), recorded in the PR"
  - id: P3
    property: "The exposure assessment holds: the app runs as one process that never forks (the image's entrypoint `exec`s the binary; actix-web's workers are threads), so the advisory's first condition fails."
    check: "manual: CRP-0058's evidence bundle, re-checked in the PR"
context:
  - deny.toml
  - crates/kauppa-web/src/main.rs
  - deploy/docker-entrypoint.sh
  - .agentic/runbooks/dependency-bump.md
  - .agentic/resolutions/RR-0016-sqlite-advisory-interim-ignore.md
  - .agentic/resolutions/RR-0032-ci-pinning-and-maintenance.md
  - .agentic/resolutions/RR-0051-actix-http-and-chrono-advisories.md
  - .agentic/mentorship/security.md
autonomy:
  may_decide:
    - "the wording of the `deny.toml` comment and reason"
  escalate:
    - { when: "the fix path and its review date: an interim ignore now, or waiting for a fixed actix-session (decided: RR-0058, an interim ignore, review by 2027-02-28)", to: platform-owner }
    - { when: "the exposure assessment, if anything is found that forks the server process or runs the app under a pre-forking supervisor", to: security }
  forbidden:
    - "change a `Cargo.toml`, `Cargo.lock` or `rust-toolchain.toml`"
    - "ignore the advisory permanently or without an approved RR"
    - "lower lint strictness"
    - "open the pull request before the RR is approved (dependency-bump runbook, entry gate 3)"
runbook: .agentic/runbooks/dependency-bump.md@v1
mentorship:
  - AGENTS.md@v1
  - .agentic/mentorship/security.md@v1
resolutions: [RR-0058]
---
```

## Context

Requested by the owner (2026-12-05): "create a temporary cargo deny with a
follow-up date", after `cargo deny` was found failing on every pull request
opened since 2026-11-30 (#151, #152, #153, #154; first failing run
46340978297 on #153). `cargo deny` is a required check, so nothing can merge.

- **The advisory (RUSTSEC-2026-0594):** `cookie` seals private
  (encrypted) cookies with AES-256-GCM and a random 96-bit nonce drawn from
  `rand::thread_rng()`. That generator notices a `fork()` only when its
  buffer refills, so the parent and child of a fork reuse nonces for their
  first private cookies (at most 21 per process). A repeated nonce under one
  key lets an attacker recover plaintexts and forge private cookies. All of
  these must hold: a Unix process forks without `exec`; the forking thread
  used `thread_rng()` before; private cookies are then added on that same
  thread in two or more of the processes; they share the key. Signed
  cookies and threads created after the fork are not affected. Fixed only
  in `cookie` 0.18.3 (2026-11-23).
- **Where `cookie` comes from:** `cookie` 0.16.2, through actix-web
  4.18.2's `cookies` and `secure-cookies` features, used by actix-session
  0.10.1 and actix-identity 0.8.0. Our sessions use
  `SessionMiddleware::builder(CookieSessionStore::default(), Key::from(secret))`
  (`main.rs`), and actix-session's default content security is `Private`,
  so the affected `PrivateJar` is in use. `cookie` 0.16.2 draws its nonce
  from `thread_rng()` (`src/secure/private.rs`).
- **No fix to take yet:** actix-web 4.21.0 (2026-12-04) adds an opt-in
  `cookies-0_18` feature, but actix-session 0.12.0 and actix-identity
  0.10.0 (2026-11-23) still ask actix-web for `cookies`, that is `cookie`
  0.16. A lockfile or manifest change can't reach 0.18.3 for the session
  cookie.
- **Exposure:** nothing in the workspace forks; the image's entrypoint
  ends with `exec /usr/local/bin/kauppa-web`, and actix-web's
  `HttpServer` runs its workers as threads of that one process. The
  advisory's first condition fails, so it can't be triggered here.

## Conceptual plan

1. **Done (2026-12-05): Clarify (S1).** CRP-0058: the fix path and the
   review date (platform). The owner chose an interim ignore with a
   follow-up date; RR-0058 (approved 2026-12-05) sets review by 2027-02-28.
2. The `deny.toml` entry, in a commit of its own (P1, P2).
3. Re-check the exposure in the PR (P3); the usual gates.
4. Then the blocked Dependabot PRs re-run `cargo deny`.

## Validation plan

- `cargo deny check` locally and in CI; `git diff --stat main` shows
  `deny.toml` only.
- By the review date: a dependency-bump mission takes a fixed `cookie`
  through actix-session and removes the entry, or a consult extends it.
