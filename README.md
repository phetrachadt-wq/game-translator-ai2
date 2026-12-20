# Game Translator AI (starter)

Android starter project for a Lao/Thai game-screen translator.

## Current status
This is a starter UI/build project, **not a finished translator APK**. It currently provides:
- Lao/Thai target-language selector
- Translation text display area
- Text-to-speech button

The screen-capture/OCR pipeline and floating overlay are not implemented yet. They need a follow-up development step and testing on the target Android device. Do not assume the capture button currently extracts game text.

## Build
Open this project in Android Studio, or upload the complete repository to GitHub and run the included Actions workflow. The output APK is at `app/build/outputs/apk/debug/app-debug.apk`.

## Important
Translation service/API and OCR support for Lao need to be selected and tested before release.
