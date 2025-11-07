# Architecture

Understanding how NightGardFileSystem is organized internally.

## Design Philosophy

NightGardFileSystem follows a **hierarchical organization model** inspired by physical libraries:

```
Library (Building)
└── Sections (Shelves)
    └── Collections (Shelf Areas)
        └── Binders (Books)
            └── Pages (Book Pages)
                └── Media (Pockets with photos)
```

## File Structure

### Physical Layout

```
OnionBlog/                          ← Library folder
├── index.json                      ← Library index (all binders)
├── Fiction-SciFi-Dune/            ← Binder folder
│   ├── toc.json                   ← Table of contents
│   ├── 2025-NOV-01-Analysis.md    ← Note/Page
│   ├── 2025-NOV-02-Quotes.md
│   └── media/                     ← Media pocket
│       ├── cover.jpg
│       └── map.png
└── Work-Projects-App/             ← Another binder
    ├── toc.json
    ├── 2025-NOV-05-Meeting.md
    └── media/
        └── screenshot.png
```

### JSON Indices

**Library Level (`index.json`):**
```json
{
  "libraryName": "OnionBlog",
  "createdDate": "2025-11-01T12:00:00Z",
  "lastModified": "2025-11-07T15:30:00Z",
  "notebooks": [
    {
      "id": "Fiction-SciFi-Dune",
      "displayName": "📚 Dune Analysis",
      "description": "Notes on Frank Herbert's Dune",
      "tags": ["Fiction", "Sci-Fi", "Classic"],
      "icon": "📚",
      "color": "blue",
      "noteCount": 12,
      "lastModified": "2025-11-07T14:00:00Z",
      "createdDate": "2025-11-01T10:00:00Z"
    }
  ]
}
```

**Binder Level (`toc.json`):**
```json
{
  "notebookName": "Fiction-SciFi-Dune",
  "displayName": "📚 Dune Analysis",
  "description": "Notes on Frank Herbert's Dune",
  "tags": ["Fiction", "Sci-Fi", "Classic"],
  "createdDate": "2025-11-01T10:00:00Z",
  "lastModified": "2025-11-07T14:00:00Z",
  "pages": [
    {
      "id": "2025-NOV-01-Analysis.md",
      "title": "Character Analysis",
      "tags": ["analysis", "characters"],
      "preview": "Paul Atreides undergoes significant...",
      "wordCount": 450,
      "createdDate": "2025-11-01T10:30:00Z",
      "lastModified": "2025-11-01T11:00:00Z",
      "hasFrontmatter": true
    }
  ]
}
```

## Component Architecture

### FileSystemManager

**Responsibilities:**
- Markdown file I/O
- Image extraction from `NSAttributedString`
- Image saving to `media/` folder
- Markdown generation with image references
- TOC updates

**Key Methods:**
- `saveNote()` - Writes markdown + updates TOC
- `loadNote()` - Reads markdown + loads images
- `deleteNote()` - Removes file
- `saveImage()` - Saves to media folder

**Internal Flow:**
```
saveNote()
  ↓
convertToMarkdown()
  ↓
Extract NSTextAttachment images
  ↓
Save each image to media/
  ↓
Generate markdown with ![](media/image.jpg)
  ↓
Write markdown file
  ↓
updateTableOfContents()
```

### IndexManager

**Responsibilities:**
- Library-wide indexing
- Binder metadata management
- TOC generation per binder
- JSON persistence

**Key Methods:**
- `rebuildLibraryIndex()` - Scans filesystem, builds index
- `loadLibraryIndex()` - Reads existing index
- `updateNotebookMetadata()` - Updates binder metadata

**Internal Flow:**
```
rebuildLibraryIndex()
  ↓
Scan library folder for subdirectories
  ↓
For each binder:
  - Count markdown files
  - Load toc.json if exists
  - Create NotebookMetadata
  ↓
Build LibraryIndex
  ↓
Write index.json
```

## Data Models

### Hierarchy

```
LibraryIndex
├── libraryName: String
├── createdDate: Date
├── lastModified: Date
└── notebooks: [NotebookMetadata]
    ├── id: String (folder name)
    ├── displayName: String
    ├── description: String
    ├── tags: [String]          ← [Section, Collection, ...keywords]
    │   ├── tags[0] = Section   (e.g., "Fiction", "Work")
    │   ├── tags[1] = Collection (e.g., "Sci-Fi", "Projects")
    │   └── tags[2+] = Keywords
    ├── icon: String?
    ├── color: String?
    ├── noteCount: Int
    ├── lastModified: Date
    └── createdDate: Date
```

### Tag System

Tags provide virtual grouping without filesystem nesting:

- **First tag (Section)**: Top-level category
  - Examples: Fiction, Non-Fiction, Work, Personal
- **Second tag (Collection)**: Sub-category
  - Examples: Sci-Fi, Technology, Projects
- **Additional tags**: Keywords for search
  - Examples: Swift, AI, Important

This allows flexible organization:
```
Work → Projects → Swift
Work → Meetings → Team
Fiction → Sci-Fi → Classic
Fiction → Fantasy → Contemporary
```

## Design Decisions

### Why JSON instead of Database?

**Advantages:**
- ✅ Human-readable and editable
- ✅ Version control friendly (git)
- ✅ No schema migrations
- ✅ Cross-platform (easy sync)
- ✅ Simple to implement

**Trade-offs:**
- ⚠️ Full file reads required
- ⚠️ Not ideal for thousands of notes
- ⚠️ No query language

**Best for:** Personal note collections (< 10,000 notes)

### Why Markdown?

**Advantages:**
- ✅ Plain text (portable)
- ✅ Human-readable
- ✅ Version control friendly
- ✅ Wide tool support
- ✅ Future-proof format

**Trade-offs:**
- ⚠️ No true rich text (uses NSAttributedString conversion)
- ⚠️ Image embedding requires separate files

### Why Media Folders?

**Advantages:**
- ✅ Images stay with notes
- ✅ Easy to find/manage
- ✅ Relative paths work across devices
- ✅ Simple backup (copy entire binder)

**Trade-offs:**
- ⚠️ Can grow large
- ⚠️ No automatic cleanup of unused images

## Security Model

### Sandboxed Apps (App Store)

Uses **security-scoped bookmarks**:

```swift
// User picks folder
let url = // ... from UIDocumentPickerViewController

// Request access
url.startAccessingSecurityScopedResource()

// Save bookmark
let bookmark = try url.bookmarkData(options: .minimalBookmark, ...)
UserDefaults.save(bookmark)

// On next launch, restore bookmark
let url = try URL(resolvingBookmarkData: bookmark, ...)
url.startAccessingSecurityScopedResource()
```

### Unsandboxed Apps (Self-Distributed)

Full filesystem access, no bookmarks needed.

## Performance Considerations

### Index Rebuilding

- **Slow operation**: Scans entire filesystem
- **When to rebuild**:
  - First launch
  - After manual file changes
  - When index is corrupted
- **Optimize**: Cache results, only rebuild when needed

### TOC Updates

- **Fast operation**: Only updates single binder
- **Auto-triggered**: On every note save
- **Optimize**: Debounce rapid saves

### Memory Usage

- **Index loaded into memory**: Full `LibraryIndex` object
- **TOC loaded on demand**: Per-binder basis
- **Images**: Not kept in memory (loaded from disk as needed)

## Extension Points

### Custom Metadata

`NotebookMetadata` and `PageMetadata` support additional fields via JSON:

```json
{
  "id": "my-binder",
  "customField": "customValue"
}
```

Codable decoding ignores unknown fields.

### Custom File Types

Extend `FileSystemManager` to support:
- Plain text (`.txt`)
- HTML (`.html`)
- Custom formats

### Custom Indexing

Subclass `IndexManager` to add:
- Full-text search index
- Tag frequency analysis
- Recent notes tracking
