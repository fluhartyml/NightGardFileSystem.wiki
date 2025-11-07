# Troubleshooting

Common issues and solutions when using NightGardFileSystem.

## File Access Issues

### "Operation not permitted" Error

**Symptom**: App crashes or errors when trying to read/write files

**Cause**: Security-scoped resource access not started

**Solution**:
```swift
// Before accessing any files
guard url.startAccessingSecurityScopedResource() else {
    print("Failed to access resource!")
    return
}

// Do your work
try FileSystemManager.shared.saveNote(...)

// Stop when done
url.stopAccessingSecurityScopedResource()
```

**See Also**: [Security-Scoped-Resources](Security-Scoped-Resources)

---

### "No such file or directory" After Restart

**Symptom**: App works on first launch but fails after restart

**Cause**: Not saving/restoring security-scoped bookmarks

**Solution**:

1. Save bookmark when user selects folder:
```swift
let bookmarkData = try url.bookmarkData(
    options: .minimalBookmark,
    includingResourceValuesForKeys: nil,
    relativeTo: nil
)
UserDefaults.standard.set(bookmarkData, forKey: "libraryBookmark")
```

2. Restore bookmark on next launch:
```swift
guard let bookmarkData = UserDefaults.standard.data(forKey: "libraryBookmark") else {
    return nil
}

var isStale = false
let url = try URL(
    resolvingBookmarkData: bookmarkData,
    bookmarkDataIsStale: &isStale
)

guard !isStale else {
    // User must re-select folder
    return nil
}

guard url.startAccessingSecurityScopedResource() else {
    return nil
}

return url
```

**See Also**: [Security-Scoped-Resources](Security-Scoped-Resources)

---

### Bookmark is Stale

**Symptom**: `bookmarkDataIsStale` returns `true`

**Causes**:
- User moved the folder
- User renamed the folder
- External drive was ejected
- Permissions were revoked

**Solution**: Prompt user to re-select the folder

```swift
var isStale = false
let url = try URL(resolvingBookmarkData: bookmarkData, bookmarkDataIsStale: &isStale)

if isStale {
    // Show alert to user
    showAlert(
        title: "Library Location Changed",
        message: "Please select your library folder again."
    )
    // Show document picker
    showDocumentPicker()
}
```

---

### Files Not Appearing in Index

**Symptom**: Notes exist on disk but don't show in app

**Cause**: Index is out of sync with filesystem

**Solution**: Rebuild the library index

```swift
let indexManager = IndexManager.shared
try indexManager.rebuildLibraryIndex(libraryURL: libraryURL)
let index = try indexManager.loadLibraryIndex(libraryURL: libraryURL)
```

**When to rebuild**:
- After manually creating folders/files outside the app
- After importing notes from another source
- When index.json is corrupted or missing

---

## Image Issues

### Images Not Saving

**Symptom**: Images don't appear after saving note

**Causes**:
1. Missing Info.plist permission
2. Media folder not created
3. Security-scoped access not started

**Solutions**:

1. Check Info.plist has:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>We need access to your photo library to insert images.</string>
```

2. Ensure media folder exists:
```swift
let mediaURL = binderURL.appendingPathComponent("media")
try FileManager.default.createDirectory(
    at: mediaURL,
    withIntermediateDirectories: true
)
```

3. Verify security-scoped access is active:
```swift
guard parentURL.startAccessingSecurityScopedResource() else {
    print("Cannot access parent folder!")
    return
}
```

---

### Images Not Loading

**Symptom**: Notes load but images are missing/broken

**Causes**:
1. Image files were deleted
2. Incorrect relative path in markdown
3. Security-scoped access not started when loading

**Solutions**:

1. Check if image file exists:
```swift
let imagePath = binderURL.appendingPathComponent("media/image.jpg")
if !FileManager.default.fileExists(atPath: imagePath.path) {
    print("Image file missing: \(imagePath.path)")
}
```

2. Verify markdown image syntax:
```markdown
![](media/image.jpg)  ← Correct
![](/media/image.jpg)  ← Wrong (absolute path)
![](image.jpg)  ← Wrong (not in media folder)
```

3. Ensure security-scoped access when loading:
```swift
guard url.startAccessingSecurityScopedResource() else { return }
let (title, content) = try FileSystemManager.shared.loadNote(from: noteURL)
url.stopAccessingSecurityScopedResource()
```

---

### Images Too Large / Out of Memory

**Symptom**: App crashes or becomes slow with many images

**Cause**: Loading full-resolution images into memory

**Solution**: Resize images before saving

```swift
func resizeImage(_ image: UIImage, maxWidth: CGFloat = 1024) -> UIImage? {
    let scale = min(maxWidth / image.size.width, 1.0)
    let newSize = CGSize(
        width: image.size.width * scale,
        height: image.size.height * scale
    )

    UIGraphicsBeginImageContextWithOptions(newSize, false, 1.0)
    image.draw(in: CGRect(origin: .zero, size: newSize))
    let resized = UIGraphicsGetImageFromCurrentImageContext()
    UIGraphicsEndImageContext()

    return resized
}

// Use when saving
if let resized = resizeImage(originalImage) {
    let path = try FileSystemManager.shared.saveImage(
        resized,
        to: mediaURL
    )
}
```

---

## Index / Metadata Issues

### Notebook Count is Wrong

**Symptom**: `noteCount` in `NotebookMetadata` doesn't match actual files

**Cause**: Index not updated after manual file changes

**Solution**: Rebuild index

```swift
try IndexManager.shared.rebuildLibraryIndex(libraryURL: libraryURL)
```

---

### Tags Not Showing Correctly

**Symptom**: Tags appear wrong in UI or searches

**Cause**: Tag hierarchy not set up correctly

**Solution**: Ensure tag order follows hierarchy

```swift
// Correct tag hierarchy:
let tags = [
    "Fiction",      // Section (first tag)
    "Sci-Fi",       // Collection (second tag)
    "Classic"       // Keyword (third+ tags)
]

try IndexManager.shared.updateNotebookMetadata(
    libraryURL: libraryURL,
    notebookID: notebookID,
    displayName: "Dune Notes",
    description: "Analysis of Frank Herbert's Dune",
    tags: tags,
    icon: "📚",
    color: "blue"
)
```

**See Also**: [Architecture](Architecture) - Tag System section

---

### Table of Contents (toc.json) Corrupted

**Symptom**: Cannot load binder, crashes when opening

**Cause**: Invalid JSON in `toc.json`

**Solution**: Delete `toc.json` and rebuild

```swift
let tocURL = binderURL.appendingPathComponent("toc.json")
try? FileManager.default.removeItem(at: tocURL)

// Rebuild will recreate it
try IndexManager.shared.rebuildLibraryIndex(libraryURL: libraryURL)
```

---

## Performance Issues

### Slow Library Loading

**Symptom**: App takes a long time to load library

**Causes**:
1. Too many notebooks (> 1000)
2. Large index.json file
3. Rebuilding index on every launch

**Solutions**:

1. Don't rebuild index unless necessary:
```swift
// Only rebuild if index doesn't exist
let indexURL = libraryURL.appendingPathComponent("index.json")
if !FileManager.default.fileExists(atPath: indexURL.path) {
    try IndexManager.shared.rebuildLibraryIndex(libraryURL: libraryURL)
}

// Otherwise just load it
let index = try IndexManager.shared.loadLibraryIndex(libraryURL: libraryURL)
```

2. Load index in background:
```swift
Task {
    let index = try await loadIndexInBackground()
    await MainActor.run {
        self.libraryIndex = index
    }
}

func loadIndexInBackground() async throws -> LibraryIndex {
    return try IndexManager.shared.loadLibraryIndex(libraryURL: libraryURL)
}
```

3. Consider pagination if you have > 500 notebooks

---

### Slow Note Saving

**Symptom**: Auto-save causes UI lag

**Cause**: Saving on every keystroke

**Solution**: Debounce save operations

```swift
class NoteSaver: ObservableObject {
    private var saveTask: Task<Void, Never>?

    func debouncedSave(title: String, content: NSAttributedString) {
        saveTask?.cancel()

        saveTask = Task {
            try await Task.sleep(for: .seconds(0.5))  // Wait 500ms
            guard !Task.isCancelled else { return }

            try? FileSystemManager.shared.saveNote(
                title: title,
                attributedContent: content,
                to: noteURL
            )
        }
    }
}
```

---

## Sandbox / Permissions Issues

### Document Picker Not Appearing

**Symptom**: Nothing happens when trying to select folder

**Cause**: Missing `UISupportsDocumentBrowser` in Info.plist

**Solution**: Add to Info.plist

```xml
<key>UISupportsDocumentBrowser</key>
<true/>
```

---

### "App Does Not Have Permission" on macOS

**Symptom**: macOS shows permission error dialog

**Cause**: App Sandbox not configured correctly

**Solution**: Enable correct entitlements

**Xcode** → **Signing & Capabilities** → **App Sandbox**:
- ✅ User Selected File: Read/Write
- ✅ Downloads Folder: Read/Write (if needed)

**See Also**: [Permissions-Setup](Permissions-Setup)

---

### Cannot Access External Drive

**Symptom**: Works with internal drive but not external

**Cause**: Bookmark becomes stale when drive is ejected

**Solution**: Handle stale bookmarks gracefully

```swift
var isStale = false
let url = try URL(resolvingBookmarkData: data, bookmarkDataIsStale: &isStale)

if isStale {
    // Check if drive is mounted
    if FileManager.default.fileExists(atPath: url.path) {
        // Recreate bookmark
        let newBookmark = try url.bookmarkData(options: .minimalBookmark)
        UserDefaults.standard.set(newBookmark, forKey: "libraryBookmark")
    } else {
        // Drive not mounted
        showAlert(title: "External Drive Not Connected")
    }
}
```

---

## JSON Parsing Issues

### "Data corrupted" When Loading Index

**Symptom**: Cannot decode `index.json` or `toc.json`

**Causes**:
1. Invalid JSON syntax
2. File written partially (app crashed during save)
3. Encoding mismatch

**Solution**: Validate and repair JSON

```swift
do {
    let data = try Data(contentsOf: indexURL)
    let index = try JSONDecoder().decode(LibraryIndex.self, from: data)
} catch {
    print("Failed to decode index: \(error)")

    // Option 1: Rebuild from scratch
    try IndexManager.shared.rebuildLibraryIndex(libraryURL: libraryURL)

    // Option 2: Restore from backup (if you implement backups)
    restoreIndexFromBackup()
}
```

**Prevention**: Implement atomic writes

```swift
// Write to temporary file first
let tempURL = indexURL.appendingPathExtension("tmp")
try data.write(to: tempURL)

// Then move atomically
try FileManager.default.replaceItemAt(indexURL, withItemAt: tempURL)
```

---

## Common Error Codes

| Error Code | Meaning | Common Causes |
|------------|---------|---------------|
| NSCocoaErrorDomain 257 | Permission denied | Security-scoped access not started |
| NSCocoaErrorDomain 260 | No such file | Bookmark stale or file deleted |
| NSCocoaErrorDomain 4864 | Bookmark resolution failed | Invalid bookmark data |
| POSIXErrorDomain 1 | Operation not permitted | Sandbox violation |

---

## Debugging Tips

### Enable Verbose Logging

```swift
func saveNote(title: String, content: NSAttributedString, to url: URL) throws {
    print("📝 Saving note to: \(url.path)")
    print("📝 Title: \(title)")
    print("📝 Content length: \(content.length)")

    // Save
    try FileSystemManager.shared.saveNote(title: title, attributedContent: content, to: url)

    print("✅ Note saved successfully")
}
```

### Check File Existence

```swift
func debugFileAccess(url: URL) {
    print("📍 File Debug:")
    print("  Path: \(url.path)")
    print("  Exists: \(FileManager.default.fileExists(atPath: url.path))")
    print("  Readable: \(FileManager.default.isReadableFile(atPath: url.path))")
    print("  Writable: \(FileManager.default.isWritableFile(atPath: url.path))")
}
```

### Verify Security-Scoped Access

```swift
let canAccess = url.startAccessingSecurityScopedResource()
print("Can access resource: \(canAccess)")

if canAccess {
    url.stopAccessingSecurityScopedResource()
}
```

---

## Getting Help

If you're still stuck:

1. **Check console logs** for detailed error messages
2. **Review [Security-Scoped-Resources](Security-Scoped-Resources)** documentation
3. **Review [Permissions-Setup](Permissions-Setup)** configuration
4. **File an issue** on GitHub with:
   - iOS/macOS version
   - Sandboxed or unsandboxed
   - Complete error message
   - Steps to reproduce
