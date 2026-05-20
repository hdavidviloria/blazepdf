# BlazePDF

**For students. By students.**

BlazePDF is a fast, local-first PDF annotation app for students. It is built for highlighting, writing, adding images, creating pages, and switching annotation tools quickly with custom shortcuts.

> Early beta. Keep backups of important PDFs while BlazePDF is still stabilizing.

## Features

- **Highlight at study speed** — switch between colors and marker styles quickly.
- **Power-user shortcuts** — configure shortcuts for tool + color + width + opacity.
- **Image manipulation support** — add, insert, move, and resize images directly in PDFs.
- **Works offline. Stays local.** — open, annotate, and save PDFs without Wi-Fi or uploads.
- **Page tools** — add blank pages, import images as pages, and reorder pages.

## Download

The latest beta builds are published under **GitHub Releases**.

Recommended macOS download:

- `BlazePDF-mac-beta.dmg`

Because early builds may be unsigned, macOS may ask you to right-click the app and choose **Open** the first time.

## Install on macOS

1. Download the latest `.dmg` from Releases.
2. Open the DMG.
3. Drag **BlazePDF.app** into **Applications**.
4. Open BlazePDF.

If macOS blocks the app because it is unsigned:

1. Right-click **BlazePDF.app**.
2. Click **Open**.
3. Confirm **Open** again.

## Development setup

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Run locally:

```bash
python src/blazepdf.py
```

Build unsigned macOS app:

```bash
chmod +x scripts/build_unsigned_mac_with_dmg.sh
./scripts/build_unsigned_mac_with_dmg.sh src/blazepdf.py
```

Create `.icns` from a PNG icon:

```bash
chmod +x scripts/make_icns.sh
./scripts/make_icns.sh assets/icon.png
```

## Release process

1. Update the version and changelog.
2. Build the macOS DMG locally.
3. Create a GitHub Release, for example `v0.1.0-beta`.
4. Upload `BlazePDF-mac-beta.dmg`.
5. Mark it as a **pre-release** while BlazePDF is in beta.

## Privacy

BlazePDF is designed to be local-first. PDFs are opened and edited on your computer. No account or upload step is required for the core app.

See [`PRIVACY.md`](PRIVACY.md).

## Roadmap

- Autosave and recovery
- Better editable annotation reload
- Shortcut preset manager
- Signed/notarized macOS builds
- Windows build later

## License

MIT License. See [`LICENSE`](LICENSE).
