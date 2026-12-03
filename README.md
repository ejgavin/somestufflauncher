# Somestuff Launcher

The jsDelivr entry point is `https://cdn.jsdelivr.net/gh/ejgavin/somestufflauncher@main/launcher.svg`. It is a parameter-only SVG that checks the public GitHub API for the selected app's latest `main`-branch commit, then navigates directly to that exact jsDelivr revision. Direct navigation avoids nested SVG rendering issues in some browsers.

- SomestuffV2: ?app=somestuffv2&page=gmes (substitute the page name).
- Nexus: one nexus= parameter accepts either an encoded full Nexus SVG URL or encoded query-string-plus-hash.
- No app iframe or Netlify fallback is used; the launcher navigates directly to the pinned jsDelivr SVG.

Example Nexus settings before URL-encoding the full value:
httpbridge=1&httpbridgews=1&longpollws=1&restrict=skribbl.io&sseproxy=1#skribbl.io

The repository also contains index.html as a standard HTML alternative. No API token or secret is stored in either launcher.
