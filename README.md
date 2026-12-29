# LogiSpruit safe preview

Standalone, single-file interface preview for user testing. This is **not** the production LogiSpruit application and is not connected to its backend, login, database, or external services.

- All displayed names, routes, dates, amounts, receipts, and metrics are fictional test data.
- Adding a sample trip and resetting sample records use browser-local storage only; nothing is sent to a server.
- The preview offers no authentication, live fleet tracking, messaging, payment, or operational controls.
- A `noindex,nofollow` robots directive is set to discourage search indexing; the page remains accessible to people with its direct URL.

To run locally, serve this directory over HTTP (for example, `python -m http.server`) and open the local URL; do not use a `file://` URL because browsers block the preview's same-origin JavaScript asset loading there. The page has no third-party script, font, or asset dependencies.
