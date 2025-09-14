# Dual-Environment Development Plan: Frieght Agent Android App

## Overview
This plan establishes a precise dual-environment development workflow for the **Frieght Agent** Android application using Termux on Android and macOS for full development capabilities.

## Environment Specifications

### Primary Environment: Samsung Galaxy S24 Ultra
- **OS**: Android 15 (One UI 7.x)
- **Device**: Samsung Galaxy S24 Ultra
- **Role**: Repository editing, git commits, light CLI work, testing on physical device
- **Terminal**: Termux with pkg ecosystem

### Secondary Environment: MacBook Air M4
- **OS**: macOS Sequoia 15.0
- **Chip**: Apple Silicon M4
- **Role**: Full Android builds, emulation, debugging, heavy development tasks
- **Terminal**: Terminal.app / iTerm2

## SDK and Build Tool Versions

### Android SDK Configuration
```
minSdk: 26          # Android 8.0 (API level 26)
targetSdk: 35       # Android 15 (API level 35)
compileSdk: 35      # Android 15 (API level 35)
buildTools: 35.0.0  # Latest build tools for Android 15
```

### Build System Versions
```
Gradle: 8.9
Android Gradle Plugin (AGP): 8.6.1
JDK: OpenJDK 17 (required for AGP 8.6.1)
Kotlin: 1.9.24 (compatible with AGP 8.6.1)
```

### Gradle Wrapper Configuration
- **Required**: Gradle wrapper must be committed to repository
- **Version**: Pinned to Gradle 8.9 in `gradle/wrapper/gradle-wrapper.properties`
- **Usage**: Always use `./gradlew` commands for consistent builds across environments

## Environment Setup

### Termux (Android) Setup

#### Package Installation
```bash
# Update package list
pkg update && pkg upgrade

# Install core development tools
pkg install git gh openjdk-17 gradle android-tools

# Install additional utilities
pkg install curl wget nano vim openssh

# Verify installations
java -version        # Should show OpenJDK 17
gradle --version     # Should show Gradle 8.9
git --version       # Should show latest git
```

#### Environment Variables
```bash
# Add to ~/.bashrc or ~/.profile
export JAVA_HOME=$PREFIX/opt/openjdk-17
export ANDROID_HOME=$HOME/android-sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools/bin
export GRADLE_OPTS="-Dorg.gradle.daemon=false -Xmx2g"
```

#### Android SDK Setup (Limited)
```bash
# Create SDK directory
mkdir -p $HOME/android-sdk

# Download platform-tools only (for adb, fastboot)
cd $HOME/android-sdk
wget https://dl.google.com/android/repository/platform-tools_r35.0.0-linux.zip
unzip platform-tools_r35.0.0-linux.zip
```

### macOS Setup

#### Prerequisites Installation
```bash
# Install Homebrew if not present
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install core tools
brew install git gh openjdk@17 gradle android-platform-tools

# Install Android Studio or Android SDK
brew install --cask android-studio
# OR standalone SDK
brew install --cask android-commandlinetools
```

#### Environment Variables
```bash
# Add to ~/.zshrc or ~/.bash_profile
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools/bin:$ANDROID_HOME/emulator
export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g"
```

#### Android SDK Components
```bash
# Install required SDK components
sdkmanager --install "platform-tools"
sdkmanager --install "platforms;android-35"
sdkmanager --install "build-tools;35.0.0"
sdkmanager --install "system-images;android-35;google_apis;arm64-v8a"
```

## CLI Reproducible Build Steps

### Standard Build Commands (Both Environments)
```bash
# Clean build
./gradlew clean

# Debug build
./gradlew assembleDebug

# Release build (signed)
./gradlew assembleRelease

# Run tests
./gradlew test

# Lint check
./gradlew lint

# Verify build tools
./gradlew --version
```

### Environment-Specific Considerations

#### Termux (Android) Limitations
- **No emulator support**: Cannot run Android emulators
- **Limited memory**: Use `-Xmx2g` for Gradle
- **No daemon**: Disable Gradle daemon with `-Dorg.gradle.daemon=false`
- **Storage access**: Use `/storage/emulated/0/` for shared storage

#### macOS Advantages
- **Full SDK access**: Complete Android SDK with emulators
- **Better performance**: Enable Gradle daemon, higher memory allocation
- **Emulation**: Can test on multiple virtual devices
- **Debugging**: Full Android Studio integration

## Workflow Integration Checklist

### SSH Keys and Authentication
- [ ] Generate SSH keys on both environments
- [ ] Add both public keys to GitHub account
- [ ] Configure `gh` CLI on both environments
- [ ] Test `git push` from both environments

### File Synchronization
- [ ] Use git for all code synchronization (no manual file copying)
- [ ] Ensure `.gitignore` includes platform-specific files
- [ ] Verify line ending consistency (`.gitattributes`)

### Storage Considerations (Android)
- [ ] Repository location: `/data/data/com.termux/files/home/`
- [ ] Shared storage access: `/storage/emulated/0/` if needed
- [ ] Backup strategy for Termux data

### Path Differences
- [ ] Use relative paths in build scripts
- [ ] Environment variables for tool locations
- [ ] Gradle wrapper eliminates Gradle version differences

## Branching and Commit Policy

### Branch Strategy
- **main**: Production-ready code, protected branch
- **develop**: Integration branch for features
- **feature/***: Feature development branches
- **hotfix/***: Critical bug fixes

### Commit Guidelines by Environment

#### Termux (Android) - Preferred for:
- Quick bug fixes and small changes
- Documentation updates
- Configuration tweaks
- Git operations (commit, push, pull)

#### macOS - Preferred for:
- Major feature development
- Build configuration changes
- Performance testing
- Release preparation

### Commit Message Format
```
type(scope): description

[optional body]

[optional footer]
```

Examples:
- `feat(ui): add freight tracking dashboard`
- `fix(build): update gradle wrapper to 8.9`
- `docs: update README with setup instructions`

## Verification and Parity Confirmation

### Build Parity Verification
1. **Clean builds on both environments**
   ```bash
   ./gradlew clean assembleDebug
   ```

2. **Compare APK checksums**
   ```bash
   # Generate checksum
   shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
   
   # Compare between environments (should be identical)
   ```

3. **Verify build reproducibility**
   ```bash
   # Build twice on same environment
   ./gradlew clean assembleDebug
   shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
   
   ./gradlew clean assembleDebug
   shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
   
   # Checksums should be identical
   ```

### Testing Checklist
- [ ] Unit tests pass on both environments
- [ ] Lint checks pass on both environments
- [ ] Debug APK builds successfully on both
- [ ] APK checksums match between environments
- [ ] Git operations work from both environments

## Quick Start CLI Snippets

### Termux (Android) - First 5 Commands
```bash
# 1. Verify Java installation
java -version

# 2. Clone repository
git clone https://github.com/your-username/frieght-agent.git
cd frieght-agent

# 3. Verify Gradle wrapper
./gradlew --version

# 4. Clean and build
./gradlew clean assembleDebug

# 5. Verify APK and checksum
ls -la app/build/outputs/apk/debug/
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

### macOS - First 5 Commands
```bash
# 1. Verify Java installation
java -version

# 2. Clone repository (if not already cloned)
git clone https://github.com/your-username/frieght-agent.git
cd frieght-agent

# 3. Verify Gradle wrapper
./gradlew --version

# 4. Clean and build
./gradlew clean assembleDebug

# 5. Verify APK and checksum
ls -la app/build/outputs/apk/debug/
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

### Expected Output Verification
Both environments should produce:
- Identical Gradle version output
- Successful build completion
- APK file at `app/build/outputs/apk/debug/app-debug.apk`
- **Identical SHA-256 checksums** (key parity indicator)

## Troubleshooting Common Issues

### Termux-Specific Issues
- **Out of memory**: Reduce Gradle heap size with `-Xmx1g`
- **Storage permission**: Grant storage permission to Termux
- **Network issues**: Check `pkg upgrade` and DNS resolution

### macOS-Specific Issues
- **ARM64 compatibility**: Ensure M4 native tools are used
- **Rosetta dependency**: Avoid x86_64 emulated tools
- **Xcode command line tools**: Install with `xcode-select --install`

### Cross-Platform Issues
- **Line endings**: Configure git with `core.autocrlf=input`
- **File permissions**: Use `chmod +x gradlew` after cloning
- **Timezone differences**: Use UTC for build timestamps

---

*Plan created: 2025-09-14*
*Target completion: Ready for immediate implementation*