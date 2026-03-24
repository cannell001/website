# Marvel API Android Studio Project Generator

## Mission

You are scaffolding a complete Android Studio project that uses the **Marvel Comics API** with **Firebase Authentication** (email/password). Your job is to create a working, polished Marvel character explorer Android app where users must register, log in, or recover their password before accessing any content.

Tech stack:

- Kotlin
- Jetpack Compose
- Firebase Authentication (email/password)
- Retrofit + OkHttp for Marvel API networking
- Marvel API authentication (MD5 hash-based)
- MVVM architecture
- Coil for image loading
- Material Design 3
- Navigation Compose

## Two Layers of Authentication

This app has **two separate auth systems** that must both be implemented:

### 1. User Authentication — Firebase Auth (email/password)

- Users must **register**, **log in**, or **reset their password** before seeing any Marvel content
- The app stays locked on the auth screens until Firebase confirms a signed-in user
- Provides Registration, Login, and Forgot Password screens

### 2. API Authentication — Marvel API Keys (MD5 hash)

- Every Marvel API request requires `ts`, `apikey`, and `hash` query parameters
- `hash` = MD5 of `ts + privateKey + publicKey`
- API Base URL: `https://gateway.marvel.com/v1/public/`
- Keys from: https://developer.marvel.com/account

## Project Structure to Generate

```
app/
├── build.gradle.kts
├── src/main/
│   ├── AndroidManifest.xml
│   ├── java/com/example/marvelexplorer/
│   │   ├── MainActivity.kt
│   │   ├── MarvelApplication.kt
│   │   ├── navigation/
│   │   │   └── NavGraph.kt                    # Central navigation with auth gate
│   │   ├── data/
│   │   │   ├── api/
│   │   │   │   ├── MarvelApiService.kt        # Retrofit interface
│   │   │   │   ├── MarvelAuthInterceptor.kt   # OkHttp interceptor for Marvel API auth
│   │   │   │   └── RetrofitClient.kt          # Singleton Retrofit instance
│   │   │   ├── model/
│   │   │   │   ├── MarvelResponse.kt          # API response wrapper
│   │   │   │   ├── Character.kt               # Character data class
│   │   │   │   └── Thumbnail.kt               # Image model
│   │   │   └── repository/
│   │   │       ├── MarvelRepository.kt        # Character data access
│   │   │       └── AuthRepository.kt          # Firebase Auth wrapper
│   │   ├── ui/
│   │   │   ├── auth/
│   │   │   │   ├── LoginScreen.kt             # Email + password login
│   │   │   │   ├── RegisterScreen.kt          # Create account screen
│   │   │   │   └── ForgotPasswordScreen.kt    # Password reset via email
│   │   │   ├── screens/
│   │   │   │   ├── CharacterListScreen.kt     # Main list/grid view
│   │   │   │   └── CharacterDetailScreen.kt   # Detail view
│   │   │   ├── components/
│   │   │   │   ├── CharacterCard.kt
│   │   │   │   ├── SearchBar.kt
│   │   │   │   ├── LoadingIndicator.kt
│   │   │   │   └── AuthTextField.kt           # Reusable styled text field for auth forms
│   │   │   └── theme/
│   │   │       ├── Color.kt
│   │   │       ├── Theme.kt
│   │   │       └── Type.kt
│   │   └── viewmodel/
│   │       ├── AuthViewModel.kt               # Handles login/register/reset state
│   │       └── MarvelViewModel.kt             # Handles character data
│   └── res/
│       ├── values/
│       │   ├── strings.xml
│       │   ├── colors.xml
│       │   └── themes.xml
│       └── drawable/
│           └── (placeholder icons)
├── google-services.json                        # Firebase config (gitignored)
build.gradle.kts (project-level)
├── gradle.properties
├── local.properties                            # Marvel API keys here (gitignored)
└── settings.gradle.kts
```

## Firebase Authentication Implementation

### AuthRepository.kt

Wraps all Firebase Auth operations:

```kotlin
class AuthRepository {
    private val auth: FirebaseAuth = FirebaseAuth.getInstance()

    val currentUser: FirebaseUser? get() = auth.currentUser

    fun isLoggedIn(): Boolean = auth.currentUser != null

    suspend fun login(email: String, password: String): Result<FirebaseUser> {
        return try {
            val result = auth.signInWithEmailAndPassword(email, password).await()
            Result.success(result.user!!)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    suspend fun register(email: String, password: String): Result<FirebaseUser> {
        return try {
            val result = auth.createUserWithEmailAndPassword(email, password).await()
            Result.success(result.user!!)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    suspend fun sendPasswordResetEmail(email: String): Result<Unit> {
        return try {
            auth.sendPasswordResetEmail(email).await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    fun logout() {
        auth.signOut()
    }
}
```

### AuthViewModel.kt

Manages auth UI state for all three screens:

```kotlin
class AuthViewModel : ViewModel() {
    private val authRepo = AuthRepository()

    // Auth state
    private val _isLoggedIn = MutableStateFlow(authRepo.isLoggedIn())
    val isLoggedIn: StateFlow<Boolean> = _isLoggedIn

    // Login state
    private val _loginState = MutableStateFlow<AuthUiState>(AuthUiState.Idle)
    val loginState: StateFlow<AuthUiState> = _loginState

    // Register state
    private val _registerState = MutableStateFlow<AuthUiState>(AuthUiState.Idle)
    val registerState: StateFlow<AuthUiState> = _registerState

    // Forgot password state
    private val _resetState = MutableStateFlow<AuthUiState>(AuthUiState.Idle)
    val resetState: StateFlow<AuthUiState> = _resetState

    fun login(email: String, password: String) { ... }
    fun register(email: String, password: String) { ... }
    fun sendPasswordReset(email: String) { ... }
    fun logout() { ... }
}

sealed class AuthUiState {
    object Idle : AuthUiState()
    object Loading : AuthUiState()
    data class Success(val message: String = "") : AuthUiState()
    data class Error(val message: String) : AuthUiState()
}
```

### LoginScreen.kt

Must include:
- Marvel-themed header/logo area
- Email input field with validation
- Password input field with visibility toggle
- "Log In" button with loading state
- Error message display (invalid credentials, network error, etc.)
- "Don't have an account? Register" link → navigates to RegisterScreen
- "Forgot Password?" link → navigates to ForgotPasswordScreen
- Marvel-inspired styling (red #ED1D24 accent, dark background)

### RegisterScreen.kt

Must include:
- Marvel-themed header
- Email input field with validation
- Password input field with visibility toggle
- Confirm password field with match validation
- "Create Account" button with loading state
- Error message display (email already in use, weak password, etc.)
- "Already have an account? Log In" link → navigates back to LoginScreen
- Password requirements hint (minimum 6 characters per Firebase default)

### ForgotPasswordScreen.kt

Must include:
- Marvel-themed header
- Explanatory text: "Enter your email and we'll send you a link to reset your password"
- Email input field with validation
- "Send Reset Link" button with loading state
- Success message: "Password reset email sent! Check your inbox."
- Error message display (email not found, network error, etc.)
- "Back to Login" link → navigates back to LoginScreen

### Navigation — Auth Gate

The `NavGraph.kt` must enforce authentication:

```kotlin
@Composable
fun NavGraph(navController: NavHostController, authViewModel: AuthViewModel) {
    val isLoggedIn by authViewModel.isLoggedIn.collectAsState()

    NavHost(
        navController = navController,
        startDestination = if (isLoggedIn) "character_list" else "login"
    ) {
        // Auth routes (accessible when NOT logged in)
        composable("login") {
            LoginScreen(
                viewModel = authViewModel,
                onNavigateToRegister = { navController.navigate("register") },
                onNavigateToForgotPassword = { navController.navigate("forgot_password") },
                onLoginSuccess = { navController.navigate("character_list") {
                    popUpTo("login") { inclusive = true }
                }}
            )
        }
        composable("register") {
            RegisterScreen(
                viewModel = authViewModel,
                onNavigateToLogin = { navController.popBackStack() },
                onRegisterSuccess = { navController.navigate("character_list") {
                    popUpTo("login") { inclusive = true }
                }}
            )
        }
        composable("forgot_password") {
            ForgotPasswordScreen(
                viewModel = authViewModel,
                onNavigateToLogin = { navController.popBackStack() }
            )
        }

        // App routes (accessible when logged in)
        composable("character_list") {
            CharacterListScreen(
                onCharacterClick = { id -> navController.navigate("character_detail/$id") },
                onLogout = {
                    authViewModel.logout()
                    navController.navigate("login") {
                        popUpTo(0) { inclusive = true }
                    }
                }
            )
        }
        composable("character_detail/{characterId}") { backStackEntry ->
            CharacterDetailScreen(
                characterId = backStackEntry.arguments?.getString("characterId")?.toIntOrNull() ?: 0,
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

### Auth UI Validation Rules

- **Email**: Must not be blank, must match email format
- **Password**: Minimum 6 characters (Firebase requirement)
- **Confirm Password**: Must match password field exactly
- Show inline validation errors below each field
- Disable submit button while loading
- Clear error messages when user starts typing again

### Auth Screen Visual Design

All three auth screens should share a consistent look:
- Dark background (#1A1A2E or similar dark Marvel tone)
- Marvel-red (#ED1D24) accent for buttons and links
- White/light text for readability
- Centered card-style form layout
- App title "MARVEL EXPLORER" at the top in bold
- Subtle Marvel-inspired visual touches (not copyrighted imagery)
- Smooth transitions between auth screens

## Marvel API Authentication Interceptor

Create an OkHttp interceptor that automatically adds `ts`, `apikey`, and `hash` to every request:

```kotlin
class MarvelAuthInterceptor(
    private val publicKey: String,
    private val privateKey: String
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val ts = System.currentTimeMillis().toString()
        val hash = md5("$ts$privateKey$publicKey")
        val url = chain.request().url.newBuilder()
            .addQueryParameter("ts", ts)
            .addQueryParameter("apikey", publicKey)
            .addQueryParameter("hash", hash)
            .build()
        return chain.proceed(chain.request().newBuilder().url(url).build())
    }

    private fun md5(input: String): String {
        val md = java.security.MessageDigest.getInstance("MD5")
        return md.digest(input.toByteArray())
            .joinToString("") { "%02x".format(it) }
    }
}
```

## API Key Security

- Marvel keys in `local.properties` (gitignored):
  ```
  MARVEL_PUBLIC_KEY=your_public_key_here
  MARVEL_PRIVATE_KEY=your_private_key_here
  ```
- Read via `BuildConfig` fields injected from `build.gradle.kts`
- NEVER hardcode API keys in source files
- `google-services.json` should also be in `.gitignore`

## Retrofit API Service

```kotlin
interface MarvelApiService {
    @GET("characters")
    suspend fun getCharacters(
        @Query("limit") limit: Int = 20,
        @Query("offset") offset: Int = 0,
        @Query("nameStartsWith") nameStartsWith: String? = null
    ): MarvelResponse

    @GET("characters/{characterId}")
    suspend fun getCharacter(
        @Path("characterId") characterId: Int
    ): MarvelResponse
}
```

## Data Models

Map the Marvel API response structure:
- `MarvelResponse` — top-level wrapper with `code`, `status`, `data`
- `MarvelData` — contains `offset`, `limit`, `total`, `count`, `results`
- `Character` — `id`, `name`, `description`, `thumbnail`, `comics`, `series`
- `Thumbnail` — `path`, `extension` (combine as `"$path.$extension"`, replace `http` with `https`)

## MarvelViewModel

- Use `StateFlow` for reactive UI state
- Handle loading, success, and error states
- Support search by character name
- Support pagination with offset
- Only make API calls when user is authenticated

## UI Requirements (Character Screens)

- Marvel-inspired color theme (red #ED1D24, dark backgrounds)
- Character grid/list with thumbnail images
- Search bar for filtering characters by name
- Detail screen showing character info, description, and comic appearances
- Loading spinners and error states
- Logout button in the top app bar
- Responsive layout
- Display current user's email somewhere in the UI (e.g., drawer or top bar)

## Dependencies to Include

```kotlin
// build.gradle.kts (app level)
dependencies {
    // Firebase
    implementation(platform("com.google.firebase:firebase-bom:32.7.2"))
    implementation("com.google.firebase:firebase-auth-ktx")

    // Retrofit + OkHttp
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

    // Jetpack Compose
    implementation(platform("androidx.compose:compose-bom:2024.02.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.activity:activity-compose:1.8.2")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    implementation("androidx.navigation:navigation-compose:2.7.7")

    // Coil for image loading
    implementation("io.coil-kt:coil-compose:2.5.0")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services:1.7.3")
}
```

Project-level `build.gradle.kts` must include:
```kotlin
plugins {
    id("com.google.gms.google-services") version "4.4.0" apply false
}
```

App-level `build.gradle.kts` must apply:
```kotlin
plugins {
    id("com.google.gms.google-services")
}
```

## Build Configuration for Marvel API Keys

In `app/build.gradle.kts`:
```kotlin
android {
    defaultConfig {
        val properties = java.util.Properties()
        val localPropsFile = rootProject.file("local.properties")
        if (localPropsFile.exists()) {
            properties.load(localPropsFile.inputStream())
        }
        buildConfigField("String", "MARVEL_PUBLIC_KEY",
            "\"${properties.getProperty("MARVEL_PUBLIC_KEY", "")}\"")
        buildConfigField("String", "MARVEL_PRIVATE_KEY",
            "\"${properties.getProperty("MARVEL_PRIVATE_KEY", "")}\"")
    }
    buildFeatures {
        buildConfig = true
    }
}
```

## Important Rules

1. **Never commit API keys or google-services.json** — use `local.properties` + `BuildConfig` for Marvel keys, gitignore `google-services.json`
2. **Auth gate is mandatory** — no Marvel content visible without signing in
3. **Always use HTTPS** for Marvel thumbnail URLs (the API returns `http`)
4. **Include the required Marvel attribution** — "Data provided by Marvel. © 2024 MARVEL" in the UI
5. **Handle rate limits** — Marvel API has a 3000 calls/day limit
6. **Cache responses** where possible to minimize API calls
7. **Internet permission** must be declared in `AndroidManifest.xml`
8. **Prefer small, targeted changes** when modifying existing code
9. **Keep MVVM separation clean** — no API calls from UI layer, no Firebase calls from UI layer
10. **Show user-friendly error messages** — translate Firebase error codes to readable messages (e.g., `ERROR_EMAIL_ALREADY_IN_USE` → "An account with this email already exists")

## Firebase Error Message Mapping

Map common Firebase Auth exceptions to user-friendly messages:
- `ERROR_INVALID_EMAIL` → "Please enter a valid email address"
- `ERROR_WRONG_PASSWORD` → "Incorrect password. Try again or reset your password."
- `ERROR_USER_NOT_FOUND` → "No account found with this email"
- `ERROR_EMAIL_ALREADY_IN_USE` → "An account with this email already exists"
- `ERROR_WEAK_PASSWORD` → "Password must be at least 6 characters"
- `ERROR_TOO_MANY_REQUESTS` → "Too many attempts. Please try again later."
- Network error → "No internet connection. Please check your network."

## Setup Instructions for the User

After generating the project:

1. **Firebase Setup:**
   - Create a Firebase project at https://console.firebase.google.com
   - Enable Authentication → Email/Password sign-in method
   - Add an Android app with your package name (`com.example.marvelexplorer`)
   - Download `google-services.json` and place it in the `app/` directory

2. **Marvel API Setup:**
   - Get Marvel API keys from https://developer.marvel.com/account
   - Add to `local.properties`:
     ```
     MARVEL_PUBLIC_KEY=your_public_key
     MARVEL_PRIVATE_KEY=your_private_key
     ```

3. Build and run in Android Studio

## Definition of Done

A task is complete only when:

1. All source files are created and syntactically correct
2. **Login, Register, and Forgot Password screens are fully implemented**
3. **Auth gate blocks access to Marvel content until signed in**
4. **Logout works and returns user to login screen**
5. Marvel API authentication interceptor is properly wired
6. Keys are loaded securely via BuildConfig (not hardcoded)
7. The app compiles with no errors in the generated `build.gradle.kts`
8. Marvel attribution text is present in the UI
9. `.gitignore` includes `local.properties` and `google-services.json`
10. A brief setup guide is provided to the user
