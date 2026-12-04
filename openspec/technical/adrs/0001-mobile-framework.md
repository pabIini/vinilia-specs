# ADR-0001: Mobile framework for iOS and Android

- **Status**: Proposed
- **Date**: 2026-12-04

## Context
Vinilia is a mobile-only application for iOS and Android (`openspec/business/overview.md`). The first change (`add-vinyl-collection-core`) needs: account screens (sign-up, sign-in, recovery, account management), collection list and detail screens, forms with client-side validation, taking a cover photo with the camera or picking it from the gallery, deep links for email confirmation and password recovery, and secure storage of the session on the device. There is no existing mobile code and no stated team skill set; the team is assumed to be small.

## Decision drivers
- One codebase for iOS and Android, delivered by a small team.
- Mature camera, photo library, secure storage and deep link support.
- Ability to share language and tooling with the backend (see ADR-0003) and to generate a typed API client from the OpenAPI contract.
- Fast release cadence (store builds and over-the-air updates for non-native changes).
- Room for likely extensions: multiple photos per record, search and filters, offline reading, third-party sign-in.

## Options considered
### Option A – React Native with Expo (TypeScript)
- Pros: single TypeScript codebase; Expo provides maintained modules for camera/image picker (`expo-image-picker`, `expo-camera`), image manipulation (resize, re-encode, strip metadata), secure storage (`expo-secure-store`, Keychain/Keystore), deep/universal links (`expo-router`, `expo-linking`), image caching (`expo-image`); managed cloud builds (EAS) and over-the-air updates; same language as the recommended backend, so the OpenAPI-generated client and validation rules share tooling; large hiring pool.
- Cons: dependency on the Expo/React Native release cycle; occasional native module upgrades; performance slightly below fully native for very heavy UIs (not a concern for list/form screens).
### Option B – Flutter (Dart)
- Pros: single codebase; very consistent rendering and good performance; good camera and image picker plugins.
- Cons: Dart is not shared with the backend; smaller pool than JavaScript/TypeScript; OTA updates are not a first-class feature; platform look-and-feel is emulated.
### Option C – Native apps (Swift/SwiftUI and Kotlin/Jetpack Compose)
- Pros: best platform integration and performance; first-party tooling.
- Cons: two codebases and two skill sets, roughly double the effort for every feature; not justified by the feature set (forms, lists, a photo).

## Decision
Recommended: **Option A – React Native with Expo (TypeScript)**, using the managed workflow with development builds, `expo-router` for navigation and deep links, a typed API client generated from the backend OpenAPI document, and `expo-secure-store` for session tokens. It delivers both platforms from one codebase with all the native capabilities this change needs and shares the language with the backend.

## Consequences
- Positive: one codebase, one language across mobile and backend; OTA fixes for JavaScript-only changes; built-in modules cover camera, gallery, secure storage and links.
- Negative: must track Expo SDK upgrades (roughly two per year); some lock-in to EAS for builds (can be replaced by local builds).
- Follow-up: set up universal links (iOS) and App Links (Android) on the domain used in emails; decide the app's supported OS versions; configure crash reporting (see the platform technical spec).
