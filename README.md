<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/homedeck-logo-dark.svg">
  <img alt="HomeDeck" src="docs/brand/homedeck-logo-light.svg" width="320">
</picture>

# HomeDeck firmware

Firmware releases for HomeDeck, a 7" home display (Guition JC1060F570C, ESP32-S31).
The displays update themselves from here: they read `releases/latest/download/manifest.json`
every 12 hours and install a newer version at night (or from Settings > About > Update now).

Each release has:

- `homedeck.bin`: the app image (OTA)
- `manifest.json`: version, download address, size, SHA-256 and a one-line note

This repo holds only the release files. The source code is kept private.
