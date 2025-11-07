# API Reference

Complete API documentation for NightGardFileSystem.

## FileSystemManager

Manages markdown file I/O with embedded images.

### Instance

```swift
let fsManager = FileSystemManager.shared
```

### Methods

#### `saveNote(title:attributedContent:to:)`

Saves note content to markdown file with automatic media handling.

```swift
public func saveNote(
    title: String,
    attributedContent: NSAttributedString,
    to fileURL: URL
) throws
```

**Parameters:**
- `title`: Note title (becomes first line as `# Title`)
- `attributedContent`: Rich text with images as `NSTextAttachment`
- `fileURL`: Full path to markdown file (e.g., `/path/to/Binder/Note.md`)

**Behavior:**
- Creates binder folder if needed
- Creates `media/` subfolder automatically
- Extracts images from attributed string
- Saves images to `media/` folder
- Generates markdown with image references: `![](media/image.jpg)`
- Updates table of contents automatically

**Example:**
```swift
let content = NSMutableAttributedString(string: "My note")
// Add image as NSTextAttachment...

try fsManager.saveNote(
    title: "2025 NOV 07 Meeting Notes",
    attributedContent: content,
    to: binderURL.appendingPathComponent("meeting.md")
)
```

---

#### `loadNote(from:)`

Loads note content from markdown file, including images.

```swift
public func loadNote(from fileURL: URL) throws -> (title: String, attributedContent: NSAttributedString)
```

**Parameters:**
- `fileURL`: Path to markdown file

**Returns:**
- `title`: Extracted title (from `# Title` line or filename)
- `attributedContent`: Rich text with images loaded as `NSTextAttachment`

**Behavior:**
- Reads markdown file
- Parses image references: `![](media/image.jpg)`
- Loads images from `media/` folder
- Converts to `NSAttributedString` with embedded images
- Preserves formatting

**Example:**
```swift
let (title, content) = try fsManager.loadNote(from: noteURL)
print("Loaded: \(title)")
// Use content in editor
```

---

#### `deleteNote(at:)`

Deletes note file (does not delete associated images).

```swift
public func deleteNote(at fileURL: URL) throws
```

**Parameters:**
- `fileURL`: Path to markdown file to delete

**Note**: This only deletes the markdown file. Images in `media/` folder are preserved and can be cleaned up separately.

---

#### `saveImage(_:originalFilename:to:)`

Saves image to media folder and returns relative path.

```swift
public func saveImage(
    _ image: UIImage,
    originalFilename: String? = nil,
    to mediaURL: URL
) throws -> String
```

**Parameters:**
- `image`: UIImage to save
- `originalFilename`: Optional original filename (preserves name)
- `mediaURL`: Path to `media/` folder

**Returns:**
- Relative path for markdown: `"media/image.jpg"`

**Example:**
```swift
let mediaURL = binderURL.appendingPathComponent("media")
let path = try fsManager.saveImage(
    myImage,
    originalFilename: "photo.jpg",
    to: mediaURL
)
// path = "media/photo.jpg"
```

---

## IndexManager

Manages library-wide `index.json` and binder-level `toc.json` files.

### Instance

```swift
let indexManager = IndexManager.shared
```

### Methods

#### `loadLibraryIndex(libraryURL:)`

Loads library index from `index.json`.

```swift
public func loadLibraryIndex(libraryURL: URL) throws -> LibraryIndex
```

**Parameters:**
- `libraryURL`: Path to library folder (parent of all binders)

**Returns:**
- `LibraryIndex` containing metadata about all notebooks/binders

**Example:**
```swift
let index = try indexManager.loadLibraryIndex(libraryURL: parentURL)
print("Library: \(index.libraryName)")
for notebook in index.notebooks {
    print("📓 \(notebook.displayName) - \(notebook.noteCount) notes")
}
```

---

#### `rebuildLibraryIndex(libraryURL:)`

Scans library folder and rebuilds `index.json` from scratch.

```swift
public func rebuildLibraryIndex(libraryURL: URL) throws
```

**Parameters:**
- `libraryURL`: Path to library folder

**Behavior:**
- Scans all subdirectories (excluding `media/`)
- Creates `NotebookMetadata` for each binder
- Counts notes in each binder
- Loads metadata from binder's `toc.json` if exists
- Writes `index.json` to library folder

**When to use:**
- First time setting up library
- After creating/deleting binders manually
- When index is out of sync with filesystem

**Example:**
```swift
try indexManager.rebuildLibraryIndex(libraryURL: parentURL)
print("Index rebuilt successfully")
```

---

#### `updateNotebookMetadata(libraryURL:notebookID:displayName:description:tags:icon:color:)`

Updates metadata for a specific notebook/binder.

```swift
public func updateNotebookMetadata(
    libraryURL: URL,
    notebookID: String,
    displayName: String,
    description: String,
    tags: [String],
    icon: String?,
    color: String?
) throws
```

**Parameters:**
- `libraryURL`: Path to library folder
- `notebookID`: Folder name of binder (e.g., "My-Binder")
- `displayName`: User-friendly name
- `description`: User-editable description
- `tags`: Array of tags (first = Section, second = Collection)
- `icon`: Optional emoji icon
- `color`: Optional color name

**Behavior:**
- Updates binder's entry in `index.json`
- Updates binder's `toc.json`
- Preserves note count and dates

**Example:**
```swift
try indexManager.updateNotebookMetadata(
    libraryURL: parentURL,
    notebookID: "Work-Notes",
    displayName: "💼 Work Projects",
    description: "Project notes and meeting minutes",
    tags: ["Work", "Projects", "Swift"],
    icon: "💼",
    color: "blue"
)
```

---

## Models

### LibraryIndex

Root library index structure.

```swift
public struct LibraryIndex: Codable {
    public var libraryName: String
    public var createdDate: Date
    public var lastModified: Date
    public var notebooks: [NotebookMetadata]
}
```

**Stored in:** `<LibraryFolder>/index.json`

---

### NotebookMetadata

Metadata about a notebook/binder.

```swift
public struct NotebookMetadata: Codable, Identifiable {
    public var id: String              // Folder name
    public var displayName: String     // User-editable name
    public var description: String     // User-editable description
    public var tags: [String]          // [Section, Collection, ...keywords]
    public var icon: String?           // Emoji icon
    public var color: String?          // Color identifier
    public var noteCount: Int          // Number of pages
    public var lastModified: Date
    public var createdDate: Date
}
```

**Tag Hierarchy:**
- `tags[0]` = Section (e.g., "Fiction", "Work")
- `tags[1]` = Collection (e.g., "Sci-Fi", "Projects")
- `tags[2+]` = Keywords (e.g., "Swift", "AI")

---

### NotebookTOC

Table of contents for a single binder.

```swift
public struct NotebookTOC: Codable {
    public var notebookName: String
    public var displayName: String
    public var description: String
    public var tags: [String]
    public var createdDate: Date
    public var lastModified: Date
    public var pages: [PageMetadata]
}
```

**Stored in:** `<Binder>/toc.json`

---

### PageMetadata

Metadata about a single note/page.

```swift
public struct PageMetadata: Codable, Identifiable {
    public var id: String              // Filename
    public var title: String           // Note title
    public var tags: [String]          // Page-specific tags
    public var preview: String         // First few lines
    public var wordCount: Int
    public var createdDate: Date
    public var lastModified: Date
    public var hasFrontmatter: Bool
}
```

---

### PageFrontmatter

YAML-style frontmatter in markdown files.

```swift
public struct PageFrontmatter: Codable {
    public var title: String?
    public var tags: [String]
    public var created: Date?
    public var modified: Date?
    public var customFields: [String: String]
}
```

**Example in markdown:**
```markdown
---
title: My Note
tags: [work, important]
created: 2025-11-07T12:00:00Z
---

Note content here...
```

---

## File Structure

```
Library/
├── index.json                    # LibraryIndex
├── Binder-1/
│   ├── toc.json                 # NotebookTOC
│   ├── Note-1.md                # Markdown file
│   ├── Note-2.md
│   └── media/                   # Media folder
│       ├── image1.jpg
│       └── video1.mp4
└── Binder-2/
    ├── toc.json
    └── media/
```

## Next Steps

- See **[Examples](Examples)** for real-world usage
- See **[Architecture](Architecture)** to understand the design
