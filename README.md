# Location-Based Reminder App

A mobile app that reminds you when you get there. Save a place on the map, add reminders to it, and your phone notifies you when you arrive.

Built with React Native for COMP 4990 at the University of Windsor.

## Features

- **Arrival notifications:** get an alert when you come within 50 metres of a saved place.
- **Map and search:** find nearby places by name, or press and hold anywhere on the map to add a marker.
- **Markers:** name, pin, sort and delete your saved places.
- **Reminders:** add reminders to a marker, check them off, and sort or delete them.
- **Groups:** share markers and reminders with other people by adding them to a group.
- **Accounts:** register, log in, and change your email or password.
- **Light and dark themes**

## Screenshots

| Welcome | Search for a place | View it on the map |
| --- | --- | --- |
| <img src="screenshots/welcome.jpg" width="240" alt="Welcome screen with Login and Register buttons"> | <img src="screenshots/search.jpg" width="240" alt="Search results for Walmart with addresses and ratings"> | <img src="screenshots/map-result.jpg" width="240" alt="Map centred on the chosen Walmart"> |

| Add a marker | Add a reminder | Switch groups |
| --- | --- | --- |
| <img src="screenshots/add-marker.jpg" width="240" alt="Add Marker form below a pin on the map"> | <img src="screenshots/add-reminder.jpg" width="240" alt="Add Reminder form with a description field"> | <img src="screenshots/groups.jpg" width="240" alt="List of groups with a Create Group button"> |

## How it works

1. Markers for your current group are loaded from Supabase.
2. The app registers a 50 metre geofence around each marker with `expo-location`.
3. When you enter one, a background task sends a notification with `expo-notifications`.
4. Changing groups replaces the geofences with the new group's markers.

The geofencing code is in [`App.js`](location-based-reminder-app-main/App.js).

## Built with

- [React Native](https://reactnative.dev/) and [Expo](https://expo.dev/) (SDK 46)
- [Supabase](https://supabase.com/) for accounts and data
- Google Places API for search
- [Zustand](https://github.com/pmndrs/zustand) for state, and [NativeBase](https://nativebase.io/) for the interface

## Running it locally

You need Node.js, plus an Android or iOS device or emulator.

1. Clone the repository and open the app folder:

   ```bash
   git clone https://github.com/ConnorHames/LocationReminderApp-COMP4990.git
   cd LocationReminderApp-COMP4990/location-based-reminder-app-main
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. To use place search, add your own Google Maps API key, with the Places API enabled, after `&key=` in `src/components/bottomSheet/BottomSheetSearch.js`. Don't commit your key.

4. Start the development server:

   ```bash
   npm start
   ```

The app uses an older Expo SDK, so the current Expo Go app may not open it. If that happens, use a development build or an Expo Go version that supports SDK 46.

Allow location access all the time, and allow notifications. Arrival alerts need both.

## Contact

Connor Hames: hamesc@uwindsor.ca
