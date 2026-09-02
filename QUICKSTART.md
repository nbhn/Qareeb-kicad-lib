# KiCad PCM Repository - Quick Start

Your repository is **production-ready**. Follow these steps to go live.

---

## 1. Initial Setup (One-Time)

### Initialize Git

```bash
cd C:\path\to\Qareeb-kicad-lib
git init
git add .
git commit -m "Initial commit: Qareeb KiCad PCM repository"
```

### Push to GitHub

```bash
git remote add origin https://github.com/nbhn/Qareeb-kicad-lib.git
git branch -M main
git push -u origin main
```

---

## 2. Test PCM Installation

Before releasing, verify teammates can install from your repo:

### Add Repository to KiCad

1. Open **KiCad 10**
2. **Tools** → **Plugin and Content Manager**
3. **Repositories** tab → **+** button
4. Paste:
   ```
   https://raw.githubusercontent.com/nbhn/Qareeb-kicad-lib/main/packages.json
   ```
5. Click **OK** and **Refresh**
6. Select "Qareeb Component Library" → **Install**
7. **Restart KiCad**

Your symbols and footprints should now appear in **Manage Symbol/Footprint Libraries**.

---

## 3. Making Your First Release

### Add Initial Symbols/Footprints

In KiCad:
1. **Symbol Editor** → Open `symbols/Qareeb.kicad_sym`
2. Add your ESP32, LoRa, custom modules
3. Save

Repeat for footprints: **Footprint Editor** → `footprints/Qareeb.pretty/`

### Release v1.0.0

```bash
# 1. Commit changes
git add symbols/ footprints/
git commit -m "Add initial ESP32 and LoRa modules"
git push origin main

# 2. Create zip
cd C:\path\to\Qareeb-kicad-lib
zip -r Qareeb-kicad-lib-1.0.0.zip symbols/ footprints/ 3dmodels/

# 3. Generate SHA256 (Windows)
certutil -hashfile Qareeb-kicad-lib-1.0.0.zip SHA256
# Copy the hash value

# 4. packages.json already has v1.0.0 template with placeholder SHA256
# Replace "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
# with your actual SHA256 from step 3

# 5. Commit JSON update
git add packages.json
git commit -m "v1.0.0 - Initial release with ESP32 and LoRa modules"
git push origin main

# 6. Create GitHub Release
# Go to: https://github.com/nbhn/Qareeb-kicad-lib/releases
# Click "Create a new release"
# Tag: v1.0.0
# Title: v1.0.0 - Initial release
# Upload: Qareeb-kicad-lib-1.0.0.zip
# Publish

# 7. Test in KiCad PCM
# Open KiCad → Tools → PCM → Refresh
# Should show Qareeb library ready to install
```

---

## 4. Future Updates

Every time you add symbols/footprints:

```bash
# Commit library changes
git add symbols/ footprints/
git commit -m "Add SX1278 LoRa module"

# Bump version: 1.0.1 (fix) or 1.1.0 (new features)
# Edit packages.json:
# - Change version from 1.0.0 to 1.1.0
# - Update download_url: v1.1.0 instead of v1.0.0
# - Update download_sha256 (see below)

# Create zip with new version number
zip -r Qareeb-kicad-lib-1.1.0.zip symbols/ footprints/ 3dmodels/

# Generate new SHA256
# Windows: certutil -hashfile Qareeb-kicad-lib-1.1.0.zip SHA256
# Linux: sha256sum Qareeb-kicad-lib-1.1.0.zip
# macOS: shasum -a 256 Qareeb-kicad-lib-1.1.0.zip

# Update packages.json with new SHA256, then:
git add packages.json
git commit -m "v1.1.0 - Add SX1278 LoRa module"
git push origin main

# Create GitHub Release with the zip file
# Tag: v1.1.0
# Upload: Qareeb-kicad-lib-1.1.0.zip
```

---

## 5. Files You Have

| File | Purpose |
|------|---------|
| `README.md` | Full user guide + maintenance instructions |
| `MAINTENANCE.md` | Checklist and copy-paste commands |
| `FOLDER_STRUCTURE.md` | Folder organization reference |
| `QUICKSTART.md` | This file (get started quickly) |
| `repository.json` | PCM config (don't change) |
| `packages.json` | Package index (edit for releases) |
| `metadata.json` | Package info (rarely edit) |
| `.gitignore` | Git ignore patterns |
| `symbols/Qareeb.kicad_sym` | Symbol library |
| `footprints/Qareeb.pretty/` | Footprint library |
| `3dmodels/Qareeb.3dmodels/` | 3D models (empty for now) |

---

## 6. Critical Reminders

⚠️ **Before every release:**
1. Add/test new symbols/footprints in KiCad
2. Create zip file
3. Generate SHA256 hash
4. **Update packages.json with new version AND SHA256**
5. Commit JSON
6. Push to GitHub
7. Create GitHub Release with zip file
8. Test in KiCad PCM (Refresh → Install)

⚠️ **Common mistakes:**
- ❌ Forgetting to update SHA256 → PCM won't install
- ❌ Using wrong version in GitHub tag → PCM won't recognize release
- ❌ Uploading zip to GitHub but not updating download_url → PCM looks for old version
- ❌ Not restarting KiCad → symbols/footprints don't appear

---

## 7. Support Files

Read these in order:
1. **QUICKSTART.md** (you are here) - Get started now
2. **README.md** - Full guide for team + maintenance
3. **MAINTENANCE.md** - Quick reference checklist
4. **FOLDER_STRUCTURE.md** - Reference for folder organization

---

## 8. Test Installation URL

Share this link with teammates:

```
https://raw.githubusercontent.com/nbhn/Qareeb-kicad-lib/main/packages.json
```

They add it in KiCad PCM → Repositories → + → Paste URL → OK → Refresh

---

**Repository:** https://github.com/nbhn/Qareeb-kicad-lib  
**Status:** Ready for production ✓
