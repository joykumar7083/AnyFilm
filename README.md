# NanoBox

A community-customized Android entertainment app built with Kotlin, Jetpack Compose, Material 3 and Media3.

## Brand
- App name: NanoBox
- Developer: YUTA 複
- Developer website: https://yutadev.cv
- Telegram: https://t.me/yuta_005
- Visual direction: premium navy and electric-blue, clean cards, restrained motion and responsive layouts.

## App capabilities
The project includes a multi-provider entertainment experience and existing modules for:
- Movie, series and anime discovery through configured providers
- Home hero carousel, trending shelves and category browsing
- Search, filters, title details and watchlist
- Continue-watching and local playback history
- Media3 video playback, fullscreen, subtitles, audio/quality controls and picture-in-picture support where available
- Download manager and offline playback
- Music browsing and background playback
- Live TV / live sports modules where supported by the configured sources
- Provider selection and settings
- Local preferences and Room-based persistence
- Notifications and update-check UI
- Cast integration where supported by the device
- Developer profile with website and Telegram shortcuts

## Performance and design goals
- Lazy lists and image loading/caching
- Lightweight transitions and limited continuous animation
- Avoid unnecessary blur, oversized effects and expensive recomposition
- Adaptive layouts for phones and landscape playback
- Reduced-motion / low-performance behavior should be preferred over decorative effects

Feature availability depends on provider uptime, API compatibility, device support and applicable content rights. This project does not guarantee that every third-party stream or source will always work.

## Build
Open the project in Android Studio or run:

```bash
./gradlew assembleDebug
```

Debug APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## License and upstream notices
This repository is distributed under the MIT License. The original copyright and license notice is retained in [LICENSE](LICENSE), as required by that license. NanoBox branding and developer links do not imply ownership of upstream code or third-party services.
