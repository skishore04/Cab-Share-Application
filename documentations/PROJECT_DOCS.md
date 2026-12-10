# Cab-Share-Application — Project documentation

## Project overview

Cab-Share-Application is a carpooling and ride-sharing mobile platform implemented as an Android application. According to the repository structure and configuration (`README.md`, `app/build.gradle`), the system is designed around two main actors: **Riders** and **Drivers**. The application addresses urban transportation and ride coordination by allowing users to authenticate, manage profiles, interact with location-based services via Google Maps, and coordinate trips backed by Firebase infrastructure.

The system relies heavily on Firebase services (`app/build.gradle`) including Firebase Authentication (`com.google.firebase:firebase-auth`), Firebase Realtime Database / GeoFire integration (`app/src/main/java/com/example/mycabshare/Model/DriverGeoModel.java`), and Firebase Cloud Messaging (`com.example.mycabshare/Services/MyFirebaseMessagingService.java`) for real-time notifications and messaging. Network operations for routing and location-based directions are handled using Retrofit (`app/src/main/java/com/example/mycabshare/Remote/RetrofitClient.java`) interacting with Google APIs (`app/src/main/java/com/example/mycabshare/Remote/IGoogleAPI.java`).

The boundaries of the application are defined by its client-side Android activities and services. It produces interactive user interfaces for authentication (`LoginActivity.java`, `PhoneLoginActivity.java`), home dashboards (`HomeActivity.java`), and map-based trip management (`MapsActivity2.java`, `SearchActivity.java`, `FoundActivity.java`, `FinalActivity.java`). A concrete flow involves a user launching the app, authenticating via phone or other login methods, searching for available rides or drivers on an embedded Google Map view, initiating a trip, and finally completing and rating the journey.

## Contents

- [Project overview](#project-overview)
- [Core concepts](#core-concepts)
- [How the project is built](#how-the-project-is-built)
- [System architecture](#system-architecture)
- [How it works end to end](#how-it-works-end-to-end)
- [Data and state](#data-and-state)
- [Interfaces and integrations](#interfaces-and-integrations)
- [Design decisions and behavior](#design-decisions-and-behavior)
- [Implementation map](#implementation-map)
- [Source coverage](#source-coverage)

## Core concepts

To build a mental model of the Cab-Share-Application, several project-specific actors, entities, states, and data models must be understood as implemented in the source code:

### Actors and Entities

- **Driver**: Represented via data models such as `DriverInfoModel` (`app/src/main/java/com/example/mycabshare/Model/DriverInfoModel.java`) and `DriverGeoModel` (`app/src/main/java/com/example/mycabshare/Model/DriverGeoModel.java`). A driver entity maintains attributes such as first name, last name, phone number, avatar URL, rating, geographic key, and precise `GeoLocation` coordinates.
- **Rider / User**: Represented by user management entities and schemas (`User.java`, `TokenModel.java`), tracking authentication tokens and user phone numbers.
- **TokenModel**: Encapsulates push notification tokens (`TokenModel.java`), enabling remote communication via `MyFirebaseMessagingService`.

### States and Communication

- **Geospatial Tracking**: Drivers and their real-time locations are indexed using GeoFire references (`DriversLocation` references in `Common.java`), which allow the application to query nearby drivers relative to a rider's geographic position.
- **Remote Messaging**: Firebase Cloud Messaging (`MyFirebaseMessagingService.java`) handles background and foreground messages, translating remote data payloads into actionable user notifications via `Common.showNotification`.
- **API Integration**: Retrofit (`RetrofitClient.java`) provides REST communication capabilities, mapping query parameters for navigation and directions via `IGoogleAPI`.

The following table summarizes the core entities and their corresponding implementation paths:

| Entity / Concept | Purpose | Implementation Path |
| :--- | :--- | :--- |
| `DriverInfoModel` | Stores driver profile details (name, rating, avatar, phone). | `app/src/main/java/com/example/mycabshare/Model/DriverInfoModel.java` |
| `DriverGeoModel` | Binds driver identifiers, geographic locations, and info models. | `app/src/main/java/com/example/mycabshare/Model/DriverGeoModel.java` |
| `TokenModel` | Manages device registration tokens for push notifications. | `app/src/main/java/com/example/mycabshare/Model/TokenModel.java` |
| `MyFirebaseMessagingService` | Receives push messages and triggers notifications. | `app/src/main/java/com/example/mycabshare/Services/MyFirebaseMessagingService.java` |
| `IGoogleAPI` | Defines endpoints for fetching map directions. | `app/src/main/java/com/example/mycabshare/Remote/IGoogleAPI.java` |

## How the project is built

Cab-Share-Application is structured as an Android mobile application targeting API level 32 with a minimum SDK of 21 (`app/build.gradle`). The codebase is organized under the `com.example.mycabshare` package and is built using Gradle (`build.gradle`, `app/build.gradle`) with Google Play Services and Firebase integration plugins.

### Languages, Frameworks, and Key Dependencies

The project is implemented primarily in Java and leverages several prominent libraries and backend services:

- **Android SDK & Jetpack**: Core UI components, fragments, and activities (`AppCompatActivity`, `ConstraintLayout`, Navigation components).
- **Firebase Services**: Firebase Authentication (`com.google.firebase:firebase-auth`), Firebase Realtime Database (`com.google.firebase:firebase-database`), and Firebase Cloud Messaging (`com.google.firebase:firebase-messaging`) managed via `MyFirebaseMessagingService.java`.
- **Geospatial & Location Services**: Google Maps SDK (`com.google.android.gms.maps.SupportMapFragment`) and GeoFire for Android (`com.firebase.geofire.GeoFire`) to index and query driver locations (`DriverGeoModel.java`).
- **Networking**: Retrofit (`com.squareup.retrofit2:retrofit`) combined with Scalars and Gson converters (`RetrofitClient.java`) to communicate with Google APIs (`IGoogleAPI.java`).
- **Utility Libraries**: Glide (`com.github.bumptech.glide:glide`) for image loading and RxJava (`io.reactivex.rxjava2:rxjava`) for reactive operations.

### Entry Points and Module Wiring

The application execution begins at Android entry points defined in `app/src/main/AndroidManifest.xml` and launched via activities such as `MainActivity.java` and `LoginActivity.java`. Authentication flows branch into phone-based authentication (`PhoneLoginActivity.java`) or standard dashboard navigation (`HomeActivity.java`), while background push notifications are wired through `MyFirebaseMessagingService.java` which registers tokens and delegates incoming data payloads to helper utilities (`UserUtils.java`, `Common.java`).

| Directory / Path | Primary Responsibility |
| :--- | :--- |
| `app/src/main/java/com/example/mycabshare/` | Core application activities, common logic, and user session models. |
| `app/src/main/java/com/example/mycabshare/Model/` | Data schemas including `DriverGeoModel`, `DriverInfoModel`, and `TokenModel`. |
| `app/src/main/java/com/example/mycabshare/Remote/` | Retrofit client configuration (`RetrofitClient`) and endpoint definitions (`IGoogleAPI`). |
| `app/src/main/java/com/example/mycabshare/Services/` | Background services handling remote messaging (`MyFirebaseMessagingService`). |
| `app/src/main/res/` | Layout XML files, animations, fonts, and drawable assets. |

## System architecture

The runtime architecture of Cab-Share-Application consists of a client-side Android application communicating synchronously and asynchronously with external cloud services. Execution state and UI rendering reside entirely on the client mobile device, while user authentication, geospatial queries, and real-time messaging are coordinated via Firebase backend infrastructure and Google Maps platforms.

### Component Boundaries and Communication

- **Client Execution**: Activities (`MapsActivity2.java`, `HomeActivity.java`, `LoginActivity.java`) manage user interaction and local view states. Fused location providers and map fragments handle device positioning synchronously on the UI thread.
- **Asynchronous Messaging**: `MyFirebaseMessagingService` runs asynchronously in the background, intercepting remote messages (`RemoteMessage`) and invoking notification builders (`Common.showNotification`).
- **External Services**: Firebase Realtime Database and Auth act as external data persistence and security layers. Retrofit handles HTTP REST calls to Google APIs for directional routing data (`IGoogleAPI.java`).

```text
+-------------------------------------------------------------+
|                   Android Client Device                     | 
|                                                             | 
|  [Activities / UI] <---> [Fused Location / Maps Fragment]   | 
|          ^                           ^                      | 
|          |                           |                      | 
|  [MyFirebaseMessagingService]        | (Retrofit / REST)    | 
+----------|---------------------------|----------------------+ 
           |                           |                      
           v                           v                      
+---------------------+     +-------------------------+       
| Firebase Cloud      |     | Google Maps &           |       
| Messaging & Auth    |     | Directions API          |       
+---------------------+     +-------------------------+       
```

## How it works end to end

### Authentication and Initialization Flow

When a user launches the application, execution starts at `MainActivity.java`, which applies full-screen window flags and delays for a set duration before transitioning to `LoginActivity.java`. From the login interface, users can select phone-based authentication or standard sign-in routines. In `PhoneLoginActivity.java`, user credentials or phone tokens are validated and processed against Firebase Authentication.

### Geospatial Driver Search and Trip Coordination Flow

Once authenticated, users navigate through dashboards such as `HomeActivity.java` and map interfaces (`MapsActivity2.java`). The system coordinates trips through the following sequential phases:

1. **Location Tracking & Querying**: The device obtains location updates and queries nearby drivers using GeoFire references (`DriversLocation`) mapped through `DriverGeoModel.java` and `DriverInfoModel.java`.
2. **API Navigation Request**: Navigation and routing parameters are dispatched via Retrofit (`Common.getGoogleApi()`) using `IGoogleAPI` endpoints to fetch directional data.
3. **Trip Progression**: Users interact with intermediate states represented across activities like `FoundActivity.java` and `SearchActivity.java` before confirming trip completion.
4. **Completion and Notification**: Upon finishing a trip, users are directed to `FinalActivity.java` or completion screens where intents clear activity stacks (`finishAffinity()`), and background notifications are dispatched via `MyFirebaseMessagingService` and `Common.showNotification()` when remote payloads are received.

## Data and state

The Cab-Share-Application manages runtime data models, user profiles, and geospatial states centered on Android components interacting with Firebase and local storage. Information is consumed through user inputs during authentication, transformed into structured model objects, stored within Firebase Realtime Database and device state, and emitted via Firebase Cloud Messaging or navigation intents.

### Core Data Structures and Schemas

The project defines several entity models in `app/src/main/java/com/example/mycabshare/Model/`:-

- `DriverInfoModel.java`: Encapsulates driver profile properties, including `firstName`, `lastName`, `phoneNumber`, `avatar` (URL string), and `rating` (double).
- `DriverGeoModel.java`: Binds a driver's Firebase database key, exact `GeoLocation` coordinates, and an embedded `DriverInfoModel` instance.
- `TokenModel.java`: Holds device registration tokens (`token` string) used for targeting push notifications.
- `User.java`: Represents user records with `num` and `token` attributes.

| Data Model | Key Attributes | Implementation Path |
| :--- | :--- | :--- |
| `DriverInfoModel` | `firstName`, `lastName`, `phoneNumber`, `avatar`, `rating` | `app/src/main/java/com/example/mycabshare/Model/DriverInfoModel.java` |
| `DriverGeoModel` | `key`, `geoLocation`, `driverInfoModel` | `app/src/main/java/com/example/mycabshare/Model/DriverGeoModel.java` |
| `TokenModel` | `token` | `app/src/main/java/com/example/mycabshare/Model/TokenModel.java` |
| `User` | `num`, `token` | `app/src/main/java/com/example/mycabshare/User.java` |

### Lifecycle and Persistence Transitions

State transitions occur primarily through user authentication and service hooks. When a user authenticates via phone or other flows, their session state is managed by Firebase Authentication (`com.google.firebase.auth.FirebaseAuth`). When a token refreshes or a user logs in, `MyFirebaseMessagingService.java` intercepts the lifecycle event and updates the user token via `UserUtils.updateToken` if an authenticated user instance is present.

## Interfaces and integrations

Public boundaries in the application include Google Maps rendering, REST communication via Retrofit, Firebase Cloud Messaging, and Android Activity transitions.

### Google APIs and Retrofit Integration

The application communicates with Google APIs using Retrofit. `RetrofitClient.java` constructs singleton Retrofit instances configured with `ScalarsConverterFactory`, mapping endpoints defined in `IGoogleAPI.java`:

```java
public interface IGoogleAPI {
    @GET("maps/api/directions/json")
    Observable<String> getDirection(
        @Query("mode") String mode,
        @Query("transit_routing_preference") String transit_routing,
        @Query("origin") String from,
        @Query("destination") String to,
        @Query("key") String key
    );
}
```

### Firebase Cloud Messaging Integration

`MyFirebaseMessagingService.java` handles push notifications by extending `FirebaseMessagingService`. Incoming remote messages containing data payloads are extracted and rendered into local notifications using notification builders and channels defined in `Common.java`:

```java
@Override
public void onMessageReceived(@NonNull RemoteMessage remotemessage) {
    super.onMessageReceived(remotemessage);
    Map<String,String> dataRecv = remotemessage.getData();
    if(dataRecv != null)
    {
        Common.showNotification(this, new Random().nextInt(),
                dataRecv.get(Common.NOTI_TITLE),
                dataRecv.get(Common.NOTI_CONTENT),
                null);
    }
}
```

## Design decisions and behavior

Mechanisms observed in the codebase govern initialization sequences, UI animations, and notification management.

### Splash Screen and Activity Orchestration

`MainActivity.java` implements an initial entry point that hides the system status bar (`WindowManager.LayoutParams.FLAG_FULLSCREEN`) and applies up/right transition animations (`AnimationUtils.loadAnimation`) to text and image views before transitioning to subsequent views via a `Handler` delay.

### Notification Display Behavior

In `Common.java`, notification creation configures channel attributes (`NotificationChannel`) on Android versions supporting Oreo and above (`Build.VERSION_CODES.O`), ensuring that notification priorities and visual indicators (such as small and large icons) are correctly instantiated before dispatching through `NotificationManager`.

## Implementation map

Developers looking to inspect or extend the system should consult the following primary files and modules:

- `app/build.gradle`: Specifies project dependencies, including Firebase libraries, Retrofit converters, and Android SDK compile/target configurations (compileSdk 32, minSdk 21).
- `app/src/main/java/com/example/mycabshare/Common.java`: Centralizes application constants, base URLs (`https://googleapis.com`), and notification utility functions.
- `app/src/main/java/com/example/mycabshare/Services/MyFirebaseMessagingService.java`: Manages FCM token refreshes and incoming remote message handling.
- `app/src/main/java/com/example/mycabshare/Remote/RetrofitClient.java` and `IGoogleAPI.java`: Configure REST communication and Google Directions API endpoints.

## Source coverage

This documentation is based on 46 source files read at [5f85d3b659396b48adefa5d891a37fbeaefb535e](https://github.com/skishore04/Cab-Share-Application/tree/5f85d3b659396b48adefa5d891a37fbeaefb535e). The scan found 117 eligible paths and sampled their contents. Some files may be represented by excerpts.
