# Platform Adaptation (iOS + macOS)

## Mental model

iOS and macOS are not "same app, different screen size." They are different interaction paradigms:

- **iOS**: touch-first, full-screen focus, large tap targets, fluid transitions, scroll-heavy.
- **macOS**: pointer-first, multi-window, dense information, keyboard shortcuts, hover states.

An app that runs on both should feel native on both. "Scaled-up iPhone" on Mac is worse than no Mac version at all.


## Navigation patterns

### iOS (phone)

```swift
NavigationStack {
    List(items) { item in
        NavigationLink(value: item) { ItemRow(item: item) }
    }
    .navigationDestination(for: Item.self) { item in
        ItemDetail(item: item)
    }
}
```

- Tab bar at the bottom (`TabView` with `Tab` API) for top-level navigation.
- `NavigationStack` for drill-down within each tab.
- Never mix `NavigationLink(destination:)` and `navigationDestination(for:)`.

### iPad + macOS

```swift
NavigationSplitView {
    List(items, selection: $selectedItem) { item in
        NavigationLink(value: item) { ItemRow(item: item) }
    }
    .navigationSplitViewColumnWidth(min: 200, ideal: 260, max: 320)
} detail: {
    if let selectedItem {
        ItemDetail(item: selectedItem)
    } else {
        ContentUnavailableView("Select an item", systemImage: "doc")
    }
}
```

- Sidebar + detail split for content-browsing apps.
- Three-column split (`NavigationSplitView` with content column) for mail-like apps.
- Always provide a detail placeholder for empty selection state.
- Use `.navigationSplitViewColumnWidth()` to prevent awkward default sizing.


## Toolbar and controls

### Placement differences

| Intent | iOS | macOS |
|--------|-----|-------|
| Primary action | `.topBarTrailing` or `.bottomBar` | `.topBarTrailing` |
| Secondary action | `.topBarLeading` | `.topBarLeading` |
| Search | `.searchable()` (automatic) | `.searchable(placement: .sidebar)` |
| Destructive action | Swipe action or confirmation dialog | Toolbar button with confirmation |

### macOS-specific

```swift
#if os(macOS)
.toolbar {
    ToolbarItem(placement: .automatic) {
        Button("New Item", systemImage: "plus", action: addItem)
            .keyboardShortcut("n", modifiers: .command)
    }
}
#endif
```

- Add keyboard shortcuts for primary actions on macOS.
- Use `.controlSize(.small)` for toolbar controls on macOS — default size feels oversized.
- macOS toolbar buttons should use `.buttonStyle(.borderless)` or `.buttonStyle(.bordered)` — not the iOS-default `.borderedProminent`.


## Density and spacing

macOS users expect more information per screen. Adapt your `DesignToken` spacing:

```swift
extension DesignToken {
    #if os(macOS)
    static let listRowPadding: CGFloat = spacingS    // 8pt
    static let sectionSpacing: CGFloat = spacingM     // 16pt
    #else
    static let listRowPadding: CGFloat = spacingM     // 16pt
    static let sectionSpacing: CGFloat = spacingL     // 24pt
    #endif
}
```

Or use environment-driven adaptation:

```swift
@Environment(\.horizontalSizeClass) private var sizeClass

var bodySpacing: CGFloat {
    sizeClass == .compact ? DesignToken.spacingL : DesignToken.spacingM
}
```


## Size classes and adaptive layout

Use size classes to reflow, not to hide:

```swift
@Environment(\.horizontalSizeClass) private var horizontalSizeClass

var body: some View {
    if horizontalSizeClass == .compact {
        VStack { content }
    } else {
        HStack { content }
    }
}
```

Better: use `ViewThatFits` or `AnyLayout` for cleaner switching:

```swift
let layout = horizontalSizeClass == .compact
    ? AnyLayout(VStackLayout(spacing: DesignToken.spacingM))
    : AnyLayout(HStackLayout(spacing: DesignToken.spacingL))

layout { content }
```

Key scenarios:
- **iPhone portrait**: single-column, full-width cards.
- **iPhone landscape / iPad compact**: consider side-by-side where it adds value.
- **iPad regular / macOS**: multi-column, denser controls, more visible content.
- **iPad Stage Manager**: your app can be any size. Test with split view.


## Dark Mode

Non-negotiable on all platforms. Implementation:

1. **Asset catalog colors** with automatic Light/Dark variants. This is the only reliable way.
2. **Never assume background color.** Use semantic colors (`.background`, your custom `.surfacePrimary`), not `.white` or `Color(hex: "#FFFFFF")`.
3. **Test both modes.** Not "looks fine" — check contrast ratios, shadow visibility, image legibility.
4. **Elevation in dark mode.** On dark backgrounds, distinguish layers with slightly lighter surfaces, not shadows (shadows are invisible on dark backgrounds).

```swift
// Wrong — invisible elevation in dark mode
.shadow(color: .black.opacity(0.1), radius: 8)

// Right — surface color differentiation
.background(.surfaceSecondary)  // slightly lighter than .surfacePrimary in dark mode
```


## Conditional compilation vs. environment checks

Use `#if os()` for:
- Features that don't exist on the other platform (keyboard shortcuts, menu bar).
- Platform-specific framework imports.

Use environment checks for:
- Layout adaptation (size class, dynamic type size).
- Density adjustments that might change at runtime (iPad rotation, Stage Manager resize).

```swift
// Compile-time: this feature only exists on macOS
#if os(macOS)
.onCopyCommand { selectedItems.map { NSItemProvider(object: $0.title as NSString) } }
#endif

// Runtime: layout reflows based on available space
@Environment(\.horizontalSizeClass) private var sizeClass
```


## Common mistakes

- **Using `UIScreen.main.bounds`**: doesn't exist on macOS, gives wrong values on iPad with split view. Use `containerRelativeFrame()` or `GeometryReader`.
- **Forgetting `ContentUnavailableView`**: on iPad/macOS, the detail column needs a placeholder when nothing is selected.
- **Hard-coding toolbar placements**: `.navigationBarTrailing` is deprecated; use `.topBarTrailing`.
- **Ignoring hover on macOS**: pointer-based interfaces benefit from hover states. Use `.onHover` or `HoverEffect` to give feedback on interactive elements.
- **Testing only on iPhone 16 Pro**: test on SE (small), Pro Max (large), iPad (split view), and macOS (window resize). Four form factors, four chances to break.
