# Pothole Detector

An Android application that detects potholes and road hazards using device sensors (accelerometer) and GPS location data, with real-time data synchronization to Firebase.

## Features

- **Accelerometer Sensing**: Detects sudden vibrations and impacts that indicate potential potholes
- **GPS Location Tracking**: Records the precise location of detected potholes
- **Firebase Integration**: Real-time synchronization of detected potholes to Firebase Realtime Database
- **Material Design UI**: Modern Android UI with Jetpack Compose support
- **Permission Handling**: Proper Android permission management for location and sensors

## Tech Stack

- **Language**: Kotlin
- **Build System**: Gradle (Kotlin DSL)
- **Android Minimum SDK**: 23
- **Target SDK**: 34
- **Key Libraries**:
  - AndroidX Core, AppCompat, Material Design 3
  - Jetpack Compose 1.6.0
  - Google Play Services (Location)
  - Firebase Realtime Database
  - Google Mobile Services

## Project Structure

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/example/potholedetector/
│   │   │   ├── MainActivity.kt          # Main activity with sensor handling
│   │   │   └── ui/theme/                # UI theme configuration
│   │   ├── res/                         # Resources (layouts, drawables, colors)
│   │   └── AndroidManifest.xml          # App manifest
│   ├── test/                            # Unit tests
│   └── androidTest/                     # Instrumented tests
├── build.gradle.kts                     # App build configuration
└── proguard-rules.pro                   # ProGuard obfuscation rules
```

## Setup & Installation

### Prerequisites
- Android Studio (latest version)
- JDK 17 or higher
- Android SDK API level 34
- Firebase project configured with Realtime Database

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/rogerface/Pothole-Detector.git
   cd Pothole-Detector
   ```

2. **Open in Android Studio**
   - Open Android Studio
   - Select "Open an Existing Project"
   - Navigate to the cloned repository

3. **Configure Firebase**
   - Create a Firebase project at [firebase.google.com](https://firebase.google.com)
   - Download `google-services.json` from your Firebase console
   - Place it in the `app/` directory

4. **Build the project**
   ```bash
   ./gradlew build
   ```

5. **Run on device/emulator**
   ```bash
   ./gradlew installDebug
   ```

## How It Works

### Accelerometer Detection
The app uses the device's accelerometer to detect sudden vibrations and impacts:
- **Threshold**: 15.0 units (configurable)
- Vibrations exceeding the threshold trigger pothole detection
- Location is captured at the moment of detection

### GPS Location
- Uses Google Play Services for precise location data
- Requires `ACCESS_FINE_LOCATION` permission
- Location is requested when a pothole is detected

### Firebase Synchronization
- Detected potholes are uploaded to Firebase Realtime Database in real-time
- Data structure: `/potholes/{timestamp}/{latitude, longitude, severity}`
- Connection status is displayed via Toast notifications

## Permissions Required

Add these in `AndroidManifest.xml`:
- `android.permission.ACCESS_FINE_LOCATION`
- `android.permission.ACCESS_COARSE_LOCATION`
- `android.permission.INTERNET`

## Development

### Building from Command Line
```bash
# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease

# Run tests
./gradlew test
```

### Code Structure
- **MainActivity.kt**: Main activity implementing `SensorEventListener`
  - Initializes sensors and location services
  - Handles sensor events and detects vibrations
  - Uploads data to Firebase

## Dependencies

Key dependencies are managed in `app/build.gradle.kts`:
- AndroidX libraries (Core, AppCompat, Material)
- Jetpack Compose for modern UI
- Google Play Services for location
- Firebase for backend data storage

## Future Enhancements

- Machine learning model for improved pothole detection accuracy
- Offline storage with sync when online
- User reporting and rating system
- Map visualization of detected potholes
- Severity classification algorithm
- Push notifications for road hazards
- Community leaderboard

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Contact & Support

For issues, questions, or contributions, please visit:
- GitHub: [rogerface/Pothole-Detector](https://github.com/rogerface/Pothole-Detector)

## Acknowledgments

- Built with Kotlin and Android Jetpack
- Firebase for real-time data synchronization
- Google Play Services for location APIs