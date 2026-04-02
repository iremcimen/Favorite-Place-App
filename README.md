# Favorite Place App

A simple Flutter app that allows users to save and manage their favorite places with photos and locations.

## Features

- Add new favorite places with a title, photo, and location
- Capture a photo or choose one from the gallery
- Select a location using current GPS or an interactive map
- View saved places later with their details
- Built with Flutter and Dart

## Screens Used in the Project

- `main.dart` → app entry point
- `places.dart` → main places list screen
- `add_place.dart` → screen for adding a new place
- `places_detail.dart` → detailed view of a saved place
- `map.dart` → map screen for selecting and viewing locations
- `places_list.dart` → displays the list of saved places
- `image_input.dart` → handles image selection
- `location_input.dart` → handles location picking
- `place.dart` → place data model
- `user_places.dart` → manages saved places state

## How It Works

The app starts with the main places screen.  
When the user adds a new place, they can enter a title, attach a photo, and choose a location either from their current GPS or on the map.  
The saved place is then shown in the places list and can be viewed later in detail.

## Technologies

- Flutter
- Dart
- flutter_riverpod
- SQLite
- Google Maps
- image_picker
- location
- http

## Getting Started

To run this project locally:

```bash
git clone https://github.com/iremcimen/Favorite-Place-App.git
cd Favorite-Place-App
flutter pub get
flutter run
