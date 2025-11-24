# Breaking Bad Project - Interview Discussion Points

## Overview of Your Project

This document helps you prepare to discuss your Breaking Bad iOS app during the interview. Interviewers often ask about recent projects to understand your coding style, decision-making, and problem-solving approach.

---

## Key Technical Decisions to Highlight

### 1. Architecture Pattern (MVVM)
**What they might ask:** "I see you used MVVM in your Breaking Bad app. Why did you choose this pattern?"

**Strong Answer:**
"I chose MVVM for several reasons:
- **Separation of Concerns**: The ViewModel handles all business logic and data transformation, keeping the Views pure and focused on UI
- **Testability**: ViewModels can be unit tested without UI dependencies
- **SwiftUI Compatibility**: MVVM works naturally with SwiftUI's declarative syntax and @ObservedObject/@StateObject
- **Data Binding**: Combine publishers provide reactive updates between ViewModel and View"

**Follow-up:** "How would you improve this architecture?"
- "I would consider adding a Coordinator pattern for navigation logic"
- "For a larger app, I might introduce a Repository layer between ViewModel and Network services"
- "Could benefit from dependency injection container for better testability"

### 2. Combine Framework Usage
**What they might ask:** "You're using Combine in CharactersListViewModel. How would you refactor this with async/await?"

```swift
// Current Combine approach
func loadCharacters() {
    charactersService.getCharacters()
        .map { response in
            response.map(CharacterRowViewModel.init)
        }
        .map(Array.removeDuplicates)
        .receive(on: DispatchQueue.main)
        .sink(
            receiveCompletion: { /* ... */ },
            receiveValue: { /* ... */ }
        )
        .store(in: &disposables)
}

// Refactored with async/await
@MainActor
func loadCharacters() async {
    state = .loading
    do {
        let response = try await charactersService.getCharacters()
        let viewModels = response.map(CharacterRowViewModel.init)
        dataSource = Array.removeDuplicates(viewModels)
        state = .finished
    } catch {
        state = .finished
        dataSource = []
        // Handle error appropriately
    }
}
```

### 3. Network Layer Design
**What they might ask:** "Walk me through your networking implementation."

**Key Points to Discuss:**
- Protocol-oriented design with `Serviceable`, `Requestable`, and `NativeRequestable`
- Separation between request building and execution
- Generic error handling with custom `NetworkError` enum
- Support for different HTTP methods and customizable headers
- Timeout configuration support

**Potential Improvement:**
"I would add:
- Retry logic with exponential backoff
- Request/response interceptors for logging
- Better caching strategy
- Certificate pinning for security
- Async/await support alongside Combine"

### 4. Search Implementation
**What they might ask:** "I notice you're using NSObject.cancelPreviousPerformRequests for search. Why?"

**Your Answer:**
"This is a debouncing mechanism to avoid excessive search operations while typing. However, I recognize this is an older Objective-C approach. In modern Swift, I would refactor this using:"

```swift
// Option 1: Combine debounce
@Published var searchKey = ""

init() {
    $searchKey
        .debounce(for: .milliseconds(300), scheduler: RunLoop.main)
        .removeDuplicates()
        .sink { [weak self] searchText in
            self?.performSearch(searchText)
        }
        .store(in: &cancellables)
}

// Option 2: Async/await with Task
private var searchTask: Task<Void, Never>?

var searchKey = "" {
    didSet {
        searchTask?.cancel()
        searchTask = Task {
            try? await Task.sleep(nanoseconds: 300_000_000)
            if !Task.isCancelled {
                await performSearch(searchKey)
            }
        }
    }
}
```

### 5. Memory Management
**What they might ask:** "How are you preventing retain cycles?"

**Your Answer:**
"I'm using `[weak self]` in all closure captures to prevent retain cycles, particularly in:
- Combine sink operators
- Completion handlers
- Any asynchronous callbacks

This ensures the ViewModel can be deallocated properly when the View is dismissed."

### 6. Array Extension for Removing Duplicates
**What they might ask:** "Tell me about your Array+Filtering extension."

**Discussion Points:**
- Custom generic extension for removing duplicates
- Could be improved with `Hashable` constraint for O(n) performance using Set
- Consider using Swift's native `uniqued()` methods if available

### 7. Testing Approach
**What they might ask:** "How do you test this ViewModel?"

**Your Answer with Mock Example:**
```swift
class CharactersListViewModelTests: XCTestCase {
    var sut: CharactersListViewModel!
    var mockService: MockCharactersService!
    
    override func setUp() {
        super.setUp()
        mockService = MockCharactersService()
        sut = CharactersListViewModel(charactersService: mockService)
    }
    
    func testLoadCharactersSuccess() async {
        // Given
        let expectedCharacters = [Character(id: 1, name: "Walter White")]
        mockService.charactersToReturn = expectedCharacters
        
        // When
        await sut.loadCharacters()
        
        // Then
        XCTAssertEqual(sut.dataSource.count, 1)
        XCTAssertEqual(sut.dataSource.first?.name, "Walter White")
        XCTAssertEqual(sut.state, .finished)
    }
    
    func testSearchFiltersCorrectly() {
        // Given
        sut.dataSource = [
            CharacterRowViewModel(character: Character(id: 1, name: "Walter White")),
            CharacterRowViewModel(character: Character(id: 2, name: "Jesse Pinkman"))
        ]
        
        // When
        sut.searchKey = "Walter"
        sut.performSearch()
        
        // Then
        XCTAssertEqual(sut.searchResultDataSource.count, 1)
        XCTAssertEqual(sut.searchResultDataSource.first?.name, "Walter White")
    }
}
```

---

## Questions You Might Be Asked

### Q1: "What challenges did you face in this project?"
**Prepared Answer:**
"The main challenges were:
1. **State Management**: Coordinating loading states between search and regular data
2. **Performance**: Ensuring smooth scrolling with large character lists
3. **Error Handling**: Providing meaningful feedback for network failures
4. **Search UX**: Implementing responsive search without overwhelming the API"

### Q2: "How would you scale this app?"
**Prepared Answer:**
"For scaling, I would:
1. **Implement pagination** for character lists
2. **Add caching layer** using Core Data or SQLite
3. **Implement offline mode** with sync strategy
4. **Add image caching** for character photos
5. **Modularize features** into separate frameworks
6. **Add CI/CD pipeline** with automated testing"

### Q3: "What's the performance bottleneck?"
**Prepared Answer:**
"Potential bottlenecks:
1. **Search on main thread**: Filtering happens on main thread, could move to background
2. **No pagination**: Loading all characters at once
3. **No caching**: Every app launch fetches fresh data
4. **Image loading**: If images were added, would need async loading and caching"

### Q4: "How would you add unit tests?"
**Key Testing Areas:**
- ViewModel logic testing with mocked services
- Network layer testing with URLProtocol
- Search filtering logic
- State transitions
- Error handling paths

### Q5: "Security considerations?"
**Your Answer:**
"Current security gaps and solutions:
1. **No certificate pinning**: Add SSL pinning for API calls
2. **No request signing**: Could add HMAC for request integrity
3. **Data storage**: If caching, encrypt sensitive data
4. **API keys**: Move to secure configuration, not hardcoded"

---

## Code Improvements to Mention

### 1. Convert to Modern Concurrency
```swift
// Before (Combine)
func loadCharacters() {
    service.getCharacters()
        .sink { /* ... */ }
        .store(in: &disposables)
}

// After (async/await)
func loadCharacters() async throws {
    let characters = try await service.getCharacters()
    await MainActor.run {
        self.dataSource = characters.map(CharacterRowViewModel.init)
    }
}
```

### 2. Improve Error Handling
```swift
enum ViewState {
    case idle
    case loading
    case loaded([CharacterRowViewModel])
    case error(Error)
}

@Published private(set) var viewState = ViewState.idle
```

### 3. Add Dependency Injection
```swift
protocol CharactersListViewModelProtocol: ObservableObject {
    var dataSource: [CharacterRowViewModel] { get }
    func loadCharacters() async
    func search(_ text: String)
}

// Allows for easier testing and SwiftUI previews
```

### 4. Implement Proper Cancellation
```swift
class CharactersListViewModel {
    private var loadTask: Task<Void, Never>?
    
    func loadCharacters() {
        loadTask?.cancel()
        loadTask = Task {
            // Load implementation
        }
    }
    
    deinit {
        loadTask?.cancel()
    }
}
```

---

## SwiftUI Views Discussion Points

### CharactersListView
- Discuss use of `@ObservedObject` vs `@StateObject`
- Navigation approach
- List performance optimizations
- Search bar integration

### CharacterDetailsView
- Data passing between views
- Detail view design patterns
- Back navigation handling

### Custom Components (SearchBar, CharacterRowCardView)
- Reusability considerations
- View composition strategies
- Styling approaches

---

## Talking Points for Technical Discussion

### Strengths of Current Implementation:
1. ✅ Clean separation of concerns (MVVM)
2. ✅ Protocol-oriented networking
3. ✅ Reactive UI updates with Combine
4. ✅ Custom error types for better error handling
5. ✅ Modular file structure

### Areas for Improvement:
1. ⚠️ Modernize with async/await
2. ⚠️ Add comprehensive unit tests
3. ⚠️ Implement caching strategy
4. ⚠️ Add pagination for large datasets
5. ⚠️ Improve search with better debouncing
6. ⚠️ Add error recovery mechanisms

### Modern iOS Features to Add:
1. 📱 Widget extension showing favorite characters
2. 🔍 Spotlight search integration
3. 📊 Swift Charts for character statistics
4. 🎯 App Clips for character quick view
5. ⚡ Background refresh for updates

---

## Sample Refactoring Exercise

**Interviewer:** "How would you refactor the search to be more efficient?"

**Your Implementation:**
```swift
@MainActor
class CharactersListViewModel: ObservableObject {
    @Published var searchText = ""
    @Published var characters: [Character] = []
    @Published var filteredCharacters: [Character] = []
    
    private var searchTask: Task<Void, Never>?
    
    init() {
        setupSearchObserver()
    }
    
    private func setupSearchObserver() {
        $searchText
            .receive(on: RunLoop.main)
            .sink { [weak self] text in
                self?.performSearch(text)
            }
            .store(in: &cancellables)
    }
    
    private func performSearch(_ text: String) {
        searchTask?.cancel()
        
        guard !text.isEmpty else {
            filteredCharacters = characters
            return
        }
        
        searchTask = Task {
            // Debounce
            try? await Task.sleep(nanoseconds: 300_000_000)
            
            guard !Task.isCancelled else { return }
            
            // Move filtering to background queue
            let filtered = await Task.detached(priority: .userInitiated) {
                self.characters.filter { character in
                    character.name.localizedCaseInsensitiveContains(text)
                }
            }.value
            
            // Update UI on main thread
            if !Task.isCancelled {
                self.filteredCharacters = filtered
            }
        }
    }
}
```

---

## Final Interview Tips

### When Discussing This Project:
1. **Be honest about limitations** - Show you understand where improvements are needed
2. **Demonstrate growth mindset** - Explain how you'd modernize with new APIs
3. **Show architectural thinking** - Discuss scalability and maintainability
4. **Highlight testing approach** - Even if not implemented, show you know how
5. **Connect to job requirements** - Relate your decisions to PwC's needs

### Practice Explaining:
- Why MVVM over MVC or VIPER?
- Trade-offs between Combine and async/await
- How you ensure code quality
- Your approach to performance optimization
- How you handle technical debt

### Be Ready to Whiteboard:
- The app's architecture diagram
- Data flow from API to UI
- State management approach
- Navigation flow

Remember: Your ability to articulate technical decisions and show awareness of improvements is as important as the code itself!