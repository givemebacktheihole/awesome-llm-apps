## 2026-09-06 - DevTools Protocol Host Permission Bypass
**Vulnerability:** A network protocol method bypassed extension host permission checks, allowing unauthorized cross-origin reads with user credentials.
**Learning:** The method omitted a per-URL authorization gate that its sibling methods implemented. It incorrectly assumed that being able to attach to a page implied broad permission to fetch arbitrary URLs on the user's behalf.
**Prevention:** Consistently apply authorization and capability checks (like host permission validation) at the point of action for every API method, rather than relying on initial attachment permissions.
