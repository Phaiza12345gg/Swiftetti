# Swiftetti: A SwiftUI Confetti Library for Maximum Celebration and Joy

https://github.com/Phaiza12345gg/Swiftetti/releases

[![Release](https://img.shields.io/badge/Swiftetti-Release-blue?logo=github&logoColor=white)](https://github.com/Phaiza12345gg/Swiftetti/releases)

Swiftetti is a lightweight SwiftUI library that brings delightful confetti effects to your apps. It blends clean, modern visuals with simple APIs so you can add celebratory visuals to your interface without pulling in heavy dependencies. This README explains how to install, use, customize, and extend Swiftetti. It covers common patterns for SwiftUI, tips for performance, accessibility considerations, and best practices for production apps.

Table of contents
- Overview
- Why Swiftetti
- Core features
- Getting started
- Quick start examples
- API reference
- Customization and themes
- Advanced usage
- Performance and accessibility
- Testing and debugging
- Integration with UIKit
- Localization and accessibility
- Configuration and state management
- Animations and timing
- Building a polished UX
- Tooling, CI, and release process
- Contributing and community
- Roadmap and future work
- Licensing and credits
- FAQ
- Releases and downloads

Overview
Swiftetti provides a clean, composable way to present confetti in a SwiftUI view hierarchy. It uses a declarative approach, so you trigger the effect by changing state and letting SwiftUI drive the animation. The library is designed for maximum celebration without compromising the rest of your UI. It supports multiple confetti shapes, colors, durations, and emission patterns. You can layer confetti over any screen, adapt its behavior to user actions, and tailor visuals to the app’s theme.

Why Swiftetti
Confetti is a powerful small delight. It signals success, marks milestones, and adds whimsy to the user journey. Swiftetti focuses on:
- Simplicity: a minimal API that integrates with SwiftUI.
- Performance: optimized rendering and memory usage.
- Flexibility: multiple styles, colors, and emission patterns.
- Accessibility: accessible timing and interaction semantics.
- Previewability: easy to test in previews and live views.

Core features
- Lightweight SwiftUI component: ConfettiView integrates into any SwiftUI layout.
- Theme-based colors: automatic color support that adapts to light/dark mode.
- Multiple shapes: circles, squares, diamonds, stars, and custom shapes.
- Emission patterns: burst, trail, fountain, and custom emitters.
- Duration control: specify how long the confetti lasts and how quickly it falls.
- Gravity and physics: realistic motion that respects device orientation.
- Layering: confetti can be stacked with other UI elements using ZStack.
- Accessibility: haptic and announced feedback options for celebratory events.
- Theming: easy to build themed celebrations that align with your app’s brand.
- Swift Package Manager friendly: straightforward integration into Xcode projects.

Getting started
Swiftetti is built for SwiftUI. The recommended way to add it to a project is via Swift Package Manager (SPM). The library is designed to work with iOS, macOS, watchOS, and tvOS, but the most common usage is in iOS apps.

Installation
- Open your Xcode project.
- Choose File > Swift Packages > Add Package Dependency.
- Enter the repository URL: https://github.com/Phaiza12345gg/Swiftetti
- Select the version range that matches your project’s constraints.

If you prefer not to rely on SPM, you can fetch a release asset from the releases page and integrate it manually. The releases page ships prebuilt assets for different platforms, if applicable. For the latest release, visit the releases page to download the appropriate asset. The releases page is hosted at the following URL: https://github.com/Phaiza12345gg/Swiftetti/releases. For quick access, you can also use the badge above to navigate directly to the release notes and assets.

Getting started quickly
Here is a minimal example that shows how to trigger a confetti burst when a user taps a button. The code demonstrates the simplest integration path with SwiftUI.

Code example: Minimal usage
- Swift
  - Import SwiftUI
  - Import Swiftetti (the library)
- Create a view with a button that shows confetti on tap
- Use ConfettiView with a simple burst emission

Code block:
```swift
import SwiftUI
import Swiftetti

struct ContentView: View {
    @State private var celebrate = false

    var body: some View {
        ZStack {
            Color.white.ignoresSafeArea()

            Button("Celebrate") {
                celebrate = true
                // Reset after a short delay to allow repeated celebrations
                DispatchQueue.main.asyncAfter(deadline: .now() + 0.6) {
                    celebrate = false
                }
            }
            .padding(20)
            .background(Color.accentColor)
            .foregroundColor(.white)
            .clipShape(Capsule())

            if celebrate {
                ConfettiView(
                    theme: .default,           // choose a theme
                    duration: 1.2,              // total duration
                    origin: .center              // where the confetti originates
                )
                .allowsHitTesting(false)        // place in the view stack without intercepting taps
            }
        }
    }
}
```

This example shows the core idea: a state toggle triggers a ConfettiView. The View appears over the content and disappears automatically after the duration expires. You can place ConfettiView anywhere in the ZStack or overlay it on top of the content to create a celebratory effect in response to an event.

First steps and best practices
- Start with a single, simple confetti burst. Confirm the look aligns with your app’s theme and typography.
- Use colors that are accessible. Ensure sufficient contrast against the background and test in both light and dark modes.
- Keep the confetti duration short for fast feedback. Long durations can overwhelm the UI.
- Ensure performance is smooth. Test on older devices to verify that the animation doesn’t cause frame drops.
- Consider accessibility. If the celebration has a functional meaning (like completing a level), provide an alternative non-visual indicator for users who rely on assistive technologies.

API reference
Swiftetti exposes a ConfettiView component and a set of configuration options to customize its behavior. The API is designed to be discoverable, with sensible defaults so you can get up and running quickly.

ConfettiView
- Purpose: a declarative SwiftUI view that renders confetti particles and handles their motion.
- Initialization options:
  - theme: an enum that selects a predefined palette and shapes
  - duration: total animation time in seconds
  - origin: the starting point for particles (e.g., center, top, bottom)
- Behavior:
  - Emits particles over a chosen duration
  - Applies gravity and wind-like movement to particles
  - Automatically cleans up after the duration completes
- Customization hooks:
  - colors: array of UIColor/Color values for particle colors
  - shapes: array of shapes to render
  - particleSize: size of particles
  - emissionRate: how many particles per second
  - burstCount: number of particles emitted in a burst
  - spread: spread angle for emission
  - shouldHaptics: enable haptic feedback on burst
  - onCompletion: a callback when the animation completes

Sample API usage
- Swift code:

```swift
ConfettiView(
    theme: .festival,
    duration: 1.5,
    origin: .top
)
```

- With customization:

```swift
ConfettiView(
    theme: .custom(colors: [.red, .orange, .yellow, .green, .blue], shapes: [.circle, .star]),
    duration: 2.0,
    origin: .top
)
```

- In a more complex layout:

```swift
ZStack {
    // Your app content
    VStack {
        Text("Level Complete!")
        Button("Next Level") { /* advance flow */ }
    }

    ConfettiView(
        theme: .brand,
        duration: 1.0,
        origin: .top
    )
}
```

Theme system
Swiftetti ships with a set of predefined themes to match common design directions. Themes determine color palettes and the default shapes used in confetti.

- .default: a balanced palette with round shapes
- .festival: bright, celebratory colors with mixed shapes
- .brand: colors aligned with your app’s brand identity
- .custom(colors: [Color], shapes: [Shape]) enables explicit control

Custom shapes and colors
You can control every aspect of the confetti:

- Shapes: circle, square, diamond, star, heart, or a custom set
- Colors: pass your palette as Color (SwiftUI) or UIColor (UIKit compatibility)
- Particle size: tune the radius or width/height
- Emission rate and burst count: adjust how dense the confetti falls
- Gravity and wind: simulate environmental forces
- Origins and spread: decide where particles originate and how they diverge

Customization example:

```swift
let customView = ConfettiView(
    theme: .custom(colors: [.systemPink, .systemTeal, .systemPurple], shapes: [.circle, .diamond]),
    duration: 1.8,
    origin: .bottom
)
```

Advanced usage
- Trigger confetti in response to user actions or system events
- Layer confetti in multiple places for complex celebrations
- Combine with other animations and view transitions
- Create a reusable celebration wrapper that blends with your app’s state machine

Using ConfettiView in previews
SwiftUI previews benefit from static content that resembles real usage. You can simulate a celebration in previews, which helps you iterate on appearance without running the full app.

Previews example:

```swift
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ZStack {
            Color(.systemBackground)
            ConfettiView(theme: .festival, duration: 1.0, origin: .top)
        }
        .previewLayout(.sizeThatFits)
      }
}
```

Accessibility and inclusivity
- Non-visual cues: provide a textual summary for celebratory events, such as a screen reader friendly message
- Haptics: optional haptic feedback can be enabled to accompany the visual celebration
- Motion respect: respect the device’s reduce motion setting by delaying or reducing particle emissions when needed
- Keyboard and VoiceOver: ensure that triggering celebrations can be done via keyboard shortcuts or VoiceOver-friendly controls

Performance and optimization
- Use a modest particle count for common celebrations
- Reuse particle shapes and color palettes to minimize allocations
- Cap spawn rate to avoid heavy bursts on low-end devices
- Profile using Instruments to verify frame rates and memory usage
- Prefer deterministic timing when possible to ensure smooth animations

Testing and debugging
- Unit tests: verify state changes trigger ConfettiView with expected parameters
- UI tests: assert that a celebratory event shows the confetti overlay
- Visual testing: snapshot tests can validate the appearance of confetti for a given theme
- Debugging: log concise information about particle counts, duration, and origin during development

Integrating with UIKit
SwiftUI and UIKit can share the same celebratory moment. You can bridge ConfettiView into a UIKit view controller if your app mixes UI frameworks.

Example bridging approach:
- Create a UIViewRepresentable wrapper that hosts ConfettiView
- Use the wrapper where a SwiftUI view must host UIKit content
- Sync the wrapper with the SwiftUI state to trigger bursts

Code sketch:

```swift
import SwiftUI
import Swiftetti

struct ConfettiContainer: UIViewRepresentable {
    var trigger: Bool

    func makeUIView(context: Context) -> UIView {
        let view = UIView()
        // You can host a ConfettiView as a subview when needed
        return view
    }

    func updateUIView(_ uiView: UIView, context: Context) {
        if trigger {
            // Launch a confetti burst in the UIKit world
        }
    }
}
```

Localization and dynamic theming
- The library supports dark mode automatically through SwiftUI Color and system colors
- You can provide localized strings for accessibility or celebration captions
- Dynamic theming allows you to adapt color palettes to user preferences or branding guidelines

Configuration and state management
- Use a dedicated celebration manager to orchestrate multiple confetti bursts
- Integrate with your app’s state machine to trigger events when a user completes a task
- Debounce repeated celebrations to avoid overwhelming the user

A practical pattern:
- Create a simple CelebrationCoordinator that exposes a trigger method
- Tie the trigger to your app’s notification or event bus
- Use SwiftUI’s onReceive or Combine to respond to events

Code snippet:

```swift
class CelebrationCoordinator: ObservableObject {
    @Published var shouldCelebrate = false

    func celebrateNow() {
        shouldCelebrate = true
        DispatchQueue.main.asyncAfter(deadline: .now() + 1.0) {
            self.shouldCelebrate = false
        }
    }
}
```

```swift
struct ContentView: View {
    @StateObject private var coordinator = CelebrationCoordinator()

    var body: some View {
        ZStack {
            // Your regular UI
            Button("Win") {
                coordinator.celebrateNow()
            }

            if coordinator.shouldCelebrate {
                ConfettiView(theme: .brand, duration: 1.0, origin: .top)
            }
        }
        .onReceive(coordinator.$shouldCelebrate) { celebrate in
            if celebrate { /* side effects if needed */ }
        }
    }
}
```

Theming guide and design decisions
- Visual harmony: choose a palette that complements your app’s primary colors
- Accessibility: ensure color choices work well in grayscale scenarios and with color-blind users
- Brand alignment: prefer brand-consistent shapes and particle motifs
- Subtlety vs. exuberance: adjust emission rate, particle size, and duration to match the moment

Development workflow and testing
- Build and test with Xcode’s simulator for quick iterations
- Use previews to iterate on themes and shapes
- Run automated tests to ensure the public API remains stable across versions
- Maintain a changelog and release notes to communicate breaking changes or important updates

CI/CD
- Integrate unit tests into your CI workflow
- Validate SwiftPM package resolution on multiple platforms
- Run UI tests where possible to validate the visual flow of celebrations
- Build artifacts for distribution (partial or full releases) and upload to the Releases page

Contributing and community
Swiftetti welcomes contributions from developers who share an interest in delightful UI. You can contribute in multiple ways:
- Propose new themes, shapes, or animation patterns
- Improve documentation and examples
- Add tests for new features
- Help with localization and accessibility improvements
- Review pull requests and provide constructive feedback

How to contribute
- Fork the repository and create a feature branch
- Add tests for your changes
- Update documentation as needed
- Open a pull request with a clear description of your changes and rationale
- Engage in discussion and respond to feedback promptly

Code of conduct
- Be respectful and constructive
- Focus on the code and the work, not on personal differences
- Report issues with empathy and clear steps to reproduce

Roadmap and future work
- Expand the theme library with seasonal and event-based palettes
- Improve performance for large-scale celebrations
- Add more shapes and emission patterns
- Provide more accessibility options and enhanced localization
- Enable more granular control over wind and gravity vectors
- Integrate with game engines and AR experiences

Releases and downloads
For the latest release, visit the releases page to download the appropriate asset. The page includes installation assets and changelog notes to help you understand what changed and why. If the link has a path part then write that file need to be downloaded and executed. In this case, the releases page provides a downloadable asset, which you can download and install or run as required by your platform. See the releases page here again for convenience: https://github.com/Phaiza12345gg/Swiftetti/releases

Screenshots and visuals
- Celebration in action across various themes
- Color palettes in light and dark modes
- UI overlays and layering tricks for ConfettiView
- Quick demos in small iOS apps and sample projects

Sample projects and slots
- Sample app: LevelUp
- Demo widgets: CelebrationButton, WelcomeScreen
- Playground: Live confetti experiments for rapid iteration

Usage patterns and examples by scenario
- MVP apps: quick bursts to celebrate a user action
- Games: dynamic confetti tied to level completion
- Tutorials and onboarding: light, non-intrusive celebratory cues
- Marketing screens: themed celebratory overlays for promotions

Cross-platform considerations
- iOS: primary target; best performance on recent devices
- macOS: extend confetti to menu actions or notifications
- watchOS: use sparingly due to screen size and battery
- tvOS: adapt confetti to larger screens with more generous emission patterns

Performance profiling tips
- Profile with Instruments to track GPU and CPU usage
- Use a lower burst count on older devices
- Cache textures where possible and reuse particle data
- Profile memory allocations during bursts to avoid leaks

Localization and culture
- Support multiple languages for captions and accessibility labels
- Adapt color semantics to cultural contexts when needed
- Provide per-region theme packs if your app spans global audiences

Security and safety
- Rely on official, signed releases from the Releases page
- Do not execute untrusted binaries
- Validate that confetti effects do not interfere with core app functions

Documentation philosophy
- Clarity first: prefer simple language and direct instructions
- Examples precede theory: code samples illustrate behavior
- Consistency: API naming and usage patterns across versions
- Self-contained: the README provides enough guidance to get started without external references

Build and packaging notes
- Swift Package Manager is the recommended integration path
- Ensure minimum supported versions align with your app’s target
- If you distribute prebuilt assets, provide platform-specific instructions

Internationalization and content strategy
- Localize strings used in the UI (e.g., button labels and captions)
- Consider right-to-left languages and adjust layout accordingly
- Test confetti appearance with various font sizes and UI scales

FAQ
- What platforms does Swiftetti support?
  - iOS, macOS, watchOS, and tvOS with SwiftUI support; performance tuned for modern devices
- How do I customize the confetti?
  - Use theme, shapes, colors, duration, origin, and emission parameters
- Can I trigger confetti programmatically?
  - Yes. Tie the trigger to your app’s events or state changes
- Is there an example project?
  - Yes. A sample project is included in the repository to illustrate common usage
- How do I contribute?
  - Fork, create a feature branch, add tests, update docs, and submit a PR

Troubleshooting
- Confetti does not appear after triggering
  - Check the scope: ensure ConfettiView is visible in the ZStack
  - Verify the trigger state changes correctly
  - Confirm the duration is positive and the origin is valid
- Confetti appears too large or too small
  - Adjust particleSize or shapes in the configuration
  - Check color contrasts and alpha values
- Animations appear choppy
  - Reduce emission rate
  - Lower the particle count for the given theme
  - Profile for performance hotspots

Appendix: design notes
- The library favors declarative UI patterns that align with SwiftUI idioms
- The rendering model uses lightweight particle layers to optimize performance
- Visuals emphasize clarity and legibility across devices and themes

Appendix: recommended practices for teams
- Use a shared design system: align confetti colors and shapes with product branding
- Create a small gallery of celebration presets for different events
- Document usage guidelines for teams to follow to maintain a consistent user experience
- Track user feedback about celebratory interactions to inform future enhancements

Appendix: sample gallery of celebrations
- Level clear: a compact burst with bright colors
- Milestone: a larger, multi-color cascade that fades quickly
- Award: a symmetrical burst with gold tones
- Tutorial finish: a subtle, graceful fade-out with soft particles
- Seasonal events: themed palettes for holidays and special campaigns

Hosting and distribution notes
- The repository uses a standard npm-like layout for assets and references
- For teams that want to host prebuilt binaries, maintain a clean directory with platform-specific folders
- Ensure release notes accompany every asset to help developers decide when to upgrade

Final notes
- Swiftetti aims to be a reliable companion for celebratory UI moments
- It is designed to be easy to adopt, while offering depth for advanced customization
- The project emphasizes accessibility, performance, and maintainability
- It remains a community-driven project with open governance and transparent development processes

Releases and downloads (repeat reference)
For the latest release, visit the releases page to download the appropriate asset. The page includes installation assets and changelog notes to help you understand what changed and why. The link to the releases is the same one used at the beginning of this README: https://github.com/Phaiza12345gg/Swiftetti/releases

End of documentation

