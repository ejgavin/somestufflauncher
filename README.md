# Somestuff Launcher

A parameter-only static launcher for SomestuffV2 and Nexus. It checks the public GitHub API for the latest main-branch commit at launch, then opens that exact revision from jsDelivr. The page contains no home screen or toolbar.

SomestuffV2:
- ?app=somestuffv2&page=gmes (replace gmes with a page name).

Nexus:
- One parameter, nexus, accepts either the whole Nexus embed SVG URL or its query string and optional hash.
- Example options and target: httpbridge=1&httpbridgews=1&longpollws=1&restrict=skribbl.io&sseproxy=1#skribbl.io
- URL-encode the value so its ampersands and hash stay within the nexus parameter. A complete URL's old commit is discarded and replaced with the latest SHA.

Both apps load directly from jsDelivr, never Netlify. No token or secret is stored. Host these files as a static site; if GitHub's unauthenticated API is unavailable or rate-limited, a simple error message is shown.
