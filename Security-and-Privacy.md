# Security and Privacy

In alignment with the WeDontTrack organization’s mission, this extension is a "black box" for your data.

### The Privacy Guarantee
* **Zero External Callbacks**: The embedded Swagger UI is modified to block all outgoing network requests. Your API schemas never leave your local machine.
* **Local Processing**: All parsing, hashing, and analysis are performed strictly within your local extension host process.
* **Sandboxed Webviews**: We utilize VS Code’s Webview API to isolate the preview, preventing it from accessing unauthorized local files or network resources.

### Privacy-Centric Features
* **No Telemetry**: We do not track usage, clicks, or performance metrics.
* **No Third-Party CDNs**: All styles and scripts used by the Swagger UI are bundled locally within the extension.