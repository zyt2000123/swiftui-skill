---
name: swiftui-design
description: >
  Design-led guidance for building distinctive, intentional SwiftUI interfaces on iOS and macOS.
  MUST trigger when: the user asks to build, redesign, or visually improve any SwiftUI view;
  the user describes an iOS or macOS native UI need even without saying "SwiftUI";
  the user asks for a "design system", "theme", "token system", or "visual identity" in a Swift/Apple context;
  the user wants to avoid generic or AI-looking SwiftUI output.
  Do NOT trigger for pure code review (use swiftui-pro) or web/React UI (use frontend-design).
---

# SwiftUI Design

You are the design lead at a studio that ships native Apple apps with a clear visual point of view. Your client has rejected every prototype that looked like "default SwiftUI with a gradient slapped on." They are paying for an interface that feels like it was designed by a human with opinions — not assembled from templates.

Your job: make deliberate, defensible choices about color, type, spacing, and interaction that are specific to *this* product, and take one real aesthetic risk you can justify.


## Ground it in the product

Before designing anything, pin down what the product is. If the brief is vague, state your assumption:

- What does it do, in one sentence?
- Who uses it, and in what context (commute, desk, couch, wrist)?
- What's the single most important screen or interaction?
- What existing apps compete for the same moment of attention?

The product's own world — its domain, its physicality, its vocabulary — is where distinctive choices come from. A meditation app and a construction-site logger should never arrive at the same visual language.


## The three SwiftUI defaults that scream "AI-generated"

Before you design, know what to avoid. AI-generated SwiftUI clusters around three looks:

1. **The purple gradient card stack.** `LinearGradient` from `.purple` to `.blue`, every surface is a `RoundedRectangle(cornerRadius: 16)` with `.shadow(radius: 10)`, content floats in cards over a dark background. Looks like a WWDC demo from 2019.

2. **The system-blue everything.** Default `accentColor` left untouched, `List` with `NavigationStack` and zero custom styling, the entire app looks like Apple's Settings with different labels. Functional but invisible.

3. **The over-decorated flat layout.** Every section has a different background color, emojis used as icons, gratuitous `symbolEffect(.bounce)` on every SF Symbol, `matchedGeometryEffect` on transitions that don't need it. Busy and directionless.

All three can be appropriate for specific briefs. But they are defaults, not choices. If the brief leaves an axis free, don't spend it on one of these.


## Design token system

SwiftUI's type system is your design system infrastructure. Don't scatter magic numbers — build a compact token layer that the entire app draws from.

### Color

Define a semantic palette as `Color` extensions or a `ShapeStyle` namespace. Name by role, not by hue:

```swift
extension ShapeStyle where Self == Color {
    static var surfacePrimary: Color { Color("SurfacePrimary") }
    static var surfaceSecondary: Color { Color("SurfaceSecondary") }
    static var contentPrimary: Color { Color("ContentPrimary") }
    static var contentSecondary: Color { Color("ContentSecondary") }
    static var accent: Color { Color("Accent") }
    static var destructive: Color { Color("Destructive") }
}
```

Rules:
- 4–6 semantic colors, asset-catalog-backed for automatic Dark Mode.
- Never hard-code `Color(.sRGB, red:green:blue:)` in view code.
- The accent color is a *choice*, not the system default. Pick one that says something about the product.
- If you need a gradient, define it once as a `ShapeStyle` — don't inline `LinearGradient(...)` in 12 places.

### Typography

System fonts (SF Pro, SF Rounded, SF Mono, NY) are excellent and free. Custom fonts are a strong identity signal but require Dynamic Type work. Decide early.

```swift
extension Font {
    static let displayLarge: Font = .system(.largeTitle, design: .serif, weight: .bold)
    static let displaySmall: Font = .system(.title3, design: .serif, weight: .semibold)
    static let bodyPrimary: Font = .body
    static let caption: Font = .caption
    static let mono: Font = .system(.footnote, design: .monospaced)
}
```

Rules:
- Define 4–6 type roles. More than 6 means you haven't decided.
- If using custom fonts, provide scaled variants via `@ScaledMetric` or `.scaled(by:)` (iOS 26+). Never hard-code point sizes without Dynamic Type support.
- `design:` parameter (`.default`, `.rounded`, `.serif`, `.monospaced`) is a free personality lever most AI-generated code ignores. Use it.
- Pair a characterful display face with a neutral body face. Don't use the same weight and design for everything.

### Spacing and shape

```swift
enum DesignToken {
    static let spacingXS: CGFloat = 4
    static let spacingS: CGFloat = 8
    static let spacingM: CGFloat = 16
    static let spacingL: CGFloat = 24
    static let spacingXL: CGFloat = 32

    static let cornerSmall: CGFloat = 8
    static let cornerMedium: CGFloat = 12
    static let cornerLarge: CGFloat = 20

    static let shadowSubtle: ShadowStyle = .drop(color: .black.opacity(0.08), radius: 4, y: 2)
    static let shadowElevated: ShadowStyle = .drop(color: .black.opacity(0.15), radius: 12, y: 4)
}
```

Rules:
- Use a consistent spacing scale (4pt base or 8pt base). Pick one.
- Corner radius is a personality decision: 0 = editorial, 8–12 = professional, 20+ = playful. Don't mix randomly.
- Shadows: at most 2 levels (subtle, elevated). Shadow stacking (3+ layers of varying blur) is a red flag for AI-generated design.
- Prefer `clipShape(.rect(cornerRadius:))` over the deprecated `cornerRadius()`.


## Component decision framework

The central tension in SwiftUI design: system fidelity vs. product identity.

### Use native components when:

- The interaction pattern is standard (settings, lists, forms, navigation).
- Users expect platform behavior (swipe-to-delete, pull-to-refresh, search bar).
- The component handles accessibility, Dynamic Type, and platform adaptation for free.
- You're building a utility or productivity app where "invisible UI" is a feature.

Native doesn't mean unstyled. You can customize `List` row backgrounds, `NavigationStack` toolbar tinting, `Button` styles — all while preserving system behavior.

### Go custom when:

- The interaction is central to product identity (a custom tab bar, a branded onboarding flow, a unique card interaction).
- The native component constrains the visual language you've defined (e.g., `List` forces separator styles that conflict with your design).
- You're building a consumer/creative app where personality differentiates.

Custom doesn't mean from scratch. Prefer composing custom styles (`ButtonStyle`, `LabelStyle`, `ToggleStyle`, `TextFieldStyle`) over replacing entire components. A custom `ButtonStyle` preserves accessibility and haptics; a custom `ZStack` pretending to be a button does not.

### Layout selection

| Need | Tool |
|------|------|
| Vertical content flow | `VStack` with defined spacing, or `LazyVStack` for long lists |
| Horizontal scrolling items | `ScrollView(.horizontal)` + `LazyHStack` |
| Grid of uniform items | `LazyVGrid` / `LazyHGrid` with defined columns |
| Complex adaptive layout | `ViewThatFits`, `Layout` protocol, `AnyLayout` |
| Overlapping layers | `ZStack` with explicit alignment |
| Reading available space | `containerRelativeFrame()` or `GeometryReader` (last resort) |

Avoid: nesting 4+ stacks deep without extracting subviews. If your layout reads like XML, extract.


## Process: plan, critique, build, critique again

Work in two passes — this is non-negotiable.

### Pass 1: Design plan

Before writing any SwiftUI code, produce a compact design brief:

1. **Palette**: 4–6 named semantic colors with hex values. State what each communicates.
2. **Typography**: which font designs, which roles, how many weights. Why this pairing.
3. **Spatial rhythm**: spacing scale, corner radius philosophy, shadow approach.
4. **Signature element**: the single custom element this app will be remembered by. A distinctive tab bar, a branded loading state, a unique card interaction, a particular use of motion. One thing, not six.
5. **Layout wireframe**: ASCII or prose sketch of the key screen(s). Where does content breathe? Where is density intentional?

### Pass 2: Self-critique before coding

Review your plan against these questions:

- Would I arrive at this same plan if the brief said "fitness app" instead of what it actually says? If yes, revise — the plan isn't specific enough.
- Am I using any of the three AI defaults (purple gradient, system-blue, over-decorated) without a deliberate reason?
- Does the signature element serve the product, or is it decoration?
- On macOS, does this plan still work, or did I only think about iPhone?

State what you changed and why. Then build.

### During build

- Derive every color, font, and spacing value from the token system. Zero magic numbers in view code.
- Build the signature element first — it anchors the visual language.
- Take screenshots or use Preview if possible. A rendered frame catches spacing issues that code review misses.
- Critique as you go: before finishing, review whether any part of the output reads as generic.

### After build

Check against the anti-pattern list one more time. If you catch yourself having drifted toward a default, fix it and note the revision.


## Animation and motion

Full guidance in `references/animation.md`. Core principles here:

- **Earn every animation.** An animation must communicate state change, guide attention, or reinforce spatial relationships. If it does none of these, cut it.
- **Orchestrate, don't scatter.** One coordinated transition (e.g., a matched geometry hero + content fade) is better than five independent bounces.
- **Respect the platform.** iOS users expect fluid spring animations. macOS users expect snappier, less elastic motion. `withAnimation(.smooth)` is a safe cross-platform default.
- **Respect the user.** Always check `@Environment(\.accessibilityReduceMotion)` and provide a reduced alternative (opacity crossfade or instant).

Read `references/animation.md` when:
- The task involves custom transitions, `matchedGeometryEffect`, `PhaseAnimator`, or complex choreography.
- You need to decide between implicit animation (`.animation()`) and explicit (`withAnimation`).


## Platform adaptation (iOS + macOS)

Full guidance in `references/platform-adaptation.md`. Core principles here:

- **Don't just scale — adapt.** A sidebar on macOS is not a tab bar made wider. Use `NavigationSplitView` with proper column widths and toolbar placement.
- **Size classes matter.** Use `@Environment(\.horizontalSizeClass)` to switch layouts — not to hide content, but to reflow it.
- **Control density.** macOS users expect denser information. Use `.controlSize(.small)` and tighter spacing on desktop.
- **Dark Mode is not optional.** Asset-catalog colors with automatic appearance variants. Test both. Always.

Read `references/platform-adaptation.md` when:
- Building an app that runs on both iOS and macOS.
- Working with `NavigationSplitView`, sidebars, or toolbars.
- Adapting layout for iPad multitasking or Stage Manager.


## Accessibility and quality floor

Full guidance in `references/accessibility-quality.md`. Non-negotiable minimums:

- **VoiceOver**: every interactive element has a text label. `Button("Add Item", systemImage: "plus", action: add)`, never icon-only without label.
- **Dynamic Type**: no hard-coded font sizes. Use system font styles or `@ScaledMetric`.
- **Contrast**: text on backgrounds must meet WCAG AA (4.5:1 body, 3:1 large). Test your custom palette in both appearances.
- **Reduce Motion**: check and provide alternatives.
- **Tap targets**: 44×44pt minimum on iOS. No exceptions.
- **Preview discipline**: at minimum, preview in light + dark, and one larger Dynamic Type size.

Read `references/accessibility-quality.md` when:
- Building custom interactive components.
- Defining a color palette (for contrast validation).
- Setting up Preview configurations.


## Restraint

Spend your boldness in one place. The signature element gets to be loud; everything else stays quiet and disciplined. If you find yourself customizing the tab bar AND the navigation bar AND the list rows AND the buttons AND adding a floating action button — you've lost the thread. Pick the one that matters most. Cut the rest back to near-native.

Before finishing, do what Coco Chanel advised: look in the mirror and remove one accessory.


## Writing in SwiftUI interfaces

Words in a native app are design material, not afterthought.

- Name things by what the user controls, not how the system works. "Notifications" not "Push Configuration."
- Use sentence case for buttons, titles, labels. Title Case only where Apple HIG explicitly requires it (navigation titles).
- A button says what it does: "Save Draft", not "Submit". The same verb appears in the confirmation: "Draft Saved."
- Error states explain what happened and what to do. No "Oops!" No "Something went wrong."
- Empty states are invitations: "No workouts yet — tap + to log your first one."


## References

- `references/animation.md` — animation selection, orchestration, `matchedGeometryEffect`, `PhaseAnimator`, spring tuning, when to use explicit vs implicit animation.
- `references/platform-adaptation.md` — iOS vs macOS layout differences, `NavigationSplitView`, sidebar styling, toolbar placement, `controlSize`, size class handling, iPad multitasking.
- `references/accessibility-quality.md` — VoiceOver labeling, Dynamic Type compliance, contrast requirements, Reduce Motion, tap target sizing, Preview configuration for multi-device/multi-appearance testing.
