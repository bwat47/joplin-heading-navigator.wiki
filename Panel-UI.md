# Panel UI

The `HeadingPanel` class (`src/contentScripts/ui/headingPanel.ts`) implements the floating panel interface for heading navigation.

## Structure

The panel DOM hierarchy:

```
.heading-navigator-panel
  └── .heading-navigator-input (search field)
  └── .heading-navigator-list
        └── .heading-navigator-item (per heading)
              ├── .heading-navigator-item-level (H1, H2, etc.)
              ├── .heading-navigator-item-text (heading text)
              └── .heading-navigator-copy-button
```

## Initialization

The panel is constructed with callbacks for user actions:

```typescript
const panel = new HeadingPanel(view, {
    onPreview: (heading) => { /* scroll to heading */ },
    onSelect: (heading) => { /* commit selection */ },
    onClose: (reason) => { /* handle escape/blur */ },
    onCopy: (heading) => { /* copy link */ }
}, dimensions, isMobile);
```

## Fuzzy Filtering

Uses `fuzzysort` library for Sublime Text-style matching:

- **Empty Query**: Returns all headings in document order
- **With Query**: Returns headings ranked by match relevance
- **Highlighting**: Matched characters wrapped in `<b>` tags via DOM manipulation (not innerHTML)

```typescript
const results = fuzzysort.go(query, headings, {
    key: 'text',
    limit: 100,
    threshold: -10000,
});
```

## Keyboard Navigation

| Key | Action |
|-----|--------|
| Arrow Down / Tab | Move selection down (wraps) |
| Arrow Up / Shift+Tab | Move selection up (wraps) |
| Enter | Confirm selection and close |
| Escape | Cancel and restore original position |

Navigation triggers immediate preview scrolling with debounced callbacks (30ms) to prevent scroll jitter during rapid key repeat.

## Incremental DOM Rendering

The panel uses keyed reconciliation for efficient updates:

1. **Build Item Map**: Index existing items by heading ID
2. **Remove Stale**: Delete items no longer in filtered list
3. **Update/Create**: Reuse existing nodes or create new ones
4. **Reorder**: Ensure correct DOM order via `insertBefore`

This approach minimizes DOM thrashing when filtering or when document edits change headings.

## Copy Button

Each heading item includes a hover-visible copy button:

- **Desktop**: Appears on hover, triggers `onCopy` callback
- **Feedback**: Morphs to checkmark icon then fades out (managed by `CopyButtonController`)
- **Mobile**: Hidden; replaced by long-press gesture

## Mobile Adaptations

When `isMobile` is true:

- **Layout**: Panel uses `position: fixed` centered in viewport instead of absolute positioning
- **Touch Targets**: Increased padding for easier tapping
- **Long Press Copy**: 600ms touch-and-hold triggers copy with haptic feedback
- **Gesture Cancellation**: Scrolling >10px cancels pending long-press to prevent accidental copies
- **Input Zoom Prevention**: 16px font size prevents iOS auto-zoom on focus

## Theme Integration

Styles are generated via `createPanelCss()` using Joplin CSS variables:

```css
background-color: var(--joplin-background-color3, #f4f5f6);
color: var(--joplin-color, #32373f);
border: 1px solid var(--joplin-divider-color, #dddddd);
```

The panel automatically adapts to light/dark themes and custom user themes without JavaScript color computation. Only dynamic dimensions (width, maxHeight) are injected at runtime.

## Scroll-into-View

Uses manual scroll positioning instead of `scrollIntoView()` for smoother behavior:

```typescript
private scrollActiveItemIntoView(): void {
    const containerRect = container.getBoundingClientRect();
    const itemRect = activeItem.getBoundingClientRect();

    const itemTop = itemRect.top - containerRect.top + container.scrollTop;
    if (itemTop < container.scrollTop) {
        container.scrollTop = itemTop;
    }
    // ... similar for bottom edge
}
```

This avoids layout thrash during rapid selection changes and prevents accidental scrolling of parent containers.
