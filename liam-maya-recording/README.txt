LIAM & MAYA — PWA RECORDING EDITION

WHAT THIS VERSION DOES
- Removes the on-screen fullscreen toggle and browser Fullscreen API controls.
- Adds an installable PWA manifest with display: fullscreen, intended to launch without browser chrome and request immersive display on supported Android devices.
- Keeps the existing invitation content and interactions.

IMPORTANT LIMITATION
A website cannot force fullscreen merely because someone taps an ordinary external link. Install this PWA from Chrome first, then launch it from its Home Screen icon. Android/browser behavior varies; display: fullscreen requests immersive presentation but cannot guarantee that every Nokia G21 firmware/navigation configuration hides every system indicator. Test on the actual phone.

DEPLOYMENT
Upload ALL files and folders in this package to the same directory on your existing HTTPS website. Keep the relative paths unchanged. Service workers and PWA installation require HTTPS (localhost is the development exception).

INSTALL ON NOKIA G21
1. Open the deployed microsite URL in Chrome.
2. Open Chrome menu (three dots) and choose Install app / Add to Home screen (wording may vary).
3. Complete installation.
4. Close Chrome and launch Liam & Maya from the Home Screen icon.
5. Confirm the envelope opens without browser bars, then make a short test recording and inspect whether Android status/navigation bars remain hidden.

If Chrome only offers a shortcut rather than installation, verify that all package files are deployed at the same path and that the site is served over HTTPS.
