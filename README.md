# Pain Scale Tracker

A static progressive web app intended for GitHub Pages. App records are encrypted in the browser on the device; no server/database or analytics is used.

## Publish
1. Upload all files in this folder to the root of the `pain-scale-tracker` GitHub repository.
2. In GitHub, open Settings → Pages.
3. Under Build and deployment, choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
4. Wait for the Pages URL to appear, then open it in Safari on your iPhone and use Share → Add to Home Screen.

## Security notes
- AES-GCM encrypts the records; a key is derived from the four-digit PIN with PBKDF2-SHA-256 (600,000 iterations).
- A random recovery key is generated at first setup and is needed if the PIN is forgotten.
- A four-digit PIN is a low-entropy secret and cannot resist a determined offline brute-force attack if someone copies the stored encrypted data. Use a strong iPhone passcode and keep the recovery key private.
- Records are stored in browser local storage as ciphertext. Clearing Safari website data may erase them. Export encrypted backups regularly.
- The app locks after two minutes of inactivity and when the page is hidden. This is a convenience lock, not a substitute for iOS device security.
- This is a starter app, not a certified medical device. Keep your own independent backups.
