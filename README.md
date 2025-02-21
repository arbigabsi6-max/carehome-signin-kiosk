# Kiosk mode for the reception

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- Full-screen, keeps the screen on
- Timer-driven reset between people
- Operator PIN fallback
- Counts failures and hands over to a person

**Unreleased** — planned

- Device-owner lock task mode
- Attract screen with rotating instructions
- Remote reset over MQTT
- Accessibility pass (large text, voice prompts)

## About

A full-screen kiosk for the reception that resets itself after every visitor and has an operator fallback. Records which approved visitors came and went without anyone writing in a book.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## Getting started

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Sync Gradle in Android Studio (JDK 17). Use a physical device; liveness needs a real camera. Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Links

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.
