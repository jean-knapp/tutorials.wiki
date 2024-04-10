# Privacy Guide

## Introduction

This guide outlines basic security practices aimed at enhancing your privacy when using digital devices. An emphasis is placed on the importance of using Free and Open Source Software (FOSS), as it is not only free but also open for auditing, making it more secure than proprietary software.

## Basic Security Rules

1. **Use FOSS**: Always opt for Free and Open Source Software. It's auditable, and vulnerabilities are more likely to be discovered and fixed. Don't trust proprietary software like WhatsApp, Telegram, Signal, or others promoted by government agencies or corporations.

2. **Avoid App Store Installations**: Installing software directly from Google Play or Apple's App Store could allow these companies to push updates or backdoors to your device without your consent.

## Typing

### Overview

Using the default keyboards on Android or iOS devices compromises your privacy. These keyboards, akin to having a keylogger, transmit your typing data to companies like Google, Microsoft, and Apple. It's essential to start your privacy journey by switching to a FOSS keyboard.

### Recommended Keyboard: Florisboard

- **Installation**:
  - Navigate to the [Florisboard Release Page](https://github.com/florisboard/florisboard/releases/latest).
  - Under the Assets section, download the `florisboard-XXX-release.apk` file and install it on your device.

- **Initial Setup**:
  1. Open Florisboard.
  2. Click on "Open System Settings" and enable Florisboard.
  3. Click "Switch Keyboard" and select Florisboard.
  4. Click "Start Customizing".

### Configuration Tips

#### Theme - Dracula Theme

For users who prefer a dark theme:

- Download the [Dracula Theme Zip File](https://github.com/dracula/florisboard/archive/master.zip).
- Extract and import the `dracula.flex` file into Florisboard under "Theme" settings:
  - Change "Theme mode" to "Always night".
  - Press on "Manage installed themes".
  - Press "Import" and select the extracted file.
  - Choose "Dracula Theme" under the night theme menu.

#### Keyboard Settings

- Disable sounds and vibrations:
  - Navigate to `Keyboard > Key press > Sounds & Vibration`.
  - Disable "Key press sounds" and "Key press vibration".

#### Glide Typing

- Enable glide typing:
  - Go to `Gestures & Glide typing`.
  - Enable "Glide typing".
  - Note: Only English gliding is supported in versions older than 0.4.0.

#### Language Settings

- Add and configure languages:
  - Navigate to `Languages & Layouts`.
  - Click "Add subtype", select your languages, and save.
  - The system will display your subtypes for easy selection and saving.

#### Advanced Settings

- Enable "Force private mode" to further enhance privacy.

### Finishing Up

With these settings, major corporations like Google and Apple should no longer be able to track your keystrokes through the keyboard application, significantly enhancing your privacy.

