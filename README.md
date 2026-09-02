# Qareeb Component Library

Professional KiCad symbols, footprints, and 3D models for ESP modules, LoRa boards, and custom components.

**Repository:** https://github.com/nbhn/Qareeb-kicad-lib  
**KiCad Version:** 10.0 or later  
**License:** MIT

---

# SECTION A: For Teammates (Installing the Library)

## Install via KiCad Plugin and Content Manager (PCM)

### Step 1: Open KiCad PCM

1. Open **KiCad** (version 10.0+)
2. Go to **Tools** → **Plugin and Content Manager** (or **PCM**)

### Step 2: Add the Repository

1. In PCM, go to the **Repositories** tab
2. Click the **+** button (Add repository)
3. Paste this URL:
   ```
   https://raw.githubusercontent.com/nbhn/Qareeb-kicad-lib/main/packages.json
   ```
4. Click **OK**

### Step 3: Refresh and Install

1. Click the **Refresh** button to load the repository
2. You should see "Qareeb Component Library" in the list
3. Click on it to see details
4. Click the **Install** button
5. Wait for installation to complete
6. **Restart KiCad**

### Verify Installation

- Open **KiCad Schematic Editor**
- Go to **Preferences** → **Manage Symbol Libraries**
- You should see "Qareeb" listed
- Do the same for **Manage Footprint Libraries**

---

## Get Updates

### Check for Updates

1. Open **PCM** → **Libraries** tab
2. Look for "Qareeb Component Library"
3. If an update is available, you'll see **"Update available"** button

### Install Update

1. Click **Update** button next to the library
2. Wait for download to complete
3. **Restart KiCad**

New symbols and footprints will be available immediately.

---

## Troubleshooting

### Library doesn't appear after install

- **Solution 1:** Restart KiCad completely (close and reopen)
- **Solution 2:** Refresh PCM by clicking the **Refresh** button
- **Solution 3:** Re-add the repository URL and try again

### Refresh doesn't load packages

- **Solution 1:** Check internet connection
- **Solution 2:** Click **Refresh** again
- **Solution 3:** Wait 30 seconds and try again

### Symbols/footprints are missing

- **Solution 1:** Reinstall the library (Uninstall → Install)
- **Solution 2:** Update to latest version
- **Solution 3:** Check **Manage Symbol Libraries** to ensure the library path is correct

---

# SECTION B: For Maintainers (Updating the Library)

## Repository Structure

```
Qareeb-kicad-lib/
├── repository.json          (PCM repository config)
├── packages.json            (Package index - KiCad reads this)
├── metadata.json            (Package metadata)
├── .gitignore               (Git ignore file)
├── README.md                (This file)
├── symbols/
│   └── Qareeb.kicad_sym
├── footprints/
│   └── Qareeb.pretty/       (Footprint library folder)
└── 3dmodels/
    └── Qareeb.3dmodels/     (3D model folder for future use)
```

---

## Adding New Symbols

### In KiCad Symbol Editor

1. Open **KiCad Symbol Editor**
2. Open the file: `symbols/Qareeb.kicad_sym`
3. Add your new symbol:
   - **Name:** Clear, descriptive (e.g., `ESP32-S3`, `SX1278`, etc.)
   - **Reference designator:** U, IC, etc.
   - **Pins:** Verify against datasheet
4. Save the file

### Test the Symbol

1. Create a test schematic
2. Place your new symbol
3. Verify pins and connections work
4. Delete the test schematic (don't commit)

---

## Adding New Footprints

### In KiCad Footprint Editor

1. Open **KiCad Footprint Editor**
2. Open the file: `footprints/Qareeb.pretty/Qareeb.kicad_pcb`
3. Add your new footprint:
   - **Name:** Descriptive (e.g., `ESP32-DevKit-38pin`, `SX1278-DIP`, etc.)
   - **Pads:** Correct size and pitch from datasheet
   - **Silkscreen:** Outline and reference designators
   - **Courtyard:** 0.25mm clearance minimum
4. Save the file

### Test the Footprint

1. Create a test PCB layout
2. Place your new footprint
3. Run DRC (Design Rule Check)
4. Verify 3D view
5. Delete the test PCB (don't commit)

---

## Zipping the Library for PCM Release

### What to Zip

KiCad PCM expects a specific structure inside the zip file. When extracted, it should contain:

```
symbols/
  └── Qareeb.kicad_sym
footprints/
  └── Qareeb.pretty/
3dmodels/
  └── Qareeb.3dmodels/
```

### Create the Zip on Windows

1. Open **File Explorer**
2. Navigate to your library root (where `symbols/`, `footprints/`, `3dmodels/` are)
3. Select these three folders
4. **Right-click** → **Send to** → **Compressed (zipped) folder**
5. Name it: `Qareeb-kicad-lib-1.0.0.zip` (use actual version number)

### Create the Zip on Linux/macOS

```bash
cd /path/to/Qareeb-kicad-lib
zip -r Qareeb-kicad-lib-1.0.0.zip symbols/ footprints/ 3dmodels/
```

### Verify the Zip Contents

Extract and check:
```bash
unzip -l Qareeb-kicad-lib-1.0.0.zip
```

You should see:
```
  symbols/Qareeb.kicad_sym
  footprints/Qareeb.pretty/...
  3dmodels/Qareeb.3dmodels/...
```

---

## Generate SHA256 Hash

KiCad PCM requires the SHA256 hash of the zip file for verification.

### Windows (PowerShell)

```powershell
certutil -hashfile Qareeb-kicad-lib-1.0.0.zip SHA256
```

Copy the hash value (the long hexadecimal string).

### Linux

```bash
sha256sum Qareeb-kicad-lib-1.0.0.zip
```

### macOS

```bash
shasum -a 256 Qareeb-kicad-lib-1.0.0.zip
```

---

## Pushing an Update: Complete Workflow

### Checklist Before Every Release

- [ ] New symbol/footprint added to library files
- [ ] Tested in KiCad (schematic or PCB)
- [ ] Library zipped correctly with version number
- [ ] SHA256 hash generated
- [ ] `packages.json` version bumped
- [ ] `packages.json` SHA256 updated
- [ ] `metadata.json` version bumped
- [ ] Git commits ready to push
- [ ] GitHub release created with zip file

### Step-by-Step Push Process

#### 1. Commit Library Changes

```bash
git add symbols/Qareeb.kicad_sym footprints/Qareeb.pretty/
git commit -m "Add ESP32-S3 module symbols and footprints"
```

#### 2. Update Version Numbers

Edit `packages.json`:
- Change `"version": "1.0.0"` to `"version": "1.0.1"` (or 1.1.0 for new features)
- Keep `kicad_version": ">=10.0"` as is

Edit `metadata.json`:
- No version field needed (uses package version)

#### 3. Create and Hash the Zip

```bash
# Windows
zip -r Qareeb-kicad-lib-1.0.1.zip symbols/ footprints/ 3dmodels/
certutil -hashfile Qareeb-kicad-lib-1.0.1.zip SHA256

# Linux/macOS
zip -r Qareeb-kicad-lib-1.0.1.zip symbols/ footprints/ 3dmodels/
sha256sum Qareeb-kicad-lib-1.0.1.zip
```

#### 4. Update packages.json with New Version

Add to the `"versions"` array in `packages.json`:

```json
{
  "version": "1.0.1",
  "status": "stable",
  "kicad_version": ">=10.0",
  "download_url": "https://github.com/nbhn/Qareeb-kicad-lib/releases/download/v1.0.1/Qareeb-kicad-lib-1.0.1.zip",
  "download_size": 245760,
  "install_size": 512000,
  "download_sha256": "PASTE_SHA256_HASH_HERE"
}
```

Replace `PASTE_SHA256_HASH_HERE` with the actual SHA256 from step 3.

#### 5. Commit JSON Updates

```bash
git add packages.json
git commit -m "v1.0.1 - Add ESP32-S3 module"
git push origin main
```

#### 6. Create GitHub Release

1. Go to: https://github.com/nbhn/Qareeb-kicad-lib/releases
2. Click **Create a new release**
3. **Tag:** `v1.0.1` (must match version in packages.json)
4. **Title:** `v1.0.1 - Add ESP32-S3 module`
5. **Description:** List what was added/changed
6. **Upload files:** Drag and drop `Qareeb-kicad-lib-1.0.1.zip`
7. Click **Publish release**

#### 7. Verify in PCM

1. Open KiCad PCM
2. Click **Refresh** in Repositories tab
3. Select "Qareeb Component Library"
4. Verify you see the new version with **"Update available"**

---

## Version Numbering

Use **Semantic Versioning:** `MAJOR.MINOR.PATCH`

- **1.0.0** → Initial release
- **1.0.1** → Bug fix
- **1.1.0** → New symbols/footprints added
- **2.0.0** → Breaking changes

---

## Key Rules to Remember

1. **Always bump version in `packages.json`** before pushing
2. **SHA256 hash MUST match the zip file** or KiCad PCM won't install it
3. **Download URL must point to GitHub Releases** (not raw.githubusercontent.com)
4. **Tag name in GitHub must match version** (v1.0.1 for version 1.0.1)
5. **Test every update** in KiCad before releasing

---

## Git Commit Template

```
v1.0.1 - Add ESP32-S3 module

- Added ESP32-S3-DevKit symbol and footprint
- Added SX1278 LoRa module variants
- Updated 3D model references
```

---

**Last Updated:** September 2, 2026  
**Repository:** https://github.com/nbhn/Qareeb-kicad-lib
