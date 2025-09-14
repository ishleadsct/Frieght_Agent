# Frieght Agent

Android freight tracking and management application built with Kotlin and Jetpack Compose.

## Project Specifications

- **Package ID**: `com.freightagent.app`
- **Minimum SDK**: 26 (Android 8.0)
- **Target SDK**: 35 (Android 15)
- **Gradle**: 8.9
- **Android Gradle Plugin**: 8.6.1
- **Compose BOM**: 2025.09.00
- **JDK**: 17

## Dependencies

- **UI**: Jetpack Compose with Material3
- **Architecture**: Hilt for dependency injection
- **Database**: Room with KTX extensions
- **Networking**: Retrofit + OkHttp with logging interceptor
- **Background Work**: WorkManager
- **Testing**: JUnit, Espresso, Compose UI testing

## Build Instructions

### Build (Termux)

Requirements:
- OpenJDK 17 installed (`pkg install openjdk-17`)
- Git configured with SSH keys
- Memory settings: `export GRADLE_OPTS="-Dorg.gradle.daemon=false -Xmx2g"`

```bash
# Clone repository (if not already done)
git clone git@github.com:Ishabdullah/Frieght_Agent.git
cd Frieght_Agent

# Set Java environment
export JAVA_HOME=$PREFIX/opt/openjdk-17
export GRADLE_OPTS="-Dorg.gradle.daemon=false -Xmx2g"

# Verify Gradle wrapper
./gradlew --version

# Clean and build debug APK
./gradlew clean assembleDebug

# Verify APK creation
ls -la app/build/outputs/apk/debug/
file app/build/outputs/apk/debug/app-debug.apk

# Generate checksum for build verification
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

**Expected APK Path**: `app/build/outputs/apk/debug/app-debug.apk`

**Build Time**: Approximately 2-4 minutes on Samsung Galaxy S24 Ultra (first build may take longer due to dependency downloads)

### Build (macOS)

Requirements:
- OpenJDK 17 installed (`brew install openjdk@17`)
- Git configured with SSH keys
- Memory settings: `export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g"`

```bash
# Clone repository (if not already done)
git clone git@github.com:Ishabdullah/Frieght_Agent.git
cd Frieght_Agent

# Set Java environment
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g"

# Verify Gradle wrapper
./gradlew --version

# Clean and build debug APK
./gradlew clean assembleDebug

# Build release APK (signed with debug key)
./gradlew assembleRelease

# Run tests
./gradlew test

# Run lint checks
./gradlew lint

# Verify APK creation
ls -la app/build/outputs/apk/debug/
ls -la app/build/outputs/apk/release/

# Generate checksum for build verification
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

**Expected APK Paths**:
- Debug: `app/build/outputs/apk/debug/app-debug.apk`
- Release: `app/build/outputs/apk/release/app-release-unsigned.apk`

**Build Time**: Approximately 1-2 minutes on MacBook Air M4 (first build may take longer due to dependency downloads)

## Development Workflow

### Common Gradle Tasks

```bash
# Build variants
./gradlew assembleDebug          # Build debug APK
./gradlew assembleRelease        # Build release APK
./gradlew bundle                 # Build App Bundle (AAB)

# Testing
./gradlew test                   # Run unit tests
./gradlew connectedAndroidTest   # Run instrumented tests
./gradlew testDebugUnitTest      # Run debug unit tests

# Code quality
./gradlew lint                   # Run lint checks
./gradlew lintDebug             # Run lint for debug variant

# Cleanup
./gradlew clean                 # Clean build artifacts
./gradlew cleanBuildCache       # Clean Gradle build cache

# Dependencies
./gradlew dependencies          # Show dependency tree
./gradlew dependencyInsight --dependency retrofit2
```

### Environment-Specific Notes

#### Termux Limitations
- **Memory**: Limited to 2GB heap size, use `-Xmx2g`
- **Daemon**: Gradle daemon disabled to conserve memory
- **Build time**: Longer builds due to resource constraints
- **Testing**: Cannot run Android emulator or connected tests

#### macOS Advantages
- **Memory**: Can use 4GB+ heap size for faster builds
- **Daemon**: Gradle daemon enabled for build caching
- **Emulation**: Can run Android emulator for testing
- **Parallel builds**: Better multi-core utilization

## Build Verification

To ensure build parity between environments:

```bash
# Build on both environments
./gradlew clean assembleDebug

# Compare APK checksums (should be identical)
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

**Expected checksum match**: SHA-256 hashes should be identical between Termux and macOS builds, confirming reproducible builds.

## Project Structure

```
app/
├── src/main/
│   ├── java/com/freightagent/app/
│   │   ├── FreightAgentApplication.kt    # Hilt application class
│   │   ├── MainActivity.kt               # Main Compose activity
│   │   └── ui/theme/                     # Compose theming
│   ├── AndroidManifest.xml               # App manifest
│   └── res/                              # Resources
├── build.gradle.kts                      # App module build config
└── proguard-rules.pro                    # ProGuard rules
```

## Troubleshooting

### Common Build Issues

1. **Out of memory (Termux)**
   ```bash
   export GRADLE_OPTS="-Dorg.gradle.daemon=false -Xmx1g"
   ```

2. **JDK version mismatch**
   ```bash
   java -version  # Should show OpenJDK 17
   ```

3. **Gradle wrapper not executable**
   ```bash
   chmod +x gradlew
   ```

4. **Dependency resolution failures**
   ```bash
   ./gradlew --refresh-dependencies clean assembleDebug
   ```

### Build Verification Commands

```bash
# Verify project structure
find . -name "*.kt" -o -name "*.kts" | head -10

# Check Gradle configuration
./gradlew properties | grep -E "(version|jdk)"

# Validate APK
aapt dump badging app/build/outputs/apk/debug/app-debug.apk | head -5
```

---

For development setup instructions, see [Termux-Setup-Commands.md](Termux-Setup-Commands.md) and [Dual-Environment-Development-Plan.md](Dual-Environment-Development-Plan.md).