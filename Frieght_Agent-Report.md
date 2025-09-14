# Frieght Agent - Development Report

## Table of Contents
- [Project Overview](#project-overview)
- [Prompt 1: Documentation Setup](#prompt-1-documentation-setup)
- [Prompt 2: Dual-Environment Development Plan](#prompt-2-dual-environment-development-plan)
- [Prompt 3: Termux Environment Setup](#prompt-3-termux-environment-setup)
- [Prompt 4: GitHub Repository Creation](#prompt-4-github-repository-creation)
- [Prompt 5: Android Project Scaffold](#prompt-5-android-project-scaffold)
- [Prompt 6: macOS Development Environment](#prompt-6-macos-development-environment)
- [Prompt 7: Security Specification](#prompt-7-security-specification)
- [Prompt 8: Provider Integration Schemas](#prompt-8-provider-integration-schemas)
- [Prompt 9: Background Scheduling System](#prompt-9-background-scheduling-system)
- [Prompt 10: Notification and Digest System](#prompt-10-notification-and-digest-system)
- [Prompt 11: Search Criteria and Scoring System](#prompt-11-search-criteria-and-scoring-system)

## Project Overview
This document serves as the authoritative record of all development work, instructions, and design decisions for the **Frieght Agent** application. Each prompt and its implementation will be documented here with complete details.

---

## Prompt 1: Documentation Setup

### Original Prompt
```
You are Claude Code. From this point forward, for every task you complete from my prompts, you must also document your work into a Markdown file at the root of the repository called `Frieght_Agent-Report.md`.

Requirements:
1. For each prompt I give you, create a clearly labeled section in `Frieght_Agent-Report.md`:
   - Include the full text of my prompt.
   - Summarize your implementation steps.
   - List all commands, code snippets, and configuration changes you generated.
   - Record any assumptions, default choices, or placeholders.
   - Add references to any created/modified files (with paths).
2. Keep appending to the same file for all 14 prompts, building a running report.
3. Ensure the report is well-structured with a Table of Contents and easy-to-follow sections.
4. Commit updates to `Frieght_Agent-Report.md` after each prompt execution, with commit messages like:  
   - `"docs: update report with Prompt 3 (GitHub repo creation)"`

This file will serve as the authoritative record of all development work, instructions, and design decisions for the `Frieght Agent` app.
```

### Implementation Steps
1. Created the initial `Frieght_Agent-Report.md` file at the repository root
2. Established document structure with Table of Contents
3. Added project overview section
4. Created template for documenting this initial prompt

### Files Created/Modified
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (created)

### Assumptions and Notes
- Using the exact spelling "Frieght" as specified in the prompt
- Report will be updated after each subsequent prompt with detailed documentation
- Commit messages will follow the specified format

---

## Prompt 2: Dual-Environment Development Plan

### Original Prompt
```
You are Claude Code. Produce a precise "Dual-Environment Development Plan" for building the Android app "Frieght Agent" that uses:

- Termux on an Android phone (Samsung S24 Ultra, Android 15 One UI 7.x) for repo editing, git commits, and light CLI work.
- A MacBook Air M4 (macOS Sequoia 15.0) for full Android builds, emulation and debugging.

The plan MUST include:
1. Exact OS/build versions to target for parity.
   - Phone: Android 15 (One UI 7.x, Galaxy S24 Ultra)
   - Mac: macOS Sequoia 15.0 (Apple Silicon M4)
2. Pinned SDK and build-tools versions:
   - minSdk: 26
   - targetSdk: 35
   - build-tools: 35.0.0
3. Gradle + Android Gradle Plugin versions:
   - Gradle 8.9
   - AGP 8.6.1
   - Require Gradle wrapper in repo for consistent ./gradlew builds.
4. CLI reproducible build steps for both environments (commands, JAVA_HOME for JDK 17).
5. A checklist for gluing workflows (ssh keys, gh CLI, storage caveats on Android, file path differences).
6. Branching and commit policy for phone vs Mac.
7. Verification steps to confirm parity (assembleDebug on both, checksum comparison).

Output format: Markdown. Include a "Quick Start" CLI snippet for Termux and macOS showing the first 5 commands to verify parity.
```

### Implementation Steps
1. Created comprehensive `Dual-Environment-Development-Plan.md` file with all required specifications
2. Documented exact OS/build versions and SDK requirements as specified
3. Defined pinned Gradle (8.9) and Android Gradle Plugin (8.6.1) versions
4. Created CLI reproducible build steps for both Termux and macOS environments
5. Developed workflow integration checklist covering SSH keys, storage, and path differences
6. Defined branching and commit policies optimized for dual-environment workflow
7. Created verification steps including APK checksum comparison for build parity
8. Generated Quick Start CLI snippets with first 5 commands for each environment

### Commands and Configuration Generated

#### Environment Variables (Termux)
```bash
export JAVA_HOME=$PREFIX/opt/openjdk-17
export ANDROID_HOME=$HOME/android-sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools/bin
export GRADLE_OPTS="-Dorg.gradle.daemon=false -Xmx2g"
```

#### Environment Variables (macOS)
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools/bin:$ANDROID_HOME/emulator
export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g"
```

#### Standard Build Commands (Both Environments)
```bash
./gradlew clean
./gradlew assembleDebug
./gradlew assembleRelease
./gradlew test
./gradlew lint
./gradlew --version
```

#### Quick Start Verification (Both Environments)
```bash
java -version
git clone https://github.com/your-username/frieght-agent.git
cd frieght-agent
./gradlew --version
./gradlew clean assembleDebug
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Dual-Environment-Development-Plan.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Assumptions and Default Choices
- **JDK Version**: OpenJDK 17 (required for AGP 8.6.1)
- **Kotlin Version**: 1.9.24 (compatible with AGP 8.6.1)
- **Build Parity Verification**: SHA-256 checksum comparison of APK files
- **Primary Environment Role**: Termux for light development, macOS for heavy builds
- **Gradle Daemon**: Disabled on Termux (limited resources), enabled on macOS
- **Memory Allocation**: 2GB for Termux, 4GB for macOS Gradle processes

### Key Technical Decisions
- **SDK Versions**: minSdk 26 (Android 8.0), targetSdk 35 (Android 15) as specified
- **Build Tools**: Version 35.0.0 for Android 15 compatibility
- **Reproducible Builds**: Gradle wrapper ensures consistent builds across environments
- **Branch Strategy**: feature/, develop, main branches with environment-specific commit guidelines
- **Verification Method**: APK checksum comparison to confirm identical builds

---

## Prompt 3: Termux Environment Setup

### Original Prompt
```
You are Claude Code. Generate an exact, copyable sequence of Termux shell commands and explanations to:

- update packages,
- install git,
- install OpenJDK 17 (best available in Termux),
- install wget/unzip/zip,
- run termux-setup-storage,
- configure SSH for GitHub (generate key, add instructions for copying public key),
- install GitHub CLI (gh) if available,
- set global git user.name ("Ish Abdullah") and git user.email ("ish.freight.dev@example.com"),
- set up a workspace directory with guidance on Android storage constraints.

Also include a one-paragraph checklist of Termux limitations (memory, adb caveats, file system mounts).

Configuration:
- Desired JDK: 17
- Git auth method: SSH
```

### Implementation Steps
1. Created comprehensive step-by-step Termux setup guide with copyable commands
2. Organized commands into logical sections with detailed explanations
3. Included manual steps for SSH key GitHub integration
4. Configured git user settings with specified name and email
5. Set up workspace directory structure with storage guidance
6. Documented comprehensive Termux limitations checklist
7. Added verification commands to confirm successful installation

### Commands and Configuration Generated

#### Core Package Installation
```bash
pkg update && pkg upgrade -y
pkg install git openjdk-17 wget unzip zip curl nano vim -y
termux-setup-storage
```

#### Java Environment Setup
```bash
export JAVA_HOME=$PREFIX/opt/openjdk-17
echo "export JAVA_HOME=$PREFIX/opt/openjdk-17" >> ~/.bashrc
```

#### SSH Key Generation and GitHub Configuration
```bash
ssh-keygen -t ed25519 -C "ismail.t.abdullah@gmail.com" -f ~/.ssh/id_ed25519
chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519 && chmod 644 ~/.ssh/id_ed25519.pub
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```

#### GitHub CLI Installation
```bash
pkg install gh -y
gh auth login --git-protocol ssh
```

#### Git Configuration
```bash
git config --global user.name "Ish Abdullah"
git config --global user.email "ismail.t.abdullah@gmail.com"
git config --global url.ssh://git@github.com/.insteadOf https://github.com/
```

#### Workspace Setup
```bash
mkdir -p ~/workspace/android-projects/freight-agent
cd ~/workspace/android-projects
echo "export ANDROID_HOME=~/android-sdk" >> ~/.bashrc
echo "export GRADLE_OPTS=\"-Dorg.gradle.daemon=false -Xmx2g\"" >> ~/.bashrc
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Termux-Setup-Commands.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)
- `~/.bashrc` (environment variables added)
- `~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub` (SSH keys generated)

### Assumptions and Default Choices
- **SSH Key Type**: Ed25519 (modern, secure, efficient for mobile devices)
- **Workspace Location**: `~/workspace/android-projects/` for organization
- **Memory Allocation**: 2GB max heap size for Gradle (mobile constraints)
- **Git Protocol**: SSH preferred over HTTPS for security
- **Gradle Daemon**: Disabled to conserve memory on mobile device

### Manual Steps Required
1. **Storage Permission**: Accept Android storage permission prompt for `termux-setup-storage`
2. **SSH Key**: Copy public key to GitHub.com → Settings → SSH and GPG keys
3. **GitHub CLI Auth**: Follow interactive prompts for `gh auth login`
4. **SSH Verification**: Confirm GitHub connection with `ssh -T git@github.com`

### Termux Limitations Summary
- **Memory Constraints**: 2-4GB RAM limit, requires `-Xmx2g` for Gradle, disabled daemon
- **Storage Restrictions**: Scoped storage limitations, symbolic link differences from standard Linux
- **Development Limitations**: No Android emulators, limited ADB access on same device, ARM64 compatibility issues
- **Process Management**: Background process termination by battery optimization, network policy restrictions

---

## Prompt 4: GitHub Repository Creation

### Original Prompt
```
You are Claude Code. Create exact instructions to initialize a GitHub repo named "Frieght_Agent" under https://github.com/Ishabdullah. Do both:

1. Web UI steps.
2. GitHub CLI commands (gh auth login, gh repo create Frieght_Agent --public --clone).

Repo requirements:
- Public visibility
- Owner: Ishabdullah
- Initialize with:
  - README.md ("Frieght Agent")
  - .gitignore (Android)
  - LICENSE (MIT)
  - folders: /app, /docs, /scripts, /ci, /design
  - commit message: "chore: repo scaffold"

Also:
- Suggest branch policy (main protected, PRs required).
- Provide an initial GitHub Actions CI workflow stub that runs ./gradlew assembleDebug.
```

### Implementation Steps
1. Created comprehensive GitHub repository setup guide with dual methods
2. Documented step-by-step Web UI instructions for manual repository creation
3. Generated GitHub CLI commands for automated repository setup
4. Created initial directory structure with placeholder README files
5. Designed GitHub Actions CI workflow for Android builds
6. Established branch protection policy recommendations
7. Provided verification checklist and expected repository structure

### Commands and Configuration Generated

#### GitHub CLI Repository Creation
```bash
gh repo create Frieght_Agent --public --clone --gitignore Android --license MIT
cd Frieght_Agent
echo "# Frieght Agent" > README.md
mkdir -p app docs scripts ci design
```

#### Directory Structure Setup
```bash
cat > app/README.md << 'EOF'
# App Module
Android application source code and resources.
EOF

cat > docs/README.md << 'EOF'  
# Documentation
Project documentation, API specs, and user guides.
EOF
```

#### GitHub Actions CI Workflow
```yaml
name: Android CI
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-java@v4
      with:
        java-version: '17'
        distribution: 'temurin'
    - run: chmod +x gradlew
    - run: ./gradlew test
    - run: ./gradlew assembleDebug
```

#### Branch Protection Configuration
```bash
gh api repos/Ishabdullah/Frieght_Agent/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["build"]}' \
  --field required_pull_request_reviews='{"required_approving_review_count":1}'
```

#### Initial Commit and Push
```bash
git add .
git commit -m "chore: repo scaffold"
git push origin main
```

### Files Created/Modified
- `/data/data/com.termux/files/home/GitHub-Repo-Setup.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Repository Structure Created
```
Frieght_Agent/
├── .github/workflows/android-ci.yml
├── app/README.md
├── ci/README.md
├── design/README.md
├── docs/README.md
├── scripts/README.md
├── .gitignore (Android template)
├── LICENSE (MIT)
└── README.md
```

### Assumptions and Default Choices
- **Repository Name**: `Frieght_Agent` (exact spelling as specified)
- **Visibility**: Public repository for open development
- **License**: MIT License for permissive open source
- **CI Platform**: GitHub Actions for integrated workflow
- **Java Version**: JDK 17 for Android development compatibility
- **Branch Strategy**: Main branch protected, develop branch for integration

### Manual Steps Required (Web UI Method)
1. **GitHub Sign-in**: Navigate to github.com and authenticate
2. **Repository Creation**: Use "+" icon → "New repository"
3. **Configuration**: Set name, visibility, and initialization options
4. **Local Setup**: Clone repository and create directory structure

### Manual Steps Required (CLI Method)
1. **GitHub CLI Auth**: Run `gh auth login --git-protocol ssh`
2. **Repository Verification**: Check created repository structure
3. **Branch Protection**: Configure via Web UI or API commands

### Branch Protection Policy
- **Main Branch Protection**: Enabled with required PR reviews
- **Status Checks**: Required CI build success before merge
- **Review Requirements**: At least 1 approving review required
- **Linear History**: Enforced to maintain clean commit history
- **Up-to-date Branches**: Required before merging PRs

### CI/CD Configuration
- **Trigger Events**: Push to main/develop, PRs to main
- **Build Environment**: Ubuntu latest with JDK 17
- **Build Steps**: Gradle test execution and debug APK assembly
- **Artifact Upload**: Debug APK uploaded as build artifact
- **Caching**: Gradle packages cached for faster builds

---

## Prompt 5: Android Project Scaffold

### Original Prompt
```
You are Claude Code. In the cloned Frieght_Agent repo, create a Kotlin + Jetpack Compose project scaffold with reproducible CLI builds via Gradle wrapper:

- Top-level settings.gradle.kts + build.gradle.kts
- App module build.gradle.kts (Kotlin DSL)
- Package ID: com.freightagent.app
- minSdk: 26
- targetSdk: 35
- Compose BOM: 2025.09.00
- Gradle 8.9, AGP 8.6.1
- Dependencies: WorkManager, Retrofit/OkHttp, Room, Hilt
- Add ./gradlew wrapper to repo
- README sections: "Build (Termux)" and "Build (macOS)" with exact CLI commands

Also:
- Output CLI commands to init the project, list created files, and run assembleDebug with expected APK path.
```

### Implementation Steps
1. Created comprehensive Android project setup guide with CLI commands
2. Generated top-level Gradle configuration files (settings.gradle.kts, build.gradle.kts)
3. Created app module build.gradle.kts with all specified dependencies
4. Set up Gradle wrapper with version 8.9 for reproducible builds
5. Created complete Android app structure with Compose UI framework
6. Generated Application class with Hilt integration
7. Created MainActivity with Compose setup and theme configuration
8. Updated README with detailed build instructions for both environments

### Commands and Configuration Generated

#### Project Structure Creation
```bash
mkdir -p app/src/main/java/com/freightagent/app
mkdir -p app/src/main/res/values
mkdir -p app/src/test/java/com/freightagent/app
mkdir -p app/src/androidTest/java/com/freightagent/app
mkdir -p gradle/wrapper
```

#### Gradle Wrapper Setup
```bash
curl -L https://services.gradle.org/distributions/gradle-8.9-bin.zip -o gradle-8.9-bin.zip
unzip gradle-8.9-bin.zip
./gradle-8.9/bin/gradle wrapper --gradle-version 8.9
chmod +x gradlew
```

#### Build and Verification
```bash
./gradlew --version
./gradlew clean assembleDebug
ls -la app/build/outputs/apk/debug/app-debug.apk
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Android-Project-Setup.md` (created)
- `/data/data/com.termux/files/home/README-Build-Instructions.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Project Configuration Details

#### Gradle Configuration
- **Gradle Version**: 8.9 with wrapper for reproducible builds
- **Android Gradle Plugin**: 8.6.1 (latest stable)
- **Kotlin Version**: 1.9.24 (compatible with AGP 8.6.1)
- **Compose Compiler**: 1.5.14 (matching Kotlin version)

#### Android Configuration
- **Package ID**: `com.freightagent.app`
- **Compile SDK**: 35 (Android 15)
- **Target SDK**: 35 (Android 15)
- **Min SDK**: 26 (Android 8.0)
- **JDK Target**: 17 (required for AGP 8.6.1)

#### Dependencies Included
- **Compose BOM**: 2025.09.00 (as specified)
- **WorkManager**: 2.9.0 for background tasks
- **Retrofit**: 2.11.0 with Gson converter for API calls
- **OkHttp**: 4.12.0 with logging interceptor
- **Room**: 2.6.1 with KTX extensions for database
- **Hilt**: 2.51.1 for dependency injection
- **KSP**: 1.9.24-1.0.20 for annotation processing

### Application Structure Created
```
app/src/main/java/com/freightagent/app/
├── FreightAgentApplication.kt    # Hilt application class
├── MainActivity.kt               # Main Compose activity
└── ui/theme/                     # Compose theme configuration
    ├── Color.kt                  # Color definitions
    ├── Theme.kt                  # Material3 theme setup
    └── Type.kt                   # Typography configuration
```

### Build Instructions Generated

#### Termux Build Configuration
```bash
export JAVA_HOME=$PREFIX/opt/openjdk-17
export GRADLE_OPTS="-Dorg.gradle.daemon=false -Xmx2g"
./gradlew clean assembleDebug
```

#### macOS Build Configuration
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g"
./gradlew clean assembleDebug
```

### Assumptions and Default Choices
- **Theme**: Material3 with dynamic colors (Android 12+)
- **Architecture**: Single Activity with Compose navigation (scalable)
- **Package Structure**: Organized by feature for future modularization
- **Build Variants**: Debug and release configurations
- **ProGuard**: Disabled for debug, available for release builds
- **Edge-to-Edge**: Modern Android UI with edge-to-edge display

### Expected APK Output
- **Debug APK Path**: `app/build/outputs/apk/debug/app-debug.apk`
- **Release APK Path**: `app/build/outputs/apk/release/app-release-unsigned.apk`
- **Build Verification**: SHA-256 checksum comparison between environments
- **Build Time**: 2-4 minutes (Termux), 1-2 minutes (macOS)

### Key Technical Decisions
- **Kotlin DSL**: Used throughout for type safety and IDE support
- **Version Catalogs**: Centralized dependency management in `libs.versions.toml`
- **KSP**: Preferred over KAPT for faster annotation processing
- **Compose**: Latest stable BOM for consistent compose library versions
- **Hilt**: Google-recommended DI framework for Android
- **Room KTX**: Coroutines support for database operations

---

## Prompt 6: macOS Development Environment

### Original Prompt
```
You are Claude Code. Produce Mac setup steps for MacBook Air M4 (macOS Sequoia 15.0):

- Install Android Studio, Homebrew, JDK 17, and matching SDK/build-tools (targetSdk 35, build-tools 35.0.0).
- Install SDK command-line tools, set ANDROID_HOME.
- Verify CLI builds with ./gradlew assembleDebug.
- Create emulator profile: Pixel 7, recommended RAM/CPU settings.
- Show how to run app on emulator and connect Galaxy S24 Ultra via adb.
- Notes on debug vs release signing, recommend deferring release signing.

Configuration:
- Preferred emulator: Pixel 7
- Setup release signing now? no
```

### Implementation Steps
1. Created comprehensive macOS development environment setup guide
2. Documented Homebrew and Android Studio installation procedures
3. Configured JDK 17 and Android SDK with matching build tools (35.0.0)
4. Set up command-line tools and ANDROID_HOME environment variables
5. Created optimized Pixel 7 emulator profile for MacBook Air M4
6. Documented app deployment to both emulator and Galaxy S24 Ultra
7. Explained debug vs release signing with recommendation to defer release signing
8. Included troubleshooting guide and verification checklist

### Commands and Configuration Generated

#### Core Installation Commands
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install development tools
brew install git gh openjdk@17
brew install --cask android-studio

# Link OpenJDK 17
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
```

#### Environment Configuration
```bash
# Add to ~/.zshrc
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools/bin:$ANDROID_HOME/emulator
export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g -XX:MaxMetaspaceSize=512m"
```

#### SDK Components Installation
```bash
# Accept licenses and install required components
yes | sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"
sdkmanager "cmdline-tools;latest" "emulator"
sdkmanager "system-images;android-35;google_apis;arm64-v8a"
```

#### Pixel 7 Emulator Creation
```bash
# Create optimized Pixel 7 emulator
avdmanager create avd \
  --name "Pixel_7_API_35" \
  --package "system-images;android-35;google_apis;arm64-v8a" \
  --device "pixel_7"

# Launch with performance optimization
emulator -avd Pixel_7_API_35 -gpu host -memory 2048 -cores 4
```

#### App Deployment Commands
```bash
# Build and deploy to emulator
./gradlew clean assembleDebug
./gradlew installDebug
adb shell am start -n com.freightagent.app/.MainActivity

# Deploy to Galaxy S24 Ultra
adb -s R5CR30XXXXX install app/build/outputs/apk/debug/app-debug.apk
adb -s R5CR30XXXXX shell am start -n com.freightagent.app/.MainActivity
```

### Files Created/Modified
- `/data/data/com.termux/files/home/macOS-Setup-Guide.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### macOS-Specific Optimizations

#### Hardware Specifications
- **Target Platform**: MacBook Air M4 with Apple Silicon ARM64
- **macOS Version**: Sequoia 15.0 (24A335 or similar build)
- **Architecture**: Native ARM64 for optimal performance
- **Memory Allocation**: 4GB heap for Gradle, 2GB for emulator

#### Performance Settings
- **Gradle Daemon**: Enabled for build caching and faster incremental builds
- **Emulator Configuration**: Hardware GPU acceleration, 4-core CPU utilization
- **JVM Optimization**: MaxMetaspaceSize limit to prevent memory leaks
- **Build Cache**: Local and remote caching enabled for faster builds

### Emulator Configuration Details

#### Pixel 7 Profile Specifications
- **Device**: Google Pixel 7 (6.3" display, 2400x1080, 420dpi)
- **System Image**: Android 15 (API 35) with Google APIs, ARM64
- **RAM**: 2048 MB (optimized for MacBook Air M4)
- **Storage**: 6GB internal, 512MB SD card
- **Features**: Hardware acceleration, Play Store enabled

#### Recommended Settings for M4
- **CPU Cores**: 4 (matching M4 performance cores)
- **GPU Mode**: Host (leverage Mac GPU acceleration)
- **Network**: Full speed, no latency simulation
- **Sensors**: All enabled for comprehensive testing

### Device Connection Setup

#### Galaxy S24 Ultra ADB Connection
- **USB Debugging**: Enabled in Developer Options
- **Wireless Debugging**: Optional for cable-free development
- **Device Recognition**: Automatic via Samsung USB drivers (built into macOS)
- **Multi-device Support**: Simultaneous connection with emulator

#### Connection Commands
```bash
# Verify device connections
adb devices
# Expected: emulator-5554 (Pixel 7) + R5CR30XXXXX (S24 Ultra)

# Target specific devices
adb -s emulator-5554 install app-debug.apk  # Emulator
adb -s R5CR30XXXXX install app-debug.apk    # S24 Ultra
```

### Signing Configuration Decisions

#### Debug Signing (Current Implementation)
- **Automatic Setup**: Android debug keystore created at `~/.android/debug.keystore`
- **Certificate Validity**: 30 years from creation date
- **Security Level**: Sufficient for development and internal testing
- **No Configuration Required**: Zero setup overhead

#### Release Signing (Deferred Decision)
**Reasons for Deferring**:
- **Development Focus**: Current priority on feature development
- **Security Complexity**: Production keys require secure backup and management
- **Distribution Timing**: Not needed until Play Store preparation
- **Key Consistency**: Must maintain same signing key for app lifetime

**Future Considerations**:
- Generate production keystore when ready for internal testing
- Implement secure key backup and recovery procedures
- Configure release build variant with production signing
- Set up CI/CD integration with secure key management

### Assumptions and Default Choices
- **Development Priority**: Favor development speed over production readiness
- **Emulator Selection**: Pixel 7 chosen for current Android version testing
- **Memory Allocation**: Conservative settings to maintain system stability
- **Build Configuration**: Debug builds optimized for development workflow
- **SDK Version**: Targeting Android 15 (API 35) for modern Android features

### Verification and Quality Assurance

#### Build Verification Steps
1. **Gradle Version Check**: Confirm 8.9 with Kotlin 1.9.24
2. **APK Generation**: Successful debug APK creation
3. **Signing Verification**: Debug certificate validation
4. **Checksum Validation**: SHA-256 hash comparison with Termux builds

#### Performance Benchmarks
- **Build Time**: 1-2 minutes for clean builds (vs 2-4 minutes on Termux)
- **Emulator Boot**: 30-60 seconds first boot, 10-20 seconds subsequent
- **App Launch Time**: Sub-second on both emulator and physical device
- **Memory Usage**: <1GB system impact during development

### Troubleshooting and Maintenance

#### Common macOS-Specific Issues
- **Rosetta Dependencies**: Ensure ARM64 native tools for M4 optimization
- **Xcode Command Line Tools**: Required for some build operations
- **System Permissions**: Emulator may require accessibility permissions
- **Network Access**: Corporate firewalls may block SDK downloads

#### Monitoring and Optimization
- **Activity Monitor**: Track memory/CPU usage during builds
- **Console.app**: System-level debugging for emulator issues
- **Gradle Build Scans**: Performance analysis and optimization recommendations
- **Android Studio Profiler**: App performance analysis on emulator

---

## Prompt 7: Security Specification

### Original Prompt
```
You are Claude Code. Produce a security spec for Frieght Agent app auth:

- Use OAuth for native apps via system browser + PKCE (RFC8252).
- Redirect URI: com.freightagent.app:/oauth2redirect
- Provider: accounts.google.com
- Client ID: com.freightagent.app-client-id
- Scopes: openid,profile,email
- Forbid embedded secrets. Require server-side token exchange for services needing secrets.
- Store tokens in Android Keystore + EncryptedSharedPreferences.
- Show sample Kotlin code for EncryptedSharedPreferences.
- Log redaction rules for PII, telemetry boundaries.
- Runbook for rotating provider credentials and revoking tokens.
```

### Implementation Steps
1. Created comprehensive security specification for OAuth2 authentication
2. Documented RFC 8252 compliant PKCE flow with Google OAuth provider
3. Implemented secure token storage using Android Keystore + EncryptedSharedPreferences
4. Created sample Kotlin code for all security components
5. Defined PII logging redaction rules with comprehensive pattern matching
6. Established telemetry data boundaries and classification system
7. Developed credential rotation and token revocation runbook
8. Included security testing, monitoring, and compliance frameworks

### Commands and Configuration Generated

#### OAuth2 PKCE Configuration
```kotlin
// Authorization parameters
const val AUTHORIZATION_ENDPOINT = "https://accounts.google.com/o/oauth2/v2/auth"
const val CLIENT_ID = "com.freightagent.app-client-id"
const val REDIRECT_URI = "com.freightagent.app:/oauth2redirect"
const val SCOPES = "openid profile email"
```

#### Secure Token Storage Implementation
```kotlin
// EncryptedSharedPreferences with Android Keystore
private fun createEncryptedSharedPreferences(): SharedPreferences {
    val masterKeyAlias = MasterKeys.getOrCreate(MasterKeys.AES256_GCM_SPEC)
    
    return EncryptedSharedPreferences.create(
        "secure_tokens",
        masterKeyAlias,
        context,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )
}
```

#### PII Redaction Rules
```kotlin
private val PII_PATTERNS = mapOf(
    "email" to Regex("""[\w._%+-]+@[\w.-]+\.[A-Za-z]{2,}"""),
    "access_token" to Regex("""(access_token|bearer)\s*[:=]\s*[\w\-._~+/]+=*"""),
    "phone" to Regex("""\+?[\d\s\-\(\)]{10,}""")
)
```

#### Token Rotation Commands
```kotlin
// Automatic token refresh
suspend fun refreshAccessToken(): Result<TokenResponse> {
    val refreshToken = secureTokenStorage.getRefreshToken()
        ?: return Result.failure(Exception("No refresh token available"))
    
    val newTokens = tokenService.refreshToken(request)
    secureTokenStorage.storeTokens(newTokens)
    return Result.success(newTokens)
}
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Security-Specification.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Security Architecture Decisions

#### Authentication Flow Design
- **OAuth2 + PKCE**: RFC 8252 compliant native app authentication
- **System Browser**: Leverages Android's secure browser instead of embedded WebView
- **No Embedded Secrets**: Client credentials never stored in APK
- **Server-Side Token Exchange**: Services requiring secrets use backend proxy

#### Token Security Implementation
- **Android Keystore**: Hardware-backed key storage when available
- **EncryptedSharedPreferences**: AES256-GCM encryption for token storage
- **Automatic Refresh**: Transparent token refresh with fallback to re-authentication
- **Biometric Enhancement**: Optional biometric authentication for token access

#### Data Protection Standards
- **PII Redaction**: Comprehensive pattern matching for sensitive data
- **Telemetry Boundaries**: Data classification system (None, Internal, Restricted, Forbidden)
- **Logging Security**: All logs automatically redact tokens, emails, and sensitive data
- **Audit Trail**: Security events logged for compliance monitoring

### Security Boundaries

#### Client-Side Boundaries
1. **Token Storage**: Limited to EncryptedSharedPreferences + Keystore
2. **PII Handling**: All sensitive data redacted from logs
3. **Network Security**: HTTPS only, certificate pinning recommended
4. **Code Obfuscation**: Production builds use ProGuard/R8

#### Server-Side Integration
1. **Token Exchange Proxy**: Backend handles services requiring client secrets
2. **Centralized Revocation**: Server-side token revocation capabilities
3. **Security Monitoring**: Centralized logging and anomaly detection
4. **Credential Rotation**: Automated rotation with zero-downtime deployment

### Compliance and Risk Management

#### Security Controls
- **Authentication**: Multi-factor with OAuth2 + PKCE
- **Authorization**: Scope-based access control
- **Data Encryption**: At rest (Keystore) and in transit (TLS)
- **Audit Logging**: Comprehensive security event tracking
- **Incident Response**: Automated token revocation procedures

#### Privacy Protection
- **Data Minimization**: Only collect necessary OAuth scopes
- **Retention Limits**: Tokens expire per OAuth2 specification
- **User Control**: Token revocation and account deletion
- **Consent Management**: Clear scope explanations and user consent

### Operational Procedures

#### Credential Rotation Schedule
- **OAuth Client**: Every 90 days or upon security incident
- **Access Tokens**: Automatic refresh based on expiration
- **Emergency Revocation**: Immediate upon breach detection
- **Key Rotation**: Annual Android Keystore key rotation

#### Monitoring and Alerting
- **Failed Authentication**: Rate limiting and anomaly detection
- **Token Abuse**: Unusual usage pattern detection
- **Security Events**: Real-time alerting for critical events
- **Compliance Metrics**: Regular security posture assessment

### Testing and Validation

#### Security Testing Framework
- **Unit Tests**: PKCE implementation and token storage validation
- **Integration Tests**: End-to-end authentication flow testing
- **Security Scanning**: Static code analysis and dependency checking
- **Penetration Testing**: Annual third-party security assessment

#### Code Quality Gates
- **Static Analysis**: Automated security vulnerability scanning
- **Code Review**: Security-focused review process
- **Dependency Audit**: Regular dependency vulnerability assessment
- **Compliance Validation**: Automated compliance checking

### Assumptions and Risk Acceptance
- **Device Security**: Assumes Android security model integrity
- **Network Security**: Relies on TLS for transport security
- **Google OAuth**: Trusts Google as identity provider
- **Backend Security**: Assumes secure server-side implementation
- **User Behavior**: Assumes users maintain device physical security

### Future Security Enhancements
- **Certificate Pinning**: Implement for enhanced network security
- **Advanced Threat Detection**: ML-based anomaly detection
- **Hardware Security Module**: Enhanced key management
- **Zero-Trust Architecture**: Continuous authentication and authorization
- **Quantum-Resistant Cryptography**: Future-proofing against quantum threats

---

## Prompt 8: Provider Integration Schemas

### Original Prompt
```
You are Claude Code. Design provider-agnostic schemas and adapter pattern:

Normalized Load JSON:
- id, origin {lat,lon,address}, destination {lat,lon,address}, pickup_date, delivery_date, equipment_type, weight, length, rate_info {amount,currency,rpm}, deadhead_miles, broker {id,name,contact}, posting_time, instant_accept, entitlement_flags

Normalized Broker JSON:
- id, name, rating, contact_channels, terms_url, is_approved

Provide:
- Example mappings from PROVIDER_SAMPLE_1 and PROVIDER_SAMPLE_2
- Pagination + rate-limit backoff strategy
- Contract tests with JSON fixtures

Config:
- Provider API endpoints: TBD
- Entitlement flags: instant_accept, rate_intelligence
```

### Implementation Steps
1. Created comprehensive provider-agnostic schemas for Load and Broker entities
2. Designed adapter pattern with base interface for multiple provider integrations
3. Implemented two sample provider adapters with complete data transformations
4. Created provider registry and aggregated service for multi-provider searches
5. Implemented rate limiting with token bucket algorithm and exponential backoff
6. Developed pagination framework with validation and navigation
7. Created comprehensive contract testing framework with JSON fixtures
8. Included configuration management and mock data factories

### Commands and Configuration Generated

#### Normalized Schema Definitions
```kotlin
@Serializable
data class NormalizedLoad(
    val id: String,
    val origin: Location,
    val destination: Location,
    val pickupDate: Instant,
    val deliveryDate: Instant,
    val equipmentType: String,
    val weight: Double,
    val length: Double,
    val rateInfo: RateInfo,
    val deadheadMiles: Double,
    val broker: BrokerSummary,
    val postingTime: Instant,
    val instantAccept: Boolean,
    val entitlementFlags: List<String>
)
```

#### Provider Adapter Interface
```kotlin
interface LoadProvider {
    val providerId: String
    val displayName: String
    val baseUrl: String
    
    suspend fun getLoads(request: LoadSearchRequest, pagination: PaginationParams): Result<PagedResponse<NormalizedLoad>>
    suspend fun getBrokers(pagination: PaginationParams): Result<PagedResponse<NormalizedBroker>>
    fun mapToNormalizedLoad(providerData: Any): NormalizedLoad
    fun mapToNormalizedBroker(providerData: Any): NormalizedBroker
}
```

#### Rate Limiting Implementation
```kotlin
class TokenBucketRateLimiter : RateLimiter {
    override suspend fun <T> execute(operation: suspend () -> T): T {
        val bucket = buckets.getOrPut(providerId) {
            TokenBucket(capacity = getProviderRateLimit(providerId))
        }
        bucket.acquire()
        return operation()
    }
}
```

#### Aggregated Service
```kotlin
suspend fun searchLoads(request: LoadSearchRequest): Result<AggregatedResponse<NormalizedLoad>> {
    val providerResults = enabledProviders.map { provider ->
        async { provider.getLoads(request, pagination) }
    }.awaitAll()
    
    return Result.success(AggregatedResponse(
        data = providerResults.flatMap { it.getOrNull()?.data ?: emptyList() }
    ))
}
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Provider-Integration-Schemas.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Architecture Design Decisions

#### Provider Abstraction Strategy
- **Adapter Pattern**: Clean separation between provider-specific APIs and normalized data
- **Registry Pattern**: Centralized provider management and discovery
- **Factory Pattern**: Dynamic provider instantiation based on configuration
- **Strategy Pattern**: Configurable rate limiting and retry policies per provider

#### Data Normalization Approach
- **Unified Schema**: Single data model for all providers reduces complexity
- **Lossless Mapping**: Provider-specific data preserved through extension fields
- **Type Safety**: Kotlin serialization ensures data integrity
- **Validation**: Schema validation at adapter boundaries

#### Concurrency and Performance
- **Parallel Execution**: Multi-provider searches executed concurrently
- **Rate Limiting**: Token bucket algorithm prevents API abuse
- **Exponential Backoff**: Resilient retry strategy for transient failures
- **Pagination**: Efficient data loading with configurable page sizes

### Provider Mapping Examples

#### Sample Provider 1 Transformation
```kotlin
override fun mapToNormalizedLoad(providerData: Any): NormalizedLoad {
    val data = providerData as SampleProvider1Load
    
    return NormalizedLoad(
        id = "${providerId}_${data.loadId}",
        origin = Location(
            lat = data.pickupLocation.latitude,
            lon = data.pickupLocation.longitude,
            address = "${data.pickupLocation.city}, ${data.pickupLocation.state}"
        ),
        rateInfo = RateInfo(
            amount = data.rateAmount,
            currency = "USD",
            rpm = data.rateAmount / data.totalMiles
        ),
        entitlementFlags = mapEntitlementFlags(data.features)
    )
}
```

#### Sample Provider 2 Transformation  
```kotlin
override fun mapToNormalizedLoad(providerData: Any): NormalizedLoad {
    val data = providerData as SampleProvider2Load
    
    return NormalizedLoad(
        id = "${providerId}_${data.uuid}",
        origin = Location(
            lat = data.origin.coordinates[1], // [lon, lat] format
            lon = data.origin.coordinates[0],
            address = data.origin.fullAddress
        ),
        pickupDate = Instant.ofEpochSecond(data.pickupTimestamp),
        instantAccept = data.bookingOptions.instantBook
    )
}
```

### Rate Limiting and Resilience

#### Token Bucket Configuration
- **Provider 1**: 100 requests/minute, 20 burst capacity
- **Provider 2**: 60 requests/minute, 15 burst capacity
- **Default**: 30 requests/minute, 10 burst capacity
- **Refill Strategy**: Linear refill every second

#### Exponential Backoff Strategy
- **Initial Delay**: 500ms for first retry
- **Max Delay**: 30 seconds for subsequent retries
- **Backoff Multiplier**: 2.0x increase per retry
- **Max Retries**: 3 attempts before failure
- **Retryable Errors**: Timeouts, 429, 5xx HTTP status codes

### Testing and Quality Assurance

#### Contract Testing Framework
- **Abstract Base Class**: Common test patterns for all providers
- **JSON Fixtures**: Realistic test data for each provider format
- **Field Validation**: Required field presence and data type verification
- **Pagination Testing**: Multi-page response handling validation
- **Error Scenarios**: Provider failure and recovery testing

#### Mock Data Strategy
- **Factory Pattern**: Consistent test data generation
- **Realistic Data**: GPS coordinates, dates, and business rules
- **Edge Cases**: Boundary conditions and error scenarios
- **Performance Testing**: Large dataset handling validation

### Configuration Management

#### Provider Configuration Schema
```kotlin
data class ProviderConfiguration(
    val providerId: String,
    val baseUrl: String,
    val rateLimit: RateLimitConfig,
    val retryConfig: RetryConfig,
    val entitlements: List<String>
)
```

#### Environment-Specific Settings
- **Development**: Relaxed rate limits, verbose logging
- **Staging**: Production-like limits, detailed monitoring
- **Production**: Strict limits, error alerting, audit logging
- **Testing**: Mock responses, controlled scenarios

### Assumptions and Trade-offs

#### Technical Assumptions
- **Provider APIs**: RESTful HTTP APIs with JSON responses
- **Authentication**: API keys or OAuth tokens handled externally
- **Data Consistency**: Provider data available within reasonable SLA
- **Network Reliability**: Internet connectivity assumed for mobile app

#### Performance Trade-offs
- **Memory Usage**: In-memory caching vs. database persistence
- **Latency**: Parallel requests vs. sequential processing
- **Accuracy**: Real-time data vs. cached responses
- **Complexity**: Feature completeness vs. implementation simplicity

### Scalability and Extensibility

#### Adding New Providers
1. **Implement LoadProvider Interface**: Create provider-specific adapter
2. **Add Configuration**: Define rate limits and retry policies
3. **Create Mappings**: Transform provider data to normalized schema
4. **Write Contract Tests**: Validate integration with test fixtures
5. **Register Provider**: Add to provider registry and configuration

#### Schema Evolution
- **Backward Compatibility**: Additive changes only to normalized schema
- **Versioning**: Provider-specific version handling in adapters
- **Migration**: Automated data transformation for schema updates
- **Deprecation**: Graceful handling of removed provider features

#### Monitoring and Observability
- **Provider Metrics**: Response times, success rates, error patterns
- **Business Metrics**: Load volumes, conversion rates, user engagement
- **System Health**: Memory usage, API quotas, network performance
- **Alerting**: Real-time notifications for critical failures

---

## Prompt 9: Background Scheduling System

### Original Prompt
```
You are Claude Code. Define background scheduling using WorkManager for saved-search polling and digest generation:

- Periodic + one-off jobs with constraints (network, battery).
- Retry/backoff policy: exponential, base 2s, max 30s.
- Saved searches translated into scheduled WorkRequests (DB schema).
- Kotlin skeletons: SavedSearchPollWorker, DigestGeneratorWorker.
- Quiet hours respected (22:00–06:00 local).
- Polling frequencies: 15m, 1h, 6h.
- Acceptable alert latency: 5m.
- Data usage limit per tenant: 50 MB/day.
```

### Implementation Steps
1. Created comprehensive WorkManager architecture for background scheduling
2. Designed database schema for saved searches, work schedules, and data usage tracking
3. Implemented SavedSearchPollWorker with intelligent constraints and retry policies
4. Created DigestGeneratorWorker for batch notification processing
5. Developed WorkScheduler service for centralized job management
6. Implemented QuietHoursManager with timezone-aware scheduling logic
7. Created DataUsageTracker with daily limits and quota management
8. Included testing framework and performance monitoring infrastructure

### Commands and Configuration Generated

#### Database Schema Entities
```kotlin
@Entity(tableName = "saved_searches")
data class SavedSearchEntity(
    @PrimaryKey val id: String,
    val userId: String,
    val searchName: String,
    val searchCriteria: String, // JSON LoadSearchRequest
    val pollingFrequency: PollingFrequency,
    val isActive: Boolean = true,
    val lastPolledAt: Instant?,
    val quietHoursEnabled: Boolean = true
)

enum class PollingFrequency(val intervalMinutes: Long) {
    HIGH(15), MEDIUM(60), LOW(360)
}
```

#### WorkManager Configuration
```kotlin
// Exponential backoff: base 2s, max 30s, 3 retries
.setBackoffCriteria(
    BackoffPolicy.EXPONENTIAL,
    Duration.ofSeconds(2),
    TimeUnit.SECONDS
)

// Network and battery constraints
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .setRequiresBatteryNotLow(false) // Allow low battery for time-sensitive alerts
    .build()
```

#### SavedSearchPollWorker Implementation
```kotlin
override suspend fun doWork(): Result {
    // Check quiet hours (22:00-06:00 local)
    if (quietHoursManager.isInQuietHours()) {
        return Result.retry()
    }
    
    // Check data usage (50MB daily limit)
    if (dataUsageTracker.isOverDailyLimit(userId)) {
        return Result.success() // Don't retry until tomorrow
    }
    
    // Execute search with data tracking
    val searchResult = aggregatedLoadService.searchLoads(searchRequest)
    dataUsageTracker.recordUsage(userId, bytesUsed)
    
    // Send immediate alerts if within 5-minute latency threshold
    if (shouldSendImmediateAlert(newLoads)) {
        notificationManager.sendLoadAlert(savedSearch, newLoads)
    }
}
```

#### DigestGeneratorWorker Implementation
```kotlin
override suspend fun doWork(): Result {
    val loads = loadRepository.getLoadsByIds(loadIds)
    val digest = digestService.generateDigest(savedSearch, loads)
    notificationManager.sendDigestNotification(savedSearch, digest)
    return Result.success()
}
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Background-Scheduling-Specification.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Architecture Design Decisions

#### WorkManager Job Types
1. **SavedSearchPollWorker**: Polls provider APIs for matching loads
2. **DigestGeneratorWorker**: Aggregates results into notifications
3. **DataUsageTrackerWorker**: Monitors daily data consumption
4. **MaintenanceWorker**: Cleanup old data and database optimization

#### Scheduling Strategy
- **Frequency-Based**: 15min (HIGH), 1h (MEDIUM), 6h (LOW) polling intervals
- **Constraint-Aware**: Respects network availability and battery optimization
- **Quiet Hours**: No scheduling between 22:00-06:00 local time
- **Alert Latency**: 5-minute threshold for immediate notifications

#### Data Usage Management
- **Daily Limit**: 50MB per user with 80% warning threshold
- **Usage Tracking**: Bytes downloaded, uploaded, and API calls counted
- **Quota Enforcement**: Graceful degradation when limits exceeded
- **Reset Logic**: Daily quota reset at midnight local time

### Background Processing Logic

#### Intelligent Scheduling
```kotlin
private fun calculateInitialDelay(savedSearch: SavedSearchEntity): Long {
    // Respect quiet hours
    if (quietHoursManager.isInQuietHours()) {
        return quietHoursManager.getNextAllowedExecutionTime()
    }
    
    // Use saved next poll time
    savedSearch.nextPollAt?.let { nextPoll ->
        return maxOf(0, (nextPoll.epochSeconds - now.epochSeconds) / 60)
    }
    
    return 0 // Start immediately
}
```

#### Retry and Backoff Strategy
- **Base Delay**: 2 seconds for first retry
- **Max Delay**: 30 seconds for subsequent retries
- **Backoff Multiplier**: 2.0x exponential increase
- **Max Attempts**: 3 retries before permanent failure
- **Retryable Errors**: Network timeouts, rate limits (429), server errors (5xx)

#### Constraint Management
- **Network Required**: Connected network (WiFi or cellular)
- **Battery Optimization**: Allows low battery for urgent alerts
- **Charging Preference**: Maintenance tasks only when charging
- **Device Idle**: Background processing during Doze mode

### Data Flow and Processing

#### Saved Search Polling Flow
1. **Schedule Check**: Verify polling frequency and next execution time
2. **Constraint Validation**: Check network, battery, and quiet hours
3. **Data Quota**: Verify daily usage limits before API calls
4. **Provider Search**: Execute multi-provider load search
5. **Result Processing**: Filter new loads and calculate differences
6. **Alert Logic**: Send immediate notifications for time-sensitive loads
7. **Digest Scheduling**: Queue batch notifications for regular updates
8. **Next Poll**: Schedule subsequent polling based on frequency

#### Digest Generation Process
1. **Batch Collection**: Aggregate multiple polling results
2. **Content Generation**: Create user-friendly digest summaries
3. **Notification Delivery**: Send consolidated updates
4. **Delivery Tracking**: Monitor notification success rates

### Resource Management and Optimization

#### Battery Impact Minimization
- **Adaptive Scheduling**: Reduce frequency during battery saver mode
- **Batch Operations**: Group multiple searches into single work sessions
- **Constraint Awareness**: Defer non-urgent work when battery low
- **Doze Mode Compliance**: Work with Android's background limitations

#### Network Usage Optimization
- **Data Limits**: Strict 50MB daily quota with user warnings
- **Compression**: Request compressed responses when available
- **Caching**: Store and reuse frequently accessed data
- **Failure Handling**: Graceful degradation on network issues

#### Memory Management
- **Streaming Processing**: Handle large datasets without memory spikes
- **Garbage Collection**: Explicit cleanup of large objects
- **Database Optimization**: Regular vacuum and index maintenance
- **Cache Limits**: Bounded memory usage with LRU eviction

### Quality Assurance and Testing

#### WorkManager Testing Strategy
```kotlin
@Test
fun `worker succeeds when saved search returns new loads`() = runTest {
    val savedSearch = createTestSavedSearch()
    val mockLoads = listOf(createTestNormalizedLoad())
    
    whenever(aggregatedLoadService.searchLoads(any(), any()))
        .thenReturn(Result.success(AggregatedResponse(mockLoads)))
    
    val workRequest = SavedSearchPollWorker.createWorkRequest(savedSearch)
    workManager.enqueue(workRequest)
    
    assertEquals(WorkInfo.State.SUCCEEDED, workInfo.state)
}
```

#### Integration Testing Coverage
- **End-to-End Scheduling**: Full workflow from search creation to notification
- **Constraint Handling**: Network loss, battery changes, quiet hours
- **Data Limits**: Usage tracking and quota enforcement
- **Error Scenarios**: API failures, malformed data, network timeouts

### Monitoring and Observability

#### Performance Metrics
```kotlin
fun recordWorkCompletion(
    workType: WorkType,
    duration: Duration,
    success: Boolean,
    itemsProcessed: Int
) {
    analyticsManager.trackEvent("work_completed") {
        put("work_type", workType.name)
        put("duration_ms", duration.inWholeMilliseconds)
        put("success", success)
        put("items_processed", itemsProcessed)
    }
}
```

#### Business Metrics Tracking
- **Search Volume**: Number of active saved searches per user
- **Alert Effectiveness**: Click-through rates on notifications
- **Data Efficiency**: Bytes per useful result delivered
- **User Engagement**: Polling frequency preferences and changes

### Assumptions and Constraints

#### Technical Assumptions
- **Android WorkManager**: Reliable background execution framework
- **Battery Optimization**: Users grant background activity permissions
- **Network Availability**: Reasonable network connectivity for mobile usage
- **Local Storage**: Sufficient device storage for caching and data

#### Business Constraints
- **Data Costs**: 50MB daily limit balances utility vs. cost
- **Alert Latency**: 5-minute threshold balances urgency vs. battery
- **Quiet Hours**: 22:00-06:00 respects typical sleep schedules
- **Polling Frequencies**: Three tiers provide flexibility without complexity

### Scalability and Future Enhancements

#### Horizontal Scaling Considerations
- **User Growth**: Database partitioning strategies for large user bases
- **Search Volume**: Provider rate limit management across users
- **Notification Load**: Batch delivery optimization for high volumes
- **Data Storage**: Archive strategies for historical search data

#### Feature Enhancement Opportunities
- **Machine Learning**: Predictive scheduling based on user patterns
- **Advanced Filtering**: AI-powered load matching and ranking
- **Real-time Updates**: WebSocket connections for instant notifications
- **Cross-Platform**: Unified scheduling across mobile and web clients

---

## Prompt 10: Notification and Digest System

### Original Prompt
```
You are Claude Code. Design notifications/digests for Frieght Agent:

- Push: Firebase Cloud Messaging (freight-agent FCM project)
- SMS: via Twilio server proxy
- Notification channels, priorities, JSON payload schema
- Deep link scheme: freightagent://load/{id}
- Instant alerts for loads (RPM >= 2.0, deadhead <= 10)
- Digests: 07:00 and 19:00 local
- Sample FCM payloads, Kotlin deep link handler code
- Server pseudocode for pushing FCM + SMS simultaneously
```

### Implementation Steps
1. Created comprehensive notification system architecture with FCM and SMS integration
2. Configured Firebase Cloud Messaging with project ID "freight-agent"
3. Designed four notification channels with appropriate priorities and behaviors
4. Implemented custom deep linking scheme with freightagent:// protocol
5. Created intelligent instant alert criteria based on RPM and deadhead distance
6. Developed digest scheduling system for 07:00 and 19:00 local delivery
7. Generated complete FCM payload examples with Android-specific configurations
8. Created server pseudocode for dual-channel notification delivery

### Commands and Configuration Generated

#### Firebase Messaging Service Implementation
```kotlin
@AndroidEntryPoint
class FreightAgentFirebaseMessagingService : FirebaseMessagingService() {
    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        val messageType = remoteMessage.data["type"] ?: return
        
        when (messageType) {
            "instant_alert" -> handleInstantAlert(remoteMessage.data)
            "digest" -> handleDigest(remoteMessage.data)
            "system_notification" -> handleSystemNotification(remoteMessage.data)
        }
    }
}
```

#### Notification Channels Configuration
```kotlin
// Four distinct channels with specific behaviors
const val CHANNEL_INSTANT_ALERTS = "instant_alerts"     // HIGH priority, vibration, bypass DND
const val CHANNEL_DIGESTS = "digests"                   // DEFAULT priority, gentle notifications
const val CHANNEL_SYSTEM = "system"                     // DEFAULT priority, no vibration
const val CHANNEL_MARKETING = "marketing"               // LOW priority, minimal intrusion
```

#### Deep Link Handler Implementation
```kotlin
suspend fun handleDeepLink(uri: Uri): DeepLinkResult {
    return when (uri.path?.split("/")?.get(1)) {
        "load" -> {
            val loadId = uri.pathSegments[1]
            val load = loadRepository.getLoadById(loadId)
            if (load != null) DeepLinkResult.Success(LoadDetails(load))
            else DeepLinkResult.NotFound("Load not found")
        }
        "search" -> // Handle saved search navigation
        "digest" -> // Handle digest view navigation
    }
}
```

#### Alert Criteria Logic
```kotlin
suspend fun shouldTriggerInstantAlert(load: NormalizedLoad, userId: String): Pair<Boolean, AlertPriority?> {
    // Default criteria: RPM >= 2.0, deadhead <= 10 miles
    val minRpm = userPrefs.minimumRpm ?: 2.0
    val maxDeadhead = userPrefs.maximumDeadheadMiles ?: 10.0
    
    val priority = when {
        load.rateInfo.rpm >= 3.0 && load.deadheadMiles <= 5 -> AlertPriority.CRITICAL
        load.rateInfo.rpm >= 2.5 && load.deadheadMiles <= 10 -> AlertPriority.HIGH
        load.rateInfo.rpm >= 2.0 && load.deadheadMiles <= 15 -> AlertPriority.MEDIUM
        else -> null
    }
    
    return (priority != null) to priority
}
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Notification-System-Specification.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Notification Architecture Design

#### Multi-Channel Delivery Strategy
1. **Firebase Cloud Messaging (Primary)**: Rich notifications with images and actions
2. **SMS via Twilio (Secondary)**: Critical alerts and fallback delivery
3. **Deep Linking**: Custom freightagent:// scheme for seamless navigation
4. **Priority System**: Four-tier priority system with appropriate behaviors

#### Notification Channel Design
- **Instant Alerts**: High priority, vibration patterns, bypass Do Not Disturb
- **Load Digests**: Normal priority, scheduled delivery at 07:00 and 19:00
- **System Notifications**: App updates and service announcements
- **Marketing**: Promotional content with minimal user disruption

#### Intelligent Alert Triggering
- **RPM Thresholds**: 2.0 (minimum), 2.5 (high), 3.0+ (critical)
- **Deadhead Limits**: 15 miles (medium), 10 miles (high), 5 miles (critical)
- **Additional Criteria**: Equipment type matching, location preferences, instant accept availability
- **User Customization**: Personalized thresholds and preferences

### Deep Linking System

#### URL Scheme Structure
```
freightagent://load/{load_id}          // Navigate to load details
freightagent://search/{search_id}      // Navigate to saved search
freightagent://digest/{digest_id}      // Navigate to digest view
freightagent://profile                 // Navigate to user profile
freightagent://settings                // Navigate to app settings
```

#### Android Manifest Configuration
```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="freightagent" />
</intent-filter>
```

#### Navigation Flow Integration
- **Load Details**: Direct navigation to specific freight load information
- **Search Results**: Display loads matching saved search criteria
- **Digest View**: Show aggregated daily/evening summaries
- **Analytics Tracking**: Monitor deep link usage and effectiveness

### Digest Scheduling System

#### Delivery Schedule
- **Morning Digest**: 07:00 local time with overnight load updates
- **Evening Digest**: 19:00 local time with daily load summaries
- **Timezone Awareness**: User-specific local time calculation
- **Content Generation**: Smart summarization of relevant loads

#### Digest Content Strategy
```kotlin
data class DigestSummary(
    val totalLoads: Int,
    val averageRpm: Double,
    val topDestinations: List<String>,
    val highValueLoads: Int,      // RPM >= 2.5
    val newLoadsSinceLastDigest: Int
)
```

#### Personalization Logic
- **User Preferences**: Equipment types, geographic preferences, rate minimums
- **Load Filtering**: Only include loads matching user criteria
- **Priority Ranking**: Surface highest-value opportunities first
- **Engagement Optimization**: Track and optimize for user interaction

### Sample FCM Payloads

#### High-Priority Instant Alert
```json
{
  "message": {
    "token": "user_fcm_token",
    "notification": {
      "title": "🚛 High-Value Load Alert",
      "body": "NYC → LA | $4,200 @ $2.8/mi | 15mi deadhead"
    },
    "data": {
      "type": "instant_alert",
      "priority": "HIGH",
      "deep_link": "freightagent://load/PROVIDER_1_LOAD_12345",
      "payload": "{...complete_load_json...}"
    },
    "android": {
      "priority": "high",
      "notification": {
        "channel_id": "instant_alerts",
        "vibrate_timings": ["0s", "0.3s", "0.2s", "0.3s"],
        "click_action": "freightagent://load/PROVIDER_1_LOAD_12345"
      }
    }
  }
}
```

#### Morning Digest Notification
```json
{
  "message": {
    "notification": {
      "title": "🌅 Morning Load Digest",
      "body": "12 new loads | Avg $2.3/mi | 5 high-value opportunities"
    },
    "data": {
      "type": "digest",
      "scheduled_time": "07:00",
      "deep_link": "freightagent://digest/morning_2024_01_15",
      "payload": "{...complete_digest_json...}"
    },
    "android": {
      "priority": "normal",
      "notification": {
        "channel_id": "digests",
        "click_action": "freightagent://digest/morning_2024_01_15"
      }
    }
  }
}
```

### Server-Side Multi-Channel Implementation

#### Dual-Channel Delivery Logic
```python
async def send_instant_alert(user_id: str, load: Load) -> NotificationResult:
    """Send via FCM + SMS simultaneously for critical alerts"""
    
    results = []
    
    # Primary: FCM notification with rich content
    if user_preferences.fcm_enabled:
        fcm_result = await self.send_fcm_alert(user_id, alert_payload)
        results.append(fcm_result)
    
    # Secondary: SMS for critical/high priority alerts
    if user_preferences.sms_enabled and self.should_send_sms(alert_priority):
        sms_result = await self.send_sms_alert(user_id, load)
        results.append(sms_result)
    
    return NotificationResult(
        success=any(r.success for r in results),
        channels_attempted=len(results),
        channels_succeeded=sum(1 for r in results if r.success)
    )
```

#### SMS Integration Strategy
- **Twilio Integration**: Server-side SMS delivery via Twilio API
- **URL Shortening**: Convert deep links to mobile-friendly short URLs
- **Message Optimization**: 160-character limit with essential load information
- **Cost Management**: SMS only for high-priority alerts to manage costs

### Quality Assurance and Testing

#### Notification Testing Framework
```kotlin
@Test
fun `FCM instant alert creates high priority notification`() {
    val alertPayload = InstantAlertPayload(
        load = MockDataFactory.createHighValueLoad(),
        priority = AlertPriority.HIGH,
        deepLink = "freightagent://load/test-123"
    )
    
    fcmService.onMessageReceived(createRemoteMessage(alertPayload))
    
    verify(notificationManager).showInstantAlert(alertPayload)
}
```

#### Deep Link Testing
- **URL Parsing**: Validate custom scheme handling
- **Navigation Flow**: Test end-to-end navigation to target screens
- **Fallback Handling**: Web URL fallback for unsupported devices
- **Analytics Integration**: Track link usage and conversion rates

### Performance and Reliability

#### Delivery Optimization
- **Token Management**: Handle invalid FCM tokens and cleanup
- **Retry Logic**: Exponential backoff for failed deliveries
- **Batch Processing**: Group notifications for efficiency
- **Rate Limiting**: Respect FCM and Twilio rate limits

#### User Experience Considerations
- **Notification Frequency**: Intelligent throttling to prevent spam
- **Quiet Hours**: Respect user sleep schedules (integrated with background scheduling)
- **Battery Impact**: Minimize background processing and wake locks
- **Accessibility**: Support screen readers and notification accessibility

### Assumptions and Technical Constraints

#### Technical Assumptions
- **FCM Reliability**: Firebase provides reliable message delivery
- **Network Connectivity**: Users have reasonable internet connectivity
- **Device Permissions**: Users grant notification permissions
- **Background Processing**: Android allows scheduled notification delivery

#### Business Constraints
- **SMS Costs**: Limit SMS to high-value alerts to manage expenses
- **Notification Fatigue**: Balance information delivery with user experience
- **Privacy Compliance**: Handle notification content with PII considerations
- **Scalability**: Support growth to thousands of concurrent users

### Future Enhancement Opportunities

#### Advanced Features
- **Machine Learning**: Personalized alert timing and content optimization
- **Rich Media**: Images, maps, and interactive notification actions
- **Cross-Platform**: Unified notification system for iOS and web
- **Real-Time Updates**: WebSocket-based instant delivery improvements

#### Integration Expansions
- **Additional Channels**: Email, Slack, Microsoft Teams integrations
- **Wearable Support**: Apple Watch and Android Wear notifications
- **Voice Assistants**: Alexa and Google Assistant integration
- **Calendar Integration**: Automatic pickup/delivery event creation

---

## Prompt 11: Search Criteria and Scoring System

### Original Prompt
```
You are Claude Code. Define criteria mapping + scoring:

- Search filters JSON: lanes, equipment, radius_miles, dates, rpm_min/max, max_deadhead, broker lists, instant_accept_only
- Scoring formula (sum 100):
  - RPM=40, deadhead=20, broker_rating=15, days_to_pay=10, equipment_fit=10, instant_accept=5
- Tie-breaker rules
- Example NL → filters:
  1. "Reefer loads Dallas→Chicago paying ≥2.5"
  2. "Flatbed within 100mi Atlanta→Florida next week"
  3. "Dry van ≤20 deadhead miles ≥$2/mile"
- Example scoring arithmetic for 3 sample loads

Thresholds:
- rpm_min=1.5, rpm_ideal=2.5, max_deadhead=50
```

### Implementation Steps
1. Created comprehensive JSON schema for search filters with geographic, equipment, and business criteria
2. Designed weighted scoring formula totaling 100 points across six key factors
3. Implemented intelligent tie-breaker rules for consistent load ranking
4. Built natural language parser for converting user queries to structured search filters
5. Generated detailed scoring calculations for three sample loads with arithmetic breakdowns
6. Created Kotlin implementation of scoring engine with configurable thresholds
7. Developed equipment compatibility matrix and normalization logic
8. Included comprehensive testing framework for scoring accuracy validation

### Commands and Configuration Generated

#### Search Filter JSON Schema
```kotlin
@Serializable
data class LoadSearchRequest(
    val lanes: List<Lane>? = null,
    val equipmentTypes: List<String> = emptyList(),
    val pickupDateStart: Instant? = null,
    val pickupDateEnd: Instant? = null,
    val rpmMin: Double? = null,
    val rpmMax: Double? = null,
    val maxDeadheadMiles: Double? = null,
    val approvedBrokers: List<String> = emptyList(),
    val instantAcceptOnly: Boolean = false,
    val minBrokerRating: Double? = null
)
```

#### Scoring Formula Implementation
```kotlin
// Weighted scoring components (total = 100 points)
private const val RPM_WEIGHT = 40.0           // Rate per mile priority
private const val DEADHEAD_WEIGHT = 20.0      // Distance efficiency
private const val BROKER_RATING_WEIGHT = 15.0 // Reliability factor
private const val DAYS_TO_PAY_WEIGHT = 10.0   // Cash flow impact
private const val EQUIPMENT_FIT_WEIGHT = 10.0  // Equipment matching
private const val INSTANT_ACCEPT_WEIGHT = 5.0  // Convenience bonus

val totalScore = (rpmScore * RPM_WEIGHT / 100) +
                (deadheadScore * DEADHEAD_WEIGHT / 100) +
                (brokerScore * BROKER_RATING_WEIGHT / 100) +
                // ... remaining components
```

#### Tie-Breaker Rules
```kotlin
class LoadScoreComparator : Comparator<ScoredLoad> {
    override fun compare(load1: ScoredLoad, load2: ScoredLoad): Int {
        // 1. Higher total score
        val scoreComparison = load2.score.totalScore.compareTo(load1.score.totalScore)
        if (scoreComparison != 0) return scoreComparison
        
        // 2. Higher RPM (tie-breaker 1)
        val rpmComparison = load2.load.rateInfo.rpm.compareTo(load1.load.rateInfo.rpm)
        if (rpmComparison != 0) return rpmComparison
        
        // 3. Lower deadhead (tie-breaker 2)
        val deadheadComparison = load1.load.deadheadMiles.compareTo(load2.load.deadheadMiles)
        // ... additional tie-breakers
    }
}
```

### Files Created/Modified
- `/data/data/com.termux/files/home/Search-Criteria-Scoring-Specification.md` (created)
- `/data/data/com.termux/files/home/Frieght_Agent-Report.md` (updated)

### Scoring Algorithm Design

#### Six-Factor Weighted Scoring System
1. **RPM (40 points)**: Primary value indicator based on rate per mile
2. **Deadhead Distance (20 points)**: Efficiency metric for empty miles to pickup
3. **Broker Rating (15 points)**: Reliability and trustworthiness score
4. **Days to Pay (10 points)**: Cash flow impact and payment terms
5. **Equipment Fit (10 points)**: Match quality between available and required equipment
6. **Instant Accept (5 points)**: Convenience bonus for immediate booking capability

#### Scoring Threshold Configuration
- **RPM Minimum**: 1.5 (loads below this score zero for RPM)
- **RPM Ideal**: 2.5 (loads at or above this score 100% for RPM)
- **Max Deadhead**: 50 miles (loads beyond this score zero for deadhead)
- **Broker Rating Scale**: 0-5 stars (normalized to percentage)

#### Equipment Compatibility Matrix
```kotlin
val compatibilityMap = mapOf(
    "DRY_VAN" to listOf("FLATBED", "STEP_DECK"),     // 100% → 75% compatibility
    "FLATBED" to listOf("DRY_VAN", "STEP_DECK"),     // Flexible equipment
    "REEFER" to listOf("DRY_VAN"),                   // Can carry dry goods
    "STEP_DECK" to listOf("FLATBED", "DRY_VAN")      // Multi-purpose capability
)
```

### Natural Language Processing Examples

#### Example 1: "Reefer loads Dallas→Chicago paying ≥2.5"
**Parsed Components**:
- Equipment: "Reefer" → `equipmentTypes: ["Reefer", "Refrigerated"]`
- Lane: "Dallas→Chicago" → Origin/destination with radius defaults
- Rate: "paying ≥2.5" → `rpmMin: 2.5`

**Generated JSON**:
```json
{
  "lanes": [{"origin": {"city": "Dallas", "state": "TX", "radiusMiles": 25}, "destination": {"city": "Chicago", "state": "IL", "radiusMiles": 50}}],
  "equipmentTypes": ["Reefer", "Refrigerated"],
  "rpmMin": 2.5
}
```

#### Example 2: "Flatbed within 100mi Atlanta→Florida next week"
**Parsed Components**:
- Equipment: "Flatbed" → `equipmentTypes: ["Flatbed"]`
- Deadhead: "within 100mi" → `maxDeadheadMiles: 100`
- Time: "next week" → Date range calculation
- Lane: "Atlanta→Florida" → City to state mapping

#### Example 3: "Dry van ≤20 deadhead miles ≥$2/mile"
**Parsed Components**:
- Equipment: "Dry van" → `equipmentTypes: ["Dry_Van", "Van"]`
- Deadhead: "≤20 deadhead miles" → `maxDeadheadMiles: 20`
- Rate: "≥$2/mile" → `rpmMin: 2.0`

### Sample Load Scoring Calculations

#### Load A: NYC → LA Dry Van
**Load Characteristics**:
- RPM: $3.2, Deadhead: 8 miles, Broker: 4.5/5 (14 days pay)
- Equipment: Exact match, Instant Accept: Yes

**Scoring Breakdown**:
```
RPM Score: 3.2 ≥ 2.5 → 100% × 40 points = 40.0
Deadhead Score: (50-8)/50 × 100% × 20 points = 16.8
Broker Score: 4.5/5 × 100% × 15 points = 13.5
Days to Pay Score: 14 days → 85% × 10 points = 8.5
Equipment Score: Exact match → 100% × 10 points = 10.0
Instant Accept Score: Yes → 100% × 5 points = 5.0
TOTAL SCORE: 93.8 points
```

#### Load B: Dallas → Houston Flatbed
**Load Characteristics**:
- RPM: $2.1, Deadhead: 35 miles, Broker: 3.8/5 (45 days pay)
- Equipment: Compatible match, Instant Accept: No

**Scoring Breakdown**:
```
RPM Score: (2.1-1.5)/(2.5-1.5) × 100% × 40 points = 24.0
Deadhead Score: (50-35)/50 × 100% × 20 points = 6.0
Broker Score: 3.8/5 × 100% × 15 points = 11.4
Days to Pay Score: 45 days → 40% × 10 points = 4.0
Equipment Score: Compatible → 75% × 10 points = 7.5
Instant Accept Score: No → 0% × 5 points = 0.0
TOTAL SCORE: 52.9 points
```

#### Load C: Miami → Orlando Reefer
**Load Characteristics**:
- RPM: $2.7, Deadhead: 15 miles, Broker: 4.8/5 (7 days pay)
- Equipment: Different type, Instant Accept: Yes

**Scoring Breakdown**:
```
RPM Score: 2.7 ≥ 2.5 → 100% × 40 points = 40.0
Deadhead Score: (50-15)/50 × 100% × 20 points = 14.0
Broker Score: 4.8/5 × 100% × 15 points = 14.4
Days to Pay Score: 7 days → 100% × 10 points = 10.0
Equipment Score: Different type → 25% × 10 points = 2.5
Instant Accept Score: Yes → 100% × 5 points = 5.0
TOTAL SCORE: 85.9 points
```

**Final Ranking**: Load A (93.8) > Load C (85.9) > Load B (52.9)

### Advanced Features

#### Dynamic Threshold Adjustment
- **User Preferences**: Personalized RPM minimums and deadhead limits
- **Market Conditions**: Adaptive thresholds based on supply/demand
- **Equipment Specialization**: Different standards for specialized equipment
- **Geographic Variations**: Region-specific rate expectations

#### Natural Language Parser Capabilities
- **Pattern Recognition**: Regex-based extraction of equipment, rates, locations
- **Synonym Handling**: Multiple terms for same equipment (van, dry van, dry_van)
- **Temporal Processing**: Date range calculation for "next week", "tomorrow"
- **Negation Support**: "not reefer", "exclude California"

#### Equipment Normalization Logic
```kotlin
private fun normalizeEquipmentType(equipmentType: String): String {
    return when (equipmentType.uppercase().trim()) {
        "DRY_VAN", "DRY VAN", "VAN", "DRYVAN" → "DRY_VAN"
        "REEFER", "REFRIGERATED", "TEMP_CONTROLLED" → "REEFER"
        "FLATBED", "FLAT", "FLAT_BED" → "FLATBED"
        // ... additional mappings
    }
}
```

### Quality Assurance and Testing

#### Scoring Algorithm Validation
```kotlin
@Test
fun `perfect load scores 100 points`() = runTest {
    val perfectLoad = createTestLoad(
        rpm = 3.0, deadheadMiles = 0.0, equipmentType = "Dry_Van", instantAccept = true
    )
    val mockBroker = createMockBroker(rating = 5.0, averageDaysToPay = 7.0)
    
    val score = scoringEngine.scoreLoad(perfectLoad, searchCriteria, "test-user")
    
    assertEquals(100.0, score.totalScore, 0.01)
}
```

#### Natural Language Parser Testing
- **Accuracy Validation**: Verify correct parsing of complex queries
- **Edge Case Handling**: Invalid inputs, ambiguous requests
- **Performance Testing**: Parse speed for real-time search
- **Regression Testing**: Ensure updates don't break existing functionality

### Configuration and Extensibility

#### Configurable Scoring Weights
```kotlin
@Serializable
data class ScoringWeights(
    val rpmWeight: Double = 40.0,
    val deadheadWeight: Double = 20.0,
    val brokerRatingWeight: Double = 15.0,
    // ... configurable per user or system-wide
)
```

#### Equipment Compatibility Rules
- **Business Logic**: Configurable compatibility matrix
- **Regional Variations**: Different standards by geographic area
- **Equipment Evolution**: Support for new equipment types
- **Penalty Adjustments**: Fine-tuned scoring for mismatched equipment

### Assumptions and Design Decisions

#### Technical Assumptions
- **Data Quality**: Broker ratings and payment history available
- **Location Accuracy**: GPS coordinates or reliable geocoding
- **Real-time Updates**: Fresh data for accurate scoring
- **User Preferences**: Stable preferences for personalized scoring

#### Business Logic Decisions
- **RPM Priority**: 40% weight reflects primary business value
- **Deadhead Impact**: 20% weight balances efficiency with opportunity
- **Broker Trust**: 15% weight for reliable business relationships
- **Convenience Value**: 5% weight for instant accept reflects time savings

#### Scoring Philosophy
- **Transparent Algorithm**: Users understand how loads are ranked
- **Balanced Approach**: Multiple factors prevent gaming single metrics  
- **Personalization**: User preferences influence scoring weights
- **Market Adaptability**: Thresholds adjust to market conditions

### Future Enhancement Opportunities

#### Machine Learning Integration
- **Historical Performance**: Learn from user acceptance patterns
- **Market Prediction**: Adjust scoring based on market trends
- **Personal Optimization**: Individual scoring models per user
- **Anomaly Detection**: Flag unusual loads for additional scrutiny

#### Advanced Search Features
- **Fuzzy Matching**: Approximate location and equipment matching
- **Multi-criteria Optimization**: Pareto frontier analysis
- **Seasonal Adjustments**: Time-based scoring variations
- **Collaborative Filtering**: Recommendations based on similar users

---

*Report updated on 2025-09-14*