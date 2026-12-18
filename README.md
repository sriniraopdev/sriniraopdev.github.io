# Senior iOS Developer Interview Preparation Guide

**Core Focus Areas:** Swift & Objective-C, Architecture (MVVM / Coordinator / DI), Offline-First Design, Concurrency, Memory & Performance Optimization, and End-to-End Engineering Ownership.

---

## 1. Core iOS Development: Swift & Objective-C

### Value Types vs. Reference Types (`struct` vs. `class`)
* **Value Types (`struct`, `enum`, tuples):**
  * Copied on assignment; Swift uses **Copy-on-Write (CoW)** for standard collections (`Array`, `Dictionary`, `Set`) so memory is only copied when a mutation occurs.
  * Typically allocated on the stack (unless captured by a closure or stored inside a class), offering better cache locality and zero ARC overhead.
  * Do not support inheritance, but support protocol conformance and extensions.
* **Reference Types (`class`, `actor`):**
  * Shared by reference and allocated on the heap; managed by **ARC**.
  * Support inheritance, `deinit`, and identity checking (`===`).
* **Interview Tip:** Default to `struct` for models, DTOs, and lightweight state. Use `class` when you need shared mutable state, inheritance (e.g., `UIViewController`), identity semantics, or Objective-C interoperability.

### Optionals, Closures, Protocols & Generics
* **Optionals:**
  * `if let` creates a scoped unwrapped constant; `guard let` exits early and keeps the unwrapped value available for the rest of the function scope.
  * Use `??` (nil-coalescing) for safe defaults and `?.` (optional chaining) to avoid nested checks.
* **Closures:**
  * **Non-escaping** (default): Executed before the function returns; no retain cycle occurs after return.
  * **Escaping** (`@escaping`): Stored or executed asynchronously after the function returns (e.g., network completion handlers); use `[weak self]` when capturing `self` strongly could extend object lifetime or form a retain cycle.
* **Protocols, Extensions & Generics:**
  * Use **Protocol-Oriented Programming (POP)** to compose capabilities without rigid class hierarchies.
  * Combine protocols with `associatedtype` and generic constraints (`where T: Codable`) to build reusable networking and persistence layers.
* **Property Observers & Error Handling:**
  * `willSet` (provides `newValue`) runs just before a stored property changes; `didSet` (provides `oldValue`) runs immediately after.
  * Propagate recoverable errors with `throws` / `do-try-catch`, `rethrows`, or `Result<Success, Failure>` in asynchronous pipelines.

### Objective-C & Interoperability
* **Categories vs. Extensions:** Objective-C categories add methods to existing classes at runtime (even without source access) but cannot add stored properties directly (requires `objc_setAssociatedObject`). Swift extensions serve a similar role and can also add protocol conformance and computed properties.
* **Blocks vs. Closures:** Objective-C blocks capture variables by value by default (requiring `__block` to mutate) and capture `self` strongly unless declared `__weak typeof(self) weakSelf = self;`.
* **Bridging:** Expose Objective-C to Swift via a **Bridging Header** (`Project-Bridging-Header.h`). Expose Swift classes/methods to Objective-C using `@objc` (inheriting from `NSObject`) or `@objcMembers`.
* **Memory Management:** Both use ARC, though legacy Objective-C codebases may occasionally reference Manual Retain-Release (`retain`, `release`, `autorelease`).

---

## 2. iOS Architecture & Design Patterns

### Core Frameworks Overview
| Technology | Key Responsibilities & Usage |
| :--- | :--- |
| **UIKit** | Imperative UI (`UIView`, `UIViewController`, `UITableView`, `UICollectionView`) |
| **SwiftUI** | Declarative UI (`@State`, `@Binding`, `@Observable` / `ObservableObject`) |
| **CoreData** | Local persistence, managed object graphs, `NSManagedObjectContext` |
| **URLSession** | REST API networking, background transfers, session configuration |
| **Combine** | Reactive programming, publishers, subscribers, and data streams |
| **GCD / Concurrency** | Managing concurrent background tasks and thread safety |
| **Auto Layout** | Constraint-based responsive UI layouts |

### Design Patterns
* **MVC vs. MVVM:**
  * **MVC:** `UIViewController` manages both view lifecycle and business logic, which often leads to "Massive View Controller" issues and poor unit testability.
  * **MVVM:** Moves presentation logic, data formatting, and state transitions into a UI-independent `ViewModel`. The `View`/`ViewController` binds to the `ViewModel` via Combine, closures, or SwiftUI state wrappers.
* **Coordinator Pattern:** Extracts navigation flow (`push`, `present`, deep linking) out of view controllers so screens remain decoupled and reusable.
* **Dependency Injection (DI):** Pass dependencies (network client, repository, database) via initializers rather than referencing global Singletons inside types. This enables clean protocol-based mocking in unit tests.
* **Other Key Patterns:** Delegate (1-to-1 communication), Observer (`NotificationCenter` / Combine, 1-to-many), and Singleton (shared state—use sparingly).

### Minimal MVVM + Protocol-Based DI Example
```swift
protocol UserServiceProtocol {
    func fetchUser(id: String) async throws -> User
}

struct User: Codable, Equatable {
    let id: String
    let name: String
}

@MainActor
final class ProfileViewModel {
    private let service: UserServiceProtocol
    private(set) var userName: String = ""
    private(set) var errorMessage: String?

    init(service: UserServiceProtocol) {
        self.service = service
    }

    func loadProfile(id: String) async {
        do {
            let user = try await service.fetchUser(id: id)
            self.userName = user.name
        } catch {
            self.errorMessage = "Could not load profile."
        }
    }
}
```

---

## 3. REST API Integration & Resilience

* **HTTP Methods & Status Codes:** `GET` (read), `POST` (create), `PUT` (full replace), `PATCH` (partial update), `DELETE` (remove). Handle `200`/`201` (success), `400` (bad request), `401` (unauthorized/expired token), `403` (forbidden), `404` (not found), and `5xx` (server error).
* **Authentication & Security:** Store OAuth/JWT tokens securely in the **Keychain** (never `UserDefaults`). Enforce HTTPS/TLS and consider certificate pinning for high-security endpoints.
* **Resilience Checklist:**
  * Request timeouts and exponential backoff retries for transient failures (`503`, timeouts).
  * Automatic token refresh on `401` (queuing concurrent requests so only one refresh fires).
  * Cursor-based or page-based pagination for large lists.
  * Network reachability monitoring via `NWPathMonitor`.
  * Graceful fallback to cached/local data when offline or when the server errors.

### Generic `URLSession` + `async/await` Network Client Example
```swift
enum NetworkError: Error {
    case invalidURL
    case invalidResponse(statusCode: Int)
    case decodingError(Error)
}

final class APIClient {
    private let session: URLSession

    init(session: URLSession = .shared) {
        self.session = session
    }

    func request<T: Decodable>(_ urlString: String, as type: T.Type) async throws -> T {
        guard let url = URL(string: urlString) else { throw NetworkError.invalidURL }
        let (data, response) = try await session.data(from: url)

        guard let http = response as? HTTPURLResponse, (200...299).contains(http.statusCode) else {
            let code = (response as? HTTPURLResponse)?.statusCode ?? -1
            throw NetworkError.invalidResponse(statusCode: code)
        }

        do {
            return try JSONDecoder().decode(T.self, from: data)
        } catch {
            throw NetworkError.decodingError(error)
        }
    }
}
```

### Interview Answer: How do you handle API failures?
1. Catch transport/network errors and validate HTTP status codes.
2. Implement retry logic with exponential backoff for temporary failures (timeouts, `503`).
3. Refresh expired tokens automatically on `401` before failing the request.
4. Surface clear, actionable messages to the user and fall back to cached data when available.
5. Log structured diagnostics for debugging and monitoring.

---

## 4. Offline-First Architecture (High Priority)

Because Procore serves construction teams on job sites with unreliable connectivity, expect deep architectural follow-up questions in this area.

### Local-First Write & Sync Flow
1. **iOS Application:** User creates or updates a record (e.g., inspection item or punch list).
2. **Local Database (CoreData / SQLite):** Persist immediately inside an atomic transaction with a `syncStatus` (`pending`, `syncing`, `synced`, `failed`), client-generated `UUID`, and `updatedAt` timestamp so the UI updates optimistically.
3. **Sync Manager:** Persists a **pending operations queue** to disk (survives app kills/crashes) and monitors connectivity using `NWPathMonitor`.
4. **REST API / Backend:** Drains queued mutations in order when online and pulls server deltas using a cursor/timestamp (`lastSyncedAt`).

### Deep-Dive Follow-Up Talking Points
* **How do you prevent duplicate API requests?** Attach a client-generated **idempotency key (`UUID`)** to each mutation request header/payload so the backend can safely deduplicate retries.
* **What happens when two users edit the same record?** Choose a conflict resolution strategy aligned with business risk:
  * *Last-Write-Wins:* Compares timestamps; simple, but risks silent overwrites.
  * *Server-Wins:* Safe default when backend state is authoritative.
  * *Field-Level Merge:* Merges non-conflicting fields (e.g., User A edits title, User B edits assignee).
  * *Manual Conflict Resolution:* Flags the record for user review on critical data.
* **How do you prevent data loss?** Write to local storage first, persist the sync queue on disk, and only remove a queued item after receiving a confirmed `2xx` response.
* **How do you handle background sync?** Schedule `BGProcessingTask` / `BGAppRefreshTask` via `BGTaskScheduler` and use background `URLSession` configurations for large uploads/downloads.

---

## 5. Multithreading & Concurrency

* **Main Thread vs. Background Thread:** UIKit UI operations must happen on the main thread because UIKit is not generally thread-safe; updating UI from background threads can cause crashes or visual corruption.
* **GCD vs. OperationQueue:**
  * **GCD:** Lightweight, queue-based dispatch (`serial` vs `concurrent`, QoS classes: `.userInteractive`, `.userInitiated`, `.utility`, `.background`).
  * **OperationQueue:** Built on GCD; adds task dependencies, cancellation state, max concurrent operation limits, and KVO observability.
* **Swift Concurrency (`async/await`, `TaskGroup`, `Actor`):**
  * Replaces nested callbacks with linear, readable async code.
  * **Actors** serialize access to their mutable state, helping prevent data races at compile time.
  * Be aware of **actor reentrancy** (state may change across an `await` suspension point inside an actor).
* **Concurrency Hazards:**
  * **Race condition:** Multiple threads reading/writing shared mutable state without synchronization.
  * **Deadlock:** Two threads/queues waiting on each other (e.g., calling `DispatchQueue.main.sync` from the main thread).
  * **Priority inversion:** A high-priority task waiting on a resource held by a lower-priority task.

### GCD Example
```swift
DispatchQueue.global(qos: .background).async {
    // Perform heavy background operation
    DispatchQueue.main.async {
        // Safely update UI on the main thread
    }
}
```

### Thread-Safe Actor Example
```swift
actor SyncQueue {
    private var pendingIDs: [UUID] = []

    func enqueue(_ id: UUID) {
        pendingIDs.append(id)
    }

    func dequeue() -> UUID? {
        guard !pendingIDs.isEmpty else { return nil }
        return pendingIDs.removeFirst()
    }
}
```

---

## 6. Memory Management & Performance Optimization

* **ARC (Automatic Reference Counting):** Automatically manages memory by tracking strong references to class instances and deallocating them when the strong reference count drops to zero.
* **Strong vs. Weak vs. Unowned:**
  * `strong`: Default; increments retain count.
  * `weak`: Does not increment retain count; automatically becomes `nil` on deallocation (always optional).
  * `unowned`: Does not increment retain count; assumed to remain alive while accessed (crashes if accessed after deallocation).
* **Retain Cycles:** Occur when two objects hold strong references to each other, preventing deallocation. Always mark delegates `weak` and use `[weak self]` inside escaping closures when appropriate:
```swift
class ViewController: UIViewController {
    var completion: (() -> Void)?

    func setup() {
        completion = { [weak self] in
            self?.view.backgroundColor = .red
        }
    }
}
```
* **Profiling & Optimization:**
  * **Instruments — Time Profiler:** Identify main-thread CPU spikes and slow rendering paths.
  * **Instruments — Allocations & Leaks:** Detect memory growth and retain cycles.
  * **Xcode Memory Graph Debugger:** Visualize reference cycles between live instances.
  * **UI & Data Optimizations:** Reuse `UITableView`/`UICollectionView` cells, downsample large images before decoding, cache images in memory/disk (`NSCache`), paginate APIs, and set `fetchBatchSize` on CoreData fetch requests.

---

## 7. Engineering Ownership & Production Debugging

For a 5–7 year senior/staff level role, interviewers look for independent ownership from ambiguous requirements through post-release monitoring.

* **Feature Ownership Flow:** Clarify ambiguous requirements early -> write a lightweight technical design doc with trade-offs -> break into testable milestones -> align with backend/QA/product -> ship behind a feature flag -> monitor crash-free rate and performance telemetry post-release.
* **Production Incident Playbook:**
  1. Assess severity and user impact immediately.
  2. Inspect crash logs and breadcrumbs (Crashlytics / Sentry / MetricKit).
  3. Reproduce locally and isolate the root cause.
  4. Implement a minimal, targeted fix with regression unit tests.
  5. Roll out safely (staged rollout / feature flag) and monitor stability.
  6. Document the root cause and preventive actions in a blameless post-mortem.

---

## 8. Top 20 Expected Interview Questions

## Top 20 Expected Interview Questions

1. **Explain MVC and MVVM architecture.**  
   In MVC, the Controller coordinates interactions between the Model and View, which often leads to bloated view controllers. In MVVM, a ViewModel handles presentation logic and separates business logic from the UI, improving testability and maintainability.

2. **What is ARC in Swift?**  
   Automatic Reference Counting (ARC) manages memory automatically by tracking strong references to class instances. When an instance has zero strong references left, ARC deallocates it.

3. **Difference between `weak`, `strong`, and `unowned`?**  
   `strong` is the default and increases an object's reference count. `weak` does not increase the count and becomes `nil` when the object is deallocated (optional), while `unowned` also does not increase the count but assumes the object stays alive while accessed.

4. **What is a retain cycle?**  
   A retain cycle happens when two objects hold strong references to each other (or a closure strongly captures `self`), preventing ARC from deallocating either object and causing a memory leak. Breaking it typically involves using `[weak self]` or `weak` delegates.

5. **Difference between `struct` and `class`?**  
   Structs are value types (copied on assignment) and do not support inheritance. Classes are reference types (shared by reference), support inheritance, and have their memory managed by ARC.

6. **Explain GCD and `OperationQueue`.**  
   Grand Central Dispatch (GCD) is a lightweight API for dispatching concurrent tasks onto serial or concurrent queues. `OperationQueue` is a higher-level abstraction built on GCD that adds task dependencies, cancellation, and priorities.

7. **What is `async/await`?**  
   `async/await` is Swift's structured concurrency syntax that lets you write asynchronous code linearly instead of nesting completion handlers, improving readability and error handling.

8. **How does CoreData work?**  
   CoreData is Apple's local persistence framework built around managed objects and contexts (`NSManagedObjectContext`). Changes are made in a context, persisted to an underlying store (such as SQLite), and kept synchronized across threads carefully.

9. **How do you implement offline-first architecture?**  
   Use a local-first approach: save user creates/updates immediately to CoreData or SQLite, maintain a pending sync queue, monitor connectivity, and sync with the backend using retries, timestamps, and conflict resolution when online.

10. **How do you handle API failures?**  
    Catch network errors, inspect HTTP status codes, retry transient failures, show meaningful error messages to the user, fall back to cached data when appropriate, and log errors for debugging and monitoring.

11. **How do you resolve data synchronization conflicts?**  
    Common approaches include comparing timestamps (e.g., last-write-wins), letting the server state take precedence, merging non-conflicting fields, or prompting the user to choose on critical records.

12. **How do you optimize app performance?**  
    Keep heavy work off the main thread, use lazy loading, image caching, reusable cells, pagination, and efficient database queries, and profile bottlenecks regularly with Xcode Instruments.

13. **How do you identify memory leaks?**  
    Use Xcode Instruments—specifically **Allocations** and **Leaks**—alongside the Memory Graph Debugger to spot objects that are never deallocated and trace the strong references keeping them alive.

14. **What is dependency injection?**  
    Passing an object's dependencies (such as a network service or repository) into it from the outside rather than creating them internally. This decouples components and makes unit testing much easier with mocks.

15. **How do you debug production crashes?**  
    Assess user impact, inspect crash reports and logs, reproduce the issue, isolate the root cause, implement and test a fix, roll it out safely, monitor post-release metrics, and document preventive measures.

16. **Difference between UIKit and SwiftUI?**  
    UIKit is imperative and centers on `UIView`, `UIViewController`, `UITableView`, and `UICollectionView`. SwiftUI is declarative and drives UI updates from state (`State`, `Binding`, `Observable`).

17. **How do you manage background tasks?**  
    Offload non-UI work from the main thread using GCD, `OperationQueue`, or Swift concurrency, and update UIKit UI back on the main thread since UIKit is generally not thread-safe.

18. **How do you ensure thread safety?**  
    Avoid race conditions and deadlocks by using serial queues, Swift Actors, and isolating UI updates to the main thread when sharing mutable state across concurrent tasks.

19. **How do you handle large datasets in `UITableView`?**  
    Combine reusable cells, pagination, lazy loading, image caching, and efficient local database queries so memory stays low and scrolling remains smooth.

20. **Explain your end-to-end feature development process.**  
    Clarify unclear requirements, make architectural decisions, spot technical limitations early, implement with unit tests and code reviews, collaborate with QA/backend/product, and monitor crashes and performance after release.

---

## 9. Practical Coding Questions Checklist

* Reverse a string / check for a palindrome (two-pointer approach, $O(n)$ time).
* Find duplicate elements / remove duplicates from an array (using `Set`, $O(n)$ time).
* Find the second-largest number in an array (single pass, $O(n)$ time).
* Find character frequency in a string (`Dictionary` with `counts[char, default: 0] += 1`).
* Sort an array without using built-in `sort()` (Merge Sort / Quick Sort).
* Implement a thread-safe Singleton (`static let shared`, `private init()`).
* Implement a generic API call using `URLSession` and `async/await`.
* Build a simple MVVM screen (Model + ViewModel + View).

---

## 10. 2-Minute Project Explanation Template

* **Product & Context:** What the app does, target users, and scale.
* **Your Ownership:** End-to-end responsibilities, architectural decisions, mentoring, and cross-functional work.
* **Architecture & Persistence:** Why you chose MVVM/Coordinator/DI and how REST APIs integrated with CoreData/SQLite.
* **Hardest Technical Challenge:** A concrete offline-sync, concurrency, or memory leak problem you resolved.
* **Measurable Impact:** How you improved crash-free sessions, launch time, or scroll performance, and how you handled production bugs.

---

## 11. Last-Minute Revision Schedule (~3 hrs 20 min)

* [ ] **30 min:** Swift fundamentals & ARC
* [ ] **30 min:** MVC, MVVM, UIKit & SwiftUI
* [ ] **40 min:** CoreData & offline-first synchronization
* [ ] **30 min:** GCD, `async/await` & threading
* [ ] **20 min:** REST APIs & error handling
* [ ] **20 min:** Memory management & performance (Instruments)
* [ ] **30 min:** Project explanation & behavioral scenarios
