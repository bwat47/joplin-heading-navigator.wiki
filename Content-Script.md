# Content Script

The content script (`src/contentScripts/headingNavigator.ts`) runs inside CodeMirror 6 and manages the heading navigation workflow.

## Integration Pattern

The content script exports a factory function that receives a `ContentScriptContext` for messaging and returns a `MarkdownEditorContentScriptModule`:

```typescript
export default function headingNavigator(context: ContentScriptContext): MarkdownEditorContentScriptModule {
    return {
        plugin: (editorControl: CodeMirrorControl) => {
            // Extension and command registration
        }
    };
}
```

## Responsibilities

### Editor Command Registration
Registers `headingNavigator.togglePanel` as an editor command that the plugin host invokes via `editor.execCommand`. This command receives panel dimensions and mobile flag as arguments.

### Document State Tracking
Maintains a listener on `EditorView.updateListener` that recomputes headings when the document changes while the panel is open. Skips all work when the panel is closed for performance.

### Panel Lifecycle
Coordinates the `HeadingPanel` instance:
- **Open**: Computes headings, snapshots selection/scroll state, opens panel with active heading
- **Update**: Refreshes heading list on document changes
- **Close**: Destroys panel, optionally restores original selection/scroll position

### Selection Management
Handles navigation actions from the panel:
- **Preview**: Sets editor selection and scrolls heading into view without closing panel
- **Select**: Commits the selection, closes panel, focuses editor
- **Cancel**: Restores original selection and scroll position

### Message Bridging
Forwards copy requests to the plugin host:

```typescript
const message: ContentScriptToPluginMessage = {
    type: 'copyHeadingLink',
    noteId,
    headingText: heading.text,
    headingAnchor: heading.anchor,
};
await context.postMessage(message);
```

## Active Heading Detection

The active heading is determined by cursor position:

```typescript
function findActiveHeadingId(headings: HeadingItem[], position: number): string | null {
    let candidate: HeadingItem | null = null;
    for (const heading of headings) {
        if (heading.from <= position) {
            candidate = heading;
        } else {
            break;
        }
    }
    return candidate?.id ?? headings[0].id;
}
```

Returns the last heading that starts at or before the cursor position, making it the "current section" for navigation purposes.

## Selection Restoration

When the panel is cancelled with Escape, the original editor state is restored:

1. **Selection Range**: Captured on panel open as `{ from, to }`
2. **Scroll Position**: Captured via `view.scrollSnapshot()` for pixel-perfect restoration
3. **Restoration**: Applied via dispatch with the snapshot as an effect

This ensures users can explore headings freely without losing their place.

## Mobile Detection

Mobile platform is detected by the plugin host and passed to the content script:

```typescript
const versionInfo = await joplin.versionInfo();
const isMobile = versionInfo.platform === 'mobile';
```

The content script forwards this to `HeadingPanel` for responsive layout behavior.
