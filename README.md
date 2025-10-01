# Google Maps Test - Maestro PoC

This project contains a Maestro test automation for the Google Maps Android application. The test demonstrates automated address searching functionality.

## Prerequisites

Before running this test, ensure you have the following installed:

### 1. Maestro Desktop Client
- Download and install Maestro from [maestro.mobile.dev](https://maestro.mobile.dev/)
- Maestro is a mobile UI testing framework that allows you to automate mobile app interactions
- Follow the installation instructions for macOS:
  ```bash
  curl -Ls "https://get.maestro.mobile.dev" | bash
  ```

### 2. Android Studio
- Download and install [Android Studio](https://developer.android.com/studio)
- Set up Android SDK and ADB (Android Debug Bridge)
- Ensure you have an Android emulator configured or a physical Android device connected
- Google Maps app must be installed on the target device/emulator

## Test Description

### What the test does:
The `FindLocation.yaml` test automates the following workflow in Google Maps:

1. **Launch Google Maps** (`com.google.android.apps.maps`) with a clean state
2. **Skip initial setup** by tapping "Skip" button
3. **Access search functionality** by tapping "Search here"
4. **Load address data** from `adress.js` script which provides:
   - Street: "veldkant 33 b"
   - Municipality: "2020 Kontich"
5. **Input address** by typing the complete address string
6. **Select search result** by tapping on the address
7. **Verify result** by asserting the address is visible on screen
8. **Clean up** by stopping the app

### Files included:
- `FindLocation.yaml` - Main Maestro test flow
- `adress.js` - JavaScript file containing address data used by the test

## Running the Test

1. **Start your Android device/emulator** and ensure Google Maps is installed
2. **Navigate to this directory** in your terminal:
   ```bash
   cd /path/to/googleMaps
   ```
3. **Run the Maestro test**:
   ```bash
   maestro test FindLocation.yaml
   ```

## Test Location
The test searches for an address in **Kontich, Belgium** (veldkant 33 b, 2020 Kontich), demonstrating location search functionality in the Google Maps application.

## Notes
- Ensure your device/emulator has internet connectivity for Google Maps to function properly
- The test assumes Google Maps is already installed on the target device
- Make sure ADB is properly configured and your device is detected by running `adb devices`