# Axio desktop releases

Downloads of the Axio desktop app for macOS (Apple silicon), signed with a
Developer ID and notarized by Apple. This repository holds releases only;
it has no code.

- **Install:** download `Axio-X.Y.Z-arm64.dmg` from the
  [latest release](https://github.com/axio-sh/desktop-releases/releases/latest),
  open it and drag Axio to Applications. The `.zip` is the same app.
- **Updates:** the app checks https://axio.sh/app/update.json and installs
  the `.app.tar.gz` from these releases only when its signature is good under
  the public key built into the app.

More at [axio.sh](https://axio.sh).
