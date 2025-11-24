# Live Coding Practice Problems for iOS Interview

## How to Approach Live Coding

### The UMPIRE Method
1. **U**nderstand - Clarify the problem
2. **M**atch - Identify similar problems you've solved
3. **P**lan - Outline your approach
4. **I**mplement - Write the code
5. **R**eview - Check for bugs
6. **E**valuate - Discuss complexity and improvements

---

## Problem Set 1: Data Structures & Algorithms

### Problem 1: Two Sum in Swift
**Question:** Find two numbers in an array that sum to a target value.

```swift
// Approach 1: Brute Force - O(n²)
func twoSum(_ nums: [Int], _ target: Int) -> [Int]? {
    for i in 0..<nums.count {
        for j in (i+1)..<nums.count {
            if nums[i] + nums[j] == target {
                return [i, j]
            }
        }
    }
    return nil
}

// Approach 2: Hash Map - O(n)
func twoSumOptimized(_ nums: [Int], _ target: Int) -> [Int]? {
    var dict: [Int: Int] = [:]
    
    for (index, num) in nums.enumerated() {
        let complement = target - num
        
        if let complementIndex = dict[complement] {
            return [complementIndex, index]
        }
        
        dict[num] = index
    }
    
    return nil
}

// Test
let nums = [2, 7, 11, 15]
let target = 9
print(twoSumOptimized(nums, target) ?? "No solution") // [0, 1]
```

### Problem 2: Valid Parentheses
**Question:** Determine if a string containing brackets is valid.

```swift
func isValid(_ s: String) -> Bool {
    var stack: [Character] = []
    let pairs: [Character: Character] = [")": "(", "}": "{", "]": "["]
    
    for char in s {
        if let match = pairs[char] {
            if stack.isEmpty || stack.removeLast() != match {
                return false
            }
        } else {
            stack.append(char)
        }
    }
    
    return stack.isEmpty
}

// Test cases
print(isValid("()[]{}"))     // true
print(isValid("([)]"))       // false
print(isValid("{[]}"))       // true
```

### Problem 3: Merge Two Sorted Arrays
**Question:** Merge two sorted arrays into one sorted array.

```swift
func mergeSortedArrays(_ arr1: [Int], _ arr2: [Int]) -> [Int] {
    var result: [Int] = []
    var i = 0, j = 0
    
    while i < arr1.count && j < arr2.count {
        if arr1[i] <= arr2[j] {
            result.append(arr1[i])
            i += 1
        } else {
            result.append(arr2[j])
            j += 1
        }
    }
    
    // Append remaining elements
    while i < arr1.count {
        result.append(arr1[i])
        i += 1
    }
    
    while j < arr2.count {
        result.append(arr2[j])
        j += 1
    }
    
    return result
}

// Test
let arr1 = [1, 3, 5, 7]
let arr2 = [2, 4, 6, 8]
print(mergeSortedArrays(arr1, arr2)) // [1, 2, 3, 4, 5, 6, 7, 8]
```

---

## Problem Set 2: iOS-Specific Problems

### Problem 4: Implement a Simple Observable
**Question:** Create a simple Observable pattern without using Combine.

```swift
class Observable<T> {
    typealias Observer = (T) -> Void
    
    private var observers: [Observer] = []
    
    var value: T {
        didSet {
            notifyObservers()
        }
    }
    
    init(_ value: T) {
        self.value = value
    }
    
    func observe(on observer: @escaping Observer) {
        observers.append(observer)
        observer(value) // Immediately notify with current value
    }
    
    private func notifyObservers() {
        observers.forEach { $0(value) }
    }
}

// Usage
let observable = Observable(5)

observable.observe { value in
    print("Observer 1: \(value)")
}

observable.observe { value in
    print("Observer 2: \(value)")
}

observable.value = 10 // Both observers will be notified
```

### Problem 5: Image Cache Implementation
**Question:** Implement a simple image cache with memory and disk storage.

```swift
import UIKit

class ImageCache {
    static let shared = ImageCache()
    
    private let memoryCache = NSCache<NSString, UIImage>()
    private let fileManager = FileManager.default
    private let cacheDirectory: URL
    
    private init() {
        let paths = fileManager.urls(for: .cachesDirectory, in: .userDomainMask)
        cacheDirectory = paths[0].appendingPathComponent("ImageCache")
        
        // Create cache directory if it doesn't exist
        try? fileManager.createDirectory(at: cacheDirectory, 
                                        withIntermediateDirectories: true)
        
        // Configure memory cache
        memoryCache.countLimit = 100
        memoryCache.totalCostLimit = 100 * 1024 * 1024 // 100 MB
    }
    
    func image(for url: URL) async -> UIImage? {
        let key = url.absoluteString as NSString
        
        // Check memory cache
        if let image = memoryCache.object(forKey: key) {
            return image
        }
        
        // Check disk cache
        let filePath = cacheDirectory.appendingPathComponent(url.lastPathComponent)
        if let data = try? Data(contentsOf: filePath),
           let image = UIImage(data: data) {
            memoryCache.setObject(image, forKey: key)
            return image
        }
        
        // Download image
        do {
            let (data, _) = try await URLSession.shared.data(from: url)
            guard let image = UIImage(data: data) else { return nil }
            
            // Save to caches
            memoryCache.setObject(image, forKey: key)
            try? data.write(to: filePath)
            
            return image
        } catch {
            print("Failed to download image: \(error)")
            return nil
        }
    }
    
    func clearCache() {
        memoryCache.removeAllObjects()
        try? fileManager.removeItem(at: cacheDirectory)
        try? fileManager.createDirectory(at: cacheDirectory, 
                                        withIntermediateDirectories: true)
    }
}
```

### Problem 6: Custom URLSession with Retry
**Question:** Create a network client with automatic retry logic.

```swift
enum NetworkError: Error {
    case invalidResponse
    case httpError(statusCode: Int)
    case maxRetriesExceeded
}

class NetworkClient {
    private let session = URLSession.shared
    private let maxRetries = 3
    private let retryDelay: TimeInterval = 1.0
    
    func request<T: Decodable>(
        _ url: URL,
        type: T.Type,
        retries: Int = 0
    ) async throws -> T {
        do {
            let (data, response) = try await session.data(from: url)
            
            guard let httpResponse = response as? HTTPURLResponse else {
                throw NetworkError.invalidResponse
            }
            
            guard (200...299).contains(httpResponse.statusCode) else {
                throw NetworkError.httpError(statusCode: httpResponse.statusCode)
            }
            
            return try JSONDecoder().decode(T.self, from: data)
            
        } catch {
            if retries < maxRetries {
                // Exponential backoff
                let delay = retryDelay * pow(2.0, Double(retries))
                try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                
                return try await request(url, type: type, retries: retries + 1)
            } else {
                throw NetworkError.maxRetriesExceeded
            }
        }
    }
}

// Usage
struct User: Codable {
    let id: Int
    let name: String
}

let client = NetworkClient()
Task {
    do {
        let users = try await client.request(
            URL(string: "https://api.example.com/users")!,
            type: [User].self
        )
        print(users)
    } catch {
        print("Failed: \(error)")
    }
}
```

---

## Problem Set 3: SwiftUI Challenges

### Problem 7: Custom Loading View Modifier
**Question:** Create a reusable loading overlay modifier.

```swift
import SwiftUI

struct LoadingModifier: ViewModifier {
    let isLoading: Bool
    let text: String
    
    func body(content: Content) -> some View {
        ZStack {
            content
                .disabled(isLoading)
                .blur(radius: isLoading ? 3 : 0)
            
            if isLoading {
                VStack(spacing: 20) {
                    ProgressView()
                        .scaleEffect(1.5)
                        .progressViewStyle(CircularProgressViewStyle(tint: .white))
                    
                    Text(text)
                        .font(.headline)
                        .foregroundColor(.white)
                }
                .frame(width: 150, height: 150)
                .background(Color.black.opacity(0.8))
                .cornerRadius(20)
                .transition(.scale)
            }
        }
        .animation(.easeInOut(duration: 0.3), value: isLoading)
    }
}

extension View {
    func loading(_ isLoading: Bool, text: String = "Loading...") -> some View {
        modifier(LoadingModifier(isLoading: isLoading, text: text))
    }
}

// Usage
struct ContentView: View {
    @State private var isLoading = false
    
    var body: some View {
        VStack {
            Text("Hello, World!")
            Button("Toggle Loading") {
                isLoading.toggle()
            }
        }
        .loading(isLoading)
    }
}
```

### Problem 8: Infinite Scrolling List
**Question:** Implement infinite scrolling in SwiftUI.

```swift
import SwiftUI

struct InfiniteScrollView<Item: Identifiable, Content: View>: View {
    let items: [Item]
    let content: (Item) -> Content
    let onLoadMore: () async -> Void
    
    @State private var isLoadingMore = false
    
    var body: some View {
        ScrollView {
            LazyVStack {
                ForEach(items) { item in
                    content(item)
                }
                
                if !items.isEmpty {
                    ProgressView()
                        .frame(maxWidth: .infinity)
                        .padding()
                        .onAppear {
                            Task {
                                guard !isLoadingMore else { return }
                                isLoadingMore = true
                                await onLoadMore()
                                isLoadingMore = false
                            }
                        }
                }
            }
        }
    }
}

// Usage Example
struct Post: Identifiable {
    let id = UUID()
    let title: String
    let content: String
}

struct FeedView: View {
    @State private var posts: [Post] = []
    @State private var currentPage = 0
    
    var body: some View {
        InfiniteScrollView(
            items: posts,
            content: { post in
                VStack(alignment: .leading, spacing: 8) {
                    Text(post.title)
                        .font(.headline)
                    Text(post.content)
                        .font(.body)
                        .foregroundColor(.secondary)
                }
                .padding()
                .frame(maxWidth: .infinity, alignment: .leading)
                .background(Color.gray.opacity(0.1))
                .cornerRadius(10)
                .padding(.horizontal)
            },
            onLoadMore: {
                await loadMorePosts()
            }
        )
        .task {
            await loadMorePosts()
        }
    }
    
    func loadMorePosts() async {
        // Simulate API call
        try? await Task.sleep(nanoseconds: 1_000_000_000)
        
        let newPosts = (1...10).map { index in
            Post(
                title: "Post \((currentPage * 10) + index)",
                content: "Content for post \((currentPage * 10) + index)"
            )
        }
        
        posts.append(contentsOf: newPosts)
        currentPage += 1
    }
}
```

---

## Problem Set 4: UIKit Challenges

### Problem 9: Custom Collection View Cell
**Question:** Create a custom collection view cell with async image loading.

```swift
import UIKit

class ImageCollectionViewCell: UICollectionViewCell {
    static let identifier = "ImageCollectionViewCell"
    
    private let imageView: UIImageView = {
        let imageView = UIImageView()
        imageView.contentMode = .scaleAspectFill
        imageView.clipsToBounds = true
        imageView.translatesAutoresizingMaskIntoConstraints = false
        return imageView
    }()
    
    private let activityIndicator: UIActivityIndicatorView = {
        let indicator = UIActivityIndicatorView(style: .medium)
        indicator.translatesAutoresizingMaskIntoConstraints = false
        indicator.hidesWhenStopped = true
        return indicator
    }()
    
    private var imageLoadTask: Task<Void, Never>?
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupViews()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    private func setupViews() {
        contentView.addSubview(imageView)
        contentView.addSubview(activityIndicator)
        
        NSLayoutConstraint.activate([
            imageView.topAnchor.constraint(equalTo: contentView.topAnchor),
            imageView.leadingAnchor.constraint(equalTo: contentView.leadingAnchor),
            imageView.trailingAnchor.constraint(equalTo: contentView.trailingAnchor),
            imageView.bottomAnchor.constraint(equalTo: contentView.bottomAnchor),
            
            activityIndicator.centerXAnchor.constraint(equalTo: contentView.centerXAnchor),
            activityIndicator.centerYAnchor.constraint(equalTo: contentView.centerYAnchor)
        ])
        
        contentView.layer.cornerRadius = 8
        contentView.clipsToBounds = true
    }
    
    func configure(with url: URL) {
        // Cancel previous load task
        imageLoadTask?.cancel()
        imageView.image = nil
        activityIndicator.startAnimating()
        
        imageLoadTask = Task {
            do {
                let (data, _) = try await URLSession.shared.data(from: url)
                
                if !Task.isCancelled,
                   let image = UIImage(data: data) {
                    await MainActor.run {
                        self.imageView.image = image
                        self.activityIndicator.stopAnimating()
                    }
                }
            } catch {
                await MainActor.run {
                    self.activityIndicator.stopAnimating()
                    self.imageView.image = UIImage(systemName: "photo")
                }
            }
        }
    }
    
    override func prepareForReuse() {
        super.prepareForReuse()
        imageLoadTask?.cancel()
        imageView.image = nil
    }
}
```

### Problem 10: Coordinator Pattern Implementation
**Question:** Implement a basic coordinator pattern for navigation.

```swift
import UIKit

protocol Coordinator: AnyObject {
    var childCoordinators: [Coordinator] { get set }
    var navigationController: UINavigationController { get set }
    
    func start()
}

class MainCoordinator: Coordinator {
    var childCoordinators: [Coordinator] = []
    var navigationController: UINavigationController
    
    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }
    
    func start() {
        let vc = HomeViewController()
        vc.coordinator = self
        navigationController.pushViewController(vc, animated: false)
    }
    
    func showDetail(for item: Item) {
        let vc = DetailViewController()
        vc.coordinator = self
        vc.item = item
        navigationController.pushViewController(vc, animated: true)
    }
    
    func showSettings() {
        let child = SettingsCoordinator(navigationController: navigationController)
        childCoordinators.append(child)
        child.start()
    }
    
    func childDidFinish(_ child: Coordinator?) {
        for (index, coordinator) in childCoordinators.enumerated() {
            if coordinator === child {
                childCoordinators.remove(at: index)
                break
            }
        }
    }
}

class SettingsCoordinator: Coordinator {
    weak var parent: MainCoordinator?
    var childCoordinators: [Coordinator] = []
    var navigationController: UINavigationController
    
    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }
    
    func start() {
        let vc = SettingsViewController()
        vc.coordinator = self
        navigationController.pushViewController(vc, animated: true)
    }
    
    func didFinish() {
        parent?.childDidFinish(self)
    }
}

// View Controllers
class HomeViewController: UIViewController {
    weak var coordinator: MainCoordinator?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Home"
        
        let detailButton = UIButton(type: .system)
        detailButton.setTitle("Show Detail", for: .normal)
        detailButton.addTarget(self, action: #selector(showDetail), for: .touchUpInside)
        
        let settingsButton = UIButton(type: .system)
        settingsButton.setTitle("Settings", for: .normal)
        settingsButton.addTarget(self, action: #selector(showSettings), for: .touchUpInside)
        
        // Setup constraints...
    }
    
    @objc private func showDetail() {
        coordinator?.showDetail(for: Item(name: "Sample"))
    }
    
    @objc private func showSettings() {
        coordinator?.showSettings()
    }
}

struct Item {
    let name: String
}

class DetailViewController: UIViewController {
    weak var coordinator: MainCoordinator?
    var item: Item?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        title = item?.name ?? "Detail"
    }
}

class SettingsViewController: UIViewController {
    weak var coordinator: SettingsCoordinator?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Settings"
    }
}

// App Delegate / Scene Delegate
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    var coordinator: MainCoordinator?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        
        let navController = UINavigationController()
        coordinator = MainCoordinator(navigationController: navController)
        coordinator?.start()
        
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = navController
        window?.makeKeyAndVisible()
    }
}
```

---

## Problem Set 5: Real-world Scenarios

### Problem 11: Rate Limiter
**Question:** Implement a rate limiter for API calls.

```swift
actor RateLimiter {
    private let maxRequests: Int
    private let timeWindow: TimeInterval
    private var timestamps: [Date] = []
    
    init(maxRequests: Int, timeWindow: TimeInterval) {
        self.maxRequests = maxRequests
        self.timeWindow = timeWindow
    }
    
    func shouldAllowRequest() -> Bool {
        let now = Date()
        
        // Remove old timestamps outside the window
        timestamps = timestamps.filter { timestamp in
            now.timeIntervalSince(timestamp) <= timeWindow
        }
        
        // Check if we can make a new request
        if timestamps.count < maxRequests {
            timestamps.append(now)
            return true
        }
        
        return false
    }
    
    func reset() {
        timestamps.removeAll()
    }
}

// Usage
class APIClient {
    private let rateLimiter = RateLimiter(maxRequests: 10, timeWindow: 60) // 10 requests per minute
    
    func makeRequest(to endpoint: String) async throws {
        let canProceed = await rateLimiter.shouldAllowRequest()
        
        guard canProceed else {
            throw APIError.rateLimitExceeded
        }
        
        // Make actual API call
        print("Making request to \(endpoint)")
    }
}

enum APIError: Error {
    case rateLimitExceeded
}
```

### Problem 12: Biometric Authentication Helper
**Question:** Create a helper class for Face ID/Touch ID authentication.

```swift
import LocalAuthentication

class BiometricAuthManager {
    enum BiometricType {
        case none
        case touchID
        case faceID
    }
    
    enum AuthError: Error {
        case biometryNotAvailable
        case biometryNotEnrolled
        case userCancel
        case authenticationFailed
        case unknown(Error)
    }
    
    private let context = LAContext()
    
    var biometricType: BiometricType {
        let _ = context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: nil)
        
        switch context.biometryType {
        case .none:
            return .none
        case .touchID:
            return .touchID
        case .faceID:
            return .faceID
        @unknown default:
            return .none
        }
    }
    
    func canUseBiometrics() -> Bool {
        return context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: nil)
    }
    
    func authenticate(reason: String) async -> Result<Bool, AuthError> {
        var error: NSError?
        
        guard context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: &error) else {
            if let error = error {
                return .failure(mapError(error))
            }
            return .failure(.biometryNotAvailable)
        }
        
        do {
            let success = try await context.evaluatePolicy(
                .deviceOwnerAuthenticationWithBiometrics,
                localizedReason: reason
            )
            return .success(success)
        } catch let error as NSError {
            return .failure(mapError(error))
        }
    }
    
    private func mapError(_ error: NSError) -> AuthError {
        switch error.code {
        case LAError.biometryNotAvailable.rawValue:
            return .biometryNotAvailable
        case LAError.biometryNotEnrolled.rawValue:
            return .biometryNotEnrolled
        case LAError.userCancel.rawValue:
            return .userCancel
        case LAError.authenticationFailed.rawValue:
            return .authenticationFailed
        default:
            return .unknown(error)
        }
    }
}

// Usage
class LoginViewController: UIViewController {
    let biometricAuth = BiometricAuthManager()
    
    @IBAction func loginWithBiometrics() {
        Task {
            let result = await biometricAuth.authenticate(
                reason: "Authenticate to access your account"
            )
            
            switch result {
            case .success(true):
                print("Authentication successful")
                // Navigate to main screen
            case .success(false):
                print("Authentication failed")
            case .failure(let error):
                handleAuthError(error)
            }
        }
    }
    
    func handleAuthError(_ error: BiometricAuthManager.AuthError) {
        let message: String
        
        switch error {
        case .biometryNotAvailable:
            message = "Biometric authentication is not available"
        case .biometryNotEnrolled:
            message = "No biometric data is enrolled"
        case .userCancel:
            message = "Authentication was cancelled"
        case .authenticationFailed:
            message = "Authentication failed"
        case .unknown(let error):
            message = "An error occurred: \(error.localizedDescription)"
        }
        
        // Show alert with message
        print(message)
    }
}
```

---

## Tips for Live Coding Success

### Before You Start Coding:
1. **Ask clarifying questions**
   - Input constraints?
   - Edge cases to consider?
   - Performance requirements?
   - Can I use standard library functions?

2. **State your approach**
   - "I'm going to use a hash map for O(1) lookups"
   - "I'll implement this iteratively first, then optimize"

### While Coding:
1. **Think out loud**
   - Explain your logic as you write
   - Mention trade-offs you're considering

2. **Start simple**
   - Get a working solution first
   - Then optimize if time permits

3. **Handle edge cases**
   - Empty inputs
   - Nil values
   - Single elements
   - Large inputs

### After Coding:
1. **Test your solution**
   - Walk through with sample input
   - Test edge cases

2. **Analyze complexity**
   - Time: O(?)
   - Space: O(?)

3. **Suggest improvements**
   - "We could optimize this by..."
   - "In production, I would also add..."

### Common Mistakes to Avoid:
1. **Not asking questions** - Always clarify requirements
2. **Jumping straight to code** - Plan first
3. **Ignoring edge cases** - Always consider them
4. **Not testing** - Walk through your solution
5. **Getting stuck on syntax** - Focus on logic, syntax can be fixed

Remember: The interviewer wants to see your problem-solving process, not just the final solution!