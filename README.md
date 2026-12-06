# joyose-rs

Rust core + Android shell for inspecting and editing the Xiaomi Joyose cloud
configs found in `JoyoseMod_v2_5_20_PeaceModss.apk`.

    core/     joyose-core: IO-free parser/editor (serde). `cargo test` runs on the host.
    jni/      joyose-jni:  cdylib exposing core::api over JNI (dev.joyoserust.Native).
    android/  Kotlin shell: device picker, edit one value, show diff, export JSON.

Build the app: install the Android SDK + NDK 26, `rustup target add aarch64-linux-android
armv7-linux-androideabi x86_64-linux-android`, then `cd android && gradle assembleDebug`
(the rust-android-gradle plugin runs cargo for you).

Not included: the encrypted per-game GPU profiles, the TFLite model and Xiaomi's native
libraries. This app edits configs; it cannot install them into the real Joyose service,
which needs system privileges.
