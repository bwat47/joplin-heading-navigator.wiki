# Scroll Verification

The scroll verification system ensures headings stay pinned to the viewport top despite dynamic content that causes layout shifts after initial scroll.

## The Problem

When navigating to a heading, several factors can push it out of view after `scrollIntoView`:

1. **Rich Markdown Images**: Image placeholders replaced with actual images after rendering
2. **Code Block Highlighting**: Syntax highlighting applied asynchronously
3. **Widget Rebuilds**: CodeMirror decoration widgets rebuilt on selection changes
4. **Late Asset Loading**: External content that loads after initial layout

These shifts happen 50-300ms after the initial scroll, making the heading appear to "jump away" from where the user expected it.

## Solution: Two-Phase Verification

The system uses a retry loop that verifies scroll position after short delays:

```
Initial Scroll → Wait 160ms → Verify → (if needed) Scroll + Wait 260ms → Verify
```

### Timing Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `SCROLL_VERIFY_DELAY_MS` | 160ms | First verification (~2 animation frames) |
| `SCROLL_VERIFY_RETRY_DELAY_MS` | 260ms | Second verification (late layout shifts) |
| `SCROLL_VERIFY_TOLERANCE_PX` | 12px | Acceptable offset below viewport top |
| `SCROLL_VERIFY_NEGATIVE_TOLERANCE_PX` | 1.5px | Stricter tolerance above viewport top |
| `SCROLL_VERIFY_MAX_ATTEMPTS` | 2 | Maximum retry attempts |

## Implementation

### Measurement Phase
Uses CodeMirror's `requestMeasure` for safe DOM access:

```typescript
view.requestMeasure({
    read(measureView) {
        // Measure heading position relative to viewport
        const blockMeasurement = measureSelectionBlock(measureView, selection);
        return {
            status: 'geometry',
            blockTopOffset: blockMeasurement.blockTopOffset,
            viewportTop: blockMeasurement.viewportTop,
        };
    },
    write(measurement, measureView) {
        // Apply corrective scroll if needed
        if (needsScroll) {
            measureView.scrollDOM.scrollTop = targetScrollTop;
            measureView.dispatch({
                effects: EditorView.scrollIntoView(selection, { y: 'start' }),
            });
        }
    }
});
```

### Position Calculation

```typescript
function measureSelectionBlock(view, selection) {
    const scrollDOM = view.scrollDOM;
    const rect = scrollDOM.getBoundingClientRect();
    const start = view.coordsAtPos(selection.from);

    return {
        blockTopOffset: start.top - rect.top,  // Distance from viewport top
        viewportTop: scrollDOM.scrollTop,       // Current scroll position
    };
}
```

### Scroll Decision

The system scrolls if the heading is:
- More than 12px below the viewport top (drifted down)
- More than 1.5px above the viewport top (drifted up, stricter tolerance)

```typescript
const needsScroll = offsetFromViewportTop < 0
    ? Math.abs(offsetFromViewportTop) > 1.5  // Above viewport
    : offsetFromViewportTop > 12;             // Below viewport
```

## Abort Conditions

Verification stops early when:

1. **User Moved Cursor**: Selection no longer matches the target heading
2. **Max Attempts Reached**: After 2 attempts, give up to prevent infinite loops
3. **Measurement Failure**: DOM geometry unavailable (rare edge case)

```typescript
if (!isSameSelection(selection, targetRange)) {
    return null; // Abort - user navigated elsewhere
}
```

## Mobile Considerations

Mobile WebViews have different event timing that can cause CodeMirror's write phase to overlap with other updates. Scroll dispatches are deferred via `setTimeout(fn, 0)` to avoid "update is in progress" errors:

```typescript
setTimeout(() => {
    measureView.dispatch({
        effects: EditorView.scrollIntoView(selection, { y: 'start' }),
    });
    verify(attempt + 1);
}, 0);
```

## Timeout Management

Active verification timeouts are tracked per editor instance using a `WeakMap`:

```typescript
const scrollVerificationTimeouts = new WeakMap<EditorView, number>();
```

- **Automatic cleanup**: WeakMap ensures cleanup when editors are destroyed
- **Cancellation**: Previous verification cancelled when starting new navigation
- **No leaks**: Timeout IDs removed immediately after execution
