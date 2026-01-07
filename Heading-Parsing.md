# Heading Parsing

The heading extractor (`src/headingExtractor.ts`) uses the Lezer Markdown parser to detect headings and generate clean, navigable metadata.

## Parser Integration

Uses `@lezer/markdown` for AST-based heading detection:

```typescript
import { parser } from '@lezer/markdown';

const tree = parser.parse(content);
tree.iterate({
    enter(node) {
        const level = parseHeadingLevel(node.type.name);
        // Process ATXHeading1-6 and SetextHeading1-2 nodes
    }
});
```

## Heading Types

| Markdown Syntax | Node Type | Level |
|-----------------|-----------|-------|
| `# Heading` | ATXHeading1 | 1 |
| `## Heading` | ATXHeading2 | 2 |
| `Heading` + `===` underline | SetextHeading1 | 1 |
| `Heading` + `---` underline | SetextHeading2 | 2 |

## Text Extraction

The `extractInlineText()` function recursively walks the AST to extract clean text:

### Handled Elements
- **Text/CodeText**: Included verbatim
- **EmphasisMark, StrongMark, etc.**: Skipped (just the marks, content is included)
- **HeaderMark**: Skipped (ATX `#` symbols and Setext underlines)
- **Escape nodes**: Backslash removed, character kept (`\*` becomes `*`)
- **HTMLTag**: Skipped entirely
- **Links**: URL and labels skipped, link text included
- **Images**: Skipped entirely (no alt text extraction)

### Gap Handling
Text between inline elements (gaps not covered by child nodes) is captured:

```typescript
if (from > lastPos) {
    out += doc.slice(lastPos, from);
}
```

This ensures plain text around formatted elements is preserved.

## HeadingItem Structure

Each extracted heading produces:

```typescript
interface HeadingItem {
    id: string;       // Stable ID: "heading-{from}"
    text: string;     // Clean text without markdown
    level: number;    // 1-6
    from: number;     // Byte offset (start)
    to: number;       // Byte offset (end)
    line: number;     // 0-indexed line number
    anchor: string;   // GitHub-compatible slug
}
```

## Anchor Generation

Anchors are generated using `@joplin/fork-uslug` for GitHub/Joplin compatibility:

```typescript
const anchor = uslug(headingText); // "My Heading" -> "my-heading"
```

### Deduplication
Duplicate anchors are suffixed with incrementing numbers:

| Heading Text | Anchor |
|--------------|--------|
| Introduction | `introduction` |
| Introduction | `introduction-2` |
| Introduction | `introduction-3` |

## Line Number Conversion

Uses CodeMirror's `Text` class for efficient byte-to-line conversion:

```typescript
import { Text } from '@codemirror/state';

const doc = Text.of(content.split('\n'));
const lineNumber = doc.lineAt(byteOffset).number - 1; // 0-indexed
```

## Error Handling

Parsing errors are caught and logged, returning an empty array to prevent UI crashes:

```typescript
try {
    const tree = parser.parse(content);
    // ...
} catch (error) {
    logger.error('Failed to extract headings', error);
    return [];
}
```

## Example

Input:
```markdown
# Introduction
## **Bold** Section
## Bold Section
```

Output:
```javascript
[
    { id: 'heading-0', text: 'Introduction', level: 1, anchor: 'introduction', line: 0 },
    { id: 'heading-16', text: 'Bold Section', level: 2, anchor: 'bold-section', line: 1 },
    { id: 'heading-37', text: 'Bold Section', level: 2, anchor: 'bold-section-2', line: 2 }
]
```
