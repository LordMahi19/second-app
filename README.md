# Quick App Launcher

Quick App Launcher is a simple Android application built as an educational example to demonstrate the core concepts of Android Activities and Intents.

## Features

- **Explicit Intents**: Demonstrates how to navigate between multiple screens (Activities) within the same application. Passes data (`"HELLO WORLD!"`) from the main activity to a second activity.
- **Implicit Intents**: Demonstrates how to launch external applications on the Android device. Features a button that checks for an available web browser and uses it to open a specific URL.
- **Package Visibility**: Includes modern Android 11+ `<queries>` in the manifest to securely detect installed browsers.

## Prerequisites

- [Android Studio](https://developer.android.com/studio) (Latest version recommended)
- Android SDK (API Level 21+ / Android 5.0 Lollipop or higher)

## Installation Instructions

1. **Clone or Download the Project**
   Download the source code to your local machine.

2. **Open the Project in Android Studio**
   - Launch **Android Studio**.
   - Select **Open an existing Android Studio project** (or **File > Open** if you already have a project open).
   - Navigate to the `SecondApp` directory and select it.
   - Click **OK**.

3. **Sync Project with Gradle Files**
   Android Studio will automatically begin syncing the project and downloading necessary Gradle dependencies. Wait for the process to finish (you can see the progress at the bottom of the Android Studio window).

4. **Run the App**
   - Connect an Android device to your computer via USB (ensure USB debugging is enabled), or set up an **Android Virtual Device (AVD)** using the AVD Manager in Android Studio.
   - Select your target device from the drop-down menu in the toolbar.
   - Click the **Run** button (the green play icon) or press `Shift + F10` (Windows/Linux) or `Control + R` (macOS).
   - The app will build and automatically launch on your device/emulator.

## Usage

- **Second Activity Button**: Click this button to navigate to the second screen. You will see the text "HELLO WORLD!" which was passed from the first screen. You can click the "Back to Main" button to return.
- **Google Button**: Click this button to launch your device's default web browser and navigate to `http://www.google.com`.
