# ADR-0001: Mobile platform and framework

- **Status**: Accepted
- **Date**: 2026-12-04 (proposed and accepted the same day; minimum iOS version confirmed the same day)

## Context
Vinilia is a mobile application (`openspec/business/overview.md`). The first change (`add-vinyl-collection-core`) needs: account screens (sign-up, sign-in, recovery, account management), collection list and detail screens, forms with client-side validation, taking a cover photo with the camera or picking it from the photo library, universal links for email confirmation and password recovery, and secure storage of the session on the device. There is no existing mobile code.

The first proposal recommended React Native with Expo to cover iOS and Android from one codebase. The user decided instead to start **iOS only, built natively with Xcode (Swift + SwiftUI)**, and to defer Android to a later phase.

## Decision drivers
- Best possible quality and platform integration on iOS, the platform chosen for the first release.
- First-party, maintained APIs for camera, photo picker, Keychain, universal links and image processing, without third-party framework dependencies.
- Team preference for native Apple tooling (Xcode).
- The backend must stay client-agnostic so that Android (or another client) can be added later without API changes.

## Options considered
### Option A – React Native with Expo (TypeScript), iOS and Android
- Pros: one codebase for both platforms; over-the-air updates; large ecosystem.
- Cons: dependency on the Expo/React Native release cycle; an extra abstraction layer over native APIs; not aligned with the team's preference for native Xcode development; Android is not needed in the first release.
### Option B – Flutter (Dart), iOS and Android
- Pros: one codebase; consistent rendering.
- Cons: emulated platform look-and-feel; Dart-specific tooling; same "Android not needed yet" argument.
### Option C – Native iOS first (Swift + SwiftUI in Xcode), Android later
- Pros: first-party APIs for everything this change needs (SwiftUI, PhotosUI `PhotosPicker` with no library permission, camera capture, Keychain Services, ImageIO, universal links); best performance, accessibility (VoiceOver, Dynamic Type) and look-and-feel; no third-party UI framework to upgrade; a typed API client can be generated from the OpenAPI document with Apple's Swift OpenAPI Generator.
- Cons: Android users are not served in the first release; a second native codebase (Kotlin + Jetpack Compose) will be needed later, roughly doubling client effort from then on.
### Option D – Native iOS and native Android from the start
- Pros: both platforms served natively from day one.
- Cons: double client effort before the product is validated.

## Decision
**Option C – native iOS first (Swift + SwiftUI, built with Xcode)**, decided by the user on 2026-12-04. Rationale: the first release targets iPhone users only; native development gives the best quality with first-party APIs and matches the team's tooling preference. The app is developed in the `vinilia-ios` repository.

Constraints that follow from this decision:
- **Minimum deployment target: iOS 26 (confirmed by the user on 2026-12-04).** As of December 2026, iOS 27 is current and iOS 26 still receives security updates; both support the same devices (iPhone 11 / A13 and later), so targeting iOS 26 excludes no additional devices while avoiding older OS versions without security updates.
- iPhone only in the first release (iPad layout is not required).
- Session tokens are stored in the Keychain (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`).
- The API client is generated from the `vinilia-api` OpenAPI document.

## Consequences
- Positive: best iOS experience; no cross-platform framework lock-in; fewer dependencies.
- Negative: no Android app in the first release; Android will require its own native app (future `vinilia-android` repository) and a new ADR when it is scheduled.
- Follow-up: keep every business rule enforced by the API (never only in the app) so that future clients behave the same; set up the `apple-app-site-association` file on the product domain for universal links.
