# PCM Maintenance Checklist & Quick Reference

Use this checklist every time you release an update.

---

## Pre-Release Checklist

```
BEFORE PUSHING ANY UPDATE:

☐ New symbols/footprints added to library
☐ Tested in KiCad (symbol or footprint editor)
☐ Test schematic/PCB created and verified
☐ Test files deleted (not committed)
☐ Git status is clean: git status
```

---

## Release Workflow (Copy & Paste Commands)

### 1. Commit Library Changes

```bash
git add symbols/Qareeb.kicad_sym footprints/Qareeb.pretty/
git commit -m "Add [component description]"
```

### 2. Create Zip File

**Windows:**
```powershell
cd "C:\path\to\Qareeb-kicad-lib"
zip -r Qareeb-kicad-lib-1.0.1.zip symbols/ footprints/ 3dmodels/
```

**Linux/macOS:**
```bash
cd /path/to/Qareeb-kicad-lib
zip -r Qareeb-kicad-lib-1.0.1.zip symbols/ footprints/ 3dmodels/
```

### 3. Generate SHA256

**Windows:**
```powershell
certutil -hashfile Qareeb-kicad-lib-1.0.1.zip SHA256
```

**Linux:**
```bash
sha256sum Qareeb-kicad-lib-1.0.1.zip
```

**macOS:**
```bash
shasum -a 256 Qareeb-kicad-lib-1.0.1.zip
```

Copy the hash (long hexadecimal string).

### 4. Update packages.json

Open `packages.json` and add a new entry to the `"versions"` array:

```json
{
  "version": "1.0.1",
  "status": "stable",
  "kicad_version": ">=10.0",
  "download_url": "https://github.com/nbhn/Qareeb-kicad-lib/releases/download/v1.0.1/Qareeb-kicad-lib-1.0.1.zip",
  "download_size": 245760,
  "install_size": 512000,
  "download_sha256": "PASTE_SHA256_HERE"
}
```

**IMPORTANT:** Replace:
- `1.0.1` with your version number
- `PASTE_SHA256_HERE` with the actual hash from step 3

### 5. Commit JSON Changes

```bash
git add packages.json
git commit -m "v1.0.1 - Add [component name]"
git push origin main
```

### 6. Create GitHub Release

1. Go to: https://github.com/nbhn/Qareeb-kicad-lib/releases
2. Click **New Release**
3. **Tag:** `v1.0.1` (MUST match version in packages.json)
4. **Title:** `v1.0.1 - Add [component name]`
5. **Description:** Write what changed
6. **Upload:** Drag the zip file `Qareeb-kicad-lib-1.0.1.zip`
7. Click **Publish**

### 7. Verify in KiCad PCM

1. Open KiCad → **Tools** → **Plugin and Content Manager**
2. Go to **Repositories** tab
3. Click **Refresh** button
4. Select "Qareeb Component Library"
5. Should show **"Update available"** and the new version

---

## Version Numbering

| Version | Use Case |
|---------|----------|
| 1.0.0 | Initial release |
| 1.0.1 | Bug fix, no new components |
| 1.1.0 | New symbols/footprints added |
| 1.2.0 | New features/components |
| 2.0.0 | Major breaking changes |

---

## Troubleshooting

### PCM doesn't show update after release

**Solution:**
- Verify tag in GitHub matches version in packages.json (both should be `v1.0.1`)
- Wait 5-10 minutes and refresh PCM again
- Check that SHA256 in packages.json is correct:
  ```bash
  certutil -hashfile Qareeb-kicad-lib-1.0.1.zip SHA256  # Windows
  sha256sum Qareeb-kicad-lib-1.0.1.zip                   # Linux
  ```

### Zip file won't extract correctly

**Solution:**
- Verify zip contains correct folder structure:
  ```bash
  unzip -l Qareeb-kicad-lib-1.0.1.zip
  ```
- Should show:
  ```
  symbols/Qareeb.kicad_sym
  footprints/Qareeb.pretty/...
  3dmodels/Qareeb.3dmodels/...
  ```

### SHA256 hash doesn't match

**Solution:**
- Regenerate hash and verify it matches what's in packages.json
- If not, re-zip the library and generate new hash

---

## JSON Validation

Verify your JSON files are valid:

**Online:** Paste content at https://jsonlint.com

**Command line (if jq installed):**
```bash
jq empty packages.json && echo "Valid"
```

---

## Critical Points to Remember

1. ⚠️ **SHA256 MUST be accurate** - PCM won't install otherwise
2. ⚠️ **Version in packages.json MUST match GitHub tag** - Use same number
3. ⚠️ **Download URL MUST point to GitHub Releases** - Not raw.githubusercontent.com
4. ⚠️ **Always test before releasing** - Use KiCad to verify symbols/footprints
5. ⚠️ **Zip structure must be exact** - Top level: symbols/, footprints/, 3dmodels/

---

## Quick Git Commands

```bash
# Check status
git status

# Add all changes
git add .

# Commit
git commit -m "v1.0.1 - Message here"

# Push
git push origin main

# See recent commits
git log --oneline -5

# Undo last commit (keep changes)
git reset --soft HEAD~1
```

---

## File Locations (Reference)

| File | Location | Edit When |
|------|----------|-----------|
| Symbols | `symbols/Qareeb.kicad_sym` | Adding/updating symbols |
| Footprints | `footprints/Qareeb.pretty/` | Adding/updating footprints |
| Package Config | `packages.json` | Releasing new version |
| Repo Config | `repository.json` | Rare - repository setup |
| Metadata | `metadata.json` | Rare - only if changing description |

---

**Repository:** https://github.com/nbhn/Qareeb-kicad-lib
