[Home](index) | [Basics](basics) | [Design & Architecture](designarch)

# Topics 15–21

---

## Index

| # | Topic | Key Focus Areas |
| :--- | :--- | :--- |
| 15 | [MVC, MVVM, VIPER, and Clean Architecture](#15-mvc-mvvm-viper-and-clean-architecture) | Separation of concerns, Dependency Rule, testability trade-offs |
| 16 | [Coordinator, SOLID, and Dependency Injection](#16-coordinator-solid-and-dependency-injection) | Decoupled navigation, SOLID principles, Initializer vs. Container DI |
| 17 | [URLSession, Codable, and REST APIs](#17-urlsession-codable-and-rest-apis) | `async/await` networking, HTTP codes, decoding resilience |
| 18 | [Authentication, Keychain, and Token Refresh](#18-authentication-keychain-and-token-refresh) | OAuth/JWT, Keychain accessibility, single-flight token refresh |
| 19 | [Core Data, SwiftData, Caching, and Offline Mode](#19-core-data-swiftdata-caching-and-offline-mode) | Local-first sync, `NSCache`, conflict resolution strategies |
| 20 | [Unit Testing, UI Testing, and Mocking](#20-unit-testing-ui-testing-and-mocking) | `XCTest`, `XCUITest`, stubs/fakes/mocks, testing pyramid |
| 21 | [Instruments, Performance, and Debugging](#21-instruments-performance-and-debugging) | Time Profiler, Allocations/Leaks, Memory Graph, optimizations |

---

## 15. MVC, MVVM, VIPER, and Clean Architecture

### Descriptions & Core Roles

* **MVC (Model-View-Controller):** Apple’s default UIKit pattern where the Controller mediates between the Model and View. Because `UIViewController` tightly couples view lifecycle events with presentation and business logic, it frequently grows into a "Massive View Controller".

* **MVVM (Model-View-ViewModel):** Extracts presentation logic, state transformation, and business rules into a UI-independent `ViewModel`. The View binds to it via closures, Combine, or SwiftUI (`@Observable` / `ObservableObject`), keeping UIKit or SwiftUI views thin and declarative.

* **VIPER (View, Interactor, Presenter, Entity, Router):** Splits a module into five strict, single-responsibility layers connected by protocols. The View displays data and forwards events; the Presenter formats data for display; the Interactor executes business logic; Entities are plain models; and the Router handles navigation.

* **Clean Architecture (Uncle Bob):** Organizes code into concentric layers (Presentation -> Domain -> Data) with a strict **Dependency Rule**: source code dependencies must always point inward. The Domain layer (Use Cases, Entities, Repository protocols) contains zero UIKit, SwiftUI, Core Data, or networking imports.

### Example: MVVM vs. Clean Architecture Boundary

In MVVM + Clean Architecture, a `ViewModel` depends on a Domain `UseCase` rather than directly calling a network client:

```swift
// Domain Layer (No UI or Network imports)
protocol FetchUserUseCaseProtocol {
    func execute(id: String) async throws -> User
}

// Presentation Layer
@MainActor
final class ProfileViewModel {
    private let fetchUserUseCase: FetchUserUseCaseProtocol
    private(set) var displayName: String = ""

    init(fetchUserUseCase: FetchUserUseCaseProtocol) {
        self.fetchUserUseCase = fetchUserUseCase
    }

    func load(id: String) async {
        if let user = try? await fetchUserUseCase.execute(id: id) {
            self.displayName = user.name
        }
    }
}
```

### Design Trade-offs

| Architecture | Best Fit | Key Advantage | Main Trade-off | 
| ----- | ----- | ----- | ----- | 
| **MVC** | Small utility screens, prototypes | Zero boilerplate; fast initial development | Bloated controllers; poor unit testability | 
| **MVVM** | Most production iOS apps (UIKit & SwiftUI) | High testability; clean separation with moderate boilerplate | `ViewModel` can become massive if business logic isn't extracted | 
| **VIPER** | Large enterprise teams with strict module boundaries | Very high testability and strict separation of concerns | Heavy boilerplate (many files/protocols per screen); slower feature delivery | 
| **Clean Architecture** | Complex, long-lived, multi-platform apps | Completely isolates core business rules from frameworks | High initial setup cost; over-engineering for simple CRUD screens | 

---

## 16. Coordinator, SOLID, and Dependency Injection

### Descriptions

* **Coordinator Pattern:** Removes screen navigation logic (`push`, `present`, deep linking) from view controllers and centralizes it in dedicated Coordinator objects. View controllers simply emit *intent* (e.g., `onItemSelected`) rather than knowing *where* to navigate.

* **SOLID Principles:**

  * **S**ingle Responsibility: A type should have one reason to change.

  * **O**pen/Closed: Open for extension, closed for modification (achieved via protocols and generics).

  * **L**iskov Substitution: Subtypes/conforming types must be substitutable for their base types without breaking behavior.

  * **I**nterface Segregation: Prefer small, focused protocols over large "god" protocols.

  * **D**ependency Inversion: Depend on abstractions (protocols), not concrete implementations.

* **Dependency Injection (DI):** Supplying an object's dependencies from the outside (typically via initializers, properties, or method parameters) rather than instantiating them internally or calling global Singletons.

### Example: Coordinator + Initializer DI

```swift
protocol Coordinator: AnyObject {
    var navigationController: UINavigationController { get set }
    func start()
}

final class ProfileCoordinator: Coordinator {
    var navigationController: UINavigationController
    private let userService: UserServiceProtocol

    init(navigationController: UINavigationController, userService: UserServiceProtocol) {
        self.navigationController = navigationController
        self.userService = userService
    }

    func start() {
        let vm = ProfileViewModel(service: userService) // Initializer DI
        let vc = ProfileViewController(viewModel: vm)
        vc.onEditTapped = { [weak self] in
            self?.showEditProfile()
        }
        navigationController.pushViewController(vc, animated: true)
    }

    private func showEditProfile() {
        let editVC = EditProfileViewController()
        navigationController.pushViewController(editVC, animated: true)
    }
}
```

### Design Trade-offs

* **Coordinator:** Keeps view controllers reusable across different flows, but requires explicit lifecycle management—forgetting to remove a child coordinator when a flow pops causes memory leaks.

* **DI (Initializer vs. Container):** Initializer DI guarantees compile-time safety (an object cannot exist without its required dependencies), though deep object graphs can become verbose without a lightweight factory or DI container.

---

## 17. URLSession, Codable, and REST APIs

### Descriptions

* **`URLSession`:** Apple’s networking API for HTTP/HTTPS requests, supporting ephemeral, default, and background session configurations (crucial for large uploads/downloads that continue when the app is suspended).

* **`Codable`:** Typealias for `Encodable & Decodable`, enabling type-safe JSON serialization/deserialization with custom `CodingKeys`, `keyDecodingStrategy`, and `dateDecodingStrategy`.

* **REST API Best Practices:** Properly handle HTTP verbs (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) and status codes (`200/201` success, `400` bad request, `401` unauthorized, `403` forbidden, `404` not found, `500/503` server errors), along with pagination, request timeouts, and exponential backoff retries for transient failures.

### Example: Generic `async/await` Network Client

```swift
enum NetworkError: Error {
    case invalidResponse
    case httpStatus(Int)
}

final class APIClient {
    private let session: URLSession
    private let decoder: JSONDecoder

    init(session: URLSession = .shared, decoder: JSONDecoder = JSONDecoder()) {
        self.session = session
        self.decoder = decoder
    }

    func request<T: Decodable>(_ urlRequest: URLRequest) async throws -> T {
        let (data, response) = try await session.data(for: urlRequest)
        guard let http = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }
        guard (200...299).contains(http.statusCode) else {
            throw NetworkError.httpStatus(http.statusCode)
        }
        return try decoder.decode(T.self, from: data)
    }
}
```

### Design Trade-offs

* **Native `URLSession` vs. Third-Party Libraries (e.g., Alamofire):** `URLSession` with `async/await` eliminates external dependencies, reduces binary size, and simplifies Xcode upgrades. Third-party libraries offer convenience wrappers (like automatic retry policies or multipart helpers), but can introduce breaking changes and unnecessary abstraction.

* **Synthesized `Codable` vs. Custom `init(from:)`:** Synthesized decoding is concise, while custom `init(from:)` is more resilient when handling inconsistent backend payloads (e.g., missing keys or mixed types).

---

## 18. Authentication, Keychain, and Token Refresh

### Descriptions

* **Authentication (OAuth 2.0 / JWT):** Users authenticate once to receive a short-lived **Access Token** (sent in the `Authorization: Bearer <token>` header) and a longer-lived **Refresh Token**.

* **Keychain:** Encrypted, hardware-backed system storage designed for sensitive credentials (tokens, passwords, certificates). Unlike `UserDefaults` (which stores plain plist files), Keychain items are protected by Data Protection classes (e.g., `kSecAttrAccessibleAfterFirstUnlock`) and can survive app reinstalls unless explicitly cleared.

* **Token Refresh Flow:** When an API call returns `401 Unauthorized`, the networking layer intercepts the failure, refreshes the access token using the refresh token, updates the Keychain, and retries the original request transparently.

### Example: Actor-Based Single-Flight Token Refresher

When multiple concurrent requests fail with `401` simultaneously, an `actor` ensures only **one** refresh network call is fired:

```swift
actor TokenManager {
    private var refreshTask: Task<String, Error>?

    func validToken() async throws -> String {
        if let existingTask = refreshTask {
            return try await existingTask.value
        }

        let task = Task<String, Error> {
            defer { self.refreshTask = nil }
            // Call refresh endpoint, save new tokens to Keychain, and return new access token
            return try await performTokenRefresh()
        }

        self.refreshTask = task
        return try await task.value
    }

    private func performTokenRefresh() async throws -> String {
        // Network refresh logic + Keychain update
        return "new_access_token"
    }
}
```

### Design Trade-offs

* **Keychain Accessibility:** `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` maximizes security (tokens unreadable when locked and excluded from backups), whereas `kSecAttrAccessibleAfterFirstUnlock` is typically required if your app runs background sync tasks while the device is locked.

* **Proactive vs. Reactive Refresh:** Proactive refresh (checking JWT expiry before sending a request) avoids wasted `401` round-trips, while reactive refresh (handling `401` responses) is still necessary in case a token is revoked server-side.

---

## 19. Core Data, SwiftData, Caching, and Offline Mode

### Descriptions

* **Core Data:** Mature object-graph management and persistence framework backed by SQLite. Relies on `NSPersistentContainer` and thread-confined `NSManagedObjectContext` instances (`viewContext` on the main thread, background contexts for heavy writes).

* **SwiftData:** Apple’s modern, macro-based (`@Model`) persistence layer built on top of Core Data, offering native SwiftUI integration (`@Query`) and cleaner syntax for Swift-first codebases.

* **Caching:** Using `NSCache` (thread-safe, automatically evicts on memory pressure) for in-memory caching (e.g., decoded images) paired with disk caching (`URLCache` or file system) for larger assets.

* **Offline-First Mode:** A **local-first** architecture where every user write is immediately saved to Core Data/SQLite (with a `syncStatus`, client-generated `UUID`, and `updatedAt` timestamp) so the UI updates optimistically. A Sync Manager persists a pending operations queue on disk, monitors connectivity via `NWPathMonitor`, and uploads mutations with **idempotency keys** when online.

### Design Trade-offs

| Persistence / Strategy | Strengths | Trade-offs | 
| ----- | ----- | ----- | 
| **Core Data** | Mature, battle-tested, Objective-C compatible, granular control over faulting & batching (`fetchBatchSize`) | Verbose boilerplate; strict thread-confinement rules; steeper learning curve | 
| **SwiftData** | Clean `@Model` syntax; seamless SwiftUI integration; minimal setup | Younger framework; less mature for complex custom migrations or mixed Objective-C/UIKit apps | 
| **Last-Write-Wins (Conflict)** | Simple to implement using timestamps | Risks silently overwriting another user's changes | 
| **Field-Level Merge / Manual** | Prevents data loss on critical enterprise records | Higher backend and UI complexity | 

---

## 20. Unit Testing, UI Testing, and Mocking

### Descriptions

* **Unit Testing (`XCTest` / Swift Testing):** Fast, isolated tests validating individual components (`ViewModel`, Use Cases, parsers, sync logic) without hitting the network or rendering UIKit hierarchies.

* **UI Testing (`XCUITest`):** End-to-end automated tests that launch the app in a separate process, tap controls via accessibility identifiers, and verify user flows.

* **Mocking / Test Doubles:** Replacing real dependencies (networking, Keychain, Core Data) with protocol-conforming doubles:

  * **Stub:** Returns canned data.

  * **Fake:** Lightweight working implementation (e.g., an in-memory Core Data store).

  * **Mock/Spy:** Records method calls and arguments to verify interactions.

### Example: Unit Testing a `ViewModel` with a Mock

```swift
final class MockUserService: UserServiceProtocol {
    var result: Result<User, Error> = .success(User(id: "1", name: "Alex"))

    func fetchUser(id: String) async throws -> User {
        return try result.get()
    }
}

final class ProfileViewModelTests: XCTestCase {
    @MainActor
    func test_loadProfile_updatesUserNameOnSuccess() async {
        let mock = MockUserService()
        let sut = ProfileViewModel(service: mock)

        await sut.loadProfile(id: "1")

        XCTAssertEqual(sut.userName, "Alex")
        XCTAssertNil(sut.errorMessage)
    }
}
```

### Design Trade-offs (Testing Pyramid)

* Aim for a wide base of **unit tests** (run in milliseconds, deterministic), a smaller middle layer of **integration tests** (e.g., testing Core Data migrations or JSON decoding against real fixtures), and a targeted set of **UI tests** for critical paths (login, checkout, offline sync). Relying heavily on UI tests creates slow, flaky CI pipelines that are costly to maintain.

---

## 21. Instruments, Performance, and Debugging

### Descriptions & Key Tools

* **Time Profiler:** Samples CPU stacks across threads to pinpoint main-thread spikes, slow layout passes, or expensive JSON parsing/image decoding.

* **Allocations & Leaks:** Tracks heap memory growth over time (**Allocations**) and identifies retain cycles / abandoned objects (**Leaks**).

* **Xcode Memory Graph Debugger:** Pauses the app to visually inspect the reference graph keeping a leaked object alive—often the fastest way to catch `[weak self]` omissions.

* **Common Optimizations:**

  * Reuse `UITableView` / `UICollectionView` cells and keep `cellForRowAt` lightweight.

  * **Downsample images** off the main thread to the target view's point size before displaying.

  * Set `fetchBatchSize` on Core Data fetch requests to avoid loading entire tables into RAM.

  * Use `MetricKit` and crash telemetry (Crashlytics/Sentry) to monitor launch time, hang rates, and OOM (Out-of-Memory) terminations in production.

### Design Trade-offs

* **Memory vs. CPU:** Caching aggressively in memory (e.g., decoded images or full Core Data graphs) speeds up scrolling (lower CPU), but increases memory footprint and risks iOS killing the app in the background or under memory pressure.

* **Premature Optimization vs. Profiling First:** Always measure with Instruments on a **Release** build on a physical device before optimizing—Debug builds omit compiler optimizations and distort CPU/memory readings.
