# Quick Reference - Most Commonly Asked Topics in iOS Interviews

## Based on Candidate Reports from PwC and Similar Companies

### 🔥 Hot Topics (Most Frequently Asked)

#### 1. **Modern Concurrency (40% of interviews)**
```swift
// You MUST know these patterns:

// 1. Basic async/await
func fetchUser() async throws -> User {
    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(User.self, from: data)
}

// 2. Actor for thread safety
actor Counter {
    private var value = 0
    
    func increment() {
        value += 1
    }
    
    func getValue() -> Int {
        return value
    }
}

// 3. MainActor for UI updates
@MainActor
class ViewModel: ObservableObject {
    @Published var users: [User] = []
    
    func loadUsers() async {
        users = await fetchUsers()
    }
}

// 4. TaskGroup for concurrent operations
func downloadMultipleImages(ids: [Int]) async -> [UIImage] {
    await withTaskGroup(of: UIImage?.self) { group in
        for id in ids {
            group.addTask {
                await self.downloadImage(id: id)
            }
        }
        
        var images: [UIImage] = []
        for await image in group {
            if let image = image {
                images.append(image)
            }
        }
        return images
    }
}
```

#### 2. **SwiftUI State Management (35% of interviews)**
```swift
// Know the differences and when to use each:

struct ExampleView: View {
    @State private var count = 0                    // View-owned value type
    @StateObject private var vm = ViewModel()       // View-owned reference type
    @ObservedObject var externalVM: ViewModel       // Externally-owned reference
    @EnvironmentObject var settings: Settings       // Shared across views
    @Environment(\.dismiss) var dismiss             // System environment
    @Binding var isPresented: Bool                  // Two-way binding
    
    var body: some View {
        // Your view
    }
}
```

#### 3. **Memory Management (30% of interviews)**
```swift
// Common retain cycle scenarios to know:

// 1. Closure capture lists
class NetworkManager {
    var completion: (() -> Void)?
    
    func fetchData() {
        APIClient.request { [weak self] result in  // MUST use weak self
            self?.handleResult(result)
        }
    }
}

// 2. Delegate patterns
protocol MyDelegate: AnyObject {  // AnyObject for class-only
    func didUpdate()
}

class MyClass {
    weak var delegate: MyDelegate?  // weak to avoid retain cycle
}

// 3. Timer cleanup
class ViewController: UIViewController {
    var timer: Timer?
    
    deinit {
        timer?.invalidate()  // Must invalidate
    }
}
```

#### 4. **Combine vs async/await (25% of interviews)**
```swift
// Be ready to compare and convert between them:

// Combine approach
@Published var searchText = ""

init() {
    $searchText
        .debounce(for: 0.3, scheduler: RunLoop.main)
        .removeDuplicates()
        .sink { [weak self] text in
            self?.search(text)
        }
        .store(in: &cancellables)
}

// async/await approach
var searchTask: Task<Void, Never>?

func searchTextChanged(_ text: String) {
    searchTask?.cancel()
    searchTask = Task {
        try? await Task.sleep(nanoseconds: 300_000_000)
        if !Task.isCancelled {
            await search(text)
        }
    }
}
```

#### 5. **Testing async code (25% of interviews)**
```swift
// Know both approaches:

// 1. Async test
func testAsyncMethod() async throws {
    let sut = ViewModel()
    let result = await sut.fetchData()
    XCTAssertEqual(result.count, 5)
}

// 2. Expectation-based
func testWithExpectation() {
    let expectation = expectation(description: "Data fetched")
    
    viewModel.fetchData { result in
        XCTAssertEqual(result.count, 5)
        expectation.fulfill()
    }
    
    wait(for: [expectation], timeout: 1.0)
}
```

### 📝 Whiteboard Coding Problems (Top 5)

#### 1. **Implement a Cache with Size Limit**
```swift
class LRUCache<Key: Hashable, Value> {
    private let maxSize: Int
    private var cache: [Key: Value] = [:]
    private var priority: [Key] = []
    
    init(maxSize: Int) {
        self.maxSize = maxSize
    }
    
    func get(_ key: Key) -> Value? {
        guard let value = cache[key] else { return nil }
        
        // Move to end (most recent)
        priority.removeAll { $0 == key }
        priority.append(key)
        
        return value
    }
    
    func set(_ key: Key, value: Value) {
        // Remove if exists
        if cache[key] != nil {
            priority.removeAll { $0 == key }
        }
        
        // Add to end
        cache[key] = value
        priority.append(key)
        
        // Check size limit
        if priority.count > maxSize {
            let oldestKey = priority.removeFirst()
            cache.removeValue(forKey: oldestKey)
        }
    }
}
```

#### 2. **Thread-Safe Counter**
```swift
// Option 1: Actor (Modern)
actor SafeCounter {
    private var count = 0
    
    func increment() {
        count += 1
    }
    
    func getCount() -> Int {
        count
    }
}

// Option 2: GCD (Traditional)
class SafeCounter {
    private var count = 0
    private let queue = DispatchQueue(label: "counter", attributes: .concurrent)
    
    func increment() {
        queue.async(flags: .barrier) {
            self.count += 1
        }
    }
    
    var value: Int {
        queue.sync { count }
    }
}
```

#### 3. **Debounce Implementation**
```swift
class Debouncer {
    private let delay: TimeInterval
    private var task: Task<Void, Never>?
    
    init(delay: TimeInterval) {
        self.delay = delay
    }
    
    func debounce(action: @escaping () async -> Void) {
        task?.cancel()
        task = Task {
            do {
                try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                if !Task.isCancelled {
                    await action()
                }
            } catch {
                // Cancelled
            }
        }
    }
}
```

#### 4. **Generic Network Layer**
```swift
enum NetworkError: Error {
    case invalidURL
    case noData
    case decodingError
}

protocol Endpoint {
    var baseURL: String { get }
    var path: String { get }
    var method: String { get }
    var headers: [String: String]? { get }
    var body: Data? { get }
}

class NetworkManager {
    static let shared = NetworkManager()
    
    func request<T: Decodable>(_ endpoint: Endpoint, type: T.Type) async throws -> T {
        guard let url = URL(string: endpoint.baseURL + endpoint.path) else {
            throw NetworkError.invalidURL
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = endpoint.method
        request.httpBody = endpoint.body
        endpoint.headers?.forEach { request.setValue($1, forHTTPHeaderField: $0) }
        
        let (data, _) = try await URLSession.shared.data(for: request)
        
        do {
            return try JSONDecoder().decode(T.self, from: data)
        } catch {
            throw NetworkError.decodingError
        }
    }
}
```

#### 5. **Custom Collection View Layout**
```swift
class PinterestLayout: UICollectionViewLayout {
    var numberOfColumns = 2
    var cellPadding: CGFloat = 5
    
    private var cache: [UICollectionViewLayoutAttributes] = []
    private var contentHeight: CGFloat = 0
    private var contentWidth: CGFloat {
        guard let collectionView = collectionView else { return 0 }
        let insets = collectionView.contentInset
        return collectionView.bounds.width - (insets.left + insets.right)
    }
    
    override func prepare() {
        guard let collectionView = collectionView else { return }
        
        cache.removeAll()
        
        let columnWidth = contentWidth / CGFloat(numberOfColumns)
        var xOffset: [CGFloat] = []
        for column in 0..<numberOfColumns {
            xOffset.append(CGFloat(column) * columnWidth)
        }
        
        var column = 0
        var yOffset: [CGFloat] = .init(repeating: 0, count: numberOfColumns)
        
        for item in 0..<collectionView.numberOfItems(inSection: 0) {
            let indexPath = IndexPath(item: item, section: 0)
            
            // Calculate frame
            let height = CGFloat.random(in: 100...300)  // Dynamic height
            let frame = CGRect(x: xOffset[column],
                             y: yOffset[column],
                             width: columnWidth,
                             height: height)
            let insetFrame = frame.insetBy(dx: cellPadding, dy: cellPadding)
            
            let attributes = UICollectionViewLayoutAttributes(forCellWith: indexPath)
            attributes.frame = insetFrame
            cache.append(attributes)
            
            contentHeight = max(contentHeight, frame.maxY)
            yOffset[column] = yOffset[column] + height
            
            column = column < (numberOfColumns - 1) ? (column + 1) : 0
        }
    }
    
    override var collectionViewContentSize: CGSize {
        return CGSize(width: contentWidth, height: contentHeight)
    }
    
    override func layoutAttributesForElements(in rect: CGRect) -> [UICollectionViewLayoutAttributes]? {
        return cache.filter { $0.frame.intersects(rect) }
    }
}
```

### 🎯 System Design Topics

#### Common Mobile System Design Questions:
1. **Design a chat app** (WhatsApp-like)
   - WebSocket for real-time
   - Message queue for offline
   - End-to-end encryption
   - Media handling

2. **Design an image-heavy feed** (Instagram-like)
   - Image caching strategy
   - Progressive loading
   - Prefetching
   - Memory management

3. **Design offline-first app**
   - Sync strategy
   - Conflict resolution
   - Background sync
   - Data persistence

### 💡 Quick Tips for Success

1. **Always handle errors**
```swift
do {
    let result = try await networkCall()
} catch {
    // ALWAYS handle errors in interviews
    print("Error: \(error.localizedDescription)")
}
```

2. **Consider edge cases**
- Empty arrays
- Nil values
- Network failures
- Race conditions

3. **Explain your thought process**
- "I'm using an actor here because..."
- "This could cause a retain cycle, so..."
- "For better performance, I would..."

4. **Know time/space complexity**
- Dictionary lookup: O(1)
- Array search: O(n)
- Sorting: O(n log n)

5. **Be ready to optimize**
- "This is O(n²), but we could improve it to O(n) by..."
- "We could cache this to avoid repeated calculations..."

### 🚨 Red Flags to Avoid

1. **Force unwrapping in production code**
```swift
// Bad
let user = users.first!

// Good
guard let user = users.first else { return }
```

2. **Blocking main thread**
```swift
// Bad
let data = try Data(contentsOf: url)

// Good
Task {
    let (data, _) = try await URLSession.shared.data(from: url)
}
```

3. **Not using weak/unowned in closures**
```swift
// Bad
timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
    self.updateUI()  // Retain cycle!
}

// Good
timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { [weak self] _ in
    self?.updateUI()
}
```

### 📱 PwC-Specific Focus Areas

Based on enterprise app development at PwC:
1. **Security** - Keychain, certificate pinning, data encryption
2. **Accessibility** - VoiceOver, Dynamic Type
3. **Localization** - Multiple languages, RTL support
4. **Analytics** - Event tracking, crash reporting
5. **CI/CD** - Fastlane, automated testing
6. **Code quality** - SwiftLint, code reviews, documentation

Remember: PwC values clean, maintainable, and secure code over clever one-liners!