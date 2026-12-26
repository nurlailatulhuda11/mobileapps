# FindIt: Lost & Found

> **Project 2 — Advanced Data, APIs, & Sensor Integration**
> TM2213 Mobile Programming / Mobile Application Programming

| | |
|---|---|
| **Student** | NurLailatul Huda Binti Mohd Ghazali |
| **Matric No.** | A210542 |
| **Programme** | Computer Science (Network Technology) |
| **Instructor** | Dr. Norizal |
| **SDG Theme** | SDG 11: Sustainable Cities and Communities |
| **Course** | TM2213 Mobile Programming |

---

## 1. Project Description

**FindIt: Lost & Found** is an Android application that helps students report, search and recover lost items around campus. Instead of relying on scattered WhatsApp groups or notice boards, FindIt provides one shared space where users can post lost/found items, attach a photo, tag the location using GPS, and reach the community through a live Community Board.

Project 2 upgrades the Project 1 navigation-based app into a **connected, persistent and hardware-aware application** by adding:

- **Local persistence** with Room Database (offline-first reports and claim states)
- **Cloud integration** with Firebase Firestore (public Community Board)
- **Live internet data** via Retrofit + OpenStreetMap Nominatim (reverse geocoding)
- **Hardware sensors** — GPS location and Camera/Gallery photo capture

The app keeps the same SDG theme from Project 1 and expands the navigation flow to **7+ screens**.

---

## 2. SDG Theme — SDG 11: Sustainable Cities and Communities

**Why it matters:** Safe and inclusive campus spaces help everyone recover lost items quickly and fairly. A small, well-designed community tool reduces frustration, saves time, and encourages students to help one another — making the campus community more connected and sustainable.

**How FindIt supports SDG 11:**
- Gives every student an equal, accessible way to report and find lost items
- Uses live location to connect items with people nearby
- Creates a public Community Board so reports reach more people
- Keeps data offline-first so the app still works with poor connectivity

---

## 3. Features

### Core Features
- 📝 **Report Lost / Found Item** — title, location, description, contact details, photo
- 📷 **Camera & Gallery** — capture or pick a photo via `FileProvider`
- 📍 **GPS Location** — high-accuracy current location using `FusedLocationProviderClient`
- 🗺️ **Reverse Geocoding** — latitude/longitude → human-readable place name via Nominatim
- 🗂️ **Browse & Search** — search listings by name or detail, filter by location
- 🗺️ **Nearby Activity Map** — Google Maps Compose with custom markers
- 🏠 **Home Dashboard** — greeting, search, location chips, nearby map, all listings
- 📋 **My Listings** — view, share, delete, and push reports to the Community Board
- 🌐 **Community Board** — live Firebase Firestore posts (real-time snapshot listener)
- 💬 **Messages** — conversation list and chat screen
- ⚙️ **Settings** — edit profile, dark mode toggle, delete all listings
- 🔍 **Detail Screen** — full item info, call, message, delete (own reports only)
- ✅ **Claim State** — mark items as claimed (persisted in Room)

### Technical Pillars (Project 2)
| Pillar | Implementation |
|---|---|
| **Room Database** | `ReportEntity`, `ClaimEntity`, `ReportDao`, `AppDatabase` (`findit.db`) |
| **Firebase Firestore** | `CommunityRepository` — `posts` collection, `observe()` + `share()` |
| **Web API (Retrofit)** | `NominatimApi` — reverse geocoding endpoint |
| **Sensors** | GPS (`FusedLocationProviderClient`) + Camera/Gallery (`ActivityResultContracts`) |

### Navigation Flow (7+ Screens)
1. **Home** — dashboard, search, map, listings
2. **Report Form** — create lost/found report
3. **Detail** — item details, call, message, delete
4. **My Listings** — manage own reports, share to Community
5. **Community** — live Firestore board
6. **Messages** — conversations
7. **Chat** — per-contact chat
8. **Settings** — profile, dark mode, data management

---

## 4. Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Architecture:** MVVM (`LostFoundViewModel` + `AndroidViewModel`)
- **Navigation:** Navigation Compose (`NavHost`, routes with arguments)
- **Local DB:** Room (`kotlinx.coroutines.flow`)
- **Cloud:** Firebase Firestore
- **Networking:** Retrofit + Gson
- **Location:** Google Play Services Location (`FusedLocationProviderClient`)
- **Maps:** Google Maps Compose
- **Image Handling:** `FileProvider`, `BitmapFactory` (sampled decoding)
- **Async:** Coroutines, `callbackFlow`, `suspendCancellableCoroutine`

---

## 5. Project Structure

```
com.example.project2/
├── MainActivity.kt            # App entry, theme, dark mode state
├── AppNavigation.kt           # Routes + NavHost (7+ screens)
├── LostFoundViewModel.kt      # Shared ViewModel (state + business logic)
├── LocalData.kt               # Room entities, DAO, database
├── CloudData.kt               # Firebase Firestore repository
├── LocationServices.kt        # Nominatim API + GPS helper
├── HomeScreen.kt              # Home dashboard
├── ReportScreen.kt            # Report form (camera, gallery, GPS)
├── DetailScreen.kt            # Item detail + call/message/delete
├── ProfileScreen.kt           # My Listings + Settings
├── CommunityScreen.kt         # Community Board (Firestore)
├── BrowseScreen.kt            # Browse & search
├── MessagesScreen.kt          # Messages + Chat
├── NearbyMap.kt               # Google Maps Compose card
├── BackScaffold.kt            # Reusable top bar + scaffold
└── ui/theme/                  # Material 3 theme
```

---

## 6. Setup Instructions

### Prerequisites
- Android Studio (Ladybug or newer recommended)
- Android SDK 24+ (minSdk) / compileSdk 35+
- A physical device or emulator with Google Play Services
- A Firebase project (for the Community Board)
- Internet connection (for Nominatim API and Firestore)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/A210542_NurLailatulHuda_DrNorizal_Project2.git
   cd A210542_NurLailatulHuda_DrNorizal_Project2
   ```

2. **Open in Android Studio**
   - File → Open → select the project folder
   - Wait for Gradle sync to finish

3. **Add Firebase configuration**
   - Create a Firebase project at https://console.firebase.google.com
   - Add an Android app with package name `com.example.project2`
   - Download `google-services.json` and place it in `app/`
   - Enable **Cloud Firestore** (start in test mode for development)

4. **Enable Google Maps API**
   - In Google Cloud Console, enable **Maps SDK for Android**
   - Add your API key to `local.properties`:
     ```properties
     MAPS_API_KEY=your_api_key_here
     ```
   - Make sure `AndroidManifest.xml` references the key

5. **Check permissions** (in `AndroidManifest.xml`)
   - `ACCESS_FINE_LOCATION`
   - `ACCESS_COARSE_LOCATION`
   - `INTERNET`
   - Camera/file provider config for `FileProvider`

6. **Run the app**
   - Connect a device or start an emulator
   - Click **Run ▶**
   - Grant location and camera permissions when prompted

### Notes
- If GPS is unavailable, the app falls back to a default UKM coordinate and lets the user type the location manually.
- The Community Board requires Firestore to be enabled and rules to allow read/write during development.
- Nominatim requires a valid `User-Agent` header (already set in `NominatimApi`).

---

## 7. API & Library References

- **OpenStreetMap Nominatim** — https://nominatim.openstreetmap.org (reverse geocoding). Data © OpenStreetMap contributors.
- **Retrofit** — https://square.github.io/retrofit/
- **Room** — https://developer.android.com/training/data-storage/room
- **Firebase Firestore** — https://firebase.google.com/docs/firestore
- **Google Play Services Location** — https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient
- **Google Maps Compose** — https://github.com/googlemaps/android-maps-compose
- **Jetpack Compose** — https://developer.android.com/jetpack/compose
- **Navigation Compose** — https://developer.android.com/jetpack/compose/navigation

---

## 8. Acknowledgement

AI tools (Claude / ChatGPT / Gemini) were used to assist with code explanations, debugging, and generating the e-Portfolio HTML. All application logic was understood, tested, and modified by the student.

---

## 9. e-Portfolio & VSR

- **e-Portfolio:** https://YOUR_USERNAME.github.io
- **Project 2 VSR:** (YouTube Unlisted link inside the e-Portfolio)
- **Project 1 VSR:** (YouTube Unlisted link inside the e-Portfolio)

---

## 10. License

This project is submitted for academic purposes (TM2213 Mobile Programming). Not intended for commercial use.

