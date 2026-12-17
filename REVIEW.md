---
finding_policy: balanced
---

# Open Code Review guide

Review the behavior changed by the PR. Report actionable bugs or regressions with a concrete trigger, an affected user or caller, and evidence from the changed code. Do not report style preferences, unverified tool results, or unrelated pre-existing issues.

## Automated review focus

- Trace changes to snapshot identity, diff anchors, and pagination across storage and the browser and agent APIs. Look for stale results presented as current or incomplete coverage presented as complete.
- Verify draft selection, permissions, and publication checks against the exact revision and target. Check that a partial or uncertain remote write does not trigger an automatic retry or discard local drafts.
- For installation changes, verify release checksums, safe destinations, and failure isolation. Confirm that an optional component cannot block native review.

# Aside instructions

- For review UI changes, apply [one review, two perspectives](docs/plans/aside-prd.md#one-review-two-perspectives). Flag concrete cases where guidance misstates an outcome, hides missing evidence, blocks direct diff access or turns product feedback into technical sign-off. Do not require every change to add a second UI.
- Verify PR diff completeness before trusting findings or marking a file reviewed. Missing files, truncated patches, unsupported content, and skipped scans must show incomplete coverage rather than an all-clear result.
- Check that analysis runs, evidence, findings, and imported feedback belong to the current PR base/head snapshot. After a refresh, stale results and anchors must not appear current or move to a guessed line.
- Check review acknowledgements against the canonical per-file diff fingerprint, not just a path, head SHA, or content hash. An unchanged effective diff retains its review state; a changed diff requires review again.
- Check repository exclusion rules with last-match-wins semantics, including an ignored directory with a re-included child. Ignored files must not inflate active counts, but existing comments and external feedback must remain discoverable.
- Keep GitHub reviews, threads, PR comments, checks, and annotations as attributed source records. Do not turn an approval into a defect, equate a resolved thread with a fixed finding, or present a risk score as proof of a bug.
- Review pagination and failure paths for every GitHub source. Partial pages, permission errors, rate limits, and unknown totals must retain usable records without claiming a complete import or silently inferring deletion.
- Check that browser and agent clients see the same server-owned session, coverage, and paginated findings. Stale cursors or revisions should fail recoverably; an empty result with incomplete coverage is not clean.
- Check local draft and agent actions for attribution and boundaries. An agent must not mark files reviewed, change exclusions or consent, approve, publish, or send private code to an external model without explicit human action.
- Treat structural analysis, CLI output, and other static rule-based signals as leads to investigate, not confirmed defects.
- Before GitHub publication, inspect the exact selected drafts and targets, revalidate base/head and anchors, and require explicit human confirmation. A failed or uncertain remote write must not be retried blindly or discard remaining drafts.
- Exercise persistence and migrations with an existing database as well as a fresh one. Review state, triage, drafts, source identities, and old snapshots must survive restart without being relabelled current or complete.
- Keep `aside demo` offline and non-publishing. For UI or API changes, check the embedded production assets and generated TypeScript contracts as well as the Rust tests; do not rely only on the Vite development server.
- For installer or release changes, verify asset checksums, archive paths, symlink safety, platform targets, and that the installed single executable serves its embedded UI without Node.
