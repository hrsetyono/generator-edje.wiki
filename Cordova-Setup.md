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

1. Open your project in command line, type `cordova platform add android`. It will create **node_modules** folder inside your project.
1. Then type `cordova prepare android` and finally type `cordova build android`.
1. In Android Studio, Go to **File > New > Import Project**. Select `/platforms/android/build.gradle` and import it.
1. Wait for it to compile and click *Run > Run android**.
1. Done, your app will appear in the emulator or your device if connected via cable. You can also find the APK in `platforms\android\build\outputs\apk`