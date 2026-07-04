# Animation and Motion

## When to animate

Animate only when the motion communicates something the user needs:

| Purpose | Example | Worth it? |
|---------|---------|-----------|
| State change feedback | Toggle switches, button press states | Yes — system provides most of this for free |
| Spatial continuity | Hero transition between list and detail | Yes — reduces cognitive load |
| Attention guidance | New item appearing in a list | Yes — subtle fade/slide |
| Progress indication | Loading skeleton, upload progress | Yes — reduces perceived wait |
| Decoration | Bouncing icon on idle screen | Rarely — earn it or cut it |
| "Wow factor" for its own sake | Parallax on every scroll | No — save it for the signature element |

If you can't name what the animation communicates, delete it.


## Implicit vs explicit animation

**Implicit** (`.animation(.spring, value: isExpanded)`):
- Tied to a specific state change. Predictable and scoped.
- Preferred for single-property changes on a single view.
- Always specify the `value:` parameter — never use the deprecated parameterless `.animation(.spring)`.

**Explicit** (`withAnimation(.spring) { isExpanded.toggle() }`):
- Controls which state changes animate and which don't.
- Preferred when one action triggers multiple view updates and you want all of them coordinated.
- Preferred for user-initiated actions (button taps, gestures).

Rule of thumb: if the animation is a response to user action, use explicit. If it's a response to data change, use implicit.


## Spring animations

SwiftUI's spring system is the default for good reason. Avoid `linear` and `easeInOut` unless you have a specific reason (e.g., looping progress indicators).

```swift
// Recommended defaults
withAnimation(.smooth) { }           // general purpose, works cross-platform
withAnimation(.snappy) { }           // quick, responsive — good for macOS
withAnimation(.bouncy) { }           // playful — use sparingly

// Custom spring when defaults don't fit
withAnimation(.spring(duration: 0.35, bounce: 0.2)) { }
```

Platform guidance:
- **iOS**: `.smooth` or `.bouncy` with moderate bounce. Users expect fluidity.
- **macOS**: `.snappy` or `.smooth` with near-zero bounce. Desktop interactions feel snappier.
- **Cross-platform**: `.smooth` is the safe choice.


## Transitions

For views entering/exiting the hierarchy:

```swift
// Good: purposeful, directional
.transition(.move(edge: .bottom).combined(with: .opacity))
.transition(.scale(scale: 0.8).combined(with: .opacity))

// Adequate: simple, unobtrusive
.transition(.opacity)

// Avoid: asymmetric transitions that confuse spatial logic
// (unless the asymmetry communicates something real, like "sent" vs "received")
```

Prefer `.combined(with: .opacity)` on most transitions — pure scale or move without fade looks unfinished.


## matchedGeometryEffect

Powerful but overused in AI-generated code. Rules:

1. **Use for hero transitions** between two views that represent the same data (e.g., thumbnail → full image, list row → detail card).
2. **Don't use for decorative parallels** between unrelated views.
3. **Always pair with `@Namespace`** — never create a namespace inside a view body.
4. **Ensure only one view with the same ID is visible at a time** — use `if/else`, not opacity toggling.

```swift
@Namespace private var heroNamespace

// In list view
Image(item.thumbnail)
    .matchedGeometryEffect(id: item.id, in: heroNamespace)

// In detail view (mutually exclusive with above via if/else)
Image(item.fullImage)
    .matchedGeometryEffect(id: item.id, in: heroNamespace)
```


## PhaseAnimator

For multi-step, sequenced animations (iOS 17+):

```swift
PhaseAnimator([Phase.initial, .expanded, .settled]) { content, phase in
    content
        .scaleEffect(phase == .expanded ? 1.1 : 1.0)
        .opacity(phase == .initial ? 0 : 1)
} animation: { phase in
    switch phase {
    case .initial: .smooth(duration: 0.3)
    case .expanded: .spring(duration: 0.2, bounce: 0.3)
    case .settled: .smooth(duration: 0.2)
    }
}
```

Use when:
- You need a choreographed sequence (appear → scale up → settle).
- A single `withAnimation` can't express the timing you want.

Don't use when:
- A simple `.transition()` would suffice.
- The animation is a one-shot response to user action (use explicit `withAnimation` instead).


## Symbol effects

SF Symbols have built-in effects. Use with restraint:

```swift
Image(systemName: "bell")
    .symbolEffect(.bounce, value: notificationCount)  // on change only

Image(systemName: "arrow.down.circle")
    .symbolEffect(.pulse)  // continuous — use for active states like downloading
```

- `.bounce` on value change: good for notification badges, completion checkmarks.
- `.pulse` continuous: only for genuinely active states (downloading, syncing). Not for idle decoration.
- `.wiggle`, `.breathe`, `.rotate`: very situational. If every icon on the screen is doing something, nothing is doing something.


## Reduce Motion

Non-negotiable. Check and adapt:

```swift
@Environment(\.accessibilityReduceMotion) private var reduceMotion

withAnimation(reduceMotion ? .none : .smooth) {
    isExpanded.toggle()
}

// For transitions
.transition(reduceMotion ? .opacity : .move(edge: .bottom).combined(with: .opacity))
```

When Reduce Motion is on:
- Replace slides/bounces with opacity crossfades.
- Keep functional animations (progress bars) but remove decorative ones.
- `PhaseAnimator` sequences should collapse to a single final state.


## Common anti-patterns

- **Animating everything**: if 10 things animate simultaneously, nothing is guiding attention. Pick the most important one.
- **Mismatched durations**: related animations (e.g., card expanding + content fading in) should use the same duration or deliberately stagger. Random durations look like a bug.
- **Animation on appear without purpose**: a view fading in on first appear is fine. Every view sliding in from the bottom on every navigation push is exhausting.
- **Using `withAnimation` in `task()` or `onAppear`**: this animates the initial state, which often looks like a glitch. Use `.animation(_, value:)` tied to a specific state change instead.
