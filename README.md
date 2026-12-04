# ON Mobile

Android app (Kotlin + Jetpack Compose) for the ON protocol: capture camera/microphone/screen and publish as an ON source over the network.

## Build

```bash
JAVA_HOME="/path/to/jdk-17" ./gradlew :app:assembleDebug
```

Requires Android SDK (compileSdk 34) and NDK 26+.
