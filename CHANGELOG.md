# Changelog

## Unreleased

### Added

- Require pm 2027.1.2 and register all fields in one call, so the first import in a large tracker takes seconds ([pm-review-add-fields-once](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-add-fields-once.toon))

## 2027.1.2 - 2027-01-02

### Fixed

- Require pm 2026.10.14, because older versions cannot install the package ([pm-review-minimum-pm](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-minimum-pm.toon))

### Security

- Use a patched glob in the coverage tool ([pm-review-glob-15](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-glob-15.toon))

### Dependencies

- Bump jscpd ([#196](https://github.com/unbraind/pm-review/pull/196))
- Bump the pm-toolchain group with 4 updates ([#195](https://github.com/unbraind/pm-review/pull/195))

## 2027.1.1 - 2027-01-01

### Other

- Make the pm-review README runnable from a fresh project ([pm-review-readme-walk](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-readme-walk.toon))

### Dependencies

- Bump the pm-toolchain group with 2 updates ([#192](https://github.com/unbraind/pm-review/pull/192))
- Bump minimatch from 11.0.12 to 11.0.31 ([#190](https://github.com/unbraind/pm-review/pull/190))

## 2026.12.31 - 2026-12-31

### Closed

- Closed: Daily gated issue sync is failing ([pm-review-github-d686d81c4a08-181](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-github-d686d81c4a08-181.toon))

### Dependencies

- Bump the pm-toolchain group with 3 updates ([#188](https://github.com/unbraind/pm-review/pull/188))

## 2026.12.30 - 2026-12-30

### Fixed

- Run the Bun gate of CI Deep at quick depth ([pm-review-quick-bun-gate](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-quick-bun-gate.toon))
- One test takes 52 of 71 minutes in CI Deep ([pm-review-request-model-in-parts](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-request-model-in-parts.toon))
- The daily issue sync fails as soon as an issue changed ([pm-review-sync-journal-format](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-sync-journal-format.toon))

### Dependencies

- Bump the pm-toolchain group with 3 updates ([#180](https://github.com/unbraind/pm-review/pull/180))

## 2026.12.29 - 2026-12-29

### Security

- Track development coverage glob cancellation advisory ([pm-review-coverage-glob-advisory](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-coverage-glob-advisory.toon)) (recorded late, declared release v2026.12.13)

### Other

- Adopt the released reusable Daily Release caller ([pm-review-release-caller-rollout](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-release-caller-rollout.toon)) (recorded late, declared release v2026.11.19)
- Delegate pending changelog drift checks to pm-changelog ([pm-review-z531](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-z531.toon)) (recorded late, declared release v2026.11.28)
- Use the unbrained commit identity ([pm-review-identity-unbrained](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-identity-unbrained.toon)) (recorded late, declared release v2026.11.20)

## 2026.12.28 - 2026-12-28

### Dependencies

- Bump the pm-github-workflows group with 2 updates ([#174](https://github.com/unbraind/pm-review/pull/174))
- Bump the pm-toolchain group with 4 updates ([#176](https://github.com/unbraind/pm-review/pull/176))
- Bump unbraind/pm-ops/.github/workflows/daily-release.yml ([#175](https://github.com/unbraind/pm-review/pull/175))

## 2026.12.25 - 2026-12-25

### Dependencies

- Bump the pm-toolchain group with 2 updates ([#172](https://github.com/unbraind/pm-review/pull/172))

## 2026.12.24 - 2026-12-24

### Fixed

- Authenticate CI release lookups and continue merged releases from their tag ([pm-review-ci-token-continuation](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-ci-token-continuation.toon))

### Dependencies

- Bump the dependencies group across 1 directory with 3 updates ([#164](https://github.com/unbraind/pm-review/pull/164))

## 2026.12.23 - 2026-12-23

### Dependencies

- Bump the pm-toolchain group with 3 updates ([#168](https://github.com/unbraind/pm-review/pull/168))

## 2026.12.22 - 2026-12-22

### Dependencies

- Bump the pm-toolchain group with 3 updates ([#166](https://github.com/unbraind/pm-review/pull/166))

## 2026.12.21 - 2026-12-21

### Dependencies

- Bump unbraind/pm-ops/.github/workflows/daily-release.yml ([#162](https://github.com/unbraind/pm-review/pull/162))
- Bump the codeql-action group with 2 updates ([#160](https://github.com/unbraind/pm-review/pull/160))
- Bump the pm-toolchain group with 3 updates ([#163](https://github.com/unbraind/pm-review/pull/163))
- Bump the pm-github-workflows group with 2 updates ([#161](https://github.com/unbraind/pm-review/pull/161))

## 2026.12.17 - 2026-12-17

### Dependencies

- Bump the pm-toolchain group with 3 updates ([#158](https://github.com/unbraind/pm-review/pull/158))

## 2026.12.16 - 2026-12-16

### Fixed

- Use incremental c8 coverage merging in the remaining package gates ([pm-review-github-db3225403a4b-492](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-github-db3225403a4b-492.toon))

## 2026.12.15 - 2026-12-15

### Dependencies

- Bump the dependencies group with 2 updates ([#153](https://github.com/unbraind/pm-review/pull/153))
- Bump the pm-toolchain group with 4 updates ([#152](https://github.com/unbraind/pm-review/pull/152))
- Bump @types/node ([#150](https://github.com/unbraind/pm-review/pull/150))
- Bump unbraind/pm-ops/.github/workflows/daily-release.yml ([#148](https://github.com/unbraind/pm-review/pull/148))
- Bump the pm-toolchain group with 4 updates ([#149](https://github.com/unbraind/pm-review/pull/149))
- Bump the pm-github-workflows group with 2 updates ([#147](https://github.com/unbraind/pm-review/pull/147))
- Bump the codeql-action group with 2 updates ([#146](https://github.com/unbraind/pm-review/pull/146))

## 2026.12.13 - 2026-12-13

### Security

- Clear the moderate glob advisories in the development dependency graph ([pm-review-u82f](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-u82f.toon))

## 2026.12.11 - 2026-12-11

### Fixed

- Align changelog checks and release caller with the December toolchain ([pm-review-dec-toolchain](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-dec-toolchain.toon))

### Dependencies

- Bump the pm-toolchain group across 1 directory with 4 updates ([#133](https://github.com/unbraind/pm-review/pull/133))

## 2026.12.9 - 2026-12-09

### Fixed

- Let the release planner read the changelog hooks again ([pm-review-6usn](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-6usn.toon))

### Dependencies

- Bump the dependencies group with 2 updates ([#131](https://github.com/unbraind/pm-review/pull/131))
- Bump the pm-github-workflows group with 2 updates ([#129](https://github.com/unbraind/pm-review/pull/129))
- Bump unbraind/pm-ops/.github/workflows/daily-release.yml ([#130](https://github.com/unbraind/pm-review/pull/130))
- Bump actions/setup-node from 7.1.0 to 7.2.0 ([#132](https://github.com/unbraind/pm-review/pull/132))

## 2026.12.3 - 2026-12-03

### Dependencies

- Bump eslint ([#124](https://github.com/unbraind/pm-review/pull/124))
- Bump cross-spawn from 7.0.6 to 7.1.2 ([#125](https://github.com/unbraind/pm-review/pull/125))
- Bump the pm-toolchain group with 2 updates ([#123](https://github.com/unbraind/pm-review/pull/123))

## 2026.11.30 - 2026-11-30

### Dependencies

- Bump the pm-toolchain group across 1 directory with 2 updates ([#120](https://github.com/unbraind/pm-review/pull/120))
- Bump the codeql-action group across 1 directory with 2 updates ([#111](https://github.com/unbraind/pm-review/pull/111))
- Bump @types/node ([#121](https://github.com/unbraind/pm-review/pull/121))
- Bump unbraind/pm-ops/.github/workflows/daily-release.yml ([#119](https://github.com/unbraind/pm-review/pull/119))
- Bump the pm-github-workflows group with 2 updates ([#118](https://github.com/unbraind/pm-review/pull/118))

## 2026.11.28 - 2026-11-28

### Fixed

- Align the tracker identity test with the reference-tag rule: a gh: tag is not an importer identity ([pm-review-d4u9](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-d4u9.toon))

## 2026.11.26 - 2026-11-26

No changes.

## 2026.11.25 - 2026-11-25

### Fixed

- Changelog gate fails silently on drift: print the drift classification and diff ([pm-review-2jcx](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-2jcx.toon))

### Other

- Adopt pm-cli 2026.11.24 host-aligned SDK behaviour ([pm-review-sdk-host-alignment-1122](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-sdk-host-alignment-1122.toon))

## 2026.11.23 - 2026-11-23

### Dependencies

- Bump unbraind/pm-ops/.github/workflows/daily-release.yml ([#102](https://github.com/unbraind/pm-review/pull/102))
- Bump unbraind/pm-github/.github/workflows/pm-github-sync.yml ([#103](https://github.com/unbraind/pm-review/pull/103))
- Bump unbraind/pm-github/.github/workflows/pm-github-closeout.yml ([#104](https://github.com/unbraind/pm-review/pull/104))

## 2026.11.20 - 2026-11-20

### Fixed

- Daily release never publishes: npm reads release-artifact/package.tgz as a GitHub repository ([pm-review-kucs](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-kucs.toon))

### Dependencies

- Bump @unbrained/pm-cli ([#97](https://github.com/unbraind/pm-review/pull/97))

## 2026.11.19 - 2026-11-19

### Added

- Expose conflicting verdict witnesses without voting them away ([pm-review-conflicting-verdicts](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-conflicting-verdicts.toon))
- Request the smallest missing review evidence for each obligation ([pm-review-targeted-evidence-requests](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-targeted-evidence-requests.toon))
- Carry review attention across unaffected artifact revisions ([pm-review-review-carry-forward](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-review-carry-forward.toon))
- Import provider-neutral review evidence envelopes ([pm-review-evidence-envelopes](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-evidence-envelopes.toon))
- Keep one disposition across provider finding observations ([pm-review-finding-lineage](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-finding-lineage.toon))
- Map substantive review evidence to declared criteria ([pm-review-criterion-coverage-map](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-criterion-coverage-map.toon))
- Verify closeout evidence and detect gamed gates ([pm-review-closeout-verification](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-closeout-verification.toon))
- Post recorded verdicts and gate unanswered review work ([pm-review-respond](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-respond.toon))
- Record verdicts and apply replay-safe thread actions ([pm-review-verdict](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-verdict.toon))
- Typed GitHub transport and recorded public fixtures ([pm-review-transport](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-transport.toon))
- Compute exact-head review round completion ([pm-review-round](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-round.toon))
- Scaffold fleet gates and certify packed consumers ([pm-review-quality](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-quality.toon))
- Import every bot thread, review and issue comment idempotently ([pm-review-import](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-import.toon))

### Changed

- Adopt pm-github 2026.10.16: default-branch-safe gated sync and daily gated closeout PRs ([pm-review-f82w](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-f82w.toon))
- Enable the gated pm-github issue sync and remove the braces chain ([pm-review-gated-issue-sync](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-gated-issue-sync.toon))

### Fixed

- Refuse malformed scope receipts and invalidate interleaved evidence replays ([pm-review-scope-boundary-revalidation](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-scope-boundary-revalidation.toon))
- Restore unique import identity for shared delivery PRs ([pm-review-sync-identity](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-sync-identity.toon))
- Treat vanished deadline descendants as terminated ([pm-review-deadline-esrch](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-deadline-esrch.toon)) ([pm-review-github-d686d81c4a08-56](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-github-d686d81c4a08-56.toon))
- Investigate intermittent native Bun closeout copy failure ([pm-review-bun-closeout-copy](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-bun-closeout-copy.toon))
- Exact-head completion accepts unavailable-review notices and rejects substantive rate-limit reviews ([pm-review-github-d686d81c4a08-14](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-github-d686d81c4a08-14.toon))
- Withdrawn lineage observations block response and status for live findings ([pm-review-withdrawn-lineage](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-withdrawn-lineage.toon))
- Round success returns unsupported explicit zero exit code ([pm-review-round-exit-contract](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-round-exit-contract.toon))
- Track development glob dependency advisory before publication ([pm-review-dev-audit](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-dev-audit.toon))
- Prefer the actionable heading over CodeRabbit static-analysis wrapper text ([pm-review-summary-ux](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-summary-ux.toon))
- Close review findings when their source resolves ([pm-review-finding-lifecycle](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-finding-lifecycle.toon))
- Preserve custom ReviewFinding folders in changelog item links ([pm-review-changelog-links](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-changelog-links.toon))
- Linear bot classification, mapped rounds and non-thread voting ([pm-review-round-ux](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-round-ux.toon))
- coderabbitai: Fix the tracking link in the automated release PR body. ([pm-review-gh-300d404ccc6050b4b5da589a](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-300d404ccc6050b4b5da589a.toon))
- Fix repeated extension value placeholders and duplicate help flags ([pm-review-help-ux](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-help-ux.toon))
- Classify Sourcery budget, Sourcery guide and CodeRabbit manual-review notices as informational ([pm-review-pr7r](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-pr7r.toon))
- Find durable fix and refusal precedents ([pm-review-precedents](https://github.com/unbraind/pm-review/blob/main/.agents/pm/features/pm-review-precedents.toon))
- Pin the host so history verifies and keep CodeRabbit under the file cap ([pm-review-host-pin](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-host-pin.toon))
- Follow up SDK schemaAddField type forwarding ([pm-review-sdk-gap](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-sdk-gap.toon))
- Preserve closeout assertion evidence across SDK output changes ([pm-review-sdk-output-1117](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-sdk-output-1117.toon))
- Keep sync changelog regeneration consistent with the release gate ([pm-review-sync-changelog](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-sync-changelog.toon))

### Removed

- coderabbitai: Remove the timed-reply completion criterion. ([pm-review-gh-b8d0ce4233d43151b6ae2029](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-b8d0ce4233d43151b6ae2029.toon))
- Apply Fleet CI v2 and remove classifier timing flakiness ([pm-review-classifier-timing](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-classifier-timing.toon))

### Security

- github-advanced-security: You are seeing this message because GitHub Code Scanning has recently been set up for this repository, or this pull request contains the workflow file for the Code Scanning tool. ([pm-review-gh-f2f579d4b6d672c020c36332](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-f2f579d4b6d672c020c36332.toon))
- github-advanced-security: CodeQL / Polynomial regular expression used on uncontrolled data ([pm-review-gh-91c81475a10045016ff3d2fe](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-91c81475a10045016ff3d2fe.toon))
- github-advanced-security: CodeQL / Incomplete multi-character sanitization ([pm-review-gh-e42de0001e8f08c535d7dff8](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-e42de0001e8f08c535d7dff8.toon))
- github-advanced-security: CodeQL / Polynomial regular expression used on uncontrolled data ([pm-review-gh-fcc4fe2547554c06f3402e3c](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-fcc4fe2547554c06f3402e3c.toon))

### Other

- Adopt current pm-cli and regenerate toolchain changelog ([pm-review-toolchain-1114b](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-toolchain-1114b.toon))
- Release readiness behind PM_RELEASE_APPROVED ([pm-review-release-gate](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-release-gate.toon))
- Use the pm SDK for review criterion parsing and evidence lookup ([pm-review-sdk-adoption-1025](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-sdk-adoption-1025.toon))
- Reconcile stale in-progress tracker records (2026-10-23) ([pm-review-reconcile-1023](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-reconcile-1023.toon))
- Adopt native custom-type folders in changelog generation ([pm-review-native-folders](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-native-folders.toon))
- Characterize the canonical attestation refusal in the release review-thread loop ([pm-review-release-scanner-blocker](https://github.com/unbraind/pm-review/blob/main/.agents/pm/tasks/pm-review-release-scanner-blocker.toon))
- coderabbitai: Actionable comments posted: 8 ([pm-review-gh-62f3c6c9f2d29d92515c6046](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-62f3c6c9f2d29d92515c6046.toon))
- coderabbitai: Actionable comments posted: 4 ([pm-review-gh-62994f50a613b4005c178d77](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-62994f50a613b4005c178d77.toon))
- coderabbitai: Summary by CodeRabbit ([pm-review-gh-b0d87dd071a6a4f0cff46215](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-b0d87dd071a6a4f0cff46215.toon))
- coderabbitai: ✅ Action performed ([pm-review-gh-5e614f78db4d44b38d159bdc](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-5e614f78db4d44b38d159bdc.toon))
- coderabbitai: ✅ Action performed ([pm-review-gh-5401fc1422f7e46f3479fd80](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-5401fc1422f7e46f3479fd80.toon))
- coderabbitai: Do not use `committedDate` as proof that a reply came after the head. ([pm-review-gh-aca6c43075af8d69f4fb9a9b](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-aca6c43075af8d69f4fb9a9b.toon))
- coderabbitai: Do not mark review bodies with outside-diff findings as `informational`. ([pm-review-gh-080f2180d3733dfb2533e992](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-080f2180d3733dfb2533e992.toon))
- coderabbitai: Keep the event loop alive in the timeout test. ([pm-review-gh-4fe7132133cc04f1d104a05c](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-4fe7132133cc04f1d104a05c.toon))
- coderabbitai: Enforce the identity baseline in a required CI check. ([pm-review-gh-90f7c5234969bd35da36bb39](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-90f7c5234969bd35da36bb39.toon))
- coderabbitai: Keep the search directory visible to the exception. ([pm-review-gh-2c5d13c400035aff589849a2](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-2c5d13c400035aff589849a2.toon))
- coderabbitai: Handle a repository-root source entry before building the include pattern. ([pm-review-gh-33c714f8e3cfe97db7eb821d](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-33c714f8e3cfe97db7eb821d.toon))
- coderabbitai: Reject `--apply` for the `pending` verdict. ([pm-review-gh-93684c3be62cabcfe63f51fc](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-93684c3be62cabcfe63f51fc.toon))
- coderabbitai: Parse the pack manifest after npm 10 prepare output. ([pm-review-gh-77f0ef9d8d9a0823cf38c1a4](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-77f0ef9d8d9a0823cf38c1a4.toon))
- coderabbitai: Raise the `execFileSync` output limit for patch reads. ([pm-review-gh-ba23afc402641b64f22d341a](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-ba23afc402641b64f22d341a.toon))
- coderabbitai: Resolve the root argument before using it. ([pm-review-gh-3756aee5638da26537c52013](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-3756aee5638da26537c52013.toon))
- sourcery-ai: Pull request larger than review limit ([pm-review-gh-28697439f32d9689fa28611d](https://github.com/unbraind/pm-review/blob/main/.agents/pm/review-findings/pm-review-gh-28697439f32d9689fa28611d.toon))
- Adopt the November 4 pm review toolchain contracts ([pm-review-toolchain-1104](https://github.com/unbraind/pm-review/blob/main/.agents/pm/chores/pm-review-toolchain-1104.toon))

### Closed

- Closed: Shared delivery PR \#46 is tagged as duplicate importer identity, blocking gated issue sync ([pm-review-github-d686d81c4a08-57](https://github.com/unbraind/pm-review/blob/main/.agents/pm/issues/pm-review-github-d686d81c4a08-57.toon))

### Dependencies

- Bump the pm-toolchain group with 2 updates ([#94](https://github.com/unbraind/pm-review/pull/94))
- Bump eslint ([#92](https://github.com/unbraind/pm-review/pull/92))
- Bump @babel/eslint-parser ([#89](https://github.com/unbraind/pm-review/pull/89))
- Bump jscpd ([#83](https://github.com/unbraind/pm-review/pull/83))
- Bump the pm-toolchain group across 1 directory with 3 updates ([#78](https://github.com/unbraind/pm-review/pull/78))
- Bump unbraind/pm-github/.github/workflows/pm-github-closeout.yml ([#81](https://github.com/unbraind/pm-review/pull/81))
- Bump unbraind/pm-github/.github/workflows/pm-github-sync.yml ([#80](https://github.com/unbraind/pm-review/pull/80))
- Bump the codeql-action group with 2 updates ([#79](https://github.com/unbraind/pm-review/pull/79))
- Bump the pm-toolchain group across 1 directory with 3 updates ([#75](https://github.com/unbraind/pm-review/pull/75))
- Bump eslint ([#72](https://github.com/unbraind/pm-review/pull/72))
- Bump unbraind/pm-github/.github/workflows/pm-github-closeout.yml ([#68](https://github.com/unbraind/pm-review/pull/68))
- Bump unbraind/pm-github/.github/workflows/pm-github-sync.yml ([#67](https://github.com/unbraind/pm-review/pull/67))
- Bump the pm-toolchain group across 1 directory with 3 updates ([#65](https://github.com/unbraind/pm-review/pull/65))
- Bump @types/node ([#66](https://github.com/unbraind/pm-review/pull/66))
- Bump the pm-toolchain group across 1 directory with 3 updates ([#63](https://github.com/unbraind/pm-review/pull/63))
- Bump the pm-toolchain group with 2 updates ([#58](https://github.com/unbraind/pm-review/pull/58))
- Bump pm-changelog ([#54](https://github.com/unbraind/pm-review/pull/54))
- Bump the pm-toolchain group across 1 directory with 3 updates ([#51](https://github.com/unbraind/pm-review/pull/51))
- Bump jscpd ([#52](https://github.com/unbraind/pm-review/pull/52))
- Bump unbraind/pm-github/.github/workflows/pm-github-sync.yml ([#50](https://github.com/unbraind/pm-review/pull/50))
- Bump unbraind/pm-github/.github/workflows/pm-github-closeout.yml ([#49](https://github.com/unbraind/pm-review/pull/49))
- Bump the codeql-action group with 2 updates ([#48](https://github.com/unbraind/pm-review/pull/48))
- Bump the pm-toolchain group across 1 directory with 3 updates ([#35](https://github.com/unbraind/pm-review/pull/35))
- Bump the pm-toolchain group with 2 updates ([#28](https://github.com/unbraind/pm-review/pull/28))
- Bump @unbrained/pm-cli ([#24](https://github.com/unbraind/pm-review/pull/24))
- Bump the pm-toolchain group across 1 directory with 2 updates ([#21](https://github.com/unbraind/pm-review/pull/21))
- Bump eslint ([#22](https://github.com/unbraind/pm-review/pull/22))
- Bump the pm-toolchain group with 3 updates ([#19](https://github.com/unbraind/pm-review/pull/19))
- Bump the codeql-action group with 2 updates ([#20](https://github.com/unbraind/pm-review/pull/20))
- Bump pm-changelog ([#13](https://github.com/unbraind/pm-review/pull/13))
- Bump actions/setup-node from 7.0.0 to 7.1.0 ([#5](https://github.com/unbraind/pm-review/pull/5))
- Bump actions/download-artifact from 8.0.1 to 8.0.2 ([#6](https://github.com/unbraind/pm-review/pull/6))
- Bump actions/upload-artifact from 7.0.1 to 7.0.2 ([#4](https://github.com/unbraind/pm-review/pull/4))
- Bump the codeql-action group with 2 updates ([#3](https://github.com/unbraind/pm-review/pull/3))
- Bump the dependencies group with 3 updates ([#2](https://github.com/unbraind/pm-review/pull/2))
