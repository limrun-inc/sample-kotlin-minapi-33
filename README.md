# Kotlin sample (minimum API 33)

A Jetpack Compose Android app with `minSdk` 33 that you build on a remote Gradle sandbox and
run on a cloud Android emulator with [Limrun](https://limrun.com). You need no Android SDK,
JDK or emulator on your machine.

The application ID is `com.limrun.samplekotlin33`.

## Setup

Get an API key from [Limrun Console](https://console.limrun.com), then install the `lim` CLI:

```bash
npm install --global lim
export LIM_API_KEY=lim_...
```

## Build and run with Limrun

Run these commands from the repository root.

```bash
lim gradle build .
lim android create
lim gradle attach-emulator <android-instance-id>
```

`lim gradle build .` syncs the project and runs `assembleDebug` with the Gradle wrapper.
`lim android create` prints the emulator's instance ID and a URL where you can watch its
screen. The attach installs and launches the latest APK, and every later successful build
installs the same way.

## Check the app

The screen shows the text `Hello Android!`.

```bash
lim android find-element --text "Hello Android!" --json
lim android screenshot ./home.png
lim android app-log com.limrun.samplekotlin33 --tail 50
```

Delete the emulator when you finish, with `lim android delete <android-instance-id>`.

## Local build

With the Android SDK installed, build the same APK with `./gradlew assembleDebug`.

## Docs

See [Build with Gradle](https://docs.limrun.com/android/build-with-gradle) and
[Run an Android emulator](https://docs.limrun.com/android/run-emulator).
