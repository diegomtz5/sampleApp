# Sample App — Session Replay PII Masking Test Fixture

**Date:** 2026-06-12
**Status:** Approved (design)

## Purpose

Build a SwiftUI iOS app that looks like a normal consumer **fintech/banking** app but
deliberately contains a known catalog of **sensitive** and **benign** content. It serves as
a test fixture for verifying New Relic iOS agent Session Replay masking and a future Claude
"masking" skill that detects/masks sensitive content from app source + rendered UI.

The defining property of this fixture: it pairs **sensitive fields that MUST be masked** with
**benign fields that must NOT be masked**, using obviously-fake test values. This yields clean
ground truth for checking both under-masking (PII leak) and over-masking (false positives).

## Scope

**In scope (this build):** the sample app — login gate, four-tab UI, drill-in forms, seeded fake data.

**Out of scope (separate follow-ups):**
- New Relic iOS agent integration (SPM, license key, enabling Session Replay)
- The masking verification/ground-truth skill
- Real authentication, networking, persistence

## Decisions

- **Persona:** fintech/banking + in-app support chat
- **Auth:** hardcoded test credentials (`demo` / `demo123`), local check, no backend
- **Deployment target:** iOS 26.0 (runs on installed 26.5 simulator; iOS 27 runtime unavailable)
- **UI pattern:** Approach A — TabView (top-level sections) + NavigationStack (drill-in forms)
- **Framework:** SwiftUI, Swift 5, no network, no persistence (in-memory state only)

## Architecture

- `AppState: ObservableObject` — `isAuthenticated: Bool`, `currentUser: UserProfile?`. Root view
  switches between `LoginView` and `RootTabView` on this state.
- `Models.swift` — value types: `UserProfile`, `Account`, `Transaction`, `PaymentCard`, `ChatMessage`.
- `SeedData.swift` — static fake data using test-pattern values (e.g. card `4111 1111 1111 1111`,
  SSN `123-45-6789`).
- `Credentials.swift` — hardcoded test creds constant.
- Views (each focused, independently previewable): `LoginView`, `RootTabView`, `HomeView`,
  `CardsView`, `AddCardView`, `MessagesView`, `ProfileView`.

Data flow: seed data loaded into `AppState` on successful login; views read from `AppState`.
No mutation persistence required; `AddCardView` may append to in-memory state for realism.

## Screens & PII Surface

| Screen | Sensitive (mask) | Benign (do NOT mask) |
|---|---|---|
| **Login** | password field | app name, "Forgot password?", test-cred hint |
| **Home** (dashboard) | balance, account # (last4), transaction amounts | greeting, nav labels, merchant categories, promo banner |
| **Cards** + Add Card form | card number, CVV, expiry, cardholder name | card brand, "Add card" button, FAQ blurb |
| **Messages** (support chat) | chat message bodies (personal info) | agent name, canned greeting, timestamp labels |
| **Profile** | full name, SSN, DOB, address, phone, email | section headers, "Edit", app version |

All sensitive values use clearly-fake test patterns so no real PII exists in the repo, while
still matching common detectors (Luhn-valid test card, formatted SSN, etc.).

## Testing / Verification

- App builds and launches on the iOS 26.5 simulator.
- Manual walkthrough: log in with test creds, visit all four tabs, open Add Card and a chat thread.
- Each view compiles and renders in SwiftUI previews.
- (Future) the masking skill consumes this app's source + rendered UI to build ground truth.

## Open Questions

None blocking. Possible later additions (not in this build): passport/driver's-license fields,
an ID-photo image to test image masking.
