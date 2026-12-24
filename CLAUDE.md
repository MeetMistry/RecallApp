# Project Rules (Android + AI Sandbox)

## Stack & Commands
- Kotlin + Jetpack Compose + Material 3 + Coroutines/Flow + Room + Hilt
- Build check: `./gradlew assembleDebug`
- Unit tests: `./gradlew testDebugUnitTest`
- Keep Gradle version catalog (`libs.versions.toml`) changes minimal and explain why.

## Architecture Conventions
- Unidirectional data flow: UI -> ViewModel (StateFlow<UiState>) -> UseCase/Repository -> AI Provider
- All AI engines sit behind an `AiEngine` interface so we can swap On-Device / LiteRT / Cloud / Fake easily.
- Never leak `GenAiException` or raw JSON strings into Composables; map to sealed `UiState`.
- Handle `CancellationException` properly—never swallow it in generic `catch (e: Exception)`.

## Compose Rules
- Stateless UI Composables where possible; hoist state to the screen/ViewModel.
- Provide `@Preview` with fake state for every new screen.
- Avoid heavy allocations or sorting inside Composable bodies.

## Verification
- After edits, run `./gradlew testDebugUnitTest` and report exact failures before finishing.