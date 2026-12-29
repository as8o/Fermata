# F1 branch separation

- `master`: exact upstream snapshot at `e69e405d2801301965fc94fa0aace122e41cfd09` (2026-12-29 sync).
- `fix/android-auto-session-reactivation`: preserved original patch. Upstream PR [#849](https://github.com/AndreyPavlenko/Fermata/pull/849) merged; no duplicate implementation.
- `fix/youtube-fullscreen-quality`: clean upstream-compatible quality menu patch; no F1 packaging changes.
- `feature/android-auto-f1`: clean quality patch plus F1 branding, package suffix, projection wrappers, build and test documentation.
- `archive/f1-2026-12-29` and `archive/f1-launcher-2026-12-29`: previous F1 and master snapshots.

Keep F1-specific changes out of upstream PRs. Compare the clean patch to the latest upstream before opening a PR. Update F1 from the clean patch, not the reverse.

The F1 package remains `me.aap.fermata.auto.f1` with the same deterministic repository signing setup. Test release APKs are built for arm64. Existing projection wrapper classes are preserved; new upstream service classes are unchanged.

Prior test: projection and Mirror entries coexisted with official Fermata. The old session test and documentation remain available on the archive branch.
