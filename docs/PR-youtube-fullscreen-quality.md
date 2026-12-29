# Fix YouTube quality selection in Fermata fullscreen

## Problem
The Fermata quality menu relies on the website's old settings DOM. When the expected elements are absent, it can show only a checked Auto option and leave a hidden website menu behind.

## Changes
- Query available quality IDs directly through the player interface already used by the auto-highest feature.
- Use quality IDs rather than DOM indices, and reject selections from stale videos.
- Avoid opening native website settings while constructing Fermata's menu.
- Preserve manually requested quality for the current video, preventing the auto-highest handler from overriding it.
- Offer an explicit website settings fallback, exiting fullscreen if required.

## Tests
- Mocked JavaScript player: available list and deduplication, selection, Auto request, stale video rejection, unavailable quality.
- Compilation and parked Android Auto validation pending.
- No changes to application identity or F1 build settings in the PR branch.
