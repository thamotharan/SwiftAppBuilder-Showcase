# SwiftAppBuilder — Capabilities Reference

What the tool generates for **iOS (SwiftUI)** and **Android (Jetpack Compose)**: UI elements, API support, architecture and optional features.

Compiled from the tool's source code on 2 December 2026.

**Status labels used below**

| Label | Meaning |
|---|---|
| ✅ **Demo-tested** | Generated, compiled and used end to end in the demo apps (MyCart, Option A/B, E.Store, the Items template) |
| ⚙️ **Generated** | The tool generates it and it's covered by the tool's own tests, but it hasn't been exercised in a demo app yet |
| — | Not supported on that platform |

---

## 1. Inputs

| Input | Formats | iOS | Android |
|---|---|---|---|
| UI design | Figma file key + access token, or exported Figma JSON | ✅ | ✅ |
| API contract | **Postman Collection v2.1** (JSON) | ✅ | ✅ |
| API contract | **OpenAPI** (YAML / JSON) | ⚙️ | ⚙️ |
| Domain | `domain.yaml` (entities, use cases, validation, states, errors) | ✅ | ✅ |
| Screens and navigation | `app.dsl.yaml` | ✅ | ✅ |
| Business rules (optional) | `business-rules.yaml` (formulas, cross-field rules) | ⚙️ | ⚙️ |
| Validation (optional) | `validation.yaml` | ⚙️ | ⚙️ |
| Environments / secrets (optional) | `environments.yaml`, secrets folder | ⚙️ | ⚙️ |
| User stories (optional) | `user_story.txt` / `.md`: features are detected from the text | ⚙️ | ⚙️ |

Templates for the inputs (README, design guidelines, domain / app.dsl / API templates) are available on request.

---

## 2. Screen types

| Screen type (`app.dsl.yaml`) | What you get | iOS | Android |
|---|---|---|---|
| `form` | Inputs, validation, submit button, loading and error states, API call | ✅ | ✅ |
| `list` | API-driven scrolling list, image cards, pull to refresh, load more, empty/error states, tap to detail | ✅ | ✅ |
| `detail` | Hero image, image gallery, fields from the API, opened with an id from the list | ✅ | ✅ |
| `display` | Read-only content screen | ⚙️ | ⚙️ |
| List as `grid` (`layoutType: grid`) | Grid layout | ⚙️ | — |
| Search on a list (`searchable: true`) | Search field filtering the list | ⚙️ | ⚙️ |
| Sections (`groupBy`) | List rows grouped by a field | ⚙️ | — |
| Swipe actions (`swipeActions`) | Swipe buttons on rows (e.g. delete) | ⚙️ | — |
| Multi-step form (`steps`) | Wizard with steps | ⚙️ | — |
| Wizard flows (`flows`) | Screens sharing state across a flow | ⚙️ | — |
| Chart screen (`chart`) | Bar, line, area, pie | ⚙️ | ⚙️ |
| Web content (`webUrl`, `webUrlField`) | In-app web view | ⚙️ | ⚙️ (feature `webview`) |
| Video (`mediaField`) | Video player | ⚙️ | — |
| Popover / sheet (`presentedAs: popover`) | Adaptive popover (iPad) / sheet (iPhone) | ⚙️ | — |
| Multi-API screen (`apiFeatures`) | Several API calls loaded in parallel | ⚙️ | — |
| Tab bar | Detected from the design | ⚙️ | ⚙️ |

---

## 3. UI elements recognised from the Figma design

### 3a. Recognised from the design's structure (no special layer names needed)

| Element | How it's recognised in Figma | iOS (SwiftUI) | Android (Compose) |
|---|---|---|---|
| Text | Text layer | ✅ `Text` | ✅ `Text` |
| Text field | Rounded box with placeholder text; label from the text just above it | ✅ `TextField` | ✅ `OutlinedTextField` |
| Password field | "password" in label/placeholder, or an eye/lock icon | ✅ `SecureField` | ✅ password `OutlinedTextField` |
| Button | Filled or outlined frame with one text | ✅ `Button` | ✅ `Button` / `OutlinedButton` / `TextButton` |
| Image | Rectangle with image fill | ✅ `Image` / `AsyncImage` | ✅ `AsyncImage` (Coil) |
| Icon | Small vector-only group (≤ 80 pt) | ✅ | ✅ `Icon` |
| Card | Frame with background fill and corner radius | ✅ | ✅ `Card` |
| Repeated cards → live list | 3+ cards with the same structure, also in grids or rows | ✅ `ForEach` from API | ✅ `LazyColumn` from API |
| Divider | Line or rectangle ≤ 2 pt high | ✅ `Divider` | ✅ `HorizontalDivider` |
| Checkbox | Small box + text | ⚙️ `Toggle` (checkbox style) | ⚙️ via `fields` (3c) |
| Slider | Track + thumb shapes | ⚙️ `Slider` | — |
| Segmented control | 2–4 equal-width texts on a background | ⚙️ `Picker(.segmented)` | ⚙️ category chips on lists (`FilterChip`) |
| Progress bar | Two stacked rectangles of different width | ⚙️ `ProgressView` | — |
| Label (icon + text) | One icon next to one text | ⚙️ `Label` | — |
| Key/value row | Two texts in a row | ⚙️ `LabeledContent` | — |
| Text area | Single text in a frame taller than 100 pt | ⚙️ `TextEditor` | — |
| Link | Text starting with `http` / `www.` | ⚙️ `Link` | — |
| Avatar | Circle image | ⚙️ | ⚙️ |
| Carousel / pager | 2+ screen-sized children | ⚙️ `TabView(.page)` | ⚙️ onboarding pager only |
| Search bar | Search field shape/icon | ⚙️ `.searchable` | ⚙️ `SearchBar` |
| Date field | Field with a calendar icon | ⚙️ `DatePicker` | ⚙️ via `fields` (3c) |
| Stack layout | Figma Auto Layout direction | ✅ `VStack` / `HStack` | ✅ `Column` / `Row` |

### 3b. Recognised from the layer name

Name the Figma layer as shown to get these elements (iOS):

| Layer name contains | iOS element | Android |
|---|---|---|
| `toggle`, `switch` | `Toggle` | ⚙️ via `fields` (3c) |
| `stepper`, `quantity control` | `Stepper` | — |
| `picker`, `dropdown` | `Picker` / `Menu` | — |
| `menu` | `Menu` | — |
| `color picker` | `ColorPicker` | — |
| `photo picker`, `image picker`, `gallery picker` | `PhotosPicker` | ⚙️ (feature `camera`) |
| `map view` | `Map` | ⚙️ (feature `maps`) |
| `chart`, `graph` | Swift Charts | ⚙️ (feature `charts`) |
| `gauge`, `dial` | `Gauge` | — |
| `video player` | `VideoPlayer` | — |
| `table`, `data grid` | `Table` | — |
| `tree view`, `outline group` | `OutlineGroup` | — |
| `accordion`, `expandable` | `DisclosureGroup` | — |
| `group box`, `info card` | `GroupBox` | — |
| `empty state`, `no data` | `ContentUnavailableView` | ⚙️ empty state |
| `toolbar` | `ControlGroup` | — |
| `split view`, `sidebar` | `NavigationSplitView` | — |
| `form` | `Form` | — |
| `… list` | `List` | — |
| `lazy grid`, `collection view` | `LazyVGrid` | ⚙️ `LazyVerticalGrid` |
| `paste button` | `PasteButton` | — |
| `ar view`, `spritekit` | AR / SpriteKit view | ⚙️ (feature `ar`) |

### 3c. Form fields declared in `app.dsl.yaml`

A `form` screen can also list its inputs explicitly, which is the reliable route on Android:

```yaml
    - name: ProfileScreen
      type: form
      fields:
        - name: email
          type: String
        - name: newsletter
          type: Bool
```

| Field | iOS | Android |
|---|---|---|
| Text, email, phone | ⚙️ `TextField` with matching keyboard | ⚙️ `OutlinedTextField` with matching keyboard |
| Password | ⚙️ `SecureField` | ⚙️ password field |
| Date | ⚙️ `DatePicker` | ⚙️ `DatePicker` |
| Yes/no | ⚙️ `Toggle` | ⚙️ `Switch` / `Checkbox` |
| Slider, stepper, picker, text area | ⚙️ | — |

### 3d. Always generated (not drawn in Figma)

| Element | iOS | Android |
|---|---|---|
| Navigation with back button, push / replace | ✅ `NavigationStack` | ✅ Navigation Compose |
| Loading indicator during API calls | ✅ | ✅ `CircularProgressIndicator` |
| Error message and retry | ✅ | ✅ `Snackbar` |
| Empty list state | ✅ | ✅ |
| Pull to refresh | ✅ | ✅ `PullToRefreshBox` |
| Load more (paging) | ✅ | ✅ |
| Field validation messages | ✅ | ✅ |
| Offline / network banner | ⚙️ | ⚙️ |
| Image cache | ⚙️ | ⚙️ |
| Design tokens (colours, fonts, spacing from Figma) | ✅ `AppColors`, `AppTypography`, `AppSpacing` | ✅ Material 3 theme |
| Dark mode, Dynamic Type, accessibility labels | ⚙️ | ⚙️ |

---

## 4. API support

| Capability | iOS | Android |
|---|---|---|
| HTTP methods GET, POST, PUT, PATCH, DELETE | ✅ GET/POST · ⚙️ others | ✅ GET/POST · ⚙️ others |
| JSON request body | ✅ | ✅ |
| Path parameters (`/items/:id`) | ✅ | ✅ |
| Query parameters (`?limit=&skip=`) | ✅ | ✅ |
| Paging (skip / limit) | ✅ | ✅ |
| Typed models from example responses | ✅ `Codable` | ✅ kotlinx.serialization |
| Bearer token after sign in | ✅ | ✅ |
| Error mapping (validation, unauthorized, network, not found) | ✅ | ✅ |
| Retry with backoff, timeouts | ⚙️ | ⚙️ |
| Multipart / form-urlencoded bodies | ⚙️ | — |
| OAuth 2.0 with token refresh (`authType: oauth`) | ⚙️ | ⚙️ (feature `auth`) |
| OAuth PKCE login | ⚙️ | — |
| API key auth (`authType: apikey`) | ⚙️ | — |
| Certificate pinning | ⚙️ | — |
| Environments (dev / staging / prod) | ⚙️ | ⚙️ |
| Secrets kept out of source | ⚙️ | — |
| GraphQL (`graphqlEndpoint`) | ⚙️ | — |
| WebSocket / real-time (`webSocketEndpoint`) | ⚙️ | ⚙️ (feature `websocket`) |
| Streaming data mode (`--data-mode streaming`) | ⚙️ | ⚙️ |
| Offline cache | ⚙️ | — |

---

## 5. Architecture and code quality

| Option | iOS | Android |
|---|---|---|
| MVVM (default) | ✅ | ✅ |
| MVI (`architecture: mvi`) | ⚙️ | ⚙️ |
| Clean layers: UI / Domain / Data (API) | ✅ | ✅ |
| Use cases with state machines from `domain.yaml` | ✅ | ✅ |
| Validation rules from `domain.yaml` | ✅ | ✅ |
| Business formulas (`business-rules.yaml`: EMI, GST, discount, margin…) | ⚙️ | ⚙️ |
| Unit tests for view models and validation | ⚙️ | ⚙️ |
| Local database (`persistence`) | ⚙️ SwiftData / Core Data | ⚙️ Room (feature `room`) |
| Generated project opens directly | ✅ Xcode project | ✅ Gradle project |
| Input validation before generating (rules R1–R7, auto-fix) | ✅ | ✅ |

---

## 6. Optional features

Turn these on in `app.dsl.yaml` (iOS) or with a feature name (in the Desktop app: **Step 5 — Configure App Features**, or detected from a user-stories file).

| Feature | `app.dsl.yaml` key (iOS) | Feature name | iOS | Android |
|---|---|---|---|---|
| Push notifications | `pushNotifications: true` | `push` | ⚙️ APNs | ⚙️ FCM |
| Biometric sign in | — | `biometric` | ⚙️ Face ID / Touch ID | ⚙️ BiometricPrompt |
| Sign in with Apple | `signInWithApple: true` | `sign_in_apple` | ⚙️ | — |
| Sign in with Google | — | `sign_in_google` | ⚙️ | ⚙️ |
| Two-factor / OTP | `mfaEnabled: true` | — | ⚙️ | — |
| Password reset flow | `passwordReset: true` | — | ⚙️ | — |
| Guest session | `guestSession: true` | — | ⚙️ | — |
| Session timeout | `sessionTimeout: 900` | — | ⚙️ | — |
| In-app purchases | `inAppPurchases: true` | `iap` | ⚙️ StoreKit 2 | ⚙️ Play Billing |
| Payments (Stripe) | — | `payments` | ⚙️ | ⚙️ |
| Maps | `mapView: true` | `maps` | ⚙️ MapKit | ⚙️ Google Maps |
| Location, geofencing | `locationServices`, `geofencing` | `maps` | ⚙️ | ⚙️ |
| Camera / QR scan | `cameraCapture: true` | `camera` | ⚙️ | ⚙️ CameraX |
| Photos library | `photosAccess: true` | — | ⚙️ | — |
| Charts | screen `chart:` | `charts` | ⚙️ Swift Charts | ⚙️ |
| Bluetooth LE | `bluetooth: true` | `bluetooth` | ⚙️ | ⚙️ |
| NFC | `nfc: true` | — | ⚙️ | — |
| AR | — | `ar` | ⚙️ ARKit | ⚙️ ARCore |
| Web view | screen `webUrl` | `webview` | ⚙️ | ⚙️ |
| Onboarding screens | `app.onboarding: true` | `onboarding` | ⚙️ | ⚙️ |
| Deep links | `urlScheme`, `universalLinkDomain` | — | ⚙️ | ⚙️ |
| Localisation, right-to-left | `supportedLocales`, `rtlSupport` | — | ⚙️ | ⚙️ |
| Analytics | — | — | ⚙️ | ⚙️ |
| Crash reporting | `crashReporting`, `crashProvider` | — | ⚙️ Sentry / Firebase | — |
| Feature flags | `featureFlags` | — | ⚙️ | — |
| iCloud sync | `cloudKitSync: true` | — | ⚙️ | — |
| Background sync | `backgroundSync: true` | — | ⚙️ | — |
| Encrypted storage | `encryptedStorage: true` | — | ⚙️ | — |
| Calendar, Contacts, HealthKit, Motion, SharePlay | `eventKit`, `contacts`, `healthKit`, `motionServices`, `sharePlay` | — | ⚙️ | — |
| App Group (widgets) | `appGroupID` | — | ⚙️ | — |
| Code shrinking (ProGuard / R8) | — | always | — | ⚙️ |

Unknown keys are ignored. Key names are case-sensitive.

---

## 7. Known limits (current version)

- **Layout fidelity depends on the design's structure.** Designs built with Auto Layout match most closely; hand-placed designs may differ in spacing and alignment. Better support for hand-placed designs is in progress. Design guidelines are available on request.   
- **iOS has more features than Android.** Many optional features (section 6) are iOS-only today.
- **UI elements recognised by layer name** (section 3b) need that name in Figma.
- **Android recognises fewer elements from Figma than iOS.** It recognises text, inputs, buttons, images, cards, lists, dividers, search and tab bars; other inputs come from `fields:` (section 3c).
- **The form must match the API.** A register-style design wired to a login API sends only the fields the API takes.
- **Animations and custom transitions** aren't generated.
- **The YAML reader is strict:** comments must be on their own line, and lists one item per line.
