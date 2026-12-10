# ADR-0001: Mobile platform and framework

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
Vinilia is a mobile app (`openspec/business/overview.md`). The first change (`add-vinyl-collection-core`) needs account screens, a collection list and detail, forms with validation, taking or picking a cover photo, universal links for email confirmation and password recovery, and secure session storage on the device.

Requested by the product owner: start with **iOS only, built natively with Xcode (Swift + SwiftUI)**, with Android in a later phase, and a minimum of **iOS 26**.

## Decision drivers
- Best quality and platform integration on iOS, the first target platform.
- First-party APIs for camera, photo picker, Keychain, universal links and image processing.
- Team preference for native Xcode development.
- A client-agnostic API, so Android can be added later.

## Options considered
### Option A – React Native with Expo (iOS and Android)
- Pros: one codebase for both platforms; over-the-air updates.
- Cons: an abstraction layer over native APIs; framework upgrade cycle; Android is not needed yet.
### Option B – Flutter (iOS and Android)
- Pros: one codebase.
- Cons: emulated look-and-feel; Dart tooling; Android not needed yet.
### Option C – Native iOS first (Swift + SwiftUI), Android later
- Pros: first-party APIs for everything needed (SwiftUI, PhotosUI `PhotosPicker` without library permission, camera, Keychain Services, ImageIO, universal links); best performance and accessibility; a typed client generated from the OpenAPI document (Swift OpenAPI Generator).
- Cons: no Android app in the first release; a separate native Android app later.
### Option D – Native iOS and native Android from the start
- Cons: double client effort before the product is validated.

## Decision
Recommended: **Option C – native iOS first, Swift + SwiftUI, in the `vinilia-ios` repository**:
- Minimum deployment target **iOS 26** (iOS 27 is current and iOS 26 still receives security updates as of December 2026; both support iPhone 11 / A13 and later). iPhone only.
- Refresh token in the Keychain (`AfterFirstUnlockThisDeviceOnly`); API client generated from the `vinilia-api` OpenAPI document.
- Every business rule is enforced by the API too, so future clients behave the same.

## Consequences
- Positive: best iOS experience; no cross-platform framework lock-in.
- Negative: Android users are not served until a native Android app (`vinilia-android`) is built.
- Follow-up: `apple-app-site-association` on the product domain for universal links.
