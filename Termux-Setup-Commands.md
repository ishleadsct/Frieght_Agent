# Termux Development Environment Setup

Complete command sequence for setting up Termux for Frieght Agent development on Samsung Galaxy S24 Ultra (Android 15).

## Step 1: Update Package Repository

```bash
# Update package list and upgrade existing packages
pkg update && pkg upgrade -y
```

**Explanation**: Updates Termux package repository and upgrades all installed packages to latest versions. The `-y` flag automatically confirms all prompts.

## Step 2: Install Core Development Tools

```bash
# Install git for version control
pkg install git -y

# Install OpenJDK 17 (best available JDK in Termux)
pkg install openjdk-17 -y

# Install essential utilities
pkg install wget unzip zip curl nano vim -y
```

**Explanation**: 
- `git`: Version control system for repository management
- `openjdk-17`: Java Development Kit 17, required for Android development
- `wget/unzip/zip`: File download and archive utilities
- `curl/nano/vim`: Network utility and text editors

## Step 3: Set Up Storage Access

```bash
# Grant Termux access to Android shared storage
termux-setup-storage
```

**Explanation**: This command requests Android storage permissions and creates symbolic links in `~/storage/` pointing to various Android directories. **You must manually accept the permission prompt that appears.**

## Step 4: Verify Java Installation

```bash
# Verify JDK 17 installation and set JAVA_HOME
java -version
export JAVA_HOME=$PREFIX/opt/openjdk-17
echo "export JAVA_HOME=$PREFIX/opt/openjdk-17" >> ~/.bashrc
```

**Explanation**: Confirms JDK 17 is installed correctly and sets the JAVA_HOME environment variable permanently in your shell configuration.

## Step 5: Configure SSH for GitHub

```bash
# Generate SSH key pair for GitHub authentication
ssh-keygen -t ed25519 -C "ismail.t.abdullah@gmail.com" -f ~/.ssh/id_ed25519

# Set proper permissions on SSH directory and files
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# Start SSH agent and add key
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Display public key for copying to GitHub
echo "=== Copy this SSH public key to GitHub ==="
cat ~/.ssh/id_ed25519.pub
echo "==========================================="
```

**Manual Steps Required**:
1. Copy the displayed public key (entire content from `ssh-ed25519` to email)
2. Go to GitHub.com → Settings → SSH and GPG keys → New SSH key
3. Paste the public key and save
4. Return to Termux and test the connection:

```bash
# Test SSH connection to GitHub
ssh -T git@github.com
```

**Expected output**: "Hi [username]! You've successfully authenticated, but GitHub does not provide shell access."

## Step 6: Install GitHub CLI

```bash
# Install GitHub CLI (gh) for repository management
pkg install gh -y

# Authenticate with GitHub using SSH
gh auth login --git-protocol ssh
```

**Manual Steps Required**:
- Follow the interactive prompts to authenticate
- Choose "SSH" as the git protocol
- Use existing SSH key when prompted

## Step 7: Configure Git User Settings

```bash
# Set global git user name and email
git config --global user.name "Ish Abdullah"
git config --global user.email "ismail.t.abdullah@gmail.com"

# Set SSH as default git protocol
git config --global url.ssh://git@github.com/.insteadOf https://github.com/

# Verify configuration
git config --global --list | grep -E "(user|url)"
```

**Explanation**: Configures git with your identity and ensures SSH is used for GitHub operations instead of HTTPS.

## Step 8: Set Up Workspace Directory

```bash
# Create development workspace
mkdir -p ~/workspace/android-projects
cd ~/workspace/android-projects

# Create projects directory structure
mkdir -p freight-agent

# Set up environment variables for development
echo "# Android Development Environment" >> ~/.bashrc
echo "export ANDROID_HOME=~/android-sdk" >> ~/.bashrc
echo "export PATH=\$PATH:\$ANDROID_HOME/platform-tools" >> ~/.bashrc
echo "export GRADLE_OPTS=\"-Dorg.gradle.daemon=false -Xmx2g\"" >> ~/.bashrc

# Reload shell configuration
source ~/.bashrc

# Verify workspace setup
pwd
ls -la
echo "JAVA_HOME: $JAVA_HOME"
```

**Storage Path Guidance**:
- **Termux Internal**: `~/workspace/` (recommended for active development)
- **Shared Storage**: `~/storage/shared/` (accessible from Android file managers)
- **External SD**: `~/storage/external-1/` (if SD card is present)

## Step 9: Final Verification

```bash
# Verify all installations
echo "=== Installation Verification ==="
git --version
java -version
gh --version
wget --version

echo "=== Environment Variables ==="
echo "JAVA_HOME: $JAVA_HOME"
echo "PATH: $PATH"

echo "=== SSH Configuration ==="
ssh-add -l

echo "=== Git Configuration ==="
git config --global --list | head -5

echo "=== Workspace Ready ==="
pwd
ls -la ~/workspace/android-projects/
```

## Termux Limitations Checklist

**Memory and Performance**: Termux runs within Android's memory constraints, typically limited to 2-4GB RAM allocation. Gradle builds should use `-Xmx2g` maximum heap size to prevent out-of-memory errors. The Gradle daemon should be disabled (`-Dorg.gradle.daemon=false`) to conserve memory between builds.

**Storage and File System**: Termux operates in a containerized environment with limited access to Android's full file system. While `termux-setup-storage` provides access to shared storage directories, file permissions and symbolic links may behave differently than standard Linux systems. Android's scoped storage restrictions (API 30+) can limit file access patterns.

**Development Tools**: Termux cannot run Android emulators due to nested virtualization limitations and lacks direct access to hardware debugging interfaces. ADB (Android Debug Bridge) functionality is limited when running on the same device being debugged. Native development tools and some Java libraries may have architecture-specific compatibility issues on ARM64 Android systems.

**Network and Process Management**: Background processes may be terminated by Android's battery optimization and app standby modes. SSH agents and long-running development servers should be monitored for unexpected termination. Network operations may be subject to Android's network security policies and battery optimization restrictions.

---

*Setup commands verified for Termux on Android 15 (Samsung Galaxy S24 Ultra)*