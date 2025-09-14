# macOS Development Setup: MacBook Air M4 (Sequoia 15.0)

Complete setup guide for Android development on MacBook Air M4 with macOS Sequoia 15.0, optimized for the Frieght Agent project.

## Prerequisites Verification

```bash
# Check macOS version
sw_vers

# Expected output:
# ProductName:		macOS
# ProductVersion:	15.0
# BuildVersion:		24A335 (or similar)

# Check chip architecture
uname -m
# Expected: arm64 (Apple Silicon M4)
```

## Step 1: Install Homebrew

```bash
# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to PATH (for Apple Silicon Macs)
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
source ~/.zshrc

# Verify installation
brew --version
```

**Expected Output**: `Homebrew 4.x.x` or later

## Step 2: Install Core Development Tools

```bash
# Install Git (if not already installed)
brew install git

# Install GitHub CLI
brew install gh

# Install OpenJDK 17 (required for AGP 8.6.1)
brew install openjdk@17

# Link OpenJDK 17 for system use
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk

# Verify Java installation
java -version
javac -version
```

**Expected Java Output**:
```
openjdk version "17.0.x" 2024-xx-xx
OpenJDK Runtime Environment Homebrew (build 17.0.x+x)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.x+x, mixed mode, sharing)
```

## Step 3: Install Android Studio

### Option A: Using Homebrew (Recommended)

```bash
# Install Android Studio via Homebrew Cask
brew install --cask android-studio

# Verify installation
ls -la /Applications/Android\ Studio.app
```

### Option B: Manual Download

1. **Download Android Studio**
   - Go to https://developer.android.com/studio
   - Download "Android Studio for Mac with Apple chip"
   - File: `android-studio-2024.x.x.x-mac_arm.dmg`

2. **Install Android Studio**
   - Open the downloaded DMG file
   - Drag Android Studio to Applications folder
   - Launch Android Studio from Applications

### First-Time Android Studio Setup

```bash
# Launch Android Studio
open -a "Android Studio"
```

**Setup Wizard Steps**:
1. **Welcome Screen**: Click "Next"
2. **Install Type**: Choose "Standard" installation
3. **UI Theme**: Select preferred theme
4. **SDK Components**: Accept default selections
5. **Emulator Settings**: Accept default settings
6. **License Agreement**: Accept all licenses
7. **Download**: Wait for SDK components to download (~2-4 GB)

## Step 4: Configure Android SDK and Build Tools

### Set Environment Variables

```bash
# Add Android environment variables to shell profile
cat >> ~/.zshrc << 'EOF'

# Android Development Environment
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin

# Gradle optimization for macOS
export GRADLE_OPTS="-Dorg.gradle.daemon=true -Xmx4g -XX:MaxMetaspaceSize=512m -XX:+HeapDumpOnOutOfMemoryError"

EOF

# Reload shell configuration
source ~/.zshrc

# Verify environment variables
echo "JAVA_HOME: $JAVA_HOME"
echo "ANDROID_HOME: $ANDROID_HOME"
```

### Install Required SDK Components

```bash
# Accept all licenses first
yes | sdkmanager --licenses

# Install platform tools (adb, fastboot)
sdkmanager "platform-tools"

# Install Android 15 (API 35) platform
sdkmanager "platforms;android-35"

# Install build tools version 35.0.0
sdkmanager "build-tools;35.0.0"

# Install command line tools
sdkmanager "cmdline-tools;latest"

# Install system images for emulator
sdkmanager "system-images;android-35;google_apis;arm64-v8a"

# Install emulator
sdkmanager "emulator"

# Verify installations
sdkmanager --list_installed
```

**Expected Installed Components**:
```
build-tools;35.0.0
cmdline-tools;latest
emulator
platform-tools
platforms;android-35
system-images;android-35;google_apis;arm64-v8a
```

## Step 5: Verify CLI Build Setup

### Clone and Build Frieght Agent Project

```bash
# Clone repository (if not already done)
git clone git@github.com:Ishabdullah/Frieght_Agent.git
cd Frieght_Agent

# Verify Gradle wrapper
./gradlew --version

# Expected output should show:
# - Gradle 8.9
# - Kotlin: 1.9.24
# - Groovy, Ant, JVM versions

# Clean and build debug APK
./gradlew clean assembleDebug

# Verify APK creation
ls -la app/build/outputs/apk/debug/app-debug.apk

# Generate build checksum
shasum -a 256 app/build/outputs/apk/debug/app-debug.apk
```

**Expected Build Time**: 1-2 minutes (first build may take longer for dependency downloads)

**Expected APK Size**: ~2-5 MB for the basic scaffold

## Step 6: Create Pixel 7 Emulator Profile

### Create AVD via Command Line

```bash
# Create Pixel 7 emulator profile with optimized settings
avdmanager create avd \
  --name "Pixel_7_API_35" \
  --package "system-images;android-35;google_apis;arm64-v8a" \
  --device "pixel_7"

# Verify AVD creation
avdmanager list avd
```

### Configure Emulator Settings (Recommended)

```bash
# Create emulator configuration directory
mkdir -p ~/.android/avd/Pixel_7_API_35.avd

# Create optimized config.ini for MacBook Air M4
cat > ~/.android/avd/Pixel_7_API_35.avd/config.ini << 'EOF'
# Pixel 7 Optimized Configuration for MacBook Air M4
AvdId=Pixel_7_API_35
PlayStore.enabled=true
abi.type=arm64-v8a
avd.ini.displayname=Pixel 7 API 35
avd.ini.encoding=UTF-8
disk.dataPartition.size=6442450944
hw.accelerometer=yes
hw.arc=false
hw.audioInput=yes
hw.battery=yes
hw.camera.back=virtualscene
hw.camera.front=emulated
hw.cpu.arch=arm64
hw.cpu.ncore=4
hw.dPad=no
hw.device.hash2=MD5:4c3c1d057df6a05ea17fdb3e3f00f6cd
hw.device.manufacturer=Google
hw.device.name=pixel_7
hw.gps=yes
hw.gpu.enabled=yes
hw.gpu.mode=auto
hw.initialOrientation=Portrait
hw.keyboard=yes
hw.lcd.density=420
hw.lcd.height=2400
hw.lcd.width=1080
hw.mainKeys=no
hw.ramSize=2048
hw.sdCard=yes
hw.sensors.orientation=yes
hw.sensors.proximity=yes
hw.trackBall=no
image.sysdir.1=system-images/android-35/google_apis/arm64-v8a/
runtime.network.latency=none
runtime.network.speed=full
tag.display=Google APIs
tag.id=google_apis
vm.heapSize=256
EOF
```

### Alternative: Create AVD via Android Studio

1. **Open Android Studio**
2. **Tools** → **AVD Manager**
3. **Create Virtual Device**
4. **Select Device**: Pixel 7
5. **System Image**: Android 15 (API 35) with Google APIs (arm64)
6. **AVD Name**: `Pixel_7_API_35`
7. **Advanced Settings**:
   - **RAM**: 2048 MB (2GB)
   - **VM Heap**: 256 MB
   - **Internal Storage**: 6 GB
   - **SD Card**: 512 MB
8. **Finish**

## Step 7: Launch Emulator and Deploy App

### Start Emulator from Command Line

```bash
# List available AVDs
emulator -list-avds

# Launch Pixel 7 emulator (verbose for troubleshooting)
emulator -avd Pixel_7_API_35 -verbose

# Alternative: Launch with performance optimization
emulator -avd Pixel_7_API_35 -gpu host -memory 2048 -cores 4
```

**Emulator Boot Time**: 30-60 seconds for first boot, 10-20 seconds for subsequent boots

### Deploy App to Emulator

```bash
# Wait for emulator to fully boot
adb wait-for-device

# Verify emulator connection
adb devices
# Expected output: emulator-5554	device

# Install and launch app on emulator
./gradlew installDebug

# Launch app via ADB
adb shell am start -n com.freightagent.app/.MainActivity

# View app logs
adb logcat | grep "FreightAgent"
```

## Step 8: Connect Galaxy S24 Ultra via ADB

### Enable Developer Options on S24 Ultra

1. **Settings** → **About phone** → **Software information**
2. **Tap "Build number" 7 times** → Developer mode enabled
3. **Settings** → **Developer options**
4. **Enable "USB debugging"**
5. **Enable "Wireless debugging"** (optional)

### Connect via USB

```bash
# Connect S24 Ultra via USB-C cable
# Accept debugging authorization on phone when prompted

# Verify connection
adb devices
# Expected output: 
# R5CR30XXXXX     device    (S24 Ultra serial)
# emulator-5554   device    (if emulator running)

# Deploy to physical device
adb -s R5CR30XXXXX install app/build/outputs/apk/debug/app-debug.apk

# Launch app on S24 Ultra
adb -s R5CR30XXXXX shell am start -n com.freightagent.app/.MainActivity

# View device logs
adb -s R5CR30XXXXX logcat | grep "FreightAgent"
```

### Connect via Wireless ADB (Optional)

```bash
# Enable wireless debugging on S24 Ultra
# Note the IP address and port shown in Developer options

# Connect wirelessly (replace IP:PORT with actual values)
adb connect 192.168.1.XXX:XXXX

# Verify wireless connection
adb devices
```

## Step 9: Debug vs Release Signing Overview

### Debug Signing (Current Setup)

**Automatic Configuration**:
- Debug keystore automatically generated at `~/.android/debug.keystore`
- Default passwords and alias used
- Certificate valid for 30 years from creation
- **No manual configuration required**

```bash
# View debug keystore details
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android

# Debug APK signing verification
jarsigner -verify -verbose -certs app/build/outputs/apk/debug/app-debug.apk
```

### Release Signing (Future Consideration)

**Why Defer Release Signing**:
- Debug builds sufficient for development and testing
- Release signing requires secure key management
- Production keystore must be backed up securely
- Play Store requires consistent signing key

**When to Set Up Release Signing**:
- Ready for internal testing distribution
- Preparing for Play Store submission
- Need performance profiling (release builds)

```bash
# Future release signing setup (NOT recommended now)
# keytool -genkey -v -keystore release-key.keystore -alias release -keyalg RSA -keysize 2048 -validity 10000
```

## Verification Checklist

### Development Environment

- [ ] macOS Sequoia 15.0 confirmed
- [ ] Homebrew installed and functional
- [ ] OpenJDK 17 installed and configured
- [ ] Android Studio installed with SDK
- [ ] ANDROID_HOME and PATH configured
- [ ] Environment variables loaded in shell

### SDK and Build Tools

- [ ] Platform tools installed (adb, fastboot)
- [ ] Android 15 (API 35) platform installed
- [ ] Build tools 35.0.0 installed
- [ ] Command line tools installed
- [ ] All licenses accepted

### Build Verification

- [ ] Gradle wrapper executable (`./gradlew --version`)
- [ ] Clean build successful (`./gradlew clean assembleDebug`)
- [ ] APK generated at expected path
- [ ] APK signed with debug certificate

### Emulator and Device Testing

- [ ] Pixel 7 emulator created and configured
- [ ] Emulator boots successfully
- [ ] App deploys and launches on emulator
- [ ] Galaxy S24 Ultra connects via ADB
- [ ] App deploys and launches on physical device

### Performance Optimization

```bash
# Check system resources during builds
# Monitor Activity Monitor for memory/CPU usage

# Gradle build optimization verification
./gradlew assembleDebug --profile
# Check build/reports/profile/ for performance analysis

# Emulator performance check
emulator -avd Pixel_7_API_35 -gpu host -memory 2048 -cores 4 -accel auto
```

## Troubleshooting Common Issues

### Build Issues

1. **Java Version Conflicts**
   ```bash
   # Reset JAVA_HOME
   export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
   java -version
   ```

2. **SDK Not Found**
   ```bash
   # Verify SDK path
   ls -la $ANDROID_HOME
   # Re-run SDK manager if directories missing
   ```

3. **Gradle Build Failures**
   ```bash
   # Clear Gradle cache
   ./gradlew clean --refresh-dependencies
   rm -rf ~/.gradle/caches
   ```

### Emulator Issues

1. **Slow Boot Times**
   ```bash
   # Enable hardware acceleration
   emulator -avd Pixel_7_API_35 -gpu host -memory 2048
   ```

2. **Emulator Not Responding**
   ```bash
   # Kill and restart emulator
   adb emu kill
   emulator -avd Pixel_7_API_35
   ```

### ADB Connection Issues

1. **Device Not Recognized**
   ```bash
   # Restart ADB server
   adb kill-server
   adb start-server
   adb devices
   ```

2. **Multiple Devices Confusion**
   ```bash
   # Target specific device
   adb -s DEVICE_SERIAL install app-debug.apk
   ```

---

*macOS setup guide for Frieght Agent development - Created 2025-09-14*
*Tested on MacBook Air M4, macOS Sequoia 15.0*