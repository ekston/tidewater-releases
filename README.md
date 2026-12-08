# Tidewater releases

Official notarised macOS releases of Tidewater — a calm, local-first information inbox.

## Download

Choose the newest stable release from [Releases](../../releases). Download the `.dmg`, open it, and move Tidewater to Applications.

Tidewater is signed and notarised by its developer. macOS should recognise it normally; if it does not, stop and download the asset again from this repository’s Releases page.

## Verify a download

Each release includes a `SHA256SUMS.txt` file. In Terminal, from the folder containing the download:

```sh
shasum -a 256 Tidewater-*.dmg
```

Compare the result with the matching line in `SHA256SUMS.txt`.

## Updates and support

This repository contains release files only. For installation help or a release issue, please open an issue in the private support channel provided with the pilot.

Tidewater stores your library locally on your Mac.
