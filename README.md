# Somestuff Launcher

The jsDelivr entry point is launcher.svg. It is a parameter-only SVG that checks the public GitHub API for the latest main-branch commit, then opens that exact revision from jsDelivr.

- SomestuffV2: ?app=somestuffv2&page=gmes (substitute the page name).
- Nexus: one nexus= parameter accepts either an encoded full Nexus SVG URL or encoded query-string-plus-hash.
- The app iframe points directly to jsDelivr; no Netlify fallback is used.

Example Nexus settings before URL-encoding the full value:
httpbridge=1&httpbridgews=1&longpollws=1&restrict=skribbl.io&sseproxy=1#skribbl.io

The repository also contains index.html as a standard HTML alternative. No API token or secret is stored in either launcher.
