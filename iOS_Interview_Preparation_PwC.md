# Senior iOS Engineer Interview Preparation - PwC
## Technical Interview Questions Guide

---

## 1. Modern Concurrency in Swift (async/await, Actors, Structured Concurrency)

### Fundamental Questions

**Q1: Explain the difference between async/await and completion handlers. What are the advantages of async/await?**
- Expected Answer: Discuss avoiding callback hell, better error handling with try/catch, sequential code that reads linearly, automatic cancellation propagation, and compile-time checks for proper async usage.

**Q2: What is an Actor in Swift? How does it differ from a class?**
- Expected Answer: Actors provide data race safety through actor isolation, serialized access to mutable state, and are reference types like classes but with built-in synchronization.

**Q3: Explain Task, TaskGroup, and when to use each.**
- Expected Answer: Task creates concurrent work, TaskGroup manages multiple concurrent tasks with automatic cancellation and error propagation. Use TaskGroup when you need to run multiple async operations concurrently and wait for all results.

**Q4: What is the MainActor and when should you use it?**
- Expected Answer: MainActor ensures code runs on the main thread, essential for UI updates. Use @MainActor for View Models, UI-related properties, and methods that update UI.

### Advanced Questions

**Q5: How do you handle cancellation in async/await? Explain Task cancellation.**
```swift
// Example they might ask you to implement
func fetchDataWithCancellation() async throws -> Data {
    try Task.checkCancellation()
    // or
    if Task.isCancelled { throw CancellationError() }
    // Perform work
}
```

**Q6: Explain the difference between unstructured, detached, and structured concurrency.**
- Unstructured: Task { } - inherits context but not lifetime
- Detached: Task.detached { } - independent of context
- Structured: async let, TaskGroup - child tasks tied to parent lifetime

**Q7: How do you handle race conditions with async/await? Implement a simple cache with actor.**
```swift
actor DataCache {
    private var cache: [String: Data] = [:]
    
    func getData(for key: String) -> Data? {
        cache[key]
    }
    
    func setData(_ data: Data, for key: String) {
        cache[key] = data
    }
}
```

**Q8: What are Sendable types and why are they important?**
- Expected Answer: Types that can be safely shared across concurrent contexts. Important for preventing data races. Value types, immutable classes, actors, and @Sendable closures.

**Q9: Explain async let vs TaskGroup. When would you use each?**
```swift
// async let - when you know the number of concurrent tasks
async let photo1 = downloadPhoto(id: 1)
async let photo2 = downloadPhoto(id: 2)
let photos = await [photo1, photo2]

// TaskGroup - dynamic number of tasks
await withTaskGroup(of: UIImage.self) { group in
    for id in photoIDs {
        group.addTask { await downloadPhoto(id: id) }
    }
}
```

**Q10: How do you bridge between completion handler APIs and async/await?**
```swift
func oldAPI(completion: @escaping (Result<Data, Error>) -> Void) { }

func modernAPI() async throws -> Data {
    await withCheckedThrowingContinuation { continuation in
        oldAPI { result in
            continuation.resume(with: result)
        }
    }
}
```

---

## 2. SwiftUI Questions

### Fundamental Questions

**Q11: Explain the difference between @State, @StateObject, @ObservedObject, and @EnvironmentObject.**
- @State: Simple value types owned by view
- @StateObject: Reference types owned by view (initialized once)
- @ObservedObject: Reference types owned externally
- @EnvironmentObject: Shared across view hierarchy

**Q12: What is the purpose of @ViewBuilder and when do you use it?**
- Expected Answer: Enables building views using declarative syntax, allows conditional content, multiple child views, used in custom containers.

**Q13: How does SwiftUI handle view updates? Explain the rendering cycle.**
- Expected Answer: Views are value types, recreated on state change, body computed when dependencies change, diffing algorithm determines actual UI updates.

**Q14: Implement a custom ViewModifier for a loading overlay.**
```swift
struct LoadingModifier: ViewModifier {
    let isLoading: Bool
    
    func body(content: Content) -> some View {
        content
            .overlay {
                if isLoading {
                    ProgressView()
                        .frame(maxWidth: .infinity, maxHeight: .infinity)
                        .background(Color.black.opacity(0.3))
                }
            }
            .allowsHitTesting(!isLoading)
    }
}
```

### Advanced Questions

**Q15: Explain PreferenceKey and how to pass data up the view hierarchy.**
```swift
struct SizePreferenceKey: PreferenceKey {
    static var defaultValue: CGSize = .zero
    static func reduce(value: inout CGSize, nextValue: () -> CGSize) {
        value = nextValue()
    }
}
```

**Q16: How do you optimize List performance with large datasets?**
- Expected Answer: Use LazyVStack, implement Identifiable correctly, use .id() modifier carefully, avoid complex computations in body, use task modifiers for async loading.

**Q17: Explain the difference between onAppear, onReceive, and task modifiers.**
- onAppear: Called when view appears (can be called multiple times)
- onReceive: Subscribes to publishers
- task: Async work tied to view lifetime with automatic cancellation

**Q18: How do you handle navigation in SwiftUI? Compare NavigationStack vs NavigationView.**
```swift
// Modern approach with NavigationStack
NavigationStack(path: $navigationPath) {
    List(items) { item in
        NavigationLink(value: item) {
            Text(item.name)
        }
    }
    .navigationDestination(for: Item.self) { item in
        DetailView(item: item)
    }
}
```

**Q19: Implement a custom container view that arranges children horizontally with equal spacing.**
```swift
struct EquallySpacedHStack<Content: View>: View {
    let content: Content
    
    init(@ViewBuilder content: () -> Content) {
        self.content = content()
    }
    
    var body: some View {
        HStack(spacing: 0) {
            // Implementation details
        }
    }
}
```

**Q20: How do you handle deep linking in SwiftUI?**
- Expected Answer: Use onOpenURL modifier, parse URL, update navigation state/path accordingly.

---

## 3. UIKit Questions

### Fundamental Questions

**Q21: Explain the view controller lifecycle methods and their order.**
- loadView -> viewDidLoad -> viewWillAppear -> viewDidAppear -> viewWillDisappear -> viewDidDisappear

**Q22: What's the difference between frame and bounds?**
- Frame: Position and size in superview's coordinate system
- Bounds: Position and size in own coordinate system

**Q23: Explain Auto Layout priority and content hugging/compression resistance.**
- Priority: 1-1000, determines which constraints break first
- Content Hugging: Resistance to growing larger than intrinsic size
- Compression Resistance: Resistance to shrinking smaller than intrinsic size

**Q24: How do you create a custom UIView with proper initialization?**
```swift
class CustomView: UIView {
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupView()
    }
    
    required init?(coder: NSCoder) {
        super.init(coder: coder)
        setupView()
    }
    
    private func setupView() {
        // Common setup
    }
}
```

### Advanced Questions

**Q25: Implement a custom UICollectionViewFlowLayout for a waterfall/Pinterest layout.**
```swift
class WaterfallLayout: UICollectionViewFlowLayout {
    var columnCount = 2
    var cache: [UICollectionViewLayoutAttributes] = []
    
    override func prepare() {
        // Calculate positions
    }
    
    override func layoutAttributesForElements(in rect: CGRect) -> [UICollectionViewLayoutAttributes]? {
        // Return cached attributes
    }
}
```

**Q26: How do you handle keyboard management in UIKit?**
- Expected Answer: NotificationCenter for keyboard notifications, adjust constraints/content insets, use IQKeyboardManager or similar libraries, handle in viewWillAppear/Disappear.

**Q27: Explain the responder chain and how touch events are handled.**
- Expected Answer: hitTest/point(inside:), event travels up responder chain, first responder concept, gesture recognizer interaction.

**Q28: How do you implement infinite scrolling in UITableView/UICollectionView?**
```swift
func scrollViewDidScroll(_ scrollView: UIScrollView) {
    let offsetY = scrollView.contentOffset.y
    let contentHeight = scrollView.contentSize.height
    let height = scrollView.frame.size.height
    
    if offsetY > contentHeight - height - 100 {
        loadMoreData()
    }
}
```

**Q29: Explain Diffable Data Source and its advantages.**
- Type-safe, automatic animations, no more index path calculations, handles batch updates automatically.

**Q30: How do you handle complex animations with UIKit?**
```swift
// Property animator example
let animator = UIViewPropertyAnimator(duration: 0.3, curve: .easeInOut) {
    view.transform = CGAffineTransform(scaleX: 1.2, y: 1.2)
}
animator.addCompletion { position in
    // Handle completion
}
animator.startAnimation()
```

---

## 4. SwiftUI + UIKit Integration

**Q31: How do you integrate UIKit views in SwiftUI?**
```swift
struct UIKitView: UIViewRepresentable {
    func makeUIView(context: Context) -> UIView {
        // Create UIKit view
    }
    
    func updateUIView(_ uiView: UIView, context: Context) {
        // Update view
    }
    
    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }
}
```

**Q32: How do you use SwiftUI views in UIKit?**
```swift
let swiftUIView = MySwiftUIView()
let hostingController = UIHostingController(rootView: swiftUIView)
addChild(hostingController)
view.addSubview(hostingController.view)
// Setup constraints
```

---

## 5. Architecture & Design Patterns

**Q33: Compare MVVM, MVP, MVC, and VIPER. Which do you prefer and why?**
- Focus on testability, separation of concerns, SwiftUI compatibility

**Q34: Implement a simple Coordinator pattern.**
```swift
protocol Coordinator {
    var childCoordinators: [Coordinator] { get set }
    var navigationController: UINavigationController { get set }
    func start()
}
```

**Q35: How do you implement dependency injection in iOS?**
- Constructor injection, property injection, method injection, containers, @Environment in SwiftUI

**Q36: Explain the Repository pattern and when to use it.**
- Abstraction layer between data sources and business logic

---

## 6. Networking & Data Management

**Q37: Implement a generic network layer with async/await.**
```swift
protocol APIClient {
    func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T
}

class NetworkClient: APIClient {
    func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T {
        let (data, response) = try await URLSession.shared.data(for: endpoint.urlRequest)
        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.invalidResponse
        }
        return try JSONDecoder().decode(T.self, from: data)
    }
}
```

**Q38: How do you handle offline mode and caching?**
- URLCache, Core Data, UserDefaults, Keychain, custom caching strategies

**Q39: Implement retry logic with exponential backoff.**
```swift
func retryWithBackoff<T>(
    maxRetries: Int = 3,
    delay: TimeInterval = 1.0,
    operation: @escaping () async throws -> T
) async throws -> T {
    for attempt in 0..<maxRetries {
        do {
            return try await operation()
        } catch {
            if attempt == maxRetries - 1 { throw error }
            let backoffDelay = delay * pow(2.0, Double(attempt))
            try await Task.sleep(nanoseconds: UInt64(backoffDelay * 1_000_000_000))
        }
    }
    throw RetryError.maxRetriesExceeded
}
```

---

## 7. Testing

**Q40: How do you write testable code? What makes code hard to test?**
- Dependency injection, protocols, avoiding singletons, pure functions

**Q41: Explain the difference between unit tests, integration tests, and UI tests.**
- Scope, speed, reliability, maintenance

**Q42: How do you test async code?**
```swift
func testAsyncFunction() async throws {
    let result = await viewModel.fetchData()
    XCTAssertEqual(result.count, 5)
}

// Or with expectations
func testWithExpectation() {
    let expectation = expectation(description: "Data loaded")
    
    Task {
        await viewModel.fetchData()
        expectation.fulfill()
    }
    
    wait(for: [expectation], timeout: 5.0)
}
```

**Q43: How do you mock network calls in tests?**
- URLProtocol, dependency injection, protocol-based mocking

---

## 8. Performance & Optimization

**Q44: How do you identify and fix memory leaks?**
- Instruments, Memory Graph Debugger, weak/unowned references, capture lists

**Q45: Explain the main thread checker and how to fix common issues.**
- UI updates on main thread, @MainActor, DispatchQueue.main

**Q46: How do you optimize app launch time?**
- Reduce dynamic frameworks, lazy loading, defer non-critical work, optimize main.swift

**Q47: How do you profile and optimize scrolling performance?**
- Instruments, Core Animation profiler, reduce view hierarchy, async image loading

---

## 9. Security & Best Practices

**Q48: How do you store sensitive data securely?**
- Keychain, encryption, never in UserDefaults, certificate pinning

**Q49: Explain App Transport Security and certificate pinning.**
- HTTPS requirements, exceptions, URLSession delegate methods

**Q50: How do you handle user authentication and authorization?**
- OAuth, JWT, biometrics, Sign in with Apple

---

## 10. Modern iOS Features

**Q51: Explain Swift Charts and how to create custom charts.**
- Data visualization, marks, modifiers, accessibility

**Q52: How do you implement widgets with WidgetKit?**
- Timeline provider, entries, configuration, deep linking

**Q53: Explain App Clips and their use cases.**
- Lightweight app experiences, NFC/QR triggers, size limitations

**Q54: How do you implement push notifications with rich content?**
- APNS, notification service extension, content extension

---

## 11. Problem-Solving Questions

**Q55: Design a thread-safe image cache with size limit.**
```swift
actor ImageCache {
    private var cache: [URL: UIImage] = [:]
    private var cacheSize: Int = 0
    private let maxSize: Int
    
    func image(for url: URL) async -> UIImage? {
        cache[url]
    }
    
    func store(_ image: UIImage, for url: URL) async {
        // Implement LRU eviction if needed
    }
}
```

**Q56: Implement a debounce function for search.**
```swift
class Debouncer {
    private var workItem: DispatchWorkItem?
    private let delay: TimeInterval
    
    init(delay: TimeInterval) {
        self.delay = delay
    }
    
    func debounce(action: @escaping () -> Void) {
        workItem?.cancel()
        workItem = DispatchWorkItem(block: action)
        DispatchQueue.main.asyncAfter(deadline: .now() + delay, execute: workItem!)
    }
}
```

**Q57: Create a custom property wrapper for UserDefaults.**
```swift
@propertyWrapper
struct UserDefault<T> {
    let key: String
    let defaultValue: T
    
    var wrappedValue: T {
        get { UserDefaults.standard.object(forKey: key) as? T ?? defaultValue }
        set { UserDefaults.standard.set(newValue, forKey: key) }
    }
}
```

---

## 12. Code Review Scenarios

**Q58: What's wrong with this code and how would you fix it?**
```swift
// Problem code
class ViewController: UIViewController {
    var timer: Timer?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
            self.updateUI()  // Retain cycle
        }
    }
    
    func updateUI() { }
}

// Fixed version
timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { [weak self] _ in
    self?.updateUI()
}
```

**Q59: Review this SwiftUI code for potential issues:**
```swift
struct ContentView: View {
    @State private var data: [Item] = []
    
    var body: some View {
        List(data) { item in  // Missing id if Item isn't Identifiable
            Text(item.name)
                .onAppear {  // Will trigger multiple times during scroll
                    loadMoreData()
                }
        }
    }
}
```

---

## 13. System Design Questions

**Q60: Design an offline-first note-taking app.**
- Core Data/SQLite for storage
- Sync strategy with conflict resolution
- Background sync
- Push notifications for updates

**Q61: Design a photo sharing app like Instagram.**
- Image caching strategy
- Feed pagination
- Upload queue with retry
- Real-time updates

**Q62: Design a chat application with real-time messaging.**
- WebSocket/Socket.io integration
- Message queue and delivery receipts
- Offline message handling
- End-to-end encryption

---

## 14. Behavioral Technical Questions

**Q63: Describe a challenging bug you fixed. How did you approach it?**
- Systematic debugging approach
- Use of tools (debugger, Instruments, logging)
- Root cause analysis

**Q64: How do you stay updated with iOS development?**
- WWDC, blogs, conferences, open source
- Beta testing, Swift Evolution

**Q65: Describe your code review process.**
- What you look for
- How you give feedback
- Handling disagreements

---

## Tips for the Interview

### Before the Interview:
1. **Review your own code**: Be ready to explain the BreakingBad project in your workspace
2. **Practice live coding**: Use online platforms or Xcode playgrounds
3. **Prepare questions**: About team structure, CI/CD, code review process

### During the Interview:
1. **Think aloud**: Explain your reasoning process
2. **Ask clarifying questions**: Don't assume requirements
3. **Consider edge cases**: Null values, empty arrays, network failures
4. **Discuss trade-offs**: Performance vs readability, memory vs CPU

### Common Pitfalls to Avoid:
1. Not handling optionals safely
2. Ignoring memory management (retain cycles)
3. Blocking the main thread
4. Not considering error cases
5. Over-engineering simple problems

### Sample Coding Challenges They Might Ask:
1. Implement a custom collection view layout
2. Create a network layer with caching
3. Build a simple dependency injection container
4. Implement a thread-safe queue
5. Create a custom SwiftUI modifier
6. Design a coordinators navigation system

---

## Resources for Further Study

### Official Documentation:
- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- [UIKit Documentation](https://developer.apple.com/documentation/uikit)

### Books:
- "Modern Concurrency in Swift" by Kodeco
- "SwiftUI by Tutorials" by Kodeco
- "iOS App Architecture" by objc.io

### Practice Platforms:
- LeetCode (for algorithmic questions)
- HackerRank
- System Design Interview resources

---

## Final Preparation Checklist

- [ ] Review all async/await patterns and actors
- [ ] Practice explaining SwiftUI's declarative paradigm
- [ ] Understand UIKit's imperative approach and lifecycle
- [ ] Review your recent projects and be ready to discuss them
- [ ] Practice whiteboard coding without autocomplete
- [ ] Prepare examples of handling complex technical challenges
- [ ] Review SOLID principles and how they apply to iOS
- [ ] Understand dependency injection and testability
- [ ] Practice system design for mobile applications
- [ ] Review performance optimization techniques

Good luck with your interview! Remember to stay calm, think systematically, and demonstrate your problem-solving process clearly.