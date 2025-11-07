# Security-Scoped Resources

Deep dive into security-scoped resource access for sandboxed apps.

## Overview

Security-scoped resources are Apple's mechanism for allowing sandboxed apps to access user-selected files and folders while maintaining system security.

## The Problem

**Without security-scoping:**
- Sandboxed apps can only access their own container
- Cannot read/write files in user-selected locations
- Cannot persist access across app launches

**With security-scoping:**
- User explicitly grants access via document picker
- App can bookmark the location for future access
- System enforces that only user-granted locations are accessible

## Lifecycle

```
User Picks Folder
       ↓
Start Accessing Resource
       ↓
Create Bookmark (optional, for persistence)
       ↓
Save Bookmark to UserDefaults/File
       ↓
Use the resource (read/write files)
       ↓
Stop Accessing Resource

--- Next Launch ---
       ↓
Load Bookmark from Storage
       ↓
Resolve Bookmark to URL
       ↓
Start Accessing Resource (again)
       ↓
Use the resource
       ↓
Stop Accessing Resource
```

## Platform Differences

| Platform | When Required | When Optional |
|----------|---------------|---------------|
| iOS | Always (all apps are sandboxed) | Never |
| macOS App Store | Always (sandboxed) | Never |
| macOS Self-Distributed | Never (if unsandboxed) | Always (if sandboxed) |

## Creating Bookmarks

### Basic Bookmark Creation

```swift
func createBookmark(for url: URL) throws -> Data {
    let bookmarkData = try url.bookmarkData(
        options: .minimalBookmark,
        includingResourceValuesForKeys: nil,
        relativeTo: nil
    )
    return bookmarkData
}
```

### Bookmark Options

#### `.minimalBookmark`
- Smallest bookmark size
- May become stale if file moves
- **Best for**: User-selected folders

#### `.withSecurityScope` (macOS only)
- Includes security scope information
- Larger file size
- **Best for**: macOS App Extensions

#### `.suitableForBookmarkFile`
- Creates alias-like bookmark
- Tracks file moves
- **Best for**: Persistent file references

### Example: Full Bookmark Flow

```swift
import UIKit

class LibraryManager {
    private let bookmarkKey = "libraryBookmark"

    // Step 1: User picks folder
    func selectLibraryFolder(from viewController: UIViewController) {
        let picker = UIDocumentPickerViewController(
            forOpeningContentTypes: [.folder]
        )
        picker.delegate = self
        viewController.present(picker, animated: true)
    }

    // Step 2: Create and save bookmark
    func documentPicker(_ controller: UIDocumentPickerViewController,
                       didPickDocumentsAt urls: [URL]) {
        guard let url = urls.first else { return }

        // Start accessing
        guard url.startAccessingSecurityScopedResource() else {
            print("Failed to access resource")
            return
        }

        do {
            // Create bookmark
            let bookmarkData = try url.bookmarkData(
                options: .minimalBookmark,
                includingResourceValuesForKeys: nil,
                relativeTo: nil
            )

            // Save bookmark
            UserDefaults.standard.set(bookmarkData, forKey: bookmarkKey)

            print("✅ Bookmark saved for: \(url.path)")

        } catch {
            print("❌ Failed to create bookmark: \(error)")
        }

        // Stop accessing (for now)
        url.stopAccessingSecurityScopedResource()
    }

    // Step 3: Restore bookmark on next launch
    func restoreLibraryURL() -> URL? {
        guard let bookmarkData = UserDefaults.standard.data(forKey: bookmarkKey) else {
            print("No bookmark found")
            return nil
        }

        do {
            var isStale = false
            let url = try URL(
                resolvingBookmarkData: bookmarkData,
                options: .withoutUI,
                relativeTo: nil,
                bookmarkDataIsStale: &isStale
            )

            if isStale {
                print("⚠️ Bookmark is stale - user must re-select folder")
                return nil
            }

            // Start accessing again
            guard url.startAccessingSecurityScopedResource() else {
                print("❌ Failed to start accessing restored URL")
                return nil
            }

            print("✅ Bookmark restored: \(url.path)")
            return url

        } catch {
            print("❌ Failed to resolve bookmark: \(error)")
            return nil
        }
    }

    // Step 4: Stop accessing when done
    func stopAccessing(_ url: URL) {
        url.stopAccessingSecurityScopedResource()
        print("🛑 Stopped accessing: \(url.path)")
    }
}
```

## Balancing Start/Stop

### The Golden Rule

**Every `startAccessingSecurityScopedResource()` must have exactly one matching `stopAccessingSecurityScopedResource()`.**

### Common Patterns

#### Pattern 1: View Lifecycle

```swift
struct LibraryView: View {
    @State private var libraryURL: URL?

    var body: some View {
        Text("Library Content")
            .onAppear {
                libraryURL = LibraryManager.shared.restoreLibraryURL()
            }
            .onDisappear {
                libraryURL?.stopAccessingSecurityScopedResource()
            }
    }
}
```

#### Pattern 2: Scoped Access

```swift
func performFileOperation() {
    guard let url = restoreLibraryURL() else { return }
    defer { url.stopAccessingSecurityScopedResource() }

    // Do file operations
    try FileSystemManager.shared.saveNote(...)
}
```

#### Pattern 3: Long-Running Access

```swift
class AppState: ObservableObject {
    private var libraryURL: URL?

    func startSession() {
        libraryURL = restoreLibraryURL()
        // Access continues throughout app session
    }

    func endSession() {
        libraryURL?.stopAccessingSecurityScopedResource()
        libraryURL = nil
    }

    deinit {
        libraryURL?.stopAccessingSecurityScopedResource()
    }
}
```

## Stale Bookmarks

### What Makes a Bookmark Stale?

- User moved the folder
- User renamed the folder
- User revoked permissions
- Volume was unmounted (external drive)
- App was uninstalled and reinstalled

### Handling Stale Bookmarks

```swift
func restoreURL(from bookmarkData: Data) -> URL? {
    var isStale = false
    let url = try? URL(
        resolvingBookmarkData: bookmarkData,
        bookmarkDataIsStale: &isStale
    )

    if isStale {
        // Prompt user to re-select folder
        showFolderPicker()
        return nil
    }

    return url
}
```

### Refreshing Stale Bookmarks

If a bookmark is stale but the file still exists at the same path:

```swift
func refreshBookmark(url: URL) throws -> Data {
    // Create new bookmark from current URL
    let newBookmarkData = try url.bookmarkData(
        options: .minimalBookmark,
        includingResourceValuesForKeys: nil,
        relativeTo: nil
    )

    // Save the new bookmark
    UserDefaults.standard.set(newBookmarkData, forKey: "libraryBookmark")

    return newBookmarkData
}
```

## Multiple Bookmarks

### Managing Multiple Folders

```swift
class BookmarkManager {
    private let bookmarksKey = "allBookmarks"

    struct Bookmark: Codable {
        let id: UUID
        let name: String
        let bookmarkData: Data
    }

    func saveBookmark(name: String, url: URL) throws {
        let bookmarkData = try url.bookmarkData(
            options: .minimalBookmark,
            includingResourceValuesForKeys: nil,
            relativeTo: nil
        )

        let bookmark = Bookmark(
            id: UUID(),
            name: name,
            bookmarkData: bookmarkData
        )

        var bookmarks = loadAllBookmarks()
        bookmarks.append(bookmark)
        saveAllBookmarks(bookmarks)
    }

    func restoreURL(for id: UUID) -> URL? {
        let bookmarks = loadAllBookmarks()
        guard let bookmark = bookmarks.first(where: { $0.id == id }) else {
            return nil
        }

        var isStale = false
        let url = try? URL(
            resolvingBookmarkData: bookmark.bookmarkData,
            bookmarkDataIsStale: &isStale
        )

        guard !isStale, let url = url else {
            return nil
        }

        guard url.startAccessingSecurityScopedResource() else {
            return nil
        }

        return url
    }

    private func loadAllBookmarks() -> [Bookmark] {
        guard let data = UserDefaults.standard.data(forKey: bookmarksKey) else {
            return []
        }
        return (try? JSONDecoder().decode([Bookmark].self, from: data)) ?? []
    }

    private func saveAllBookmarks(_ bookmarks: [Bookmark]) {
        let data = try? JSONEncoder().encode(bookmarks)
        UserDefaults.standard.set(data, forKey: bookmarksKey)
    }
}
```

## Debugging

### Enable Bookmark Logging

```swift
func debugBookmark(data: Data) {
    do {
        var isStale = false
        let url = try URL(
            resolvingBookmarkData: data,
            options: .withoutUI,
            relativeTo: nil,
            bookmarkDataIsStale: &isStale
        )

        print("📍 Bookmark Debug Info:")
        print("  Path: \(url.path)")
        print("  Is Stale: \(isStale)")
        print("  Exists: \(FileManager.default.fileExists(atPath: url.path))")
        print("  Can Access: \(url.startAccessingSecurityScopedResource())")

        if url.startAccessingSecurityScopedResource() {
            url.stopAccessingSecurityScopedResource()
        }

    } catch {
        print("❌ Bookmark resolution failed: \(error)")
    }
}
```

### Common Debug Messages

```
✅ Created bookmark for: /Users/john/Documents/Notes
✅ Restored bookmark, isStale: false
✅ Started accessing: /Users/john/Documents/Notes
🛑 Stopped accessing: /Users/john/Documents/Notes
```

```
⚠️ Bookmark is stale - user must re-select folder
```

```
❌ Failed to access security-scoped resource
❌ Failed to resolve bookmark: Error Domain=NSCocoaErrorDomain Code=257
```

## Best Practices

### ✅ Do This

1. **Always balance start/stop calls**
   ```swift
   let url = restoreBookmark()
   defer { url?.stopAccessingSecurityScopedResource() }
   ```

2. **Check for stale bookmarks**
   ```swift
   var isStale = false
   let url = try URL(resolvingBookmarkData: data, bookmarkDataIsStale: &isStale)
   if isStale { /* handle */ }
   ```

3. **Use defer for guaranteed cleanup**
   ```swift
   func operation() {
       guard url.startAccessingSecurityScopedResource() else { return }
       defer { url.stopAccessingSecurityScopedResource() }
       // Your code here
   }
   ```

4. **Store bookmarks in UserDefaults or secure location**
   ```swift
   UserDefaults.standard.set(bookmarkData, forKey: "bookmark")
   ```

### ❌ Don't Do This

1. **Don't forget to stop accessing**
   ```swift
   // BAD: Leaks security-scoped access
   url.startAccessingSecurityScopedResource()
   doWork()
   // Missing stop!
   ```

2. **Don't call start multiple times**
   ```swift
   // BAD: Unbalanced calls
   url.startAccessingSecurityScopedResource()
   url.startAccessingSecurityScopedResource()  // Don't do this!
   url.stopAccessingSecurityScopedResource()
   ```

3. **Don't store URLs directly**
   ```swift
   // BAD: Won't work after restart
   UserDefaults.standard.set(url, forKey: "url")  // Won't persist!

   // GOOD: Store bookmark instead
   let bookmark = try url.bookmarkData(...)
   UserDefaults.standard.set(bookmark, forKey: "bookmark")
   ```

4. **Don't ignore errors**
   ```swift
   // BAD: Silent failures
   try? url.bookmarkData(...)

   // GOOD: Handle errors
   do {
       let data = try url.bookmarkData(...)
   } catch {
       showError(error)
   }
   ```

## Platform-Specific Notes

### iOS

- Always requires security-scoped access (no exceptions)
- Use `UIDocumentPickerViewController` for folder selection
- Bookmarks survive app updates
- Bookmarks do NOT survive app deletion/reinstall

### macOS (Sandboxed)

- Same as iOS
- Use `NSOpenPanel` for folder selection
- Supports `.withSecurityScope` option

### macOS (Unsandboxed)

- Security-scoped access not needed
- Can access any folder directly
- Still good practice to use document picker for UX consistency

## Next Steps

- See **[Permissions-Setup](Permissions-Setup)** for Info.plist configuration
- See **[Troubleshooting](Troubleshooting)** for common issues
- See **[Examples](Examples)** for complete working code
