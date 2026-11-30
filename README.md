# Voice SDK for Android

This repository hosts the released 8x8 Voice SDK for Android as a Maven repository, in
[`releases/`](releases). No login is needed to download it.

Add the repository to your `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://github.com/8x8/voice-sdk-releases-android/raw/master/releases/")
            content { includeGroup("com.eght") }
        }
    }
}
```

and the SDK to your app's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.eght:voice-sdk-android:1.0.0")
}
```

`voice-sdk-android` brings in `call-sdk-android`, `sip-sdk-android` and `logger-sdk-android`
by itself. See the [Releases](https://github.com/8x8/voice-sdk-releases-android/releases) for
what changed in each version, and the
[documentation](https://developer.8x8.com/connect/docs/overview) for setting up and
integrating the Voice SDK in your own application.

The sample app now lives in
[8x8/voice-sdk-sample-app-android](https://github.com/8x8/voice-sdk-sample-app-android).

Please refer to the [API License](API-LICENSE.md) and [SDK License](SDK-LICENSE.md) for the
license information.
