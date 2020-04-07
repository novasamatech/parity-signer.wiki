### "No dimension set for key window" on Android < 5.0

This error should be accompanied with `error: closed` in terminal when deploying the debug version of the signer on a device that runs Android older than 5.0. It happens because the Android API does not support the reverse proxy that would allow the phone to communicate with the debug server on your computer.

A suitable workaround is to run both devices on the same WiFi and use your local WiFi IP address. Check your WiFi settings for your local IP address (eg. `192.168.1.42`), then, while having the app open on the phone (either on error page or blank screen) run a command in terminal:

```
adb shell input keyevent 82
```

(You can find `adb` binary in your local Android SDK folder under `platform-tools`, eg. `/home/your_username/Android/Sdk/platform-tools`)

This should open a menu on the device. In that menu go to `Dev Settings` > `Debug server host & port for device`, and enter your local IP address with port 8081 (eg. `192.168.1.42:8081`). Restart the app, the error should disappear.

### Upgrading NDK from `r13b` to `r19`

1. [Download NDK `r19`](https://developer.android.com/ndk/downloads/), unpack it in a convenient location.
2. Update your `NDK_HOME` env variable to the absolute path of the NDK directory.
3. Edit `./android/local.properties` so that `ndk.dir` points to the absolute path to the NDK directory.
4. Remove old NDK build with `rm -rf ./NDK`.
5. Build the new NDK with `./create-ndk-standalone.sh`.

### Cannot run after upgrade to latest codebase

1. `yarn clean`
2. `yarn install`
3. `cd ios && pod install && cd ..`
4. delete app on device
5. `yarn start --reset-cache`

#### build on iOS
6. in Xcode (be sure to open with `./ios/NativeSigner.xcodeworkspace` file), clean build with `shift + command + K`
7. `yarn run ios`

#### build on Android
6. clean build with `cd android && ./gradlew clean && cd ..`
7. `yarn run android`

### E2E Tests fail or timeout unexpectedly
1. erase simulator data on iOS Simulator with `Device` -> `Erase all content and settings`
2. `yarn clean && yarn`
3. `yarn start --reset-cache`
4. build & run as above

### Can't build the rust part or start `./setup_mac.sh`
If shell has this error:
```shelll
error: component 'rust-std' for target 'armv7-apple-ios' is unavailable for download for channel stable
```
Please switch rustup toolchains to version `1.41.1` with `rustup default 1.41.1` since from 1.42.0 rust [dropped 32-bit apple target support](https://blog.rust-lang.org/2020/01/03/reducing-support-for-32-bit-apple-targets.html)), the latest version for building ios target is 1.41.1.