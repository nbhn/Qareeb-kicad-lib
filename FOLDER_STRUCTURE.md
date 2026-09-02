# Complete Folder Structure for PCM Repository

This is the exact structure you need for a working KiCad PCM repository.

---

## Full Directory Tree

```
Qareeb-kicad-lib/
│
├── README.md                    ← Installation & maintenance guide
├── MAINTENANCE.md               ← Quick reference checklist
├── .gitignore                   ← Git ignore file
│
├── repository.json              ← PCM repository config (do not edit often)
├── packages.json                ← Package index (edit for releases)
├── metadata.json                ← Package metadata (rarely edit)
│
├── symbols/
│   └── Qareeb.kicad_sym         ← All symbols in one file
│
├── footprints/
│   └── Qareeb.pretty/           ← Footprint library folder
│       ├── ESP32-DevKit.kicad_fp
│       ├── ESP8266-Module.kicad_fp
│       ├── SX1278-DIP.kicad_fp
│       └── fp-info-cache        ← Auto-generated (ignore in git)
│
└── 3dmodels/
    └── Qareeb.3dmodels/         ← 3D model folder (for future use)
        └── (empty for now)
```

---

## File Descriptions

### Core PCM Files (Required)

| File | Purpose | Edit When |
|------|---------|-----------|
| `repository.json` | Defines the repository for KiCad PCM | Setup only (not usually edited) |
| `packages.json` | Lists available packages and versions | Every release |
| `metadata.json` | Package metadata and info | Rarely (description changes) |

### Library Files (Required)

| File | Purpose | Edit When |
|------|---------|-----------|
| `symbols/Qareeb.kicad_sym` | All symbols | Adding new symbols |
| `footprints/Qareeb.pretty/` | Footprint library folder | Adding new footprints |
| `3dmodels/Qareeb.3dmodels/` | 3D models folder | Adding 3D models (future) |

### Documentation Files (Required)

| File | Purpose |
|------|---------|
| `README.md` | User guide + maintenance instructions |
| `MAINTENANCE.md` | Quick reference checklist |
| `.gitignore` | Git ignore patterns |

---

## What to Commit to Git

```
✓ README.md
✓ MAINTENANCE.md
✓ .gitignore
✓ repository.json
✓ packages.json
✓ metadata.json
✓ symbols/Qareeb.kicad_sym
✓ footprints/Qareeb.pretty/
✓ 3dmodels/Qareeb.3dmodels/

✗ *.zip (don't commit, use GitHub Releases)
✗ fp-info-cache (auto-generated, ignored)
✗ *~ *-bak *.swp (backup files, ignored)
```

---

## GitHub Release Assets

Do NOT commit zip files. Instead:

1. Create zip locally
2. Generate SHA256
3. Update `packages.json`
4. Push JSON to GitHub
5. Create GitHub Release
6. Upload zip to GitHub Release (as asset)

The URL in `packages.json` points to:
```
https://github.com/nbhn/Qareeb-kicad-lib/releases/download/v1.0.1/Qareeb-kicad-lib-1.0.1.zip
```

---

## Directory Initialization

### Create Initial Structure

```bash
mkdir -p symbols
mkdir -p footprints/Qareeb.pretty
mkdir -p 3dmodels/Qareeb.3dmodels
touch symbols/Qareeb.kicad_sym
touch footprints/Qareeb.pretty/Qareeb.kicad_pcb
```

### What Goes Inside Each Folder

**`symbols/`** - Contains KiCad symbol library files
- `Qareeb.kicad_sym` - Single file with all symbols

**`footprints/Qareeb.pretty/`** - KiCad footprint library folder
- Contains multiple `.kicad_fp` files (one per footprint)
- `.kicad_pcb` file (or `.kicad_mod` in older versions)

**`3dmodels/Qareeb.3dmodels/`** - 3D model library folder
- For future use with STEP/VRML files
- Can be empty initially

---

## PCM Repository Structure Summary

```
GitHub Repository URL:
https://github.com/nbhn/Qareeb-kicad-lib

PCM reads from:
https://raw.githubusercontent.com/nbhn/Qareeb-kicad-lib/main/packages.json

Which references:
- repository.json (describes the repo)
- metadata.json (package details)
- GitHub Releases (for zip downloads)
```

---

## Creating the Release Zip

The zip file structure MUST be:

```
Qareeb-kicad-lib-1.0.1.zip
├── symbols/
│   └── Qareeb.kicad_sym
├── footprints/
│   └── Qareeb.pretty/
│       ├── ESP32-DevKit.kicad_fp
│       └── ... (other footprints)
└── 3dmodels/
    └── Qareeb.3dmodels/
        └── (empty or with models)
```

**NOT like this:**
```
❌ Qareeb-kicad-lib-1.0.1.zip
    └── Qareeb-kicad-lib/          ← Extra folder, wrong!
        ├── symbols/
        ├── footprints/
        └── 3dmodels/
```

---

## Verification Commands

### Check Zip Contents
```bash
unzip -l Qareeb-kicad-lib-1.0.1.zip
```

### Validate JSON
```bash
jq empty repository.json && echo "Valid"
jq empty packages.json && echo "Valid"
jq empty metadata.json && echo "Valid"
```

### List Git-tracked Files
```bash
git ls-files
```

---

**Repository:** https://github.com/nbhn/Qareeb-kicad-lib
