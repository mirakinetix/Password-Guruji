# Password Guruji — Release-readiness report

Updated 14 December 2026. **Password Guruji 0.1.0 is published for fictional data only. Production distribution and real-secret use remain blocked.**

## Release and repository identity

[PR #2](https://github.com/mirakinetix/Password-Guruji/pull/2) merged into `main` at `94f21902e3c005ccf6c174257991f97b166e8f95`. The [`v0.1.0-beta.1` pre-release](https://github.com/mirakinetix/Password-Guruji/releases/tag/v0.1.0-beta.1) was published from that commit on 21 November 2026. The [published status report](https://github.com/mirakinetix/Password-Guruji/releases/download/v0.1.0-beta.1/BETA-RELEASE-STATUS.md) records the release evidence.

The 14 December maintenance baseline is `dabaafc27d04ce828202a5213bb3f80478b7c6ce`. It adds test and build dependency updates. The published packages and hosted checks apply to the tagged beta commit. See [project context](PROJECT-CONTEXT.md) for current-main verification and maintenance status.

## Current hardening

- Real-mode master-password creation/change minimum is 15 characters; explicit sample mode remains six and legacy short passwords can still unlock.
- Private file permissions, atomic-only replacement, persistent file coordination and stale-write rejection; failed edits roll back to persisted records.
- Modal dialogs clear on lock; lock no longer relies on saving. Clipboard ownership cleanup and background cryptographic tasks improve lifecycle behavior.
- Export/backup reject active vault/lock destinations. Versioned CSV encoding neutralizes spreadsheet-formula cells while preserving round trips.
- Strict malformed-vault parsing, legacy compatibility fixtures, failure injection, child-process lock/crash checks and 1,000-record fixture.
- Expanded security inventory includes Surefire's provider graph; limited tracked-source credential scanning added.
- Installer verification checks install, native startup, upgrade and removal with fictional vault preservation on hosted targets.

## Verification and PR #2 review fixes

The previous reviewed revision, `0bd8457`, passed 77 tests on each of the four hosted platforms and generated eight checksum-verified packages. Its dependency and source scan passed. [Previous platform run](https://github.com/mirakinetix/Password-Guruji/actions/runs/44881196259) · [Previous security run](https://github.com/mirakinetix/Password-Guruji/actions/runs/44881196268)

PR #2 also added literal rendering, non-overwriting backups, read-only recovery, matching CSV size limits and managed keyboard copy. On the tagged merge commit, Windows x64, Ubuntu x64, macOS Intel and macOS Apple Silicon each reported 85 passed, 0 failed and 0 skipped. All eight native installers matched their SHA-256 checksums. OSV reported zero findings in 96 entries in its recorded dependency scope. [Platform matrix](https://github.com/mirakinetix/Password-Guruji/actions/runs/44889267403) · [OSV](https://github.com/mirakinetix/Password-Guruji/actions/runs/44889270172)

Hosted Windows Server differs from consumer Windows 11. Hosted Mac install does not establish consumer Gatekeeper acceptance. Visual scaling, accessibility, physical power-loss behavior, and consumer installer prompts require separate validation.

## Artifact handoff

For the published beta, use its [release assets](https://github.com/mirakinetix/Password-Guruji/releases/tag/v0.1.0-beta.1) and verify the corresponding SHA-256 file. The native packages use build number **1.0.1**. Follow the [cross-platform beta guide](CROSS-PLATFORM-BETA.md) and [manual test guide](MANUAL-TEST-GUIDE.md) with disposable fictional data only.

Future handoffs require matching source, installers, hashes and verification evidence from the same successful candidate run. GitHub Actions archives expire after seven days.

## Remaining production gates

1. Verify the eventual production candidate’s exact source, full platform matrix, security checks and installer hashes.
2. Complete manual consumer installation, uninstall/reinstall, upgrade/rollback, visual accessibility, sleep/resume, backup/restore file-picker and large-vault stress checks. Record gaps honestly.
3. Obtain independent security review, including secret-memory lifetime and cryptographic/storage design. Existing arrays are wiped where practical; complete JVM/OS secret erasure is not guaranteed.
4. Decide and approve signing/notarization identity, eligibility and cost; verify final downloadable installers on clean consumer machines. See [SIGNING-REQUIREMENTS.md](SIGNING-REQUIREMENTS.md).
5. Establish maintenance policy for JDK, Maven/toolchain and installer vulnerabilities excluded from the current OSV scope; decide licensing and distribution policy.
6. Obtain explicit owner approval for production publication.

See [SECURITY-REVIEW.md](SECURITY-REVIEW.md) for resolved findings, severity, evidence and residual risks. No real vault data, paid services, billing changes or production deployment were used.
