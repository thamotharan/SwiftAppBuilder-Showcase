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

## Documentation

- [Capabilities reference](SwiftAppBuilder_Capabilities.md): UI elements, API support, architecture and optional features for iOS and Android
- Input templates and design guidelines are available on request.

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

  **The tool: choose platforms and architecture**


<img width="2880" height="1100" alt="1_swiftappbuilder_wizard" src="https://github.com/user-attachments/assets/65c7d8ce-3db5-4d92-a04e-38c1930a6710" />




  **Design A: Figma design (left) and generated iOS app (right)**


<img width="2880" height="1564" alt="2_ios_app_vs_figma_design_A" src="https://github.com/user-attachments/assets/cfbe0b8d-908b-44ba-9e87-637700b55e3a" />




  **Design A: generated Android app**


<img width="2112" height="1468" alt="3_android_app_design_A" src="https://github.com/user-attachments/assets/9a9b3563-8aa7-4baf-93ca-e8fe81377b09" />




  **Design B: designer updates Figma, iOS app regenerated**


<img width="2880" height="1564" alt="4_ios_app_vs_figma_design_B" src="https://github.com/user-attachments/assets/0343ec93-be89-4013-9dc6-e8dc200621b3" />




  **Design B: Android app regenerated**

  
<img width="2112" height="1468" alt="5_android_app_design_B" src="https://github.com/user-attachments/assets/4343e1d2-30eb-4109-a08b-a752a63f14b6" />


---

## Credits

- Demo data: [DummyJSON](https://github.com/Ovi/DummyJSON) (MIT License, © Muhammad Ovi), a free fake REST API for testing.
  All products, prices, images and users shown are sample data; brand names belong to their owners.

---

## Contact

https://www.linkedin.com/in/thamotharan-natarajan-18831617/ or thamotharan.n@gmail.com
Interested in a walkthrough? Reach out via LinkedIn or email.
