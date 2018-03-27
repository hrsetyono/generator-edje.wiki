**This guide is for Windows 10 and Android app**

Cordova / Phonegap is a tool to convert HTML into Mobile app. Here's how to install it in your Windows machine:

## Required Software

1. Install [Android Studio](https://developer.android.com/studio/index.html).
1. Install [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Choose the latest one.

## Android Studio Setup

1. Open Android Studio and you'll be prompted to install SDK version. My preferences is all above Android 5.0
1. Open Settings > Install Jetbrain Plugins (button at bottom) > Search "Phonegap" > Install
1. Restart Android Studio

## Project Setup

1. Open your project in command line, type `cordova platform add android`.
1. Then type `cordova prepare android`.
1. Go to the newly created `/platforms/android/` Create a new file named "build-extras.gradle" and put these codes:

    ```
    configurations.all {
        resolutionStrategy {
            force 'com.android.support:support-v4:27.1.0'
        }
    }
    ```

1. Finally, compile your project by running `cordova build android` in root directory.
1. You will find your APK file in `/platforms/android/build/outputs/apk`. Use the **debug** and **arm** APK unless you use x86 phone like from 2016 Asus.
1. Everytime you made changes, you need to run `cordova build android` again.

If you want to run it from Android Studio, follow the steps below. I assume you have already set an emulator or enable debugging-mode on your real device.

1. Open Android Studio, Go to **File > New > Import Project**. Select `/platforms/android/build.gradle` and import it.
1. Turn on emulator or connect your device to your computer.
1. Go to *Run > Run android**.
1. Done, your app will appear in the emulator or your connected device.