# Trust log

Precedents and rule-based actions for this repository (kitchen trust skill).

## 2026-12-14 · Merge #17 (weekly dependency update, devDependencies) under R1
- Case: weekly dependency PR #17 changes only devDependencies: @playwright/test 1.62.1 → 1.66.0 and @types/node 22.20.1 → 22.20.8 in `package.json` and the matching `package-lock.json` entries (minor/patch; Playwright's breaking-change notes for 1.64–1.66 do not touch the APIs the e2e tests use). Cross-family consequence check (Claude Opus): agree. Nothing is published; git installs (`pi install git:…`) pick up main on their next update but install with `--omit=dev`, so the change is inert for users. Local e2e needs `npm run install:e2e` once for the new Chromium.
- Proposal: audit run 2026-12-14; merge once CI is green on the exact head carrying this entry.
- Decision: rule R1 (dependency PRs, level 3) in the installed register, kitchen release 9d0f05a2ae.
- Scope: this PR only; squash merge after green CI on the head; an exact revert is covered on failure.
- Rule: R1.
- Link: https://github.com/dasomji/pi-annotate-remote/pull/17

## 2026-12-21 · Merge #18 (weekly dependency update) under R1

- Case: weekly dependency PR #18 changes only dev dependencies in `package-lock.json`: `@playwright/test` 1.66.0 → 1.66.1 and `typescript` 7.0.2 → 7.1.2. No runtime effect. Undone by an exact revert; nothing deploys on merge.
- Proposal: audit run 2026-12-21; cross-family consequence check (Claude Opus): agree, covered.
- Decision: rule R1 (dependency PRs, level 3) in the installed register, kitchen release 9d0f05a2ae.
- Scope: this PR only; squash merge after green CI on the exact head carrying this entry; an exact revert is covered on failure.
- Rule: R1.
- Link: https://github.com/dasomji/pi-annotate-remote/pull/18
