
### Requirements

TODO REVIEW THIS NOTE (as I can't do PR on this due to [#621](https://github.com/paritytech/parity-signer/issues/621) ): {

- `rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android`

}

- `node.js` ( `>=10`)
- `yarn` (tested on `1.6.0`)
- `rustup` (tested on `rustup 1.21.0`)
- `rustc` (tested on `rustc 1.41.1`,  from 1.42.0 rust [dropped 32-bit apple target support](https://blog.rust-lang.org/2020/01/03/reducing-support-for-32-bit-apple-targets.html))
- `cargo` (tested on `cargo 1.41.0`)
- `cocoapods` (`$ sudo gem install cocoapods`)
- `android_ndk` (tested on `r21`, can be downloaded [here](https://developer.android.com/ndk/downloads))
- `Android Studio` (only for Android, tested on `Version 3.3`)
- `Xcode` (only for iOS, tested on `Version 11.3.1 (9F2000)`)
- `$NDK_HOME` envarionment variable set to ndk home directory (eg. `/usr/local/opt/android-ndk`)
- `$JAVA_HOME` envarionment variable set to java home directory (eg. `/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home`)
- `$ANDROID_HOME` environment variable set to Android SDK directory (eg. `/home/your_username/Android/Sdk`)*.

\* It's recommended to install **Android Studio** and use that to install the necessary build tools and SDKs for the Android version you want to test on. It's also the best way to test in the emulator. 

### Setup

    ```
    ./scripts/init.sh

    echo "ndk.dir=$NDK_HOME" > android/local.properties
    echo "sdk.dir=$ANDROID_HOME" >> android/local.properties
    ```

### Run 

- Install Dependencies

    ```
    yarn
    cd ios && pod install && cd ..
    ```   

- Start React Native server with increased heap to prevent out of memory error

    ```
    yarn start
    ```

Then:
 
- iOS

    ```
    yarn run ios
    ```

- Android

    ```
    yarn run android
    ```


### Generate Android Unsigned APK

1. `yarn install` to install all the related dependencies.
2. `yarn build-rust:android` to build the Rust part for android.
3. `cd android && ./gradlew assemblyRelease` for generating unsigned apk.