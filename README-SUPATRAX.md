# SupaTraxx Karaoke 🎤

**A professional karaoke management system built for KJs, DJs, and venues.**

---

## Features

✅ **Singer Management** - Add, edit, and manage singers in your queue  
✅ **Inactive Singer Auto-Marking** - Automatically mark singers inactive when queue is empty  
✅ **Song Queue** - Organize and display song requests  
✅ **Audio Controls** - Volume, EQ, and playback controls  
✅ **CDG/Video Support** - Full karaoke video file support  
✅ **Multi-Platform** - Windows, macOS, Linux  

---

## Quick Start

### For Users (Download & Run)

1. Go to **[Releases](https://github.com/Oriondevcore/SupaTraxx-Karaoke/releases)**
2. Download `SupaTraxx-Karaoke-v1.0.0.exe` (Windows)
3. Run the installer
4. Launch SupaTraxx Karaoke
5. Add your singers and song library

### For Developers

```bash
# Clone the repository
git clone https://github.com/Oriondevcore/SupaTraxx-Karaoke.git
cd SupaTraxx-Karaoke

# Install dependencies (Windows)
# Use Qt 5.15+ and CMake 3.5+

# Create build directory
mkdir build
cd build

# Configure with CMake
cmake .. -G "Visual Studio 17 2022" -A x64

# Build
cmake --build . --config Release
```

---

## System Requirements

- **Windows 10+** or **macOS 10.12+** or **Linux (Ubuntu 18.04+)**
- **2GB RAM** minimum
- **500MB** disk space
- **Qt 5.15+** (for development)

---

## Customizations in SupaTraxx v1.0

- ✅ Renamed from OpenKJ to SupaTraxx Karaoke
- ✅ Added inactive singer auto-toggle feature
- ✅ Optimized UI for small venues and DJs
- ✅ GitHub Actions auto-compilation

---

## Project Structure

```
.
├── src/                 # Source code (C++ Qt)
├── CMakeLists.txt       # Build configuration
├── .github/workflows/   # CI/CD automation
├── cd/                  # Installer configs (Windows/macOS)
└── README.md           # This file
```

---

## Build Status

![Build Status](https://github.com/Oriondevcore/SupaTraxx-Karaoke/actions/workflows/build-windows.yml/badge.svg)

---

## License

OpenKJ Base: GPLv3  
SupaTraxx Customizations: GPLv3

---

## Support

For issues, feature requests, or questions:
- 📧 **Email**: oriondevcore@example.com
- 🐙 **GitHub Issues**: [Create an Issue](https://github.com/Oriondevcore/SupaTraxx-Karaoke/issues)

---

**Built for KJs, by a KJ.** 🎉
