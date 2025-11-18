# CLAUDE.md - AI Assistant Guide for Swift Drag & Drop CollectionView Cells

## Project Overview

This project demonstrates drag-and-drop functionality for UICollectionView cells in iOS using Swift. The implementation allows users to reorder collection view cells through drag gestures.

## Codebase Structure

### Expected Directory Layout

```
Swift-Drag-Drop-CollectionView-Cells/
├── Source/                          # Main source code
│   ├── ViewControllers/            # View controllers
│   ├── Views/                      # Custom views and cells
│   │   └── CollectionViewCells/   # Collection view cell classes
│   ├── Models/                     # Data models
│   ├── Helpers/                    # Helper classes and extensions
│   └── Resources/                  # Assets, storyboards, xibs
├── Supporting Files/
│   ├── Info.plist                 # App configuration
│   └── AppDelegate.swift          # App lifecycle
├── Assets.xcassets/               # Image assets
├── Storyboards/                   # Interface builder files
├── Tests/                         # Unit and UI tests
└── Pods/                          # CocoaPods dependencies (if used)
```

### Key Components

1. **Collection View Controller**: Manages the collection view and handles drag-and-drop gestures
2. **Custom Collection View Cells**: Cell classes that support dragging
3. **Data Source**: Manages the data model backing the collection view
4. **Drag & Drop Handlers**: Implements UICollectionViewDragDelegate and UICollectionViewDropDelegate

## Technology Stack

- **Language**: Swift (latest stable version preferred)
- **Minimum iOS Version**: iOS 11.0+ (for drag-and-drop APIs)
- **UI Framework**: UIKit (UICollectionView)
- **Dependency Management**: CocoaPods, Swift Package Manager, or Carthage (if dependencies exist)

## Development Workflows

### Setting Up the Project

1. **Clone the repository**: `git clone [repo-url]`
2. **Install dependencies** (if applicable):
   - CocoaPods: `pod install`
   - SPM: Dependencies auto-resolve in Xcode
3. **Open project**:
   - With CocoaPods: Open `.xcworkspace` file
   - Without: Open `.xcodeproj` file
4. **Build**: ⌘+B or Product > Build

### Running the Project

1. **Simulator**: Select target device and press ⌘+R
2. **Physical Device**:
   - Connect device
   - Select device as target
   - Ensure provisioning profile is configured
   - Run with ⌘+R

### Testing

- **Unit Tests**: ⌘+U or Product > Test
- **Test Coverage**: Xcode > Preferences > Behaviors > Test Coverage
- **UI Tests**: Located in UITests target

## Swift & iOS Conventions

### Code Style

1. **Naming Conventions**:
   - Classes/Structs/Enums: PascalCase (`CollectionViewController`)
   - Functions/Variables: camelCase (`numberOfItems`)
   - Constants: camelCase (`maxItems`) or SCREAMING_SNAKE_CASE for global constants
   - Protocols: PascalCase, often ending with "able" or "Delegate" (`Draggable`, `CollectionViewDelegate`)

2. **File Organization**:
   - One type per file (class, struct, enum)
   - File name matches the type name
   - Use `// MARK: -` to organize code sections

3. **Access Control**:
   - Default to `private` or `fileprivate`
   - Use `internal` for module-wide access (default)
   - Use `public` or `open` only when necessary

### Drag & Drop Implementation Patterns

#### UICollectionViewDragDelegate

```swift
extension MyViewController: UICollectionViewDragDelegate {
    func collectionView(_ collectionView: UICollectionView,
                       itemsForBeginning session: UIDragSession,
                       at indexPath: IndexPath) -> [UIDragItem] {
        // Create drag items from data source
    }
}
```

#### UICollectionViewDropDelegate

```swift
extension MyViewController: UICollectionViewDropDelegate {
    func collectionView(_ collectionView: UICollectionView,
                       performDropWith coordinator: UICollectionViewDropCoordinator) {
        // Handle the drop operation
    }

    func collectionView(_ collectionView: UICollectionView,
                       dropSessionDidUpdate session: UIDropSession,
                       withDestinationIndexPath destinationIndexPath: IndexPath?) -> UICollectionViewDropProposal {
        // Return drop proposal (move, copy, cancel)
    }
}
```

### Memory Management

- Use `weak` references in closures to avoid retain cycles
- Use `[weak self]` or `[unowned self]` in escaping closures
- Properly manage delegate references (typically `weak`)

### SwiftLint Integration (if present)

- Configuration file: `.swiftlint.yml`
- Run manually: `swiftlint` in terminal
- Auto-fix: `swiftlint autocorrect`

## AI Assistant Guidelines

### When Making Code Changes

1. **Read Before Modify**: Always read the entire file before making edits
2. **Preserve Existing Patterns**: Match the existing code style and architecture
3. **Test Compatibility**: Ensure changes work with the minimum iOS version
4. **Update Tests**: Add or modify tests when changing functionality
5. **Check Delegates**: Verify delegate method signatures match Apple's documentation

### Common Tasks

#### Adding a New Feature

1. Identify where the feature fits in the architecture
2. Create or modify necessary files
3. Update data models if needed
4. Implement UI changes
5. Add delegate methods if required
6. Test on simulator and/or device
7. Update documentation

#### Fixing Bugs

1. Reproduce the issue
2. Identify the root cause
3. Implement fix with minimal changes
4. Add regression test
5. Verify fix doesn't break existing functionality

#### Refactoring

1. Ensure test coverage exists
2. Make incremental changes
3. Run tests after each change
4. Preserve public API unless explicitly changing it

### Important iOS Considerations

1. **Thread Safety**:
   - UI updates must occur on main thread
   - Use `DispatchQueue.main.async { }` when needed

2. **Memory Management**:
   - Watch for retain cycles
   - Use weak references for delegates
   - Implement `deinit` when needed for cleanup

3. **Auto Layout**:
   - Prefer programmatic constraints or Interface Builder consistently
   - Avoid mixing approaches in same view controller

4. **Collection View Performance**:
   - Reuse cells properly with `dequeueReusableCell`
   - Avoid heavy computation in `cellForItemAt`
   - Use `prefetch` APIs for data loading

### Testing Guidelines

1. **Unit Tests**:
   - Test business logic in isolation
   - Mock dependencies
   - Use XCTest framework
   - Aim for >70% code coverage

2. **UI Tests**:
   - Test critical user flows
   - Use accessibility identifiers
   - Keep tests independent

### Documentation Standards

1. **Code Comments**:
   - Use `///` for documentation comments
   - Document public APIs
   - Explain "why" not "what" for complex logic

2. **README Updates**:
   - Keep setup instructions current
   - Document new features
   - Update screenshots if UI changes

### Version Control

1. **Commit Messages**:
   - Use clear, descriptive messages
   - Format: `[Type] Short description`
   - Types: Feature, Fix, Refactor, Docs, Test

2. **Branch Strategy**:
   - Work on feature branches
   - Use descriptive branch names
   - Keep commits atomic and focused

### Common Pitfalls to Avoid

1. ❌ Don't force-unwrap optionals without good reason
2. ❌ Don't create retain cycles with strong closure captures
3. ❌ Don't update UI from background threads
4. ❌ Don't ignore compiler warnings
5. ❌ Don't commit commented-out code
6. ❌ Don't hardcode strings that should be localized
7. ❌ Don't ignore memory warnings
8. ❌ Don't forget to call super in view lifecycle methods

### Best Practices

1. ✅ Use Swift's type system to prevent errors
2. ✅ Leverage protocol-oriented programming
3. ✅ Use enums for finite states
4. ✅ Implement proper error handling
5. ✅ Use guard statements for early returns
6. ✅ Prefer value types (structs) over reference types when appropriate
7. ✅ Use computed properties instead of methods when no parameters needed
8. ✅ Implement Equatable, Hashable, Codable where appropriate

## Drag & Drop Specific Guidelines

### Data Model Requirements

- Data source must be mutable to support reordering
- Implement move operations atomically
- Update data source before animating UI changes

### UX Considerations

- Provide visual feedback during drag (preview, snapshot)
- Show clear drop target indicators
- Support cancellation (drag outside bounds)
- Handle edge cases (single item, empty collection)

### Performance

- Use lightweight drag previews
- Avoid expensive operations during drag session
- Batch updates when possible with `performBatchUpdates`

### Accessibility

- Ensure drag-and-drop has alternative input methods
- Support VoiceOver with appropriate labels
- Implement keyboard shortcuts where applicable

## Build & Deployment

### Debug vs Release

- Debug: Development testing, verbose logging
- Release: Optimized, minimal logging, ready for App Store

### Configuration

- Use build configurations for different environments
- Leverage schemes for testing vs production
- Use `.xcconfig` files for build settings

### App Store Submission

1. Archive the app (Product > Archive)
2. Validate before submission
3. Upload via Xcode Organizer or Transporter
4. Complete App Store Connect metadata
5. Submit for review

## Resources

### Apple Documentation

- [UICollectionView](https://developer.apple.com/documentation/uikit/uicollectionview)
- [Drag and Drop](https://developer.apple.com/documentation/uikit/drag_and_drop)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

### Swift Language

- [Swift Language Guide](https://docs.swift.org/swift-book/)
- [API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)

## Questions for Human Review

When uncertain about:
- Architecture decisions affecting multiple components
- Breaking changes to public APIs
- Significant performance implications
- Security or privacy concerns
- App Store guideline compliance

Always ask for human review rather than making assumptions.

---

**Last Updated**: 2025-11-18
**For**: AI Assistants working on Swift-Drag-Drop-CollectionView-Cells project
