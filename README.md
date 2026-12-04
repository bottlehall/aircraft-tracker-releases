# Aircraft tracker releases

Signed firmware for an ESP32-P4 aircraft tracker. This repo holds only release
files; the source is kept elsewhere.

Each release has:

- `aircraft_tracker-<version>.bin`: the app image, signed (RSA-3072). Units
  only install images signed with their own key.
- `manifest.json`: the version, download address, size and SHA-256 of that
  image.

Units read `releases/latest/download/manifest.json` every night and install a
newer version by themselves. Prereleases (test builds, some deliberately
broken to prove rollback) are never installed automatically.
