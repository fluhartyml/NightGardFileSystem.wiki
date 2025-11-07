# NightGardFileSystem Wiki

> **File system management module for note-taking apps**

Welcome to the NightGardFileSystem documentation wiki. This module provides hierarchical file organization, markdown I/O, media management, and JSON-based indexing for iOS and macOS apps.

## 📚 Documentation

- **[Getting Started](Getting-Started)** - Installation and basic setup
- **[API Reference](API-Reference)** - Complete API documentation
- **[Architecture](Architecture)** - How the module is organized
- **[Examples](Examples)** - Real-world usage examples
- **[Permissions Setup](Permissions-Setup)** - Required Info.plist keys and entitlements
- **[Security Scoped Resources](Security-Scoped-Resources)** - Working with user-selected folders
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Migration Guide](Migration-Guide)** - Upgrading between versions

## 🎯 Quick Links

**Module Info:**
- **Version**: 1.0.0
- **Platforms**: iOS 17.0+, macOS 14.0+
- **Swift**: 6.0+
- **Repository**: https://github.com/fluhartyml/NightGardFileSystem

**Key Components:**
- `FileSystemManager` - Markdown file I/O with embedded images
- `IndexManager` - Library-wide JSON indexing
- `LibraryIndex` - Hierarchical metadata models

## 💡 What This Module Does

NightGardFileSystem helps you build note-taking apps with:
- Hierarchical organization (Library → Sections → Collections → Binders → Pages)
- Automatic media folder management
- JSON-based indexing for fast browsing
- Security-scoped bookmarks for persistent folder access
- Markdown file persistence with embedded images

## 🚀 Quick Start

```swift
import NightGardFileSystem

// Save a note
let fsManager = FileSystemManager.shared
try fsManager.saveNote(
    title: "My Note",
    attributedContent: content,
    to: noteURL
)

// Load library index
let indexManager = IndexManager.shared
let index = try indexManager.loadLibraryIndex(libraryURL: parentURL)
```

## 📖 Learn More

Start with **[Getting Started](Getting-Started)** for installation and setup, then explore the **[API Reference](API-Reference)** for detailed documentation.

---

**Part of the NightGard system of apps**
