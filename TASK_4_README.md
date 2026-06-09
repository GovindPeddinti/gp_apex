# Task 4 — Advanced Features and Testing

> **ApexPlanet Software Pvt. Ltd. | Android App Development Internship**
> **Timeline:** Days 28–36 (9 Days)

---

## 📋 Description

With a functional app in place, this task elevates it by introducing advanced Android features and ensuring its quality through systematic testing. You will implement features like push notifications or user authentication, write unit and integration tests, and optimize the app's performance through profiling and code refactoring.

---

## 🎯 Objectives

- Implement at least one advanced app feature (push notifications, authentication, or in-app purchases)
- Write unit tests and integration tests for key app components
- Perform manual testing to identify and resolve bugs
- Profile and optimize app performance
- Refactor code to improve readability and maintainability

---

## 📅 Day-by-Day Breakdown

### Days 28–30: Implement Advanced Features

Choose **one or more** of the following features to implement:

**Option A — Push Notifications (Firebase Cloud Messaging)**
- Integrate FCM into your project
- Handle foreground and background notifications
- Display custom notification content with intent actions

**Option B — User Authentication (Firebase Auth)**
- Implement Email/Password sign-up and login
- Add Google Sign-In using Firebase Auth
- Persist user sessions and handle logout

**Option C — In-App Purchases (Google Play Billing)**
- Set up Google Play Billing Library
- Implement a one-time purchase or subscription flow
- Handle purchase verification and entitlement

Also explore relevant third-party libraries to enhance functionality:
- **Glide / Picasso** — image loading
- **Room** — local SQLite database
- **WorkManager** — background task scheduling

### Days 31–33: Testing

**Unit Testing**
- Write JUnit tests for business logic, utility functions, and data transformations
- Mock dependencies using **Mockito** or **MockK**

**Integration Testing**
- Write Espresso UI tests for critical user flows (e.g., login → home → detail)
- Test API integration with mock responses using **MockWebServer**

**Manual Testing**
- Walk through all app screens and user flows
- Test on multiple emulator configurations (different API levels, screen sizes)
- Log and fix bugs discovered during testing

### Days 34–36: Optimization

- Use **Android Profiler** in Android Studio to identify:
  - Memory leaks (Memory Profiler)
  - CPU bottlenecks (CPU Profiler)
  - Slow network calls (Network Profiler)
- Apply fixes: lazy loading, view recycling, coroutine scope management
- Refactor code: extract repeated logic into helper functions, follow MVVM or MVC patterns
- Conduct a final code review with your mentor

---

## ✅ Prerequisites

- **Task 3 completed** — backend and API integration working
- Firebase project set up (for notification/auth features)
- Basic understanding of software testing concepts
- Android Studio with the latest tools and emulators configured

---

## 🛠️ Key Libraries & Tools

| Library / Tool | Purpose |
|---|---|
| **Firebase Cloud Messaging (FCM)** | Push notifications |
| **Firebase Authentication** | User login and session management |
| **JUnit 4 / 5** | Unit testing framework |
| **Mockito / MockK** | Mocking dependencies in tests |
| **Espresso** | UI/integration testing for Android |
| **MockWebServer (OkHttp)** | Mock HTTP responses in tests |
| **Android Profiler** | CPU, memory, and network profiling |
| **Room** | Local database with DAO/entity abstraction |

---

## 🧪 Sample Unit Test

```kotlin
// ExampleUnitTest.kt
import org.junit.Assert.assertEquals
import org.junit.Test

class CalculatorTest {
    @Test
    fun addition_isCorrect() {
        assertEquals(4, 2 + 2)
    }
}
```

---

## 📦 Deliverables

| Deliverable | Description |
|---|---|
| **GitHub Repository** | Updated with advanced feature code, unit/integration test files, and optimized codebase |
| **LinkedIn Post** | Describing the advanced features implemented, testing approach, and key optimizations made |

---

## 🔗 Useful References

- [Firebase Cloud Messaging for Android](https://firebase.google.com/docs/cloud-messaging/android/client)
- [Firebase Authentication — Android](https://firebase.google.com/docs/auth/android/start)
- [Testing in Android — Official Guide](https://developer.android.com/training/testing)
- [Espresso Testing Framework](https://developer.android.com/training/testing/espresso)
- [Android Profiler](https://developer.android.com/studio/profile/android-profiler)
- [MockK — Mocking Library for Kotlin](https://mockk.io)

---

## 📤 Submission

Once complete, submit via the ApexPlanet Internship Portal:
1. Log in at [apexplanet.in](https://www.apexplanet.in)
2. Go to **Manage Task** → verify with your offer letter ID and email
3. Click **Task 4**, fill in details, and paste your **LinkedIn post link** and **GitHub repository link**
4. Hit **Submit**, then open Task 5

---

*ApexPlanet Software Pvt. Ltd. | contact: info@apexplanet.in | +91 9905879870*
