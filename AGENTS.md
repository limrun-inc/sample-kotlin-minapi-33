# AGENTS

For testing the app, always use the `lim` CLI which provides remote Android Emulator
through `adb` tunnel.

Install `lim`:
```bash
npm install -g lim
```

Ensure `LIM_API_KEY` exists either as environment variable or in `.env` files.

## Build and run with Limrun

Build and run this app with the `lim` CLI, not a local Gradle build, Android Studio, or a
local emulator. The application ID is `com.limrun.samplekotlin33`.

Build the debug APK on a remote Gradle sandbox, create an emulator, and attach it so each
build installs and launches there:

```bash
lim gradle build .
lim android create
lim gradle attach-emulator <android-instance-id>
```

`lim android create` prints the instance ID. Delete the emulator when you finish, with
`lim android delete <android-instance-id>`.

## Development flow

Once you have an APK file, you can get an emulator from Limrun:

```bash
lim android create
```
This will start the `adb` tunnel automatically. Also, it will return a signed stream URL
that you can open in the browser to or tell user to open in their browser to stream the
Android screen.

You can install your APK with the following command:
```bash
lim android install-app <path to apk file>
```

For quick tests, you can use `lim android` commands like tapping, screenshots, element tree etc.

While testing, you can trigger recording of the Android screen:
```bash
lim android record start
```

Once the test is completed, you can have it written to a file you can show to user or upload:
```bash
lim android record stop -o recording.mp4
```

See what's available with `lim android --help`
