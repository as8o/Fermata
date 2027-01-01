# F1 test: YouTube video quality

Baseline: upstream tag v2.0.4 (2026-12-31). Upstream already contains the session reactivation fix (PR #849).

## Install

Extract the F1-arm64-test-apk artifact. Install F1-arm64.apk over the previous F1 while keeping official Fermata installed. The APK uses the same package and deterministic signing configuration. Check source-commit.txt and apk-signature.txt.

## Parked tests

1. Play a YouTube video supporting multiple resolutions, in normal mode. Open Fermata's three-dot menu > Video quality. Check that real resolutions appear, select 360p or 720p, and reopen to check the selected item. Confirm the actual resolution in YouTube where possible.
2. Repeat in Fermata fullscreen with Fermata controls. The menu should remain in fullscreen.
3. Choose Auto, and check subsequent adaptive playback. With auto-highest disabled, select a manual resolution and navigate to another video on the same page; verify the request carries over if supported. Check the interaction with YouTube's native quality menu separately.
4. Turn on auto-select highest quality. Manually choose a lower resolution. Pause/resume; it should not be overridden on the same video. Start a different video; auto highest should apply again.
5. If the player returns no quality levels or ignores a request, choose Open YouTube settings. This exits fullscreen before showing the site's settings.
6. Repeat with native YouTube fullscreen controls enabled, and with a live video.
7. Test a rapid menu open after changing videos, and verify that stale choices do not affect a different video.
8. Check steering-wheel controls after switching from Spotify; confirm F1 and F1 Mirror still coexist with official Fermata.

The player API is undocumented and may differ by WebView/YouTube rollout. Mock tests do not establish actual resolution switching. If the fallback doesn't work, record which fullscreen preference was active, video type, available options, and whether the website menu opens/responds.

Do not conduct video tests while driving.
