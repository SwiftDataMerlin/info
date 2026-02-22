# ReachMe Android App

Native Android application for ReachMe - an urgent messaging system with attention-getting features.

## Architecture Overview

ReachMe is an alerting system with 4 main components:
- **server1**: Node 18+/Express backend (REST APIs, admin panel, serves userWeb SPA).
- **userWeb**: Vue 3 + Vite SPA (user-facing web app).
- **android**: Native Compose Android app (main ReachMe client, API 31+).
- **anPoller**: Companion Android app (foreground polling service for Android 12+).

All build modes for Android use a **1-thread/CPU limit** (energy-efficient mode) to prevent overheating.

## Quick Start

```bash
# Build debug APK
./build.sh d

# Build production APK (CPU-friendly mode)
./build.sh

# Build release AAB for Play Store
./build.sh p
```

## Build Options

| Option | Description |
|--------|-------------|
| `d` | Debug APK (fast iteration) |
| `a` | Release APK (non-debug) |
| `r` | Release AAB (Play Store) |
| `p` | Production AAB (CPU-friendly, Play Store) |
| `c` | Clean build |
| `o` | Online mode (fetch dependencies) |
| `m` | Minified (R8 obfuscation) |

Examples:
```bash
./build.sh d         # Debug APK
./build.sh d o       # Debug APK, online mode
./build.sh p c m     # Production AAB, clean, minified
```

## Key Features

### Background Polling
Background checks run every **5 minutes 15 seconds** (minimum user-configurable, default paused). Polling relies on **Exact Alarm** + **WorkManager** fallback.

### "Pop Screen" Notifications
Urgent messages trigger a "Pop Screen" even if the app is in the background.
- **Full Screen Intent**: Standard Android alarm behavior (requires "Turn screen on" permission).
- **Overlay Window**: Special pop-up that draws over other apps (requires "Display over other apps" permission).

### Password Protection
Public ReachMe URLs can be password-protected.
- Lock icon (🔒) in lists indicates protection.
- Passwords can be required even for shared users.

### Startup Version Check
The app checks for updates on startup via `/api/public/app/version`. Users are prompted to update via Play Store if their version is below the minimum requirement.

## Assets & Resources

Android resource files in `res/` must be **lowercase only** (a-z), numbers (0-9), and underscores (_).

| Type | Native Android Location | Notes |
|------|-------------------------|-------|
| Sounds | `res/raw/*.mp3` | Alarm audio files |
| Images | `res/drawable/*.png` | Icons and graphics |
| Fonts | `res/font/*.ttf` | Custom typography |

## Signing Configuration

Each developer can use their own keystore without sharing production keys.

### Environment Variables

| Variable | Description |
|----------|-------------|
| `REACHME_KEYSTORE_PATH` | Path to your keystore file |
| `REACHME_KEYSTORE_PASS` | Keystore password |
| `REACHME_KEY_ALIAS` | Key alias name |
| `REACHME_KEY_PASS` | Key password (optional, defaults to keystore pass) |

### Setup for New Developers

1. **Generate a new keystore:**
   ```bash
   keytool -genkey -v -keystore ~/my-dev-key.jks \
       -keyalg RSA -keysize 2048 -validity 10000 -alias mydevkey
   ```

2. **Create your signing config:**
   ```bash
   cp signing.env.sample ~/.reachme_signing.env
   ```

3. **Edit `~/.reachme_signing.env`:**
   ```bash
   export REACHME_KEYSTORE_PATH="$HOME/my-dev-key.jks"
   export REACHME_KEYSTORE_PASS="your_password"
   export REACHME_KEY_ALIAS="mydevkey"
   ```

4. **Build:**
   ```bash
   ./build.sh d
   ```

## Google Sign-In Setup

For Google Sign-In to work, each developer must add their SHA-1 fingerprint to Firebase.

### Get Your SHA-1

```bash
keytool -list -v -keystore $REACHME_KEYSTORE_PATH -alias $REACHME_KEY_ALIAS
```

Look for the `SHA1:` line in the output.

### Add to Firebase Console

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Select the ReachMe project
3. Go to **Project Settings** → **Your apps** → Android app
4. Click **Add fingerprint**
5. Paste your SHA-1 fingerprint
6. Download the updated `google-services.json`
7. Replace `android/app/google-services.json`

## Prerequisites

- **JDK 17+**: `sudo apt install openjdk-17-jdk`
- **Gradle 8.2.x**: See [Gradle setup](#gradle-setup)
- **Android SDK**: Platform 35, Build-tools 35.0.0

### Gradle Setup

> ⚠️ This project requires Gradle 8.2.x (NOT 8.14.3 or newer)

**Option A - SDKMAN (Recommended):**
```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install gradle 8.2.1
```

**Option B - Manual:**
```bash
wget https://services.gradle.org/distributions/gradle-8.2.1-bin.zip
sudo mkdir /opt/gradle
sudo unzip -d /opt/gradle gradle-8.2.1-bin.zip
echo 'export PATH=/opt/gradle/gradle-8.2.1/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

## Project Structure

```
android/
├── app/
│   ├── src/main/
│   │   ├── java/com/sel2in/reachme/
│   │   │   ├── auth/           # Google Sign-In
│   │   │   ├── core/           # Services, receivers
│   │   │   ├── data/           # API, DataStore
│   │   │   ├── ui/             # Compose screens
│   │   │   └── utils/          # Helpers, logging
│   │   └── res/                # Resources
│   └── google-services.json    # Firebase config
├── build.sh                    # Build script
├── signing.env.sample          # Signing config template
├── version.txt                 # App version
└── versionCode.txt             # Auto-incremented build number
```

## FCM Token Registration

Firebase Cloud Messaging (FCM) tokens are used for push notifications to deliver ReachMe alerts instantly.

### Token Flow

1. **Token Generation**
   - Firebase SDK generates token on first app install
   - Token can refresh anytime (Firebase's decision)
   - `onNewToken()` in `ReachMeFirebaseMessagingService` is called

2. **Token Storage**
   - Token saved locally in DataStore
   - If user is logged in, automatically sent to server
   - If not logged in, queued for next login

3. **Post-Login Registration**
   - **Dual-send strategy**: Token sent twice after login (2s + 5s delays)
   - Ensures server receives token even if network flaky
   - Each send tracked separately (slot 1 & slot 2)
   - Status persisted in DataStore

4. **Retry Mechanism (Robust)**
   - **Per-send retries**: Up to 3 attempts per slot, 1s exponential backoff
   - **App restart retry**: If both slots failed, retries on next app start
   - **Manual retry**: Users can tap "Register FCM Token" in Controls screen
   - **Error display**: Persistent error message shown until success
   - **Non-retryable errors**: 400/401/403 fail immediately (auth issues)

5. **Token on Logout**
   - FCM token is **CLEARED** from local storage
   - Server invalidates the token on logout endpoint
   - On next login (same or different user), new token is registered
   - Old token becomes invalid and won't receive messages

6. **Token on Re-login**
   - If same token exists locally, re-registered with new user session
   - If token refreshed by Firebase, new token sent
   - Dual-send strategy applies to ensure registration

### Code Locations

- **Registration Manager**: `core/fcm/FcmRegistrationManager.kt` - Handles retries with exponential backoff
- **Messaging Service**: `core/fcm/ReachMeFirebaseMessagingService.kt` - Receives tokens & messages
- **Login Integration**: `ui/login/LoginViewModel.kt` - Triggers dual-send on login
- **App Startup Retry**: `ReachMeApplication.kt` - Retries failed registrations
- **Manual Trigger**: `ui/controls/ControlsViewModel.kt` - Manual registration button

### Troubleshooting FCM

If FCM token registration fails:
1. Check network connectivity
2. Look for "FCM sending failed..." error in app
3. Navigate to **Controls** screen
4. Tap **"Register FCM Token"** button
5. Check logs: `./logs.sh` or in-app logs from Settings2

FCM token errors are logged with `[FCM]` prefix in file logs.

## Log Management

### Log Files
- **Location**: `getExternalFilesDir(null)/reachme_log.txt`
- **Format**: `[yyyy-MM-dd HH:mm:ss.SSS] [TAG] message`
- **Max size**: 5MB current + 5MB backup (10MB total)
- **Auto-rotation**: When current exceeds 5MB, becomes backup

### Clearing Logs
Navigate to **Settings2** → **Logs section** (bottom):
- **"Clear All Logs"** - Deletes all log entries
- **"Clear Logs > 2 Days Old"** - Prunes entries older than 48 hours, keeps recent logs

Log pruning is safe - unparseable lines are preserved to avoid data loss.

## Troubleshooting

### "No Google accounts available" Error
This usually means SHA-1 fingerprint mismatch. See [Google Sign-In Setup](#google-sign-in-setup).

### Build Fails with Signing Error
Ensure your `~/.reachme_signing.env` has correct paths and passwords.

### Offline Build Fails
Run with online mode to fetch dependencies: `./build.sh d o`