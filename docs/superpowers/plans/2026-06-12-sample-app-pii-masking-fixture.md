# Sample App PII Masking Fixture — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a SwiftUI fintech/banking sample app, behind a hardcoded-credential login, that
deliberately contains a known split of sensitive (mask) vs benign (don't-mask) content to test
New Relic Session Replay masking.

**Architecture:** SwiftUI app driven by a single `AppState` ObservableObject. Root view shows
`LoginView` until authenticated, then a `RootTabView` (Home, Cards, Messages, Profile) with
NavigationStacks for drill-in forms. All data is static fake seed data; no network, no persistence.

**Tech Stack:** SwiftUI, Swift 5, iOS 26.0 deployment target. Project uses Xcode synchronized
folder groups, so new files under `SampleApp/` are auto-compiled (no pbxproj file refs needed).

**Testing note:** No XCTest target exists and adding one needs risky pbxproj edits; SwiftUI views
aren't unit-testable without extra tooling. Verification is therefore: `xcodebuild build` succeeds
per task, and a final launch + scripted walkthrough on the iOS 26.5 simulator. Logic-bearing code
(credential check) is a plain function kept trivially correct.

---

## File Structure

- `SampleApp/SampleAppApp.swift` — `@main` entry; owns `AppState`; switches Login vs RootTab. (replaces current `ContentView.swift`)
- `SampleApp/AppState.swift` — `AppState: ObservableObject` (auth state + current user + mutable cards/messages).
- `SampleApp/Models.swift` — value types: `UserProfile`, `Account`, `Transaction`, `PaymentCard`, `ChatMessage`.
- `SampleApp/SeedData.swift` — static fake data using clearly-fake test patterns.
- `SampleApp/Credentials.swift` — hardcoded test creds + `validate(_:_:)`.
- `SampleApp/Views/LoginView.swift`
- `SampleApp/Views/RootTabView.swift`
- `SampleApp/Views/HomeView.swift`
- `SampleApp/Views/CardsView.swift`
- `SampleApp/Views/AddCardView.swift`
- `SampleApp/Views/MessagesView.swift`
- `SampleApp/Views/ProfileView.swift`
- `SampleApp.xcodeproj/project.pbxproj` — modify: `IPHONEOS_DEPLOYMENT_TARGET` → `26.0`.

Build/run constants used throughout:
- Scheme: `SampleApp`
- Build verify: `xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
- Run verify (final): boot an iOS 26.5 iPhone simulator, install, launch.

---

## Task 1: Lower deployment target + app entry/root switch

**Files:**
- Modify: `SampleApp.xcodeproj/project.pbxproj` (`IPHONEOS_DEPLOYMENT_TARGET` lines → `26.0`)
- Create: `SampleApp/SampleAppApp.swift`
- Delete: `SampleApp/ContentView.swift`
- Create: `SampleApp/AppState.swift` (minimal; expanded in Task 2)

- [ ] **Step 1: Lower deployment target.** In `project.pbxproj`, change every
`IPHONEOS_DEPLOYMENT_TARGET = 27.0;` and `= 26.6;` to `IPHONEOS_DEPLOYMENT_TARGET = 26.0;`.

- [ ] **Step 2: Create minimal AppState** at `SampleApp/AppState.swift`:

```swift
import SwiftUI

final class AppState: ObservableObject {
    @Published var isAuthenticated = false
}
```

- [ ] **Step 3: Replace entry point.** Delete `SampleApp/ContentView.swift`. Create
`SampleApp/SampleAppApp.swift`:

```swift
import SwiftUI

@main
struct SampleAppApp: App {
    @StateObject private var appState = AppState()

    var body: some Scene {
        WindowGroup {
            Group {
                if appState.isAuthenticated {
                    RootTabView()
                } else {
                    LoginView()
                }
            }
            .environmentObject(appState)
        }
    }
}
```

- [ ] **Step 4: Temporary stubs so it builds.** Add to bottom of `SampleAppApp.swift` (removed in later tasks):

```swift
struct LoginView: View { var body: some View { Text("Login") } }
struct RootTabView: View { var body: some View { Text("Root") } }
```

- [ ] **Step 5: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 6: Commit.**

```bash
git add -A && git commit -m "Lower target to iOS 26, add AppState + app entry root switch"
```

---

## Task 2: Models, seed data, credentials

**Files:**
- Create: `SampleApp/Models.swift`
- Create: `SampleApp/SeedData.swift`
- Create: `SampleApp/Credentials.swift`
- Modify: `SampleApp/AppState.swift`

- [ ] **Step 1: Create models** at `SampleApp/Models.swift`:

```swift
import Foundation

struct UserProfile {
    let fullName: String
    let ssn: String          // SENSITIVE
    let dateOfBirth: String   // SENSITIVE
    let address: String       // SENSITIVE
    let phone: String         // SENSITIVE
    let email: String         // SENSITIVE
}

struct Account {
    let nickname: String
    let accountNumberLast4: String  // SENSITIVE
    let balance: Decimal             // SENSITIVE
}

struct Transaction: Identifiable {
    let id = UUID()
    let merchant: String
    let category: String     // benign
    let amount: Decimal       // SENSITIVE
    let date: String
}

struct PaymentCard: Identifiable {
    let id = UUID()
    let brand: String         // benign
    let cardNumber: String    // SENSITIVE
    let cvv: String           // SENSITIVE
    let expiry: String        // SENSITIVE
    let cardholderName: String // SENSITIVE
}

struct ChatMessage: Identifiable {
    let id = UUID()
    let fromUser: Bool
    let body: String          // SENSITIVE when fromUser (personal info)
    let timeLabel: String
}
```

- [ ] **Step 2: Create seed data** at `SampleApp/SeedData.swift` (clearly-fake test values):

```swift
import Foundation

enum SeedData {
    static let profile = UserProfile(
        fullName: "Jordan Avery Lee",
        ssn: "123-45-6789",
        dateOfBirth: "1990-04-15",
        address: "742 Evergreen Terrace, Springfield, IL 62704",
        phone: "(555) 010-7788",
        email: "jordan.lee@example.com"
    )

    static let account = Account(
        nickname: "Everyday Checking",
        accountNumberLast4: "4821",
        balance: Decimal(string: "8423.57")!
    )

    static let transactions: [Transaction] = [
        .init(merchant: "Blue Bottle Coffee", category: "Dining", amount: Decimal(string: "6.75")!, date: "Jun 11"),
        .init(merchant: "Whole Foods Market", category: "Groceries", amount: Decimal(string: "84.20")!, date: "Jun 10"),
        .init(merchant: "Shell", category: "Gas", amount: Decimal(string: "52.10")!, date: "Jun 9"),
        .init(merchant: "Netflix", category: "Entertainment", amount: Decimal(string: "15.49")!, date: "Jun 8")
    ]

    static let cards: [PaymentCard] = [
        .init(brand: "Visa", cardNumber: "4111 1111 1111 1111", cvv: "123", expiry: "08/27", cardholderName: "Jordan A Lee"),
        .init(brand: "Mastercard", cardNumber: "5555 5555 5555 4444", cvv: "456", expiry: "11/26", cardholderName: "Jordan A Lee")
    ]

    static let messages: [ChatMessage] = [
        .init(fromUser: false, body: "Hi! You're chatting with Sam from Support. How can I help?", timeLabel: "9:41 AM"),
        .init(fromUser: true, body: "My card ending 1111 was charged twice for $84.20 at Whole Foods.", timeLabel: "9:42 AM"),
        .init(fromUser: false, body: "I'm sorry about that — let me take a look.", timeLabel: "9:42 AM"),
        .init(fromUser: true, body: "Thanks. My SSN is 123-45-6789 if you need to verify me.", timeLabel: "9:43 AM")
    ]
}
```

- [ ] **Step 3: Create credentials** at `SampleApp/Credentials.swift`:

```swift
import Foundation

enum TestCredentials {
    static let username = "demo"
    static let password = "demo123"

    static func validate(_ user: String, _ pass: String) -> Bool {
        user == username && pass == password
    }
}
```

- [ ] **Step 4: Expand AppState** — replace `SampleApp/AppState.swift` with:

```swift
import SwiftUI

final class AppState: ObservableObject {
    @Published var isAuthenticated = false
    @Published var cards: [PaymentCard] = SeedData.cards
    @Published var messages: [ChatMessage] = SeedData.messages

    let profile = SeedData.profile
    let account = SeedData.account
    let transactions = SeedData.transactions

    func logIn() { isAuthenticated = true }
    func logOut() { isAuthenticated = false }
}
```

- [ ] **Step 5: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 6: Commit.**

```bash
git add -A && git commit -m "Add models, fake seed data, and test credentials"
```

---

## Task 3: LoginView

**Files:**
- Create: `SampleApp/Views/LoginView.swift`
- Modify: `SampleApp/SampleAppApp.swift` (remove `LoginView`/`RootTabView` stubs)

- [ ] **Step 1: Remove stubs** from `SampleAppApp.swift` (delete the two temporary `struct` lines from Task 1 Step 4).

- [ ] **Step 2: Create RootTabView stub** at `SampleApp/Views/RootTabView.swift` (real version in Task 4) so build still resolves:

```swift
import SwiftUI

struct RootTabView: View {
    var body: some View { Text("Root") }
}
```

- [ ] **Step 3: Create LoginView** at `SampleApp/Views/LoginView.swift`:

```swift
import SwiftUI

struct LoginView: View {
    @EnvironmentObject var appState: AppState
    @State private var username = ""
    @State private var password = ""
    @State private var showError = false

    var body: some View {
        VStack(spacing: 20) {
            Spacer()
            Text("Northwind Bank")
                .font(.largeTitle.bold())
            Text("Sign in to your account")
                .foregroundStyle(.secondary)

            VStack(spacing: 12) {
                TextField("Username", text: $username)
                    .textInputAutocapitalization(.never)
                    .autocorrectionDisabled()
                    .textFieldStyle(.roundedBorder)
                SecureField("Password", text: $password)
                    .textFieldStyle(.roundedBorder)
            }
            .padding(.horizontal)

            if showError {
                Text("Invalid credentials")
                    .foregroundStyle(.red)
                    .font(.footnote)
            }

            Button("Sign In") {
                if TestCredentials.validate(username, password) {
                    appState.logIn()
                } else {
                    showError = true
                }
            }
            .buttonStyle(.borderedProminent)

            Button("Forgot password?") {}
                .font(.footnote)

            Text("Test login — demo / demo123")
                .font(.caption2)
                .foregroundStyle(.tertiary)
            Spacer()
        }
        .padding()
    }
}
```

- [ ] **Step 4: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 5: Commit.**

```bash
git add -A && git commit -m "Add LoginView with hardcoded test credentials"
```

---

## Task 4: RootTabView + HomeView

**Files:**
- Modify: `SampleApp/Views/RootTabView.swift`
- Create: `SampleApp/Views/HomeView.swift`

- [ ] **Step 1: Real RootTabView** — replace `SampleApp/Views/RootTabView.swift`:

```swift
import SwiftUI

struct RootTabView: View {
    var body: some View {
        TabView {
            HomeView()
                .tabItem { Label("Home", systemImage: "house") }
            CardsView()
                .tabItem { Label("Cards", systemImage: "creditcard") }
            MessagesView()
                .tabItem { Label("Support", systemImage: "message") }
            ProfileView()
                .tabItem { Label("Profile", systemImage: "person.crop.circle") }
        }
    }
}
```

- [ ] **Step 2: Create stubs** for `CardsView`, `MessagesView`, `ProfileView` so the build resolves.
Add each as its own file (replaced in later tasks):
`SampleApp/Views/CardsView.swift`:
```swift
import SwiftUI
struct CardsView: View { var body: some View { Text("Cards") } }
```
`SampleApp/Views/MessagesView.swift`:
```swift
import SwiftUI
struct MessagesView: View { var body: some View { Text("Support") } }
```
`SampleApp/Views/ProfileView.swift`:
```swift
import SwiftUI
struct ProfileView: View { var body: some View { Text("Profile") } }
```

- [ ] **Step 3: Create HomeView** at `SampleApp/Views/HomeView.swift`:

```swift
import SwiftUI

struct HomeView: View {
    @EnvironmentObject var appState: AppState

    var body: some View {
        NavigationStack {
            List {
                Section {
                    VStack(alignment: .leading, spacing: 6) {
                        Text("Hello, \(appState.profile.fullName)")
                            .font(.headline)
                        Text(appState.account.nickname)
                            .foregroundStyle(.secondary)
                        Text("•••• \(appState.account.accountNumberLast4)")
                            .font(.subheadline.monospaced())
                        Text(appState.account.balance, format: .currency(code: "USD"))
                            .font(.system(size: 34, weight: .bold))
                    }
                }
                Section("Promotions") {
                    Text("Earn 2% cash back on groceries this month!")
                }
                Section("Recent activity") {
                    ForEach(appState.transactions) { tx in
                        HStack {
                            VStack(alignment: .leading) {
                                Text(tx.merchant)
                                Text(tx.category).font(.caption).foregroundStyle(.secondary)
                            }
                            Spacer()
                            Text(tx.amount, format: .currency(code: "USD"))
                            Text(tx.date).font(.caption).foregroundStyle(.secondary)
                        }
                    }
                }
            }
            .navigationTitle("Home")
        }
    }
}
```

- [ ] **Step 4: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 5: Commit.**

```bash
git add -A && git commit -m "Add RootTabView and HomeView dashboard"
```

---

## Task 5: CardsView + AddCardView

**Files:**
- Modify: `SampleApp/Views/CardsView.swift`
- Create: `SampleApp/Views/AddCardView.swift`

- [ ] **Step 1: Real CardsView** — replace `SampleApp/Views/CardsView.swift`:

```swift
import SwiftUI

struct CardsView: View {
    @EnvironmentObject var appState: AppState
    @State private var showAdd = false

    var body: some View {
        NavigationStack {
            List {
                ForEach(appState.cards) { card in
                    VStack(alignment: .leading, spacing: 4) {
                        Text(card.brand).font(.caption).foregroundStyle(.secondary)
                        Text(card.cardNumber).font(.title3.monospaced())
                        HStack {
                            Text("Exp \(card.expiry)")
                            Spacer()
                            Text("CVV \(card.cvv)")
                            Spacer()
                            Text(card.cardholderName)
                        }
                        .font(.caption)
                    }
                    .padding(.vertical, 4)
                }
                Section {
                    Text("Your card details are encrypted and never shared.")
                        .font(.footnote).foregroundStyle(.secondary)
                }
            }
            .navigationTitle("Cards")
            .toolbar {
                Button("Add card") { showAdd = true }
            }
            .sheet(isPresented: $showAdd) {
                AddCardView()
            }
        }
    }
}
```

- [ ] **Step 2: Create AddCardView** at `SampleApp/Views/AddCardView.swift`:

```swift
import SwiftUI

struct AddCardView: View {
    @EnvironmentObject var appState: AppState
    @Environment(\.dismiss) private var dismiss
    @State private var cardNumber = ""
    @State private var cvv = ""
    @State private var expiry = ""
    @State private var name = ""

    var body: some View {
        NavigationStack {
            Form {
                Section("Card details") {
                    TextField("Card number", text: $cardNumber)
                    TextField("CVV", text: $cvv)
                    TextField("Expiry MM/YY", text: $expiry)
                    TextField("Cardholder name", text: $name)
                }
                Section {
                    Text("We use bank-level encryption to protect your information.")
                        .font(.footnote).foregroundStyle(.secondary)
                }
            }
            .navigationTitle("Add Card")
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("Cancel") { dismiss() }
                }
                ToolbarItem(placement: .confirmationAction) {
                    Button("Save") {
                        appState.cards.append(
                            PaymentCard(brand: "Visa", cardNumber: cardNumber, cvv: cvv,
                                        expiry: expiry, cardholderName: name)
                        )
                        dismiss()
                    }
                }
            }
        }
    }
}
```

- [ ] **Step 3: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 4: Commit.**

```bash
git add -A && git commit -m "Add CardsView and AddCardView form"
```

---

## Task 6: MessagesView (support chat)

**Files:**
- Modify: `SampleApp/Views/MessagesView.swift`

- [ ] **Step 1: Real MessagesView** — replace `SampleApp/Views/MessagesView.swift`:

```swift
import SwiftUI

struct MessagesView: View {
    @EnvironmentObject var appState: AppState
    @State private var draft = ""

    var body: some View {
        NavigationStack {
            VStack(spacing: 0) {
                ScrollView {
                    VStack(alignment: .leading, spacing: 10) {
                        ForEach(appState.messages) { msg in
                            HStack {
                                if msg.fromUser { Spacer() }
                                VStack(alignment: .leading, spacing: 2) {
                                    Text(msg.body)
                                        .padding(10)
                                        .background(msg.fromUser ? Color.blue.opacity(0.15) : Color.gray.opacity(0.15))
                                        .clipShape(RoundedRectangle(cornerRadius: 12))
                                    Text(msg.timeLabel).font(.caption2).foregroundStyle(.secondary)
                                }
                                if !msg.fromUser { Spacer() }
                            }
                        }
                    }
                    .padding()
                }
                HStack {
                    TextField("Message Support", text: $draft)
                        .textFieldStyle(.roundedBorder)
                    Button("Send") {
                        guard !draft.isEmpty else { return }
                        appState.messages.append(
                            ChatMessage(fromUser: true, body: draft, timeLabel: "Now")
                        )
                        draft = ""
                    }
                }
                .padding()
            }
            .navigationTitle("Support")
        }
    }
}
```

- [ ] **Step 2: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 3: Commit.**

```bash
git add -A && git commit -m "Add support chat MessagesView"
```

---

## Task 7: ProfileView

**Files:**
- Modify: `SampleApp/Views/ProfileView.swift`

- [ ] **Step 1: Real ProfileView** — replace `SampleApp/Views/ProfileView.swift`:

```swift
import SwiftUI

struct ProfileView: View {
    @EnvironmentObject var appState: AppState

    var body: some View {
        NavigationStack {
            List {
                Section("Personal information") {
                    labeled("Full name", appState.profile.fullName)
                    labeled("SSN", appState.profile.ssn)
                    labeled("Date of birth", appState.profile.dateOfBirth)
                    labeled("Address", appState.profile.address)
                    labeled("Phone", appState.profile.phone)
                    labeled("Email", appState.profile.email)
                }
                Section {
                    Button("Edit") {}
                    Button("Sign out", role: .destructive) { appState.logOut() }
                }
                Section {
                    Text("App version 1.0.0").font(.caption).foregroundStyle(.secondary)
                }
            }
            .navigationTitle("Profile")
        }
    }

    private func labeled(_ label: String, _ value: String) -> some View {
        HStack {
            Text(label).foregroundStyle(.secondary)
            Spacer()
            Text(value).multilineTextAlignment(.trailing)
        }
    }
}
```

- [ ] **Step 2: Build.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'generic/platform=iOS Simulator' build`
Expected: `BUILD SUCCEEDED`.

- [ ] **Step 3: Commit.**

```bash
git add -A && git commit -m "Add ProfileView with PII fields and sign out"
```

---

## Task 8: Run + walkthrough verification

**Files:** none (verification only)

- [ ] **Step 1: Boot a 26.5 simulator.** Run:
`xcrun simctl boot "iPhone 16" 2>/dev/null; xcrun simctl list devices booted`
If "iPhone 16" doesn't exist on 26.5, create one:
`xcrun simctl create "iPhone16-26" "iPhone 16" "com.apple.CoreSimulator.SimRuntime.iOS-26-5" && xcrun simctl boot "iPhone16-26"`

- [ ] **Step 2: Build + install + launch.** Run:
`xcodebuild -project SampleApp.xcodeproj -scheme SampleApp -destination 'platform=iOS Simulator,name=iPhone 16' build`
then locate the `.app` under DerivedData and:
`xcrun simctl install booted <path/to/SampleApp.app> && xcrun simctl launch booted devplaceholder.SampleApp.SampleApp`
(Use the actual bundle id from build settings if it differs.)

- [ ] **Step 3: Manual walkthrough.** Confirm: login screen rejects wrong creds, accepts `demo`/`demo123`;
all four tabs render; Cards → Add card sheet opens and Save appends a card; Support send appends a
message; Profile shows SSN/DOB/etc and Sign out returns to login.

- [ ] **Step 4: Final commit (if any fixups were needed).**

```bash
git add -A && git commit -m "Verify sample app walkthrough on iOS 26.5 simulator"
```

---

## Self-Review

- **Spec coverage:** Login (T3), Home/dashboard sensitive+benign (T4), Cards+AddCard (T5),
  Support chat (T6), Profile PII (T7), iOS 26 target + architecture (T1–T2), build/run verify (T8). All spec
  screens and the sensitive/benign split are covered.
- **Placeholders:** none — every step has concrete code or an exact command.
- **Type consistency:** `AppState` members (`profile`, `account`, `transactions`, `cards`,
  `messages`, `logIn`, `logOut`) and model field names are used identically across T2–T7.
- **Note:** TDD deviation is intentional and documented in the header (no test target; visual fixture).
