# Mars Photos App

An Android learning project demonstrating remote API consumption and image presentation through a Jetpack Compose grid.

## Implemented features

- Fetch a list of photos from a remote API using Retrofit.
- Represent loading, success and network-error states in the ViewModel.
- Render images in an adaptive grid using Coil.
- Use HTTPS image URLs in the image-loading layer.

## Technical approach

- **Kotlin and Jetpack Compose:** reactive UI and Material 3 layout.
- **Retrofit and OkHttp:** HTTP requests.
- **Kotlin serialization:** JSON mapping.
- **Coroutines and ViewModel:** lifecycle-aware asynchronous operations.
- **Coil:** remote image display.

This is an educational API integration project. The remote service must be available and Internet access is needed. A direct API connection failure is handled in the UI; additional error handling and retry controls are potential improvements.

## Run locally

1. Clone the repository and open it in Android Studio.
2. Install Android SDK 36 and sync Gradle.
3. Select an emulator or device (API 24+) with Internet access.
4. Run the app module.

A fresh build and runtime test were not performed for this documentation update.

## Portfolio focus

API integration, JSON processing, HTTP networking, asynchronous application design and user-facing error handling.
