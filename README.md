# SwiftAppBuilder

**From a Figma design and an API spec to native iOS and Android apps, with no hand-written UI code.**

SwiftAppBuilder is a macOS tool that generates complete, compilable mobile projects:
a **SwiftUI** app for iOS (Xcode project) and a **Jetpack Compose** app for Android (Gradle project).
Both are built from the same inputs, so they share one design and one backend contract.

> 🔒 The source code is private. This repository is a showcase of the tool.
> Code walkthrough available on request.

---

## 🎬 Demo

<!-- On github.com: edit this file and drag the 2-minute video here. GitHub turns it into an inline player. -->

**2-minute demo:** Figma design → generate → iOS app → Android app

https://github.com/user-attachments/assets/02ad9c2f-72fc-49c9-9b7c-8aeee0445ed7


<!-- Optional: drag the full 4-minute demo here as well -->
**Full demo (4 min):** the same flow, then the designer changes the design and both apps are regenerated

https://github.com/user-attachments/assets/0eb15b02-508c-4f9c-8d29-6bdf97726612


---

## How it works

```
  Figma design ─┐
  API spec ─────┼──▶  SwiftAppBuilder  ──▶  iOS app (SwiftUI, Xcode)
  App inputs ───┘     (macOS app / CLI)  ──▶  Android app (Jetpack Compose, Gradle)
```

| Step | What you provide |
|---|---|
| 1. API spec | Postman collection or OpenAPI file describing the backend |
| 2. Design | Figma file key + read-only access token (or an exported Figma JSON) |
| 3. App inputs | Domain rules (YAML) and app flow / navigation (DSL) |
| 4. Generate | Choose iOS, Android or both, and MVVM or MVI, then click **Generate** |

When the design changes in Figma, you regenerate, and **both apps pick up the new colors, typography and layout**.

---

## What gets generated

**Both platforms**
- Screens built from the Figma design: colors, typography, spacing and layout as design tokens
- Networking layer generated from the API spec, wired to the live backend
- Domain layer: entities, use cases, validation rules and state machines from YAML
- MVVM by default, MVI optional
- Navigation between screens from the app-flow DSL
- Test targets created automatically

**iOS**
- SwiftUI + async/await, repository pattern, Keychain-backed auth
- Unit, UI, snapshot, accessibility and performance test targets
- Widget extension, localization, debug / staging / release configurations

**Android**
- Jetpack Compose + Hilt + Retrofit + kotlinx.serialization + StateFlow
- Room database stubs, push notifications, biometric auth, analytics hooks
- Theme (colors, typography, dimensions) generated from the Figma design

---

## Tech stack

| Area | Technology |
|---|---|
| Tool | Swift, SwiftUI (macOS app), Swift Package Manager, CLI |
| Design input | Figma REST API, Figma JSON |
| API input | Postman collections, OpenAPI |
| iOS output | SwiftUI, Xcode project |
| Android output | Kotlin, Jetpack Compose, Gradle, Hilt, Retrofit |

---

## Screenshots

<!-- Drag screenshots here, for example:
     1. SwiftAppBuilder wizard
     2. iOS app next to the Figma design
     3. Android app next to the Figma design
     4. Design B: both apps regenerated -->

---

## Contact

https://www.linkedin.com/in/thamotharan-natarajan-18831617/ or thamotharan.n@gmail.com
Interested in a walkthrough? Reach out via LinkedIn or email.
