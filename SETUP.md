# SupaTraxx Karaoke - Setup & Installation Guide

## For End Users (Non-Developers)

### Windows Installation

1. **Download**
   - Go to [Releases](https://github.com/Oriondevcore/SupaTraxx-Karaoke/releases)
   - Download `SupaTraxx-Karaoke-v1.0.0-setup.exe`

2. **Install**
   - Run the `.exe` installer
   - Follow the on-screen prompts
   - Choose installation directory (default: `C:\Program Files\SupaTraxx Karaoke`)

3. **First Run**
   - Launch SupaTraxx Karaoke from Start Menu
   - Create your singer database
   - Import song library

---

## For Developers (Building from Source)

### Prerequisites

**Windows:**
- Visual Studio 2022 Community (free) or Build Tools
- CMake 3.5+ (download from cmake.org)
- Qt 5.15.2 LTS
- Git

**macOS:**
- Xcode 12+
- Homebrew
- CMake 3.5+
- Qt 5.15.2

**Linux (Ubuntu 20.04+):**
```bash
sudo apt-get update
sudo apt-get install build-essential cmake qt5-default libqt5sql5-sqlite
```

### Step 1: Install Qt5

#### Windows (Using Qt Online Installer)
```bash
# Download from https://download.qt.io/official_releases/online_installers/
# Run qt-unified-windows-x64-online.exe
# Select Qt 5.15.2 -> MSVC 2022 64-bit
# Install to C:\Qt\5.15.2
```

#### macOS (Using Homebrew)
```bash
brew install qt5
```

#### Linux (Using apt)
```bash
sudo apt-get install qt5-default libqt5multimedia5-plugins
```

### Step 2: Clone Repository

```bash
git clone https://github.com/Oriondevcore/SupaTraxx-Karaoke.git
cd SupaTraxx-Karaoke
```

### Step 3: Create Build Directory

```bash
mkdir build
cd build
```

### Step 4: Configure with CMake

#### Windows
```bash
cmake .. -G "Visual Studio 17 2022" -A x64 -DQt5_DIR=C:\Qt\5.15.2\msvc2019_64\lib\cmake\Qt5
```

#### macOS
```bash
cmake .. -G "Xcode"
```

#### Linux
```bash
cmake ..
```

### Step 5: Build

#### Windows
```bash
cmake --build . --config Release
```

#### macOS
```bash
cmake --build . --config Release
```

#### Linux
```bash
make
```

### Step 6: Run

#### Windows
```bash
.\Release\supatrax.exe
```

#### macOS/Linux
```bash
./supatrax
```

---

## Configuration

### Environment Variables

Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

Edit `.env` with your settings:
```ini
DEBUG_MODE=true              # Enable debug output
LOG_LEVEL=DEBUG              # More verbose logging
WINDOW_WIDTH=1920            # UI size
FULLSCREEN=false             # Windowed mode
```

### Database

SupaTraxx stores data in SQLite:
- **Location**: `./data/supatrax.db`
- **Backup**: `./backups/` (auto-created)

### Song Library

Add songs by:
1. Place karaoke files in `./songs/` directory
2. Supported formats: `.cdg`, `.mp3`, `.mkv`, `.avi`
3. Use **Tools → Import Songs** in app

---

## Development Workflow

### Creating a Feature

1. **Create branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make changes**
   - Edit source files in `src/`
   - Follow Qt/C++ conventions

3. **Build locally**
   ```bash
   cd build
   cmake --build . --config Debug
   ```

4. **Test thoroughly**
   - Check singer management
   - Test queue functions
   - Verify audio playback

5. **Commit**
   ```bash
   git add .
   git commit -m "Add: your feature description"
   git push origin feature/your-feature-name
   ```

6. **Create Pull Request** on GitHub

### Code Style

- **Naming**: camelCase for variables, PascalCase for classes
- **Comments**: Use `//` for single line, `/* */` for blocks
- **Indentation**: 4 spaces (not tabs)

---

## Troubleshooting

### Build Fails: "Qt not found"

**Windows:**
```bash
# Set Qt path explicitly
set Qt5_DIR=C:\Qt\5.15.2\msvc2019_64\lib\cmake\Qt5
cmake .. -G "Visual Studio 17 2022" -A x64
```

**macOS:**
```bash
cmake .. -DQt5_DIR=/usr/local/opt/qt5/lib/cmake/Qt5
```

### CMake Error: "Unsupported generator"

Ensure you have Visual Studio 2022 or compatible generator:
```bash
cmake --version    # Check version
# If old, download latest from cmake.org
```

### Runtime Error: "QtGui5.dll not found"

Copy Qt5 DLLs to build output:
```bash
# Windows - copy from C:\Qt\5.15.2\msvc2019_64\bin\
xcopy C:\Qt\5.15.2\msvc2019_64\bin\*.dll Release\
```

---

## CI/CD Pipeline

Every push to `main` or `develop` triggers:
1. **Windows build** (Visual Studio 2022)
2. **Artifact upload** (7-day retention)
3. **Release creation** (on version tags)

View builds: https://github.com/Oriondevcore/SupaTraxx-Karaoke/actions

---

## Creating a Release

```bash
# Update version in src/okjversion.h
# Example: 1.0.1

# Commit version bump
git add src/okjversion.h
git commit -m "Bump version to 1.0.1"

# Tag release
git tag v1.0.1
git push origin main
git push origin v1.0.1

# GitHub Actions auto-creates release with .exe
```

---

## Support & Questions

- 📖 **Wiki**: [GitHub Wiki](https://github.com/Oriondevcore/SupaTraxx-Karaoke/wiki)
- 🐛 **Issues**: [GitHub Issues](https://github.com/Oriondevcore/SupaTraxx-Karaoke/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/Oriondevcore/SupaTraxx-Karaoke/discussions)

---

**Happy coding! 🎉**
