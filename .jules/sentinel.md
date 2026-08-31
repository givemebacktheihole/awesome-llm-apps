## 2026-08-31 - Network.loadNetworkResource bypasses extension host permissions

**Vulnerability:** Network.loadNetworkResource in Chrome DevTools Protocol allows fetching arbitrary cross-origin http(s) URLs with user credentials (cookies) and with CORS/ORB disabled, bypassing the extension host-permission check (client_->MayAttachToURL()) that is enforced for all other data-access methods in the Network domain.

**Learning:** Sibling methods (like GetCookies, CanAccessCookie) enforce `MayAttachToURL()` to scope attach permissions to host permissions. `LoadNetworkResource` missed this check, erroneously assuming that permission to attach to a page implied permission to fetch arbitrary URLs on the user's behalf. This missing per-URL trust check at the read path creates an extension-privilege boundary crossing.

**Prevention:** Always enforce access-mode gates (like host-permission checks for extensions) consistently across all protocol methods that handle cross-origin data. Specifically, apply `client_->MayAttachToURL(gurl)` before initiating any fetch or returning response bodies in DevTools protocols or similar privileged APIs.