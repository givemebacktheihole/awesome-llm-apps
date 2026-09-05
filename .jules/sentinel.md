## 2026-08-17 - Chrome: Network.loadNetworkResource bypasses extension host permissions
**Vulnerability:** Network.loadNetworkResource allows fetching arbitrary http(s) URLs without calling client_->MayAttachToURL(), enabling credentialed cross-origin reads.
**Learning:** Missing per-URL permission checks (like MayAttachToURL) in protocol methods can allow extensions to bypass host permissions, even if attach permission is scoped.
**Prevention:** Always enforce per-URL permission checks (e.g., client_->MayAttachToURL) before initiating requests in data-access methods, ensuring they respect the extension's host permissions.
