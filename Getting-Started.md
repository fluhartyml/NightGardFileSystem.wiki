# Getting Started

Quick guide to installing and configuring NightGardFileSystem in your app.

## Installation

### Using Xcode

1. Open your project in Xcode
2. Go to **File → Add Package Dependencies**
3. Enter: `https://github.com/fluhartyml/NightGardFileSystem`
4. Select version: **1.0.0** or higher
5. Click **Add Package**

### Using Package.swift

```swift
dependencies: [
    .package(url: "https://github.com/fluhartyml/NightGardFileSystem", from: "1.0.0")
]
```

## Basic Setup

### 1. Import the Module

```swift
import NightGardFileSystem
```

### 2. Configure Permissions

See **[Permissions Setup](Permissions-Setup)** for required Info.plist keys and sandbox configuration.

### 3. Select a Library Folder

```swift
// Use UIDocumentPickerViewController on iOS
let picker = UIDocumentPickerViewController(forOpeningContentTypes: [.folder])
// Handle selection...

// When user selects folder:
let libraryURL = selectedURL
guard libraryURL.startAccessingSecurityScopedResource() else {
    return // Handle error
}

// Save bookmark for next launch
let bookmarkData = try libraryURL.bookmarkData(
    options: .minimalBookmark,
    includingResourceValuesForKeys: nil,
    relativeTo: nil
)
UserDefaults.standard.set(bookmarkData, forKey: "libraryBookmark")
```

### 4. Initialize Index

```swift
let indexManager = IndexManager.shared
try indexManager.rebuildLibraryIndex(libraryURL: libraryURL)
let index = try indexManager.loadLibraryIndex(libraryURL: libraryURL)

print("Library: \(index.libraryName)")
print("Notebooks: \(index.notebooks.count)")
```

### 5. Save Your First Note

```swift
let fsManager = FileSystemManager.shared

let noteURL = libraryURL
    .appendingPathComponent("My-Binder")
    .appendingPathComponent("My-Note.md")

let content = NSAttributedString(string: "Hello, World!")

try fsManager.saveNote(
    title: "My First Note",
    attributedContent: content,
    to: noteURL
)
```

## Next Steps

- **[API Reference](API-Reference)** - Learn about all available methods
- **[Architecture](Architecture)** - Understand the file structure
- **[Examples](Examples)** - See complete working apps
- **[Security Scoped Resources](Security-Scoped-Resources)** - Deep dive into folder access

## Common First-Time Issues

**"Operation not permitted" error**
- Did you call `startAccessingSecurityScopedResource()`?
- Check [Permissions Setup](Permissions-Setup)

**"No such file or directory" after restart**
- You need to save and restore bookmarks
- See [Security Scoped Resources](Security-Scoped-Resources)

**Images not saving**
- Check Info.plist has `NSPhotoLibraryUsageDescription`
- See [Permissions Setup](Permissions-Setup)
