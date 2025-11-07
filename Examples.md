# Examples

Real-world usage examples for NightGardFileSystem.

## Complete Note-Taking App

A minimal but fully functional note-taking app using NightGardFileSystem.

### AppState.swift

```swift
import SwiftUI
import NightGardFileSystem

@MainActor
class AppState: ObservableObject {
    static let shared = AppState()

    @Published var libraryURL: URL?
    @Published var libraryIndex: LibraryIndex?
    @Published var selectedNotebook: NotebookMetadata?
    @Published var needsOnboarding = true

    private let bookmarkKey = "libraryBookmark"

    init() {
        restoreLibraryAccess()
    }

    // MARK: - Library Management

    func restoreLibraryAccess() {
        guard let bookmarkData = UserDefaults.standard.data(forKey: bookmarkKey) else {
            needsOnboarding = true
            return
        }

        do {
            var isStale = false
            let url = try URL(
                resolvingBookmarkData: bookmarkData,
                options: .withoutUI,
                relativeTo: nil,
                bookmarkDataIsStale: &isStale
            )

            guard !isStale else {
                needsOnboarding = true
                return
            }

            guard url.startAccessingSecurityScopedResource() else {
                needsOnboarding = true
                return
            }

            self.libraryURL = url
            loadLibraryIndex()
            needsOnboarding = false

        } catch {
            print("Failed to restore library: \(error)")
            needsOnboarding = true
        }
    }

    func setLibrary(url: URL) {
        // Save bookmark
        do {
            let bookmarkData = try url.bookmarkData(
                options: .minimalBookmark,
                includingResourceValuesForKeys: nil,
                relativeTo: nil
            )
            UserDefaults.standard.set(bookmarkData, forKey: bookmarkKey)

            guard url.startAccessingSecurityScopedResource() else {
                print("Failed to access library")
                return
            }

            self.libraryURL = url

            // Rebuild index if needed
            let indexURL = url.appendingPathComponent("index.json")
            if !FileManager.default.fileExists(atPath: indexURL.path) {
                try IndexManager.shared.rebuildLibraryIndex(libraryURL: url)
            }

            loadLibraryIndex()
            needsOnboarding = false

        } catch {
            print("Failed to set library: \(error)")
        }
    }

    func loadLibraryIndex() {
        guard let libraryURL = libraryURL else { return }

        do {
            libraryIndex = try IndexManager.shared.loadLibraryIndex(libraryURL: libraryURL)
        } catch {
            print("Failed to load index: \(error)")
            // Try rebuilding
            try? IndexManager.shared.rebuildLibraryIndex(libraryURL: libraryURL)
            libraryIndex = try? IndexManager.shared.loadLibraryIndex(libraryURL: libraryURL)
        }
    }

    // MARK: - Notebook Management

    func createNotebook(name: String, section: String, collection: String) throws {
        guard let libraryURL = libraryURL else { return }

        let notebookID = name.replacingOccurrences(of: " ", with: "-")
        let notebookURL = libraryURL.appendingPathComponent(notebookID)

        // Create folder
        try FileManager.default.createDirectory(
            at: notebookURL,
            withIntermediateDirectories: true
        )

        // Create media folder
        let mediaURL = notebookURL.appendingPathComponent("media")
        try FileManager.default.createDirectory(
            at: mediaURL,
            withIntermediateDirectories: true
        )

        // Update metadata
        try IndexManager.shared.updateNotebookMetadata(
            libraryURL: libraryURL,
            notebookID: notebookID,
            displayName: name,
            description: "",
            tags: [section, collection],
            icon: "📓",
            color: "blue"
        )

        // Reload index
        loadLibraryIndex()
    }

    deinit {
        libraryURL?.stopAccessingSecurityScopedResource()
    }
}
```

### OnboardingView.swift

```swift
import SwiftUI

struct OnboardingView: View {
    @EnvironmentObject var appState: AppState
    @State private var showPicker = false

    var body: some View {
        VStack(spacing: 30) {
            Image(systemName: "folder.badge.plus")
                .font(.system(size: 80))
                .foregroundStyle(.blue)

            Text("Select Your Library Folder")
                .font(.title)

            Text("Choose a folder where your notes will be stored")
                .multilineTextAlignment(.center)
                .foregroundStyle(.secondary)

            Button {
                showPicker = true
            } label: {
                Text("Choose Folder")
                    .frame(maxWidth: .infinity)
            }
            .buttonStyle(.borderedProminent)
            .padding(.horizontal)
        }
        .padding()
        .sheet(isPresented: $showPicker) {
            DocumentPicker { url in
                appState.setLibrary(url: url)
            }
        }
    }
}

struct DocumentPicker: UIViewControllerRepresentable {
    let onSelect: (URL) -> Void

    func makeUIViewController(context: Context) -> UIDocumentPickerViewController {
        let picker = UIDocumentPickerViewController(
            forOpeningContentTypes: [.folder]
        )
        picker.delegate = context.coordinator
        return picker
    }

    func updateUIViewController(_ uiViewController: UIDocumentPickerViewController, context: Context) {}

    func makeCoordinator() -> Coordinator {
        Coordinator(onSelect: onSelect)
    }

    class Coordinator: NSObject, UIDocumentPickerDelegate {
        let onSelect: (URL) -> Void

        init(onSelect: @escaping (URL) -> Void) {
            self.onSelect = onSelect
        }

        func documentPicker(_ controller: UIDocumentPickerViewController, didPickDocumentsAt urls: [URL]) {
            guard let url = urls.first else { return }
            onSelect(url)
        }
    }
}
```

### NotebookListView.swift

```swift
import SwiftUI
import NightGardFileSystem

struct NotebookListView: View {
    @EnvironmentObject var appState: AppState
    @State private var showCreateSheet = false

    var body: some View {
        NavigationStack {
            Group {
                if let index = appState.libraryIndex, !index.notebooks.isEmpty {
                    List {
                        ForEach(groupedNotebooks.keys.sorted(), id: \.self) { section in
                            Section(section) {
                                ForEach(groupedNotebooks[section] ?? []) { notebook in
                                    NavigationLink(value: notebook) {
                                        NotebookRow(notebook: notebook)
                                    }
                                }
                            }
                        }
                    }
                } else {
                    ContentUnavailableView(
                        "No Notebooks",
                        systemImage: "book.closed",
                        description: Text("Create your first notebook to get started")
                    )
                }
            }
            .navigationTitle(appState.libraryIndex?.libraryName ?? "Library")
            .navigationDestination(for: NotebookMetadata.self) { notebook in
                NoteListView(notebook: notebook)
            }
            .toolbar {
                Button {
                    showCreateSheet = true
                } label: {
                    Label("New Notebook", systemImage: "plus")
                }
            }
            .sheet(isPresented: $showCreateSheet) {
                CreateNotebookSheet()
            }
        }
    }

    var groupedNotebooks: [String: [NotebookMetadata]] {
        guard let index = appState.libraryIndex else { return [:] }
        return Dictionary(grouping: index.notebooks) { notebook in
            notebook.tags.first ?? "General"
        }
    }
}

struct NotebookRow: View {
    let notebook: NotebookMetadata

    var body: some View {
        HStack {
            Text(notebook.icon ?? "📓")
                .font(.title2)

            VStack(alignment: .leading) {
                Text(notebook.displayName)
                    .font(.headline)
                Text("\(notebook.noteCount) notes")
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
        }
    }
}
```

### CreateNotebookSheet.swift

```swift
import SwiftUI

struct CreateNotebookSheet: View {
    @EnvironmentObject var appState: AppState
    @Environment(\.dismiss) var dismiss

    @State private var name = ""
    @State private var section = "Personal"
    @State private var collection = "Notes"

    var body: some View {
        NavigationStack {
            Form {
                Section("Notebook Name") {
                    TextField("My Notebook", text: $name)
                }

                Section("Organization") {
                    TextField("Section", text: $section)
                    TextField("Collection", text: $collection)
                }

                Section {
                    Text("Section examples: Personal, Work, Fiction")
                    Text("Collection examples: Notes, Projects, Sci-Fi")
                } header: {
                    Text("Tag Hierarchy")
                }
                .font(.caption)
                .foregroundStyle(.secondary)
            }
            .navigationTitle("New Notebook")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("Cancel") { dismiss() }
                }
                ToolbarItem(placement: .confirmationAction) {
                    Button("Create") {
                        createNotebook()
                    }
                    .disabled(name.isEmpty)
                }
            }
        }
    }

    func createNotebook() {
        do {
            try appState.createNotebook(
                name: name,
                section: section,
                collection: collection
            )
            dismiss()
        } catch {
            print("Failed to create notebook: \(error)")
        }
    }
}
```

### NoteListView.swift

```swift
import SwiftUI
import NightGardFileSystem

struct NoteListView: View {
    @EnvironmentObject var appState: AppState
    let notebook: NotebookMetadata

    @State private var notes: [URL] = []
    @State private var showCreateNote = false

    var body: some View {
        List {
            ForEach(notes, id: \.self) { noteURL in
                NavigationLink(value: noteURL) {
                    NoteRowView(noteURL: noteURL)
                }
            }
            .onDelete(perform: deleteNotes)
        }
        .navigationTitle(notebook.displayName)
        .navigationDestination(for: URL.self) { noteURL in
            NoteEditorView(noteURL: noteURL, notebook: notebook)
        }
        .toolbar {
            Button {
                createNewNote()
            } label: {
                Label("New Note", systemImage: "square.and.pencil")
            }
        }
        .onAppear {
            loadNotes()
        }
    }

    func loadNotes() {
        guard let libraryURL = appState.libraryURL else { return }
        let notebookURL = libraryURL.appendingPathComponent(notebook.id)

        do {
            let files = try FileManager.default.contentsOfDirectory(
                at: notebookURL,
                includingPropertiesForKeys: [.contentModificationDateKey],
                options: [.skipsHiddenFiles]
            )

            notes = files
                .filter { $0.pathExtension == "md" }
                .sorted { url1, url2 in
                    let date1 = (try? url1.resourceValues(forKeys: [.contentModificationDateKey]))?.contentModificationDate ?? .distantPast
                    let date2 = (try? url2.resourceValues(forKeys: [.contentModificationDateKey]))?.contentModificationDate ?? .distantPast
                    return date1 > date2
                }

        } catch {
            print("Failed to load notes: \(error)")
        }
    }

    func createNewNote() {
        guard let libraryURL = appState.libraryURL else { return }

        let formatter = DateFormatter()
        formatter.dateFormat = "yyyy-MM-dd-HHmmss"
        let filename = "\(formatter.string(from: Date())).md"

        let noteURL = libraryURL
            .appendingPathComponent(notebook.id)
            .appendingPathComponent(filename)

        // Create empty note
        try? FileSystemManager.shared.saveNote(
            title: "Untitled Note",
            attributedContent: NSAttributedString(string: ""),
            to: noteURL
        )

        loadNotes()
    }

    func deleteNotes(at offsets: IndexSet) {
        for index in offsets {
            let noteURL = notes[index]
            try? FileSystemManager.shared.deleteNote(at: noteURL)
        }
        loadNotes()
    }
}

struct NoteRowView: View {
    let noteURL: URL

    @State private var title: String = ""
    @State private var preview: String = ""

    var body: some View {
        VStack(alignment: .leading) {
            Text(title)
                .font(.headline)
            Text(preview)
                .font(.caption)
                .foregroundStyle(.secondary)
                .lineLimit(2)
        }
        .onAppear {
            loadPreview()
        }
    }

    func loadPreview() {
        do {
            let (noteTitle, content) = try FileSystemManager.shared.loadNote(from: noteURL)
            title = noteTitle
            preview = content.string
        } catch {
            title = noteURL.deletingPathExtension().lastPathComponent
            preview = ""
        }
    }
}
```

### NoteEditorView.swift

```swift
import SwiftUI
import NightGardFileSystem

struct NoteEditorView: View {
    @EnvironmentObject var appState: AppState
    let noteURL: URL
    let notebook: NotebookMetadata

    @State private var title: String = ""
    @State private var content: NSAttributedString = NSAttributedString()

    var body: some View {
        VStack {
            TextField("Title", text: $title)
                .font(.title2.bold())
                .padding()

            TextEditor(text: .constant(content.string))
                .padding()

            Spacer()
        }
        .navigationBarTitleDisplayMode(.inline)
        .onAppear {
            loadNote()
        }
        .onChange(of: title) { _, _ in saveNote() }
        .onChange(of: content) { _, _ in saveNote() }
    }

    func loadNote() {
        do {
            let (noteTitle, noteContent) = try FileSystemManager.shared.loadNote(from: noteURL)
            title = noteTitle
            content = noteContent
        } catch {
            print("Failed to load note: \(error)")
        }
    }

    func saveNote() {
        do {
            try FileSystemManager.shared.saveNote(
                title: title,
                attributedContent: content,
                to: noteURL
            )
        } catch {
            print("Failed to save note: \(error)")
        }
    }
}
```

### MyApp.swift

```swift
import SwiftUI

@main
struct MyNotesApp: App {
    @StateObject private var appState = AppState.shared

    var body: some Scene {
        WindowGroup {
            if appState.needsOnboarding {
                OnboardingView()
                    .environmentObject(appState)
            } else {
                NotebookListView()
                    .environmentObject(appState)
            }
        }
    }
}
```

### Info.plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>UISupportsDocumentBrowser</key>
    <true/>
    <key>NSPhotoLibraryUsageDescription</key>
    <string>We need access to your photo library to insert images into your notes.</string>
    <key>NSCameraUsageDescription</key>
    <string>We need access to your camera to take photos for your notes.</string>
</dict>
</plist>
```

## Simpler Examples

### Example 1: Save a Simple Note

```swift
import NightGardFileSystem

func saveMyNote() {
    let fsManager = FileSystemManager.shared

    let noteURL = URL(fileURLWithPath: "/path/to/MyBinder/my-note.md")
    let content = NSAttributedString(string: "Hello, world!")

    do {
        try fsManager.saveNote(
            title: "My First Note",
            attributedContent: content,
            to: noteURL
        )
        print("✅ Note saved!")
    } catch {
        print("❌ Save failed: \(error)")
    }
}
```

### Example 2: Load and Display a Note

```swift
import NightGardFileSystem

func loadMyNote() {
    let fsManager = FileSystemManager.shared
    let noteURL = URL(fileURLWithPath: "/path/to/MyBinder/my-note.md")

    do {
        let (title, content) = try fsManager.loadNote(from: noteURL)
        print("Title: \(title)")
        print("Content: \(content.string)")
    } catch {
        print("❌ Load failed: \(error)")
    }
}
```

### Example 3: Create a New Notebook

```swift
import NightGardFileSystem

func createNotebook(parentURL: URL, name: String) throws {
    let indexManager = IndexManager.shared

    let notebookID = name.replacingOccurrences(of: " ", with: "-")
    let notebookURL = parentURL.appendingPathComponent(notebookID)

    // Create directories
    try FileManager.default.createDirectory(at: notebookURL, withIntermediateDirectories: true)
    try FileManager.default.createDirectory(at: notebookURL.appendingPathComponent("media"), withIntermediateDirectories: true)

    // Update metadata
    try indexManager.updateNotebookMetadata(
        libraryURL: parentURL,
        notebookID: notebookID,
        displayName: name,
        description: "My notebook description",
        tags: ["Personal", "Notes"],
        icon: "📓",
        color: "blue"
    )

    print("✅ Notebook created: \(name)")
}
```

### Example 4: Save an Image with a Note

```swift
import NightGardFileSystem
import UIKit

func saveNoteWithImage(image: UIImage) throws {
    let fsManager = FileSystemManager.shared

    let binderURL = URL(fileURLWithPath: "/path/to/MyBinder")
    let mediaURL = binderURL.appendingPathComponent("media")
    let noteURL = binderURL.appendingPathComponent("my-note.md")

    // Save image first
    let imagePath = try fsManager.saveImage(
        image,
        originalFilename: "photo.jpg",
        to: mediaURL
    )

    // Create attributed string with image reference
    let content = NSMutableAttributedString(string: "Here's my photo:\n")

    // Add image as attachment
    let attachment = NSTextAttachment()
    attachment.image = image
    content.append(NSAttributedString(attachment: attachment))

    // Save note (images will be extracted automatically)
    try fsManager.saveNote(
        title: "Photo Note",
        attributedContent: content,
        to: noteURL
    )

    print("✅ Note with image saved!")
}
```

### Example 5: List All Notebooks

```swift
import NightGardFileSystem

func listAllNotebooks(libraryURL: URL) {
    let indexManager = IndexManager.shared

    do {
        let index = try indexManager.loadLibraryIndex(libraryURL: libraryURL)

        print("Library: \(index.libraryName)")
        print("Notebooks: \(index.notebooks.count)")
        print("")

        for notebook in index.notebooks {
            print("📓 \(notebook.displayName)")
            print("   Notes: \(notebook.noteCount)")
            print("   Tags: \(notebook.tags.joined(separator: ", "))")
            print("   Modified: \(notebook.lastModified)")
            print("")
        }
    } catch {
        print("❌ Failed to load index: \(error)")
    }
}
```

### Example 6: Search Notes by Tag

```swift
import NightGardFileSystem

func findNotebooks(bySection section: String, libraryURL: URL) -> [NotebookMetadata] {
    let indexManager = IndexManager.shared

    do {
        let index = try indexManager.loadLibraryIndex(libraryURL: libraryURL)

        return index.notebooks.filter { notebook in
            notebook.tags.first == section
        }
    } catch {
        print("❌ Failed to search: \(error)")
        return []
    }
}

// Usage
let workNotebooks = findNotebooks(bySection: "Work", libraryURL: myLibraryURL)
print("Found \(workNotebooks.count) work notebooks")
```

## Next Steps

- See **[API Reference](API-Reference)** for complete method documentation
- See **[Architecture](Architecture)** to understand internal design
- See **[Troubleshooting](Troubleshooting)** if you encounter issues
