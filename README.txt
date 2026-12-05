# Data Radar — iPhone PWA prototype

This package contains the Data Radar browser prototype prepared as a Progressive Web App.

## Install on iPhone
1. Publish the contents of this folder to an HTTPS website (for example, a free static hosting service).
2. Open the published HTTPS address in Safari on your iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch Data Radar from the new Home Screen icon.

A PWA must be served from HTTPS (or localhost) for service-worker/offline support. Opening `index.html` directly from Files is not the same as installing it.

## Current capabilities
- Interactive sample app and endpoint explorer
- Sample data categories and explanations
- Local demo block toggles
- Basic offline caching after the first successful load

## Important limitations
This is a prototype. The listed apps, companies, endpoints, data categories, and explanations are illustrative sample data, not observations from your phone. Demo block toggles do not block network traffic. A webpage cannot inspect other iOS apps' network traffic. System-wide monitoring/blocking requires a native iOS Network Extension, appropriate Apple entitlements, and signed distribution.

No personal data is transmitted by this prototype.
