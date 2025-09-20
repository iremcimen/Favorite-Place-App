# Favorite Places App

A Flutter application that allows users to save and manage their favorite places with photos, locations, and interactive maps.

## Features

- 📸 *Photo Capture*: Take photos or select from gallery for each place
- 📍 *Location Services*: Automatically capture current location or select on map
- 🗺 *Interactive Maps*: View saved places on Google Maps
- 💾 *Local Storage*: All data stored locally using SQLite database
- 🎨 *Dark Theme*: Beautiful dark-themed UI with Google Fonts
- 📱 *Cross-Platform*: Works on Android, iOS, and other Flutter-supported platforms

## Screenshots

Add screenshots of your app here

## Technologies Used

- *Flutter*: UI framework for cross-platform development
- *Riverpod*: State management solution
- *SQLite*: Local database for storing places
- *Google Maps*: Interactive map integration
- *Location Services*: GPS location access
- *Image Picker*: Camera and gallery access
- *HTTP*: Network requests for geocoding

## Dependencies

yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  google_fonts: ^6.3.1
  uuid: ^4.5.1
  flutter_riverpod: ^3.0.0
  image_picker: ^1.2.0
  location: ^8.0.1
  http: ^1.5.0
  google_maps_flutter: ^2.13.1
  path_provider: ^2.1.5
  sqflite: ^2.4.2
  path: ^1.9.1


## Setup Instructions

### Prerequisites

1. Flutter SDK installed on your machine
2. Android Studio or VS Code with Flutter extensions
3. Android/iOS device or emulator

### Google Maps Setup

1. Get a Google Maps API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Enable the following APIs:

   - Maps SDK for Android/iOS
   - Geocoding API
   - Places API (optional)

3. Replace "Your Key" with your actual API key in:
   - lib/widgets/location_input.dart
   - lib/screens/places_detail.dart

### Installation

1. Clone the repository:

bash
git clone <your-repository-url>
cd favorite_places_app


2. Install dependencies:

bash
flutter pub get


3. Run the app:

bash
flutter run


## App Structure


lib/
├── main.dart                 # App entry point
├── models/
│   └── place.dart           # Place data model
├── providers/
│   └── user_places.dart     # State management for places
├── screens/
│   ├── places.dart          # Main places list screen
│   ├── add_place.dart       # Add new place screen
│   ├── places_detail.dart   # Place detail view
│   └── map.dart             # Map screen
└── widgets/
    ├── places_list.dart     # Places list widget
    ├── image_input.dart     # Image picker widget
    └── location_input.dart  # Location picker widget


## Key Features Implementation

### 1. Place Management

- Add new places with title, photo, and location
- View all saved places in a list
- Detailed view for each place

### 2. Image Handling

- Camera integration for taking photos
- Gallery selection for existing photos
- Images stored locally in app documents directory

### 3. Location Services

- GPS-based current location detection
- Map-based location selection
- Reverse geocoding for address resolution
- Google Maps integration for visualization

### 4. Data Persistence

- SQLite database for local storage
- Automatic data loading on app start
- Efficient state management with Riverpod



## Contributing

1. Fork the repository
2. Create a feature branch (git checkout -b feature/new-feature)
3. Commit your changes (git commit -am 'Add new feature')
4. Push to the branch (git push origin feature/new-feature)
5. Create a Pull Request

## Support

If you encounter any issues or have questions, please [create an issue](https://github.com/your-username/favorite_places_app/issues) on GitHub.

## Acknowledgments

- Flutter team for the amazing framework
- Google Maps for location services
- The Flutter community for helpful packages and resources