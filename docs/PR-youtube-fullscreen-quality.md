# Fix YouTube quality selection in Fermata fullscreen

## Problem
The Fermata quality menu relies on the website's old settings DOM. When the expected elements are absent, it can show only a checked Auto option and leave a hidden website menu behind.

## Changes
- Query available quality IDs directly through the player interface already used by the auto-highest feature.
- Use quality IDs rather than DOM indices, and reject selections from stale videos.
- Avoid opening native website settings while constructing Fermata's menu.
- Preserve manually requested quality for the current video, preventing the auto-highest handler from overriding it. With auto-highest disabled, reapply manual quality across videos on the same page; with auto-highest enabled, resume highest quality on a new video.
- Bound the menu's loading time and ignore late callbacks.
- Offer an explicit website settings fallback, exiting fullscreen if required.

## Tests
- Mocked JavaScript player: available list and deduplication, selection, Auto request, stale video rejection, unavailable quality.
- Initial v2.0.3 F1 build succeeded and both menus worked in parked Toyota RAV4 testing. Follow-up commits and the v2.0.4 build require separate validation.
- Upstream [PR #916](https://github.com/AndreyPavlenko/Fermata/pull/916), related to issue #573.
- No changes to application identity or F1 build settings in the PR branch.
