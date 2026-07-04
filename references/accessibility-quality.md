# Accessibility and Engineering Quality

## Non-negotiable baseline

These are not "nice to have." They are requirements. Ship without them and real users cannot use your app.


## VoiceOver

### Every interactive element needs a text label

```swift
// Correct: text label present, icon is visual-only
Button("Add Item", systemImage: "plus", action: addItem)

// Correct: visually icon-only but text is available to VoiceOver
Button("Add Item", systemImage: "plus", action: addItem)
    .labelStyle(.iconOnly)

// Wrong: invisible to VoiceOver
Button(action: addItem) {
    Image(systemName: "plus")
}
```

### Images

```swift
// Informative image: needs a label
Image("product-photo")
    .accessibilityLabel("Running shoes, side view")

// Decorative image: hide from VoiceOver
Image(decorative: "background-pattern")
// or
Image("background-pattern")
    .accessibilityHidden(true)
```

### Custom components

If you build a custom interactive component (not using `Button`, `Toggle`, etc.), you must:

1. Add `.accessibilityAddTraits(.isButton)` or appropriate trait.
2. Add `.accessibilityLabel()` with a meaningful description.
3. Add `.accessibilityHint()` if the action isn't obvious from the label.

```swift
RoundedRectangle(cornerRadius: 12)
    .onTapGesture { selectItem() }
    .accessibilityAddTraits(.isButton)
    .accessibilityLabel("Select \(item.name)")
    .accessibilityHint("Double-tap to select this item")
```

Better: use `Button` with a custom `ButtonStyle` instead. It handles all of this for free.

### Grouping

Group related elements so VoiceOver doesn't read each one separately:

```swift
HStack {
    Image(systemName: "star.fill")
    Text("4.8")
    Text("(127 reviews)")
}
.accessibilityElement(children: .combine)
// VoiceOver reads: "star.fill, 4.8, 127 reviews" as one element
```

For custom reading:

```swift
HStack { /* visual content */ }
    .accessibilityElement(children: .ignore)
    .accessibilityLabel("Rating: 4.8 out of 5, based on 127 reviews")
```


## Dynamic Type

### Rules

1. **Never hard-code point sizes** in production view code. Use system font styles: `.body`, `.headline`, `.title`, etc.
2. **Custom fonts must scale.** Use `@ScaledMetric` or `.scaled(by:)` (iOS 26+).
3. **Test at accessibility sizes.** Your layout must not break at `AX1`–`AX5`. Content can reflow; it must not clip or overlap.
4. **Fixed-height containers are usually wrong.** Use `.frame(minHeight:)` if you must constrain, never `.frame(height:)` for text containers.

```swift
// Correct: scales with Dynamic Type
@ScaledMetric(relativeTo: .body) private var iconSize: CGFloat = 24

Image(systemName: "star")
    .font(.system(size: iconSize))

// Wrong: fixed size ignores user preference
Image(systemName: "star")
    .font(.system(size: 24))
```

### Layout resilience

At large Dynamic Type sizes:
- Horizontal layouts (`HStack`) may need to become vertical (`VStack`). Use `ViewThatFits` or `@Environment(\.dynamicTypeSize)`.
- Truncation with `lineLimit(1)` should be deliberate, not a side effect of a fixed frame.
- Icons should scale with text — use `@ScaledMetric` for icon dimensions.

```swift
@Environment(\.dynamicTypeSize) private var typeSize

var body: some View {
    if typeSize.isAccessibilitySize {
        VStack(alignment: .leading) { labelContent }
    } else {
        HStack { labelContent }
    }
}
```


## Color contrast

### WCAG AA requirements

| Text type | Minimum ratio |
|-----------|--------------|
| Body text (< 18pt or < 14pt bold) | 4.5:1 |
| Large text (≥ 18pt or ≥ 14pt bold) | 3:1 |
| UI components and graphics | 3:1 |

### Validation process

When defining your color token palette:

1. For each text color + background color pair, calculate the contrast ratio.
2. Test in both Light and Dark Mode — a pair that passes in light may fail in dark.
3. Use the Accessibility Inspector in Xcode or an online contrast checker.
4. Your secondary/muted text colors are the most likely to fail. Check `.contentSecondary` especially.

### Differentiate Without Color

Respect `accessibilityDifferentiateWithoutColor`:

```swift
@Environment(\.accessibilityDifferentiateWithoutColor) private var differentiateWithoutColor

// If color is the only differentiator (e.g., status indicators), add a secondary signal
Circle()
    .fill(status.color)
    .overlay {
        if differentiateWithoutColor {
            Image(systemName: status.iconName)
                .font(.caption2)
        }
    }
```


## Reduce Motion

```swift
@Environment(\.accessibilityReduceMotion) private var reduceMotion
```

When on:
- Replace sliding/bouncing transitions with opacity fades or instant changes.
- Keep functional animations (progress indicators, loading spinners).
- Disable auto-playing animations, parallax effects, and continuous symbol effects.
- `PhaseAnimator` should snap to the final phase.

See `references/animation.md` for implementation patterns.


## Tap targets

- **Minimum 44×44pt on iOS.** This is Apple's guideline and it's tested in accessibility audits.
- Don't rely on the content being 44pt — use `.contentShape()` or padding to expand the hit area:

```swift
Button(action: toggle) {
    Image(systemName: "xmark")
        .font(.caption)  // visually small
}
.frame(minWidth: 44, minHeight: 44)  // tap target is large
.contentShape(Rectangle())
```

- On macOS, smaller targets are acceptable (pointer precision is higher), but `.controlSize(.small)` still maintains usable sizes.


## Preview discipline

Previews are your cheapest test. Configure them to catch problems early.

### Minimum preview set

```swift
#Preview("Light") {
    ContentView()
}

#Preview("Dark") {
    ContentView()
        .preferredColorScheme(.dark)
}

#Preview("Large Text") {
    ContentView()
        .dynamicTypeSize(.accessibility1)
}
```

### Recommended additions

```swift
#Preview("Small Device") {
    ContentView()
        .previewDevice("iPhone SE (3rd generation)")
}

#Preview("iPad") {
    ContentView()
        .previewDevice("iPad (10th generation)")
}

#Preview("Reduce Motion") {
    ContentView()
        .environment(\.accessibilityReduceMotion, true)
}
```

### Preview hygiene

- Use `#Preview` macro, not the legacy `PreviewProvider` protocol.
- Preview with realistic data, not empty states or single items. Three items is a useful minimum.
- If a view takes dependencies, provide `.preview`-suffixed static instances or use `@Previewable @State`.
- Don't leave broken previews in the codebase. If a preview doesn't compile, fix or remove it.


## Localization readiness

Even if shipping in one language initially:

1. **Don't hard-code strings** in view code. Use `String(localized:)` or string catalogs.
2. **Test with longer strings.** German and French are ~30% longer than English. Your layout should handle it.
3. **Support RTL.** Use `.leading`/`.trailing` alignment, never `.left`/`.right`.
4. **Use `Text` with format styles** for dates, numbers, currencies — never `String(format:)`.

```swift
// Right: respects locale
Text(price, format: .currency(code: "USD"))
Text(date, format: .dateTime.day().month().year())

// Wrong: ignores locale
Text(String(format: "$%.2f", price))
Text(dateFormatter.string(from: date))
```


## Checklist

Before considering a view "done," verify:

- [ ] Every button and interactive element has a text label for VoiceOver
- [ ] No hard-coded font sizes; all text uses system styles or `@ScaledMetric`
- [ ] Color contrast meets WCAG AA in both Light and Dark Mode
- [ ] Layout doesn't break at `accessibility1` Dynamic Type size
- [ ] Reduce Motion is checked and respected for non-functional animations
- [ ] All tap targets are ≥ 44×44pt on iOS
- [ ] Previews exist for Light, Dark, and at least one large Dynamic Type size
- [ ] No `.left`/`.right` alignment; uses `.leading`/`.trailing` instead
