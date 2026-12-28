# Invite-link web page

The Classroom's invite links (`https://quarstudio.github.io/join/?c=CODE`) open this page: it shows the class code
with a Copy button and an "Open myChessApp" button. It is static (no server, no data collected) and is published
with GitHub Pages from the public repository `QuarStudio/quarstudio.github.io` (a copy of this folder), because
GitHub Pages is not available for private repositories on the free plan.

- `join/index.html`: the page.
- `join/ok.txt`: the app checks this file before sharing links; while it is missing the app shares the code only.
- `.well-known/assetlinks.json`: lets Android (2.41 APK and later) open these links straight in the app. It holds the
  SHA-256 fingerprint of the app's signing key (public by design; from expo.dev → Credentials → Android).

To publish a change: copy the changed files into `QuarStudio/quarstudio.github.io` (same paths) and push.
