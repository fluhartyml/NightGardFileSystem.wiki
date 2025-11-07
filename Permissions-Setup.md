# Permissions Setup

Required permissions and configuration for NightGardFileSystem.

## iOS Permissions

### Info.plist Keys

Add these keys to your iOS app's `Info.plist`:

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>We need access to your photo library to insert images into your notes.</string>

<key>NSCameraUsageDescription</key>
<string>We need access to your camera to take photos for your notes.</string>

<key>UISupportsDocumentBrowser</key>
<true/>
```

### Why These Permissions?

- **NSPhotoLibraryUsageDescription**: Required when users insert images from their photo library into notes
- **NSCameraUsageDescription**: Required if your app allows camera capture for notes
- **UISupportsDocumentBrowser**: Enables document picker for selecting library folders

### App Sandbox

iOS apps are **always sandboxed** by default. You must use:
- `UIDocumentPickerViewController` for folder selection
- Security-scoped bookmarks for persistent access

**You cannot disable sandboxing on iOS.**

## macOS Permissions

### Info.plist Keys

Add these to your macOS app's `Info.plist`:

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>We need access to your photo library to insert images into your notes.</string>

<key>NSCameraUsageDescription</key>
<string>We need access to your camera to take photos for your notes.</string>
```

### App Sandbox Configuration

#### Option 1: App Store Distribution (Sandboxed)

Enable in **Signing & Capabilities** → **App Sandbox**:

```
✅ User Selected File: Read/Write
✅ Downloads Folder: Read/Write (if library is in ~/Downloads)
✅ Pictures Folder: Read Only (for photo library access)
✅ Camera (if using camera capture)
```

**Important**: Users must explicitly grant access via document picker. You cannot access arbitrary folders.

#### Option 2: Self-Distribution (Unsandboxed)

If distributing outside the App Store:

1. **Remove** App Sandbox capability entirely
2. **Add** hardened runtime entitlements if needed:
   - Disable Library Validation (if using plugins)
   - Allow Unsigned Executable Memory (if needed)

**Trade-off**: Full filesystem access but cannot distribute on Mac App Store.

### Which Should You Choose?

| Feature | Sandboxed (App Store) | Unsandboxed (Self-Distributed) |
|---------|----------------------|-------------------------------|
| Distribution | ✅ Mac App Store | ❌ Cannot use App Store |
| Security | ✅ Enhanced security | ⚠️ User must trust you |
| File Access | ⚠️ User must grant via picker | ✅ Access any folder |
| Setup Complexity | ⚠️ Requires bookmarks | ✅ Simple file access |

## Security-Scoped Bookmarks

### What Are They?

Security-scoped bookmarks allow sandboxed apps to persist access to user-selected folders across app launches.

### When Are They Needed?

| Platform | Sandboxed | Unsandboxed |
|----------|-----------|-------------|
| iOS | ✅ Always required | N/A (iOS is always sandboxed) |
| macOS App Store | ✅ Required | N/A |
| macOS Self-Distributed | ❌ Not needed | ✅ Full access |

### How to Use Bookmarks

#### 1. Request Access (First Time)

```swift
import UIKit

// User picks folder
let picker = UIDocumentPickerViewController(forOpeningContentTypes: [.folder])
picker.delegate = self

func documentPicker(_ controller: UIDocumentPickerViewController,
                   didPickDocumentsAt urls: [URL]) {
    guard let url = urls.first else { return }

    // Start accessing resource
    guard url.startAccessingSecurityScopedResource() else {
        print("Failed to access security-scoped resource!")
        return
    }

    // Create bookmark for persistent access
    do {
        let bookmarkData = try url.bookmarkData(
            options: .minimalBookmark,
            includingResourceValuesForKeys: nil,
            relativeTo: nil
        )

        // Save bookmark
        UserDefaults.standard.set(bookmarkData, forKey: "libraryBookmark")

        // Use the URL...
        scanLibraryFolder(at: url)

    } catch {
        print("Failed to create bookmark: \(error)")
    }

    // Stop accessing when done
    url.stopAccessingSecurityScopedResource()
}
```

#### 2. Restore Access (On Next Launch)

```swift
func restoreLibraryAccess() -> URL? {
    guard let bookmarkData = UserDefaults.standard.data(forKey: "libraryBookmark") else {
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
            print("Bookmark is stale, user must re-select folder")
            return nil
        }

        // Start accessing again
        guard url.startAccessingSecurityScopedResource() else {
            print("Failed to access restored bookmark")
            return nil
        }

        return url

    } catch {
        print("Failed to resolve bookmark: \(error)")
        return nil
    }
}

// Later, when done:
url.stopAccessingSecurityScopedResource()
```

#### 3. Balance Start/Stop Calls

**Critical Rule**: Every `startAccessingSecurityScopedResource()` must be balanced with `stopAccessingSecurityScopedResource()`.

**Best Practice**:
```swift
struct LibraryView: View {
    @State private var libraryURL: URL?

    var body: some View {
        Text("Library")
            .onAppear {
                libraryURL = restoreLibraryAccess()
            }
            .onDisappear {
                libraryURL?.stopAccessingSecurityScopedResource()
            }
    }
}
```

## Common Permission Issues

### Issue 1: "Operation not permitted"

**Cause**: Forgot to call `startAccessingSecurityScopedResource()`

**Fix**:
```swift
guard url.startAccessingSecurityScopedResource() else {
    print("Cannot access this folder!")
    return
}
```

### Issue 2: "No such file or directory" after restart

**Cause**: Bookmark not saved or not restored

**Fix**: Implement bookmark save/restore as shown above

### Issue 3: Photo library access denied

**Cause**: Missing `NSPhotoLibraryUsageDescription` in Info.plist

**Fix**: Add the key with a user-friendly description

### Issue 4: Camera not working

**Cause**: Missing `NSCameraUsageDescription` in Info.plist

**Fix**: Add the key and rebuild the app

## Entitlements

### iOS Entitlements

iOS apps automatically get correct entitlements. No manual setup needed.

### macOS Entitlements

#### Sandboxed App:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.files.user-selected.read-write</key>
    <true/>
    <key>com.apple.security.assets.pictures.read-only</key>
    <true/>
</dict>
</plist>
```

#### Unsandboxed App:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- No sandbox entitlements -->
    <key>com.apple.security.get-task-allow</key>
    <true/>
</dict>
</plist>
```

## Testing Permissions

### Test Checklist

- [ ] Photo library picker appears when adding images
- [ ] Camera capture works (if implemented)
- [ ] Document picker shows when selecting library
- [ ] Library access persists after app restart
- [ ] Can create/read/write notes in selected folder
- [ ] Can save images to media folders
- [ ] No "Operation not permitted" errors in console

### Debug Logging

Add logging to verify bookmark lifecycle:

```swift
// When creating bookmark
print("✅ Created bookmark for: \(url.path)")

// When restoring bookmark
print("✅ Restored bookmark, isStale: \(isStale)")

// When starting access
if url.startAccessingSecurityScopedResource() {
    print("✅ Started accessing: \(url.path)")
} else {
    print("❌ Failed to access: \(url.path)")
}

// When stopping access
print("🛑 Stopped accessing: \(url.path)")
```

## Next Steps

- See **[Security-Scoped-Resources](Security-Scoped-Resources)** for deep dive
- See **[Troubleshooting](Troubleshooting)** for common issues
- See **[Examples](Examples)** for complete working apps
