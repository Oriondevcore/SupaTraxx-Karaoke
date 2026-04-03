# SupaTraxx Karaoke - Development Log

## Version 1.0.0 (Initial Release)

### Customizations Made

#### 1. **Branding Changes**
- ✅ App name: `OpenKJ` → `SupaTraxx Karaoke`
- ✅ Version string: `2.1.39` → `1.0.0 (SupaTraxx Karaoke)`
- ✅ Project name in CMakeLists.txt: `openkj` → `supatrax`
- ✅ Branch: `unstable` → `stable`

**Files Modified:**
- `src/okjversion.h`
- `CMakeLists.txt` (lines 12-19)

#### 2. **Inactive Singer Feature (Planned)**
- [ ] Add `isActive` boolean to singer database schema
- [ ] Create toggle in singer management UI
- [ ] Auto-mark inactive when queue is empty
- [ ] Visual indicator in UI (grayed out singers)

**Implementation Plan:**
```
Files to Modify:
- src/models/ (database models)
- src/dlgaddsinger.cpp (singer dialog)
- src/mainwindow.cpp (queue logic)
```

#### 3. **CI/CD Setup**
- ✅ GitHub Actions workflow created: `.github/workflows/build-windows.yml`
- ✅ Auto-compile on push to `main` or `develop`
- ✅ Create releases with `.exe` artifacts

**Features:**
- Windows build (Visual Studio 2022, x64)
- Qt 5.15.2
- CMake configuration
- Artifact upload (7-day retention)
- Automatic release creation on tags

#### 4. **Documentation**
- ✅ Created `README-SUPATRAX.md`
- ✅ Created `DEVLOG.md` (this file)
- ✅ GitHub Actions badges

---

## Next Steps (v1.1.0)

### High Priority
1. [ ] Implement inactive singer feature
2. [ ] Test on live events (with your father)
3. [ ] UI polish for KJ workflow
4. [ ] Build Quiz Master module

### Medium Priority
5. [ ] Song library import/export
6. [ ] Backup/restore functionality
7. [ ] Custom themes/branding
8. [ ] Mobile remote control (future)

### Low Priority
9. [ ] Virtual DJ integration
10. [ ] Cloud backup
11. [ ] Multi-venue support

---

## Build & Release Instructions

### Local Build
```bash
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

### Automated Release (GitHub)
```bash
git tag v1.0.0
git push origin v1.0.0
# GitHub Actions auto-creates release with .exe
```

### Testing Checklist
- [ ] Singers can be added/edited
- [ ] Queue functions properly
- [ ] Audio playback works
- [ ] CDG files display correctly
- [ ] Settings persist on restart

---

## Known Issues & Fixes

| Issue | Status | Notes |
|-------|--------|-------|
| Inactive singer feature | ⏳ Pending | Requires database schema update |
| Qt5 version compatibility | ✅ Resolved | Using 5.15.2 LTS |
| Windows installer | 🔄 In Progress | Need to update .iss files |

---

## Team & Contact

- **Lead Developer**: Claude (AI)
- **Project Owner**: Oriondevcore
- **KJ Consultant**: Your Father (30 years experience)

---

**Last Updated**: 2026-04-03  
**Status**: 🟢 ACTIVE DEVELOPMENT
