# Design Documentation
The design documentation page on our Github wiki serves as a comprehensive resource that delves into the intricacies of our project's design principles, architecture, and user interface guidelines. This page acts as a roadmap for developers, designers, and contributors, offering insights into the rationale behind design decisions, the overall structure of the system, and key design patterns employed. Whether you are a seasoned developer or a newcomer to the project, our design documentation page is your go-to reference for fostering collaboration, maintaining design consistency, and ultimately delivering a user-friendly and visually cohesive product.

## Dependencies and Plugins
### Plugins
#### App Grade File
- `com.android.application`
- `org.jetbrains.kotlin.android`
- `kotlin-parcelize`
- `com.google.gms.google-services`
- `com.diffplug.spotless version 6.23.3`
#### Project Gradle File
- `com.android.application version 8.2.0 (apply: false)`
- `com.android.library version 8.2.0 (apply: false)`
- `org.jetbrains.kotlin.android version 1.8.10 (apply: false)` 
- `com.google.gms.google-services version 4.4.0 (apply: false)`
### Dependencies
- `androidx.compose.runtime:runtime:1.0.0`
- `androidx.datastore:datastore-preferences:1.0.0`
- `androidx.lifecycle:lifecycle-livedata-ktx:2.3.1`
- `androidx.recyclerview:recyclerview:1.2.1`
- `androidx.datastore:datastore-preferences:1.0.0`
- `androidx.core:core-ktx:1.9.0`
- `androidx.activity:activity-compose:1.7.2`
- `platform("androidx.compose:compose-bom:2023.03.00")`
- `androidx.compose.ui:ui`
- `androidx.compose.ui:ui-graphics`
- `androidx.compose.ui:ui-tooling-preview`
- `androidx.compose.material:material`
- `androidx.compose.material3:material3`
- `androidx.navigation:navigation-compose:2.7.4`
- `androidx.navigation:navigation-common-ktx:2.7.5`
- `androidx.compose.material:material-icons-extended`
- `com.google.firebase:firebase-common-ktx:20.4.2`
- `com.google.firebase:firebase-auth-ktx:22.3.0`
- `junit:junit:4.13.2 (testImplementation)`
- `androidx.test.ext:junit:1.1.5 (androidTestImplementation)`
- `androidx.test.espresso:espresso-core:3.5.1 (androidTestImplementation)`
- `platform("androidx.compose:compose-bom:2023.03.00") (androidTestImplementation)`
- `androidx.compose.ui:ui-test-junit4 (androidTestImplementation)`
- `androidx.compose.ui:ui-tooling (debugImplementation)`
- `androidx.compose.ui:ui-test-manifest (debugImplementation)`


## App Startup
When the app first starts up, we initialize a `preferencesDataStore` called `dataStore`, `isDarkModeState` (`mutableStateOf boolean`), and an `authViewModelFactory`. When the app gets created, an `accountsViewModel` and a `transactionsViewModel` get initialized as `ViewModelProviders`, with their own view model factories being passed in, as well as `dataStore` for the `UserPreferencesRepository`. These are all used in various parts of the app. Once that's all done, the content is set to a `Surface` with our `MainScreen` (with all the ViewModels and mutable states passed into it).

From the user's point of view, when the app first starts up, the CJJ logo is displayed. We use a `LandingScreen` composable that we created to make it happen. We pass in a remembered mutableStateOf `true` that will become `false` once `LandingScreen` is done working. Once it becomes `false`, the real app reveals itself. In `LandingScreen`, we use a `LaunchedEffect` to delay mutable state boolean becoming `false`.

## Main Screen
Once 
