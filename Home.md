# Heading Navigator

A Joplin plugin that provides a quick "Go to Heading" workflow inside Joplin's CodeMirror 6 markdown editor, inspired by Sublime Text's symbol palette.

## Key Goal

Enable fast document navigation through a filterable, keyboard-navigable heading list that previews headings as you browse and supports copying heading links for cross-note references.

## Core Features

- **Fuzzy Filtering**: Sublime Text-style fuzzy search that ranks headings by match relevance
- **Live Preview**: Scroll to headings as you navigate the list without committing
- **Keyboard Navigation**: Full keyboard support with arrow keys, tab cycling, and escape to cancel
- **Copy Heading Links**: Generate markdown links to headings for cross-note navigation
- **Theme Integration**: Automatic styling via Joplin's CSS variables for light/dark themes
- **Mobile Support**: Responsive modal layout with touch interactions (long-press to copy)

## Documentation

- [[Architecture]] - High-level design and component overview
- [[Content-Script]] - CodeMirror integration and editor state management
- [[Panel-UI]] - Floating panel implementation and interaction handling
- [[Heading-Parsing]] - Lezer-based markdown heading extraction
- [[Scroll-Verification]] - Reliable heading navigation with dynamic content
