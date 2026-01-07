# Architecture

The Heading Navigator plugin is built on the CodeMirror 6 (CM6) architecture standard in Joplin. It implements a two-layer system: a plugin host with Joplin API access and a content script that runs inside the editor.

## High-Level Design

The plugin follows a split architecture required by Joplin's security model:

1. **Plugin Host** (`src/index.ts`): Runs with full Joplin API access. Handles privileged operations like clipboard writes and note data retrieval.

2. **Content Script** (`src/contentScripts/headingNavigator.ts`): Runs inside CodeMirror with direct editor access but no Joplin API. Manages the panel UI and editor state.

3. **Message Bridge**: Content script communicates with the plugin host via `postMessage` for operations requiring API access.

## Core Components

| File                                     | Responsibility                                                 |
| ---------------------------------------- | -------------------------------------------------------------- |
| `src/index.ts`                           | Plugin entry point, command registration, API message handling |
| `src/contentScripts/headingNavigator.ts` | CodeMirror integration, panel lifecycle, scroll verification   |
| `src/contentScripts/ui/headingPanel.ts`  | Floating panel DOM, keyboard/mouse interactions, filtering     |
| `src/contentScripts/ui/fuzzyFilter.ts`   | Fuzzy search ranking and match highlighting                    |
| `src/contentScripts/theme/panelTheme.ts` | CSS generation using Joplin theme variables                    |
| `src/headingExtractor.ts`                | Lezer-based heading parsing and anchor generation              |
| `src/linkFormatting.ts`                  | Markdown link formatting for copy functionality                |

## User Interface

### Panel Injection & Positioning

The panel is not a standard CodeMirror widget but a standalone DOM tree managed manually to ensure it floats correctly above all editor content.

- **Injection Target**: The panel `div` is appended to the editor's scroll wrapper (`view.scrollDOM.parentElement`) or the main editor element. This keeps it strictly associated with the specific editor instance (handling split views correctly).
- **CSS Strategy**:
  - **Styles**: A singleton `<style id="heading-navigator-styles">` block is injected into the document head the first time the panel opens.
  - **Desktop Layout**: Uses `position: absolute; top: 12px; right: 12px;` to float in the top-right corner. It stays relative to the editor container.
  - **Mobile Layout**: Switches to `position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);` to act as a focused modal. This prevents the keyboard from pushing the panel off-screen and handles viewport changes gracefully.
  - **Z-Index**: Uses `z-index: 2000` to ensure it sits above CodeMirror's content layers (selections, cursors).

## Data Flow

### 1. Command Trigger

User invokes "Go to Heading" via keyboard shortcut, menu, or toolbar button. The plugin host loads settings, detects platform (mobile/desktop), and forwards the command to the content script.

### 2. Panel Display

The content script extracts headings from the current document using the Lezer parser, determines the active heading based on cursor position, and opens the floating panel.

### 3. Navigation

As the user filters or navigates the heading list, the content script updates the editor selection and scrolls the heading into view. The scroll verification system ensures headings stay visible despite dynamic content.

### 4. Selection

When a heading is selected, the panel closes and the editor cursor is positioned at the heading. If cancelled with Escape, the original selection and scroll position are restored.

### 5. Copy Operation

Copy requests are sent to the plugin host via the message bridge. The host retrieves note metadata, formats the markdown link, and writes to the clipboard.

## State Management

- **Panel State**: Managed by `HeadingPanel` class with filtered list, selection index, and debounce timers
- **Editor State**: Selection and scroll position snapshots taken on panel open for restoration
- **Heading Cache**: Recomputed on document changes while panel is open; computed fresh on panel open

## Build System

The plugin uses the standard Joplin yo-joplin scaffold with Webpack. Key configuration:

- `plugin.config.json`: Defines extra content script compilation
- `src/manifest.json`: Exposes the command and registers the content script
- Content script outputs to `./contentScripts/headingNavigator.js`
