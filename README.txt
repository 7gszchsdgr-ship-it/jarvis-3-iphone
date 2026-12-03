JARVIS 3.0 iPhone PWA starter

CONTENTS
- index.html: visual interface, language selector, browser speech input/output where supported
- manifest.webmanifest: install metadata
- icon-192.png and icon-512.png: Home Screen icons
- sw.js: basic offline cache

INSTALLATION
1. Upload the CONTENTS of this folder to a static HTTPS hosting service.
2. Open the resulting HTTPS site in Safari on iPhone.
3. Tap Share > Add to Home Screen > Add.

LIMITATIONS
This is a starter interface, not a connected AI assistant. It does not include an AI backend,
custom always-listening wake word, gesture recognition, or full iPhone control.
Do not put private API keys in index.html. A secure server-side backend is required for AI.
