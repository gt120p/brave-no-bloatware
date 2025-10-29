# Brave Browser Custom Build Configuration

This document outlines the configuration required to build a custom version of the Brave browser from source for Windows and Android with the following features disabled:
*   Brave Rewards / BAT token system
*   Crypto wallet (Brave Wallet)
*   Brave News
*   Brave VPN/Firewall features
*   Tor integration
*   IPFS support

The Brave build process uses the Chromium GN (Generate Ninja) build system, with feature flags primarily controlled by GN arguments. These arguments can be set in a `.env` file within the `brave-core` repository, or passed directly to the `gn gen` command. Setting the corresponding GN argument to `false` will disable the feature.

## 1. Required GN Arguments to Disable Features

The following GN arguments must be set to `false` to disable the requested features:

| Feature | GN Argument to Disable | Value | Notes |
| :--- | :--- | :--- | :--- |
| Brave Rewards | `enable_brave_rewards` | `false` | Disables the Rewards system and BAT integration. |
| Crypto Wallet | `enable_brave_wallet` | `false` | Disables the built-in Brave Wallet (Web3). |
| Brave News | `enable_brave_news` | `false` | Disables the Brave News feature. |
| Brave VPN | `enable_brave_vpn` | `false` | Disables the Brave VPN/Firewall features. |
| Tor Integration | `enable_tor` | `false` | Disables the Private Window with Tor feature. |
| IPFS Support | `enable_ipfs` | `false` | Disables the built-in IPFS support. |

## 2. Build Instructions (Simulated)

The actual build process is complex and resource-intensive (requiring over 60GB of disk space and many hours), so the following steps are provided as the definitive configuration for your custom build.

### A. Initial Setup (Prerequisites)

1.  **Install Prerequisites:** Install all necessary tools for building Chromium/Brave for your target platforms (Windows and Android). This includes:
    *   `depot_tools`
    *   Visual Studio (for Windows)
    *   Android NDK and SDK (for Android)
    *   Node.js (for Brave's custom build scripts)

2.  **Clone Repositories:**
    ```bash
    git clone https://github.com/brave/brave-browser
    cd brave-browser
    npm install
    npm run init
    ```

### B. Configuration for Windows (Desktop)

To configure the Windows build, you need to create or modify the GN arguments file. The most straightforward way is to use the `gn args` command in the `src/out/Default` directory (or your chosen output directory) after running `npm run init`.

1.  **Generate GN Args:**
    ```bash
    # Navigate to the brave-browser directory
    cd brave-browser
    # Run the setup script for your platform (Windows in this case)
    npm run sync -- --target_os=win
    # Generate the build files and open the args editor
    gn gen out/brave_win_custom
    ```

2.  **Edit `args.gn`:** When the editor opens, add the following lines to the `args.gn` file:
    ```gn
    # Target OS and CPU
    target_os = "win"
    target_cpu = "x64"

    # Disable Bloatware Features
    enable_brave_rewards = false
    enable_brave_wallet = false
    enable_brave_news = false
    enable_brave_vpn = false
    enable_tor = false
    enable_ipfs = false

    # Other recommended settings for a clean build
    is_debug = false
    is_official_build = true
    # Set to a dummy value to avoid errors related to official build keys
    brave_services_key = "dummy_key_to_satisfy_build"
    ```

### C. Configuration for Android

The Android build process is similar but requires specifying `target_os="android"`.

1.  **Generate GN Args:**
    ```bash
    # Navigate to the brave-browser directory
    cd brave-browser
    # Run the setup script for Android
    npm run sync -- --target_os=android
    # Generate the build files and open the args editor
    gn gen out/brave_android_custom
    ```

2.  **Edit `args.gn`:** When the editor opens, add the following lines to the `args.gn` file:
    ```gn
    # Target OS and CPU
    target_os = "android"
    target_cpu = "arm64" # Or "arm" for 32-bit

    # Disable Bloatware Features
    enable_brave_rewards = false
    enable_brave_wallet = false
    enable_brave_news = false
    enable_brave_vpn = false
    enable_tor = false
    enable_ipfs = false

    # Other recommended settings for a clean build
    is_debug = false
    is_official_build = true
    # Set to a dummy value to avoid errors related to official build keys
    brave_services_key = "dummy_key_to_satisfy_build"
    ```

## 3. Final Build Step

After configuring the `args.gn` file for your target platform, you would run the build command:

```bash
# For Windows:
autoninja -C out/brave_win_custom brave

# For Android:
autoninja -C out/brave_android_custom brave_apk
```
