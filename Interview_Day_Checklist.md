# Interview Day Checklist & Last-Minute Review

## 📅 Night Before the Interview

### Technical Setup
- [ ] Charge all devices (laptop, phone, tablet)
- [ ] Test internet connection if remote
- [ ] Have Xcode ready with a playground open
- [ ] Clear desktop/downloads folder (in case screen sharing)
- [ ] Close unnecessary browser tabs
- [ ] Have your GitHub/portfolio ready to show
- [ ] Prepare backup internet connection (mobile hotspot)

### Review Priorities (1-2 hours max)
1. **Swift Concurrency** - async/await, actors, Task
2. **SwiftUI property wrappers** - @State, @StateObject, @ObservedObject
3. **Common algorithms** - Two Sum, array manipulation
4. **Your recent projects** - Be ready to discuss Breaking Bad app
5. **iOS lifecycle** - App and View Controller lifecycles

### Prepare Your Stories
Have 2-3 examples ready for:
- A challenging bug you solved
- A time you improved performance
- A feature you're proud of implementing
- A time you disagreed with a technical decision

---

## 🌅 Morning of Interview

### 2 Hours Before
- [ ] Light breakfast (avoid heavy meals)
- [ ] Coffee/tea if you normally have it
- [ ] Quick 10-minute walk or exercise
- [ ] Review your notes one last time

### 1 Hour Before
- [ ] Set up quiet space (if remote)
- [ ] Glass of water ready
- [ ] Notebook and pen for notes
- [ ] Open relevant tabs:
  - Apple Developer Documentation
  - Your GitHub
  - Breaking Bad project
  - Swift.org

### 30 Minutes Before
- [ ] Bio break
- [ ] Test camera/microphone (if remote)
- [ ] Join waiting room (if remote)
- [ ] Take deep breaths, calm nerves
- [ ] Review STAR method for behavioral questions

---

## 🎯 Quick Reference - Must Know Concepts

### Swift Concurrency (Know Cold)
```swift
// Basic async/await
func fetchData() async throws -> Data {
    let (data, _) = try await URLSession.shared.data(from: url)
    return data
}

// Actor
actor Counter {
    private var value = 0
    func increment() { value += 1 }
}

// MainActor
@MainActor
func updateUI() {
    label.text = "Updated"
}

// Task
Task {
    let result = await fetchData()
}

// TaskGroup
await withTaskGroup(of: String.self) { group in
    for url in urls {
        group.addTask { await fetch(url) }
    }
}
```

### SwiftUI Essentials
```swift
@State private var count = 0           // View-owned value
@StateObject var vm = ViewModel()      // View-owned object
@ObservedObject var vm: ViewModel      // External object
@EnvironmentObject var settings        // Shared object
@Binding var isPresented: Bool         // Two-way binding
```

### Memory Management
```swift
// Weak reference
weak var delegate: SomeDelegate?

// Capture list in closure
{ [weak self] in
    self?.doSomething()
}

// Unowned (when you're sure it won't be nil)
{ [unowned self] in
    self.doSomething()
}
```

---

## 💭 Problem-Solving Framework

### When Given a Coding Problem:

1. **Clarify** (2-3 minutes)
   - "Can I assume the input is always valid?"
   - "What should I return if array is empty?"
   - "Are there memory/time constraints?"

2. **Examples** (1-2 minutes)
   - Work through 2-3 examples
   - Include edge cases

3. **Approach** (2-3 minutes)
   - Explain algorithm choice
   - Mention time/space complexity
   - Start with brute force, then optimize

4. **Code** (10-15 minutes)
   - Write clean, readable code
   - Use meaningful variable names
   - Add comments for complex parts

5. **Test** (2-3 minutes)
   - Walk through with example
   - Check edge cases
   - Fix any bugs

6. **Optimize** (if time)
   - Suggest improvements
   - Discuss trade-offs

---

## 🗣️ Communication Tips

### Good Phrases to Use:
- "Let me think about this for a moment..."
- "My initial approach would be..."
- "The trade-off here is..."
- "In production, I would also consider..."
- "Let me walk through an example..."
- "Could you clarify what happens when..."

### When Stuck:
- "I'm considering two approaches..."
- "Let me start with a simpler version..."
- "I'm thinking about the edge cases..."
- "Could I use [specific API/method]?"

### Showing Expertise:
- "In my experience..."
- "I've seen this pattern used for..."
- "The iOS community generally prefers..."
- "Apple's guidelines suggest..."
- "In terms of performance..."

---

## ⚡ Last-Minute Algorithm Review

### Array Manipulation
```swift
// Two pointers
func twoSum(sorted: [Int], target: Int) -> [Int]? {
    var left = 0, right = sorted.count - 1
    while left < right {
        let sum = sorted[left] + sorted[right]
        if sum == target { return [left, right] }
        if sum < target { left += 1 }
        else { right -= 1 }
    }
    return nil
}

// Sliding window
func maxSubarraySum(arr: [Int], k: Int) -> Int {
    var maxSum = 0, windowSum = 0
    for i in 0..<arr.count {
        windowSum += arr[i]
        if i >= k - 1 {
            maxSum = max(maxSum, windowSum)
            windowSum -= arr[i - k + 1]
        }
    }
    return maxSum
}
```

### Common Patterns
```swift
// Hash map for lookups
var dict: [Int: Int] = [:]

// Set for uniqueness
let unique = Set(array)

// Sort and process
let sorted = array.sorted()

// Filter and map
let result = array
    .filter { $0 > 0 }
    .map { $0 * 2 }
```

---

## 🚨 Red Flags to Avoid

### Technical:
- ❌ Force unwrapping without checking
- ❌ Not handling errors
- ❌ Blocking main thread
- ❌ Retain cycles in closures
- ❌ Ignoring edge cases

### Communication:
- ❌ Saying "I don't know" without trying
- ❌ Arguing about feedback
- ❌ Over-engineering simple problems
- ❌ Not asking clarifying questions
- ❌ Speaking negatively about past employers

### Behavioral:
- ❌ Arriving late (join 5 min early if remote)
- ❌ Not having questions ready
- ❌ Not knowing about PwC
- ❌ Being unprepared to discuss your resume
- ❌ Not following up after interview

---

## ✅ Success Indicators

You're doing well if:
- ✅ Interviewer is engaged and asking follow-ups
- ✅ You're having a technical discussion, not monologue
- ✅ You're able to adapt when given hints
- ✅ Time is flying by
- ✅ They're selling the company to you

---

## 🎤 Your Questions for Them

### About the Role:
1. "What does a typical day look like for this position?"
2. "What are the immediate challenges for this role?"
3. "How do you measure success in this position?"

### About the Team:
1. "Can you tell me about the team I'd be working with?"
2. "What's the iOS team's approach to code review?"
3. "How do you balance feature development with technical debt?"

### Technical:
1. "What's your CI/CD pipeline like?"
2. "How do you handle iOS version support?"
3. "Are you using SwiftUI in production?"
4. "What's your testing philosophy?"

### Growth:
1. "What opportunities are there for professional development?"
2. "How do you support continuous learning?"
3. "What's the career progression for this role?"

### Culture:
1. "What do you enjoy most about working at PwC?"
2. "How does the team handle disagreements about technical decisions?"
3. "What's the work-life balance like?"

---

## 📝 Post-Interview

### Immediately After:
- [ ] Write down questions you were asked
- [ ] Note what went well
- [ ] Note areas to improve
- [ ] Send thank you email within 24 hours

### Thank You Email Template:
```
Subject: Thank You - iOS Engineer Interview

Dear [Interviewer Name],

Thank you for taking the time to discuss the Senior iOS Engineer position with me today. I enjoyed our conversation about [specific topic discussed] and learning more about how the team approaches [specific technical challenge].

I'm particularly excited about [specific aspect of role/company] and believe my experience with [relevant skill] would allow me to contribute immediately to [specific project/goal mentioned].

Thank you again for your time and consideration. I look forward to the next steps in the process.

Best regards,
[Your Name]
```

---

## 💪 Confidence Boosters

Remember:
1. **You know this stuff** - You've been preparing
2. **They want you to succeed** - Interviewers are on your side
3. **It's a conversation** - Not an interrogation
4. **Everyone struggles sometimes** - It's how you recover that matters
5. **You're interviewing them too** - It's a two-way street

---

## 🎯 Final Reminders

### The Three C's:
1. **Confident** - You belong there
2. **Curious** - Ask questions, show interest
3. **Collaborative** - Work with the interviewer

### Your Mantra:
"I am a skilled iOS engineer. I solve problems methodically. I communicate clearly. I learn continuously. I will do well."

---

## Good Luck! You've Got This! 🚀

Remember: The fact that you're preparing this thoroughly already shows you're a strong candidate. Trust your preparation, be yourself, and show your passion for iOS development.

**Final Tip:** Smile, breathe, and remember - they already liked your resume enough to interview you. Now just show them the person behind it!