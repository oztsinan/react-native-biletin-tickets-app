# CLAUDE.md

Guidance for Claude Code (and human contributors) working in this repository.

## What this is

**biletin** is an open-source event-ticketing app: browse events, pick seats on a
seat map, buy tickets, and show a QR code at the door. It started in 2022 as a
React Native (Expo) project and is used by other developers as a reference and
starting point for their own ticketing UIs.

The project is now being **rewritten natively in SwiftUI**. The React Native app
stays in the repo as the reference implementation until the Swift version reaches
feature parity.

## Current code (React Native, legacy)

- Expo SDK 46, React Native 0.69, React 18. Entry point: `App.js`.
- Navigation: React Navigation (stack + bottom tabs) in `src/navigation/`.
- State: a single Redux store, `src/redux/` (selected seats, cart, user, tickets,
  favorites, events).
- Backend: Firebase Auth and Realtime Database, configured in `firebase-config.js`.
  Keys are intentionally left out of the repo; never commit real keys.
- Sample data: `events.json` mirrors the Realtime Database shape (events, prices,
  occupied seats per price tier).
- Screens: `src/screens/` (auth, home, events, seat selection `KoltukSecimi.js`,
  cart, post-purchase, profile, tickets, favorites).
- Some identifiers and UI strings are Turkish (`koltuk` = seat, `doluKoltuklar` =
  occupied seats, `seciliKoltuklar` = selected seats).

Run it: `npm install && npx expo start`.

## Target: SwiftUI rewrite

Goal: a modern, native iOS app that is a clean, well-documented reference for
building a ticketing product in SwiftUI.

- iOS 17+, Swift 6, SwiftUI, Swift Concurrency, `@Observable` models.
- Feature modules: Events, EventDetail, SeatMap, Cart & Checkout, Tickets
  (QR + Wallet pass), Profile, Auth.
- A backend-agnostic `TicketService` protocol with two implementations: a local
  JSON mock (built from `events.json`, so the app runs with zero setup) and Firebase.
- Seat map drawn with `Canvas`, with zoom/pan, accessibility labels per seat, and
  Dynamic Type support across the app.
- Seat reservation must be atomic (a transaction on the seat node) so two users
  can never buy the same seat; this is the core correctness rule of the app.
- Localization via String Catalogs: English and Turkish.

## Reusable packages (BiletinKit)

biletin is the foundation for future apps. The rewrite is split into standalone,
MIT-licensed Swift packages; biletin is their sample app, and other apps (mine and
anyone's) depend on them through Swift Package Manager:

- **AuthKit**: Sign in with Apple, email auth and session handling behind a
  backend-agnostic `AuthProvider` API (Firebase first, custom backends pluggable).
- **SeatMapKit**: accessible, zoomable seat map view and seat-selection model.
- **TicketKit**: QR ticket views and Apple Wallet pass generation.

Rules: packages never import the app, have no app-specific strings, ship DocC
documentation and their own tests, and follow semantic versioning.

## Roadmap

1. Scaffold the Xcode project under `ios/` (SwiftUI app + Swift Package for the
   domain layer), CI with `xcodebuild test` on GitHub Actions.
2. Domain models (`Event`, `PriceTier`, `Seat`, `Ticket`, `User`) and the mock
   `TicketService`, with unit tests.
3. Events list, search (by name and location), and event detail with map.
4. Interactive seat map and cart.
5. Checkout with atomic seat reservation; tickets with QR codes; Apple Wallet pass.
6. Firebase implementation of `TicketService`; auth and profile.
7. Accessibility and localization pass; snapshot tests.
8. Repo hygiene: replace trial-licensed fonts (`Cinematografica-*-trial`) and
   third-party event images with properly licensed assets; English README with
   setup steps and architecture notes; `CONTRIBUTING.md` and good-first-issues.
9. Extract AuthKit, SeatMapKit and TicketKit into their own repositories with
   tagged releases, DocC docs and sample usage; biletin consumes the released
   versions.
10. After parity, move the React Native app to `legacy/react-native/`.

## Conventions

- Swift: one type per file, feature folders, no force unwraps in app code, models
  are `Sendable`. Prefer value types; views stay thin and logic lives in models.
- Tests accompany every domain change (Swift Testing).
- New identifiers and code comments are in English; user-facing strings go through
  the String Catalog.
- Never commit secrets (Firebase keys, `GoogleService-Info.plist` with real values).
- Keep commits small and focused; describe the user-visible change in the message.
