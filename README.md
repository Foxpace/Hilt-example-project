<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Hilt in Jetpack Compose icon">
</p>

<h1 align="center">Hilt in Jetpack Compose</h1>

<p align="center">
  Inject a settings repository and a mail client into a ViewModel.
</p>

<p align="center">
  <img alt="Android API 24+" src="https://img.shields.io/badge/Android-API%2024%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

How does Hilt choose an implementation when a constructor asks for an interface? The onboarding flow needs saved settings, and the mail action needs an Android context. This sample uses `@Binds` for the first dependency and `@Provides` for the second.

## Try it

Install Android SDK Platform 35. Use a device or emulator running API 24 or later.

```sh
sh gradlew :app:installDebug
```

Open the app, finish onboarding, then close and reopen it. Follow the saved flag from the ViewModel back to its injected repository. Compare that binding with the provider that builds the mail client.

## Where to look

- [IntroDi.kt](app/src/main/java/com/tomasrepcik/hiltexample/intro/IntroDi.kt) declares both modules in `ViewModelComponent`.
- [AppViewModel.kt](app/src/main/java/com/tomasrepcik/hiltexample/app/AppViewModel.kt) consumes the interfaces and handles onboarding and mail events.

[Read the original tutorial](https://medium.com/@tomas-repcik/dependency-injection-with-hilt-in-android-development-e23fc636d65c)
