# Task 3 — Backend Integration and API Development

> **ApexPlanet Software Pvt. Ltd. | Android App Development Internship**
> **Timeline:** Days 19–27 (9 Days)

---

## 📋 Description

This task bridges the gap between the app's frontend and live data by integrating backend services and REST APIs. You will learn how backend communication works in Android, connect your app to real or mock data sources (including Firebase), handle API responses, and implement robust error handling to ensure the app behaves gracefully under unexpected conditions.

---

## 🎯 Objectives

- Understand how REST APIs work and how Android apps consume them
- Integrate a backend service (Firebase or a REST API) into your app
- Implement API calls to fetch and send data
- Parse and display dynamic data in the UI
- Add proper error handling and debugging for network requests

---

## 📅 Day-by-Day Breakdown

### Days 19–21: Backend Services Introduction
- Study how **REST APIs** work (HTTP methods: GET, POST, PUT, DELETE; JSON format)
- Explore **Firebase** as a backend option:
  - Firebase Realtime Database or Firestore for data storage
  - Firebase Authentication for user login
- Choose your backend approach: Firebase (beginner-friendly) or a public REST API (e.g., [JSONPlaceholder](https://jsonplaceholder.typicode.com), [OpenWeatherMap](https://openweathermap.org/api))
- Add the chosen networking library to your project dependencies

### Days 22–24: API Integration
- Set up API calls in your Android project using **Retrofit** (recommended) or **Volley**:
  ```gradle
  // build.gradle (app)
  implementation 'com.squareup.retrofit2:retrofit:2.9.0'
  implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
  ```
- Define API interface methods and data model classes (POJOs/data classes)
- Make asynchronous network calls using Coroutines or Retrofit callbacks
- Parse JSON responses using **Gson** or **Moshi**
- Bind fetched data to your UI components (RecyclerView, TextViews, etc.)

### Days 25–27: Error Handling and Debugging
- Implement error handling for common failure scenarios:
  - No internet connection
  - Server errors (4xx / 5xx responses)
  - Timeouts and malformed responses
- Display user-friendly error messages (Snackbar, Toast, or dedicated error UI state)
- Use **Android Logcat** to debug network issues
- Test with both a real device and the emulator; verify data flows correctly end-to-end

---

## ✅ Prerequisites

- **Task 2 completed** — UI layouts implemented and GitHub repo updated
- Understanding of JSON format
- Basic Kotlin knowledge (functions, classes, coroutines are a plus)
- A Firebase account — [console.firebase.google.com](https://console.firebase.google.com) (if using Firebase)
- An API key if using a third-party API (e.g., OpenWeatherMap)

---

## 🛠️ Key Libraries & Tools

| Library / Tool | Purpose |
|---|---|
| **Retrofit 2** | Type-safe HTTP client for Android |
| **Gson / Moshi** | JSON serialization/deserialization |
| **OkHttp** | HTTP client & logging interceptor |
| **Firebase SDK** | Realtime database, auth, and cloud storage |
| **Kotlin Coroutines** | Asynchronous, non-blocking API calls |
| **Android Logcat** | Real-time debugging and log inspection |

---

## 🔧 Sample Retrofit Setup

```kotlin
// ApiService.kt
interface ApiService {
    @GET("posts")
    suspend fun getPosts(): List<Post>
}

// RetrofitInstance.kt
object RetrofitInstance {
    val api: ApiService by lazy {
        Retrofit.Builder()
            .baseUrl("https://jsonplaceholder.typicode.com/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(ApiService::class.java)
    }
}
```

---

## 📦 Deliverables

| Deliverable | Description |
|---|---|
| **GitHub Repository** | Updated with backend integration code, API service classes, data models, and error handling logic |
| **LinkedIn Post** | Detailing the backend integration process, the API/service used, and any challenges faced |

---

## 🔗 Useful References

- [Retrofit Documentation](https://square.github.io/retrofit/)
- [Firebase for Android — Get Started](https://firebase.google.com/docs/android/setup)
- [Android Networking with Kotlin Coroutines](https://developer.android.com/kotlin/coroutines)
- [JSONPlaceholder — Free Fake REST API](https://jsonplaceholder.typicode.com)
- [Android Logcat Guide](https://developer.android.com/studio/debug/am-logcat)
- [Handling Network Errors in Android](https://developer.android.com/training/basics/network-ops/managing)

---

## 📤 Submission

Once complete, submit via the ApexPlanet Internship Portal:
1. Log in at [apexplanet.in](https://www.apexplanet.in)
2. Go to **Manage Task** → verify with your offer letter ID and email
3. Click **Task 3**, fill in details, and paste your **LinkedIn post link** and **GitHub repository link**
4. Hit **Submit**, then open Task 4

---

*ApexPlanet Software Pvt. Ltd. | contact: info@apexplanet.in | +91 9905879870*
