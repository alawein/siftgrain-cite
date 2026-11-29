# Claim review

Browser-only human citation review. Read README.md and docs/contract.md before
behavior changes. Exact source hashes and UTF-16 spans; judgments are self-reported.

- Branch work; meaningful negative integrity and browser workflow tests first.
- npm ci; npm run check; npm run validate:schema; npm run test:browser.
- No backend, model, source fetch, telemetry or service worker. Device draft
  storage is allowed only by explicit opt-in, off by default, with guarded access.
- Use safe DOM text; preserve history and visibly mark stale reviews.
- Invalid imports keep current work. Export explicitly to preserve reviews.
- MIT code; original CC0 synthetic AI-assisted non-client examples.
- No adoption, semantic accuracy, credential or production ownership claim.
- Never manually edit the lock, spend money, expose secrets or bypass a hook.

## Publishing

Follow [AG-001](https://github.com/alawein/.github/blob/main/docs/system/agents.md#safety-floor) for each task.
See [GitHub Releases](https://github.com/alawein/siftgrain-cite/releases) for release history.
Report the observed results of release actions.
Never force-push, bypass a hook, or weaken branch protection. Preserve existing release tags and feature branches.

Exclude the entire Dependabot family: do not enable or modify its alerts,
security updates, version-update configuration, or PR automation. Use existing
report-only dependency audits instead. Credentials remain owner-entered and
managed through the established secret owner. Never print or commit them.

## Review guidelines

Apply [`REVIEW.md`](REVIEW.md) and the shared [reviewer policy](https://github.com/alawein/.github/blob/main/docs/system/reviewers.md). Kilo Code reviews automatically; CodeRabbit only where the owner allow-lists this repository; Bugbot, Codex, Claude and Copilot run only on a named owner request.
