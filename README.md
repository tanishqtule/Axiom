# Axiom

Axiom is a browser-based 3D note graph built with HTML, CSS, and JavaScript. It uses Firebase Authentication and Cloud Firestore for account-based sync, with local storage as an offline cache.

## Current privacy and security limits

- Notes sync to Firestore after sign-in. The site does not keep all data exclusively on the device.
- The client encodes note fields with AES-GCM, but the key is derived from the Firebase user ID and a fixed salt. This is not a strong confidentiality boundary.
- Offline notes are stored as plain JSON in the browser cache. If encryption fails, Axiom now refuses the cloud write instead of sending plaintext.
- Do not store sensitive information until the encryption key design and the deployed Firebase Security Rules have been reviewed.

The Firebase configuration includes a client API key. Firebase keys identify the app; they do not authorize access to Firestore data. Restrict the key to Firebase APIs, configure App Check, and protect Firestore with deployed Security Rules. The sample rules in `firebase-config.js` are examples and are not deployed from this repository.

## Run locally

1. Register a Firebase web app and enable Google sign-in and Cloud Firestore.
2. Replace the placeholder values in `firebase-config.js` with your app configuration.
3. Serve the repository root using a static server and open `index.html`.

The GitHub Pages workflow deploys the static files from the `main` branch.

## Attribution

Some commits in the visible history are authored by Claude. The repository also builds on the CodeCrafters Redis challenge and tutorial linked in the source project history.
