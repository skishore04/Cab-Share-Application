# Cab-Share-Application — Project documentation

## Project overview

The **Cab-Share-Application** is a carpooling and ride-sharing mobile platform implemented as an Android application (`com.example.mycabshare`) targeting SDK 32 (`app/build.gradle`). According to project documentation and source structure (`README.md`), the ecosystem is designed around two primary application personas: **Riders** and **Drivers**. The system provides real-time ride tracking, user authentication, remote messaging notifications via Firebase Cloud Messaging, and mapping integrations via the Google Maps SDK and Google Directions API (`app/build.gradle`, `app/src/main/java/com/example/mycabshare/Remote/IGoogleAPI.java`).

The project addresses the problem of matching riders with nearby drivers, managing trip lifecycles from search and discovery to completion, and maintaining geolocation awareness. Users interact with the app via various activities ranging from initial splash screens (`MainActivity.java`), authentication flows (`LoginActivity.java`, `PhoneLoginActivity.java`), to map interfaces (`MapsActivity2.java`). Externally, the project interfaces with Firebase services (Firebase Authentication, Realtime Database, and Cloud Messaging) and Google Maps platform APIs (`app/build.gradle`, `app/google-services.json`).

Major capabilities observed in the codebase include:
- **User Authentication**: Supports phone number authentication via OTP (using `PinView` libraries in `PhoneLoginActivity.java`) and standard sign-in workflows.
- **Real-Time Geolocation Tracking**: Uses GeoFire data models (`DriverGeoModel.java`) and Google Play Services Location APIs to manage driver and rider spatial coordinates (`Common.java`).
- **Remote Notifications**: Handles incoming push notifications through `MyFirebaseMessagingService.java` to alert users of status updates or ride events.
- **Mapping & Routing**: Integrates Google Maps and Retrofit-based clients (`RetrofitClient.java`, `IGoogleAPI.java`) to fetch directional data and display routes or nearby drivers.

A concrete example illustrating the project workflow begins when a driver opens the app, authenticates, and updates their location. Concurrently, a rider launches the application, searches for nearby drivers displayed on a map interface (`MapsActivity2.java`), initiates a trip through `FoundActivity.java`, and concludes the journey at `FinalActivity.java` or `LastActivity.java` where the trip is marked complete.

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

To understand the runtime behavior of the Cab-Share-Application, it is necessary to define the domain-specific entities, models, and structural components implemented across the codebase.

### Actors and Entities

- **Driver**: A registered vehicle operator who shares location coordinates and receives ride requests. Drivers are represented in the database through models like `DriverInfoModel.java` and `DriverGeoModel.java`.
- **Rider**: A user searching for transportation, who interacts with map fragments and trip initiation activities (`FoundActivity.java`, `SearchActivity.java`).
- **User**: The baseline user entity defined in `User.java`, containing authentication identifiers (`num`) and messaging tokens (`token`).

### Data Models and State Management

The project relies on structured Plain Old Java Objects (POJOs) to map database state and network responses:

| Model Class | File Path | Primary Fields | Purpose |
| --- | --- | --- | --- |
| `DriverInfoModel` | `app/src/main/java/com/example/mycabshare/Model/DriverInfoModel.java` | `firstName`, `lastName`, `phoneNumber`, `avatar`, `rating` | Stores driver profile details and user feedback ratings. |
| `DriverGeoModel` | `app/src/main/java/com/example/mycabshare/Model/DriverGeoModel.java` | `key`, `geoLocation`, `DriverInfoModel` | Combines GeoFire location data with driver profile information. |
| `TokenModel` | `app/src/main/java/com/example/mycabshare/Model/TokenModel.java` | `token` | Encapsulates Firebase Cloud Messaging registration tokens. |
| `User` | `app/src/main/java/com/example/mycabshare/User.java` | `num`, `token` | Represents general user credentials and device tokens. |

### Communication and Networking Concepts

- **Retrofit Clients (`RetrofitClient.java`, `IGoogleAPI.java`)**: The system configures Retrofit with scalar and Gson converters to query external mapping endpoints, specifically requesting directions data from Google Maps APIs using RxJava observables and HTTP query parameters.
- **Firebase Messaging (`MyFirebaseMessagingService.java`)**: Manages token refreshes (`onNewToken`) and remote message reception (`onMessageReceived`), leveraging utility methods in `Common.java` to display high-priority system notifications with custom notification channels.
- **Callbacks (`IFirebaseDriverInfoListener.java`, `IFirebaseFailedListener.java`)**: Asynchronous event handling interfaces used when retrieving database entities, ensuring clean separation between data loading success and failure states.

## How the project is built

The **Cab-Share-Application** codebase is organized as an Android application module (`app`) targeting SDK 32 (`app/build.gradle`). Written primarily in Java, the project integrates Google Play Services, Firebase SDKs, and Square's Retrofit library for external HTTP and map routing requests.

### Languages, Frameworks, and Dependencies

The core dependency stack defined in `app/build.gradle` includes:
- **Android SDK & UI Components**: Targets compile SDK 32 and minimum SDK 21, employing AndroidX libraries, Material Design components, ConstraintLayout, and Navigation fragments (`activity_home.xml`, `content_home.xml`).
- **Firebase Services**: Utilizes Firebase Authentication, Realtime Database, and Firebase Cloud Messaging (`MyFirebaseMessagingService.java`, `RegisterActivity.java`) configured via `app/google-services.json` and the Google Services Gradle plugin (`build.gradle`).
- **Google Maps & Location**: Integrates Google Maps SDK and Location services to display map markers, process spatial positioning, and fetch directional routes via GeoFire dependencies.
- **Networking & Serialization**: Employs Retrofit 2 (`RetrofitClient.java`) coupled with `converter-scalars`, `converter-gson`, and RxJava 2 (`adapter-rxjava2`) to execute asynchronous API queries against Google Maps mapping endpoints (`IGoogleAPI.java`).
- **UI Utilities**: Incorporates third-party components like `PinView` (`com.chaos.view.PinView`) in `PhoneLoginActivity.java` for OTP input fields, and Glide for image handling.

### Directory Mapping and Entry Points

The source tree is rooted at `app/src/main/java/com/example/mycabshare/`, organized into functional packages:
- **`Model/`**: Contains Plain Old Java Objects (POJOs) mapping data models such as `DriverInfoModel.java`, `DriverGeoModel.java`, and `TokenModel.java`.
- **`Remote/`**: Houses network interface definitions (`IGoogleAPI.java`) and Retrofit connection initializers (`RetrofitClient.java`).
- **`Services/`**: Manages background messaging handlers via `MyFirebaseMessagingService.java`.
- **`Calback/`**: Defines asynchronous event listeners such as `IFirebaseDriverInfoListener.java` and `IFirebaseFailedListener.java`.
- **`Utils/`**: Contains helper routines like `UserUtils.java` for managing user state and database tokens.
- **Activities**: The root package contains top-level activities managing navigation flows, including `MainActivity.java`, `LoginActivity.java`, `PhoneLoginActivity.java`, `MapsActivity2.java`, `FoundActivity.java`, and `FinalActivity.java`.

## System architecture

The runtime environment of the Cab-Share-Application operates as a client-side Android application interacting synchronously and asynchronously with external cloud services. Execution state resides locally within Android Activity lifecycles, UI components, and cached memory, while persistent state and synchronization rely entirely on Firebase and Google platform APIs.

### Runtime Components and Boundaries

- **Client Application Layer**: Handles user interactions, local animations (`MainActivity.java`), input validation, and map rendering (`MapsActivity2.java`).
- **Location & Geolocation Tracking**: Executes background or foreground location updates using Google Play Services Location APIs and GeoFire structures.
- **Remote Cloud Services (External)**:
  - **Firebase Authentication & Realtime Database**: Stores user identities, authentication tokens, driver profiles, and spatial coordinates.
  - **Firebase Cloud Messaging (FCM)**: Delivers push notifications across devices via `MyFirebaseMessagingService.java`.
  - **Google Maps & Directions API**: Provides mapping tiles, marker overlays, and routing calculations fetched through `RetrofitClient.java` and `IGoogleAPI.java`.

```text
+-----------------------------------------------------------------------+
|                           Android Client App                          | 
|  [Activities / UI] ---> [Location / GeoFire] ---> [Retrofit Client]   | 
+-----------------------------------------------------------------------+
             |                             |                  |
             v                             v                  v
  [Firebase Auth / DB]          [Firebase Cloud Messaging]  [Google Maps API]
```

## How it works end to end

The execution flow of the Cab-Share-Application spans user discovery, authentication, geolocation tracking, and trip lifecycle management.

### Application Initialization and Authentication Flow

1. **Splash Screen**: Upon launch, `MainActivity.java` displays a full-screen layout (`activity_main.xml`) with animated UI elements (`upanimation.xml`, `right_animation.xml`) and transitions to `LoginActivity.java`.
2. **Authentication Options**: Users select either phone-based authentication or standard sign-in workflows. Phone sign-in uses `PhoneLoginActivity.java` with a `PinView` component to validate OTP codes.
3. **Token Management**: Upon successful registration or login, user tokens are registered via `MyFirebaseMessagingService.java` and saved to the Firebase Realtime Database using utility classes (`UserUtils.java`).

### Ride Discovery and Trip Lifecycle Trace

1. **Driver/Rider Interface**: Drivers and riders interact with map activities (`MapsActivity2.java`). The map initializes a Google Maps instance centered on coordinates (e.g., latitude `17.348382`, longitude `78.339812`) and plots marker options.
2. **Trip Initiation**: A rider initiates a request sequence, transitioning execution to `FoundActivity.java`. Within `FoundActivity.java`, clicking the trip button invokes an `Intent` targeting `FinalActivity.java`.
3. **Trip Completion**: `FinalActivity.java` renders the trip conclusion view (`activity_final.xml`). Selecting the exit view triggers an intent returning the user to `LoginActivity.java` while invoking `finishAffinity()` to clear the activity stack.

| Step | Trigger / Input | Processing Module | State Change / Output |
| --- | --- | --- | --- |
| 1. Launch | App start | `MainActivity.java` | Displays animated splash screen, transitions to `LoginActivity.java`. |
| 2. Authentication | Phone OTP / Credentials | `PhoneLoginActivity.java`, `RegisterActivity.java` | Authenticates via Firebase and registers FCM tokens (`TokenModel.java`). |
| 3. Mapping & Search | Map view load | `MapsActivity2.java` | Renders Google Map fragment, adds location markers (`DriverGeoModel.java`). |
| 4. Trip Processing | Trip button click | `FoundActivity.java` | Transitions application state to active trip processing. |
| 5. Completion | Exit / Finish action | `FinalActivity.java` | Displays completion view and resets activity stack via `finishAffinity()`. |

## Data and state

The Cab-Share-Application processes and persists user identity, push messaging tokens, driver spatial information, and directional mapping data. State transitions occur across Firebase services and local Android activities, coordinating between riders and drivers.

### Information Flow and Schemas

- **User and Authentication State**: Baseline user credentials are represented by `User.java`, which stores a phone/account number (`num`) and an active Firebase Cloud Messaging token (`token`). Driver profile details are defined in `DriverInfoModel.java`, maintaining `firstName`, `lastName`, `phoneNumber`, `avatar`, and `rating` fields.
- **Spatial and Location Data**: Driver positions are tracked using GeoFire models. `DriverGeoModel.java` combines a database record key, a GeoFire `GeoLocation` instance, and a nested `DriverInfoModel` to represent nearby active drivers on map interfaces.
- **Messaging Tokens**: Firebase Cloud Messaging registration tokens are encapsulated via `TokenModel.java` and synchronized back to remote reference storage using utility functions when refreshed.

| Model Class | Source Path | Primary Fields | Lifecycle & Persistence |
| --- | --- | --- | --- |
| `User` | `app/src/main/java/com/example/mycabshare/User.java` | `num`, `token` | Represents active session identity and notification dispatch targets. |
| `DriverInfoModel` | `app/src/main/java/com/example/mycabshare/Model/DriverInfoModel.java` | `firstName`, `lastName`, `phoneNumber`, `avatar`, `rating` | Stores persistent operator profile metadata in Firebase. |
| `DriverGeoModel` | `app/src/main/java/com/example/mycabshare/Model/DriverGeoModel.java` | `key`, `geoLocation`, `DriverInfoModel` | Maps real-time geospatial coordinates to driver entity profiles. |
| `TokenModel` | `app/src/main/java/com/example/mycabshare/Model/TokenModel.java` | `token` | Encapsulates push notification endpoints managed by FCM services. |

## Interfaces and integrations

External communications involve Google Maps platform APIs for spatial visualization and routing, alongside Firebase services for authentication, real-time database updates, and messaging.

### Public Boundaries and Network Endpoints

- **Google Maps and Directions API**: The application configures Retrofit clients via `RetrofitClient.java` using `Common.baseURL = "https://googleapis.com"`. `IGoogleAPI.java` defines network endpoints such as the directions query interface:

```java
@GET("maps/api/directions/json")
Observable<String> getDirection(
    @Query("mode") String mode,
    @Query("transit_routing_preference") String transit_routing,
    @Query("origin") String from,
    @Query("destination") String to,
    @Query("key") String key
);
```

- **Firebase Cloud Messaging**: Incoming push notifications are intercepted by `MyFirebaseMessagingService.java`. The service parses incoming payload data maps for `NOTI_TITLE` and `NOTI_CONTENT` keys and dispatches local notifications via `Common.showNotification`.

## Design decisions and behavior

- **Asynchronous Callbacks**: Data retrieval operations enforce decoupling through dedicated listener interfaces such as `IFirebaseDriverInfoListener.java` (`onDriverInfoLoadSuccess`) and `IFirebaseFailedListener.java` (`onFirebaseLoadFailed`), separating success and failure execution paths.
- **UI Animations and Feedback**: Startup flows and login activities employ explicit Android property and XML layout animations (`right_animation.xml`, `upanimation.xml`) managed via `AnimationUtils` within activities like `MainActivity.java` and `LoginActivity.java` to improve user experience during transitions.
- **Observed Limits**: The application targets Android SDK 32 with a minimum SDK of 21 (`app/build.gradle`). Explicit error handling is minimal across certain flow paths, falling back to basic toast messages upon login or registration failures.

## Implementation map

- `app/src/main/java/com/example/mycabshare/MainActivity.java`: Implements the initial splash screen, manages full-screen window flags, and orchestrates startup delays before navigation.
- `app/src/main/java/com/example/mycabshare/Common.java`: Provides global utility functions, constants for Firebase references (`TOKEN_REFERENCE`, `DRIVERS_LOCATION_REFERENCE`), notification channel builders, and Retrofit client initializers.
- `app/src/main/java/com/example/mycabshare/Remote/IGoogleAPI.java` & `RetrofitClient.java`: Define HTTP routing endpoints and singleton Retrofit configurations using scalar converters for map directions queries.
- `app/src/main/java/com/example/mycabshare/Services/MyFirebaseMessagingService.java`: Extends `FirebaseMessagingService` to capture FCM token updates and handle incoming remote push messages.

## Source coverage

This documentation is based on 46 source files read at [5f85d3b659396b48adefa5d891a37fbeaefb535e](https://github.com/skishore04/Cab-Share-Application/tree/5f85d3b659396b48adefa5d891a37fbeaefb535e). The scan found 117 eligible paths and sampled their contents. Some files may be represented by excerpts.
