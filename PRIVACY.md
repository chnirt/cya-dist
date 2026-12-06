# Privacy Policy — Clean Your Ads

**Last updated:** 2026-12-06

Clean Your Ads (“the Extension”) is a Chrome extension that blocks ads on configured movie-site mirrors using local rules.

## Data we collect

The Extension **does not** collect, sell, or transmit browsing history, personal identifiers, or page content to our servers.

- **Local only:** on/off preferences and overrides are stored in `chrome.storage.local` on your device.
- **No accounts:** we do not require sign-in.
- **No analytics SDK** from the Extension itself (third-party sites you visit may still run their own scripts).

## Network activity

The Extension may:

1. **Block** ad/CDN/lander requests in the browser (Declarative Net Request) — requests are cancelled locally, not proxied through us.
2. **Fetch a public rule pack** (`pack.json`) from [`chnirt/cya-dist`](https://github.com/chnirt/cya-dist) Releases to update block lists. This download contains **data only** (selectors / URL patterns), not executable code. No user URLs are sent with that request beyond normal HTTPS client headers.

## Permissions (why)

| Permission | Why |
|------------|-----|
| `storage` | Save local on/off overrides |
| `alarms` | Periodically check for pack updates |
| `tabs` | Know the active tab so the popup can toggle blocking for that site |
| `scripting` | Apply cosmetic hide / scriptlets on pages where rules match |
| `declarativeNetRequest` (+ host access) | Block ad network requests |
| Host access | Match configured movie sites and shared ad CDNs / landers |

## Contact

- Install / releases: [chnirt/cya-dist](https://github.com/chnirt/cya-dist)
- Maintainer: open an issue on the dist repo or contact the person who shared the extension.
