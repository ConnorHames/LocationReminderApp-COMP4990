# Location Based Reminder App

Welcome to the Location Based Reminder App! This app helps you set reminders based on your location, ensuring you never forget important tasks when you are at specific places.

## Features

- **Location-Based Reminders**: Get a notification when you arrive within 50 metres of a saved location.
- **User Authentication**: Secure login and registration process to keep your data safe.
- **Map Integration**: View locations on an interactive map for easy reminder setting.
- **Location Search Functionality**: Find specific places and set reminders directly from the map.
- **Custom Marker Creation**: Add markers with custom names to keep track of locations.
- **Interactive Marker Management**: Add, edit, and remove location markers effortlessly.
- **Reminder History and Editing**: Keep track of reminders and update them as needed.
- **Test Location Marker**: View example markers placed on the map.
- **Reminder Sorting Options**: Organize reminders alphabetically, by completion status, or most recent.
- **Adding New Reminders**: Easily add new location-based reminders from the input screen.
- **Search and Select Reminder Locations**: Efficiently locate destinations before setting a reminder.
- **Easy to Use Interface**: Simple and intuitive design for a seamless user experience.

## 📸 Screenshots

<table>
  <tr>
    <td><b>Welcome Screen</b></td>
    <td><b>Map View</b></td>
    <td><b>Reminder Settings</b></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/04361bd0-1081-4f2e-846e-7877eaeeadb1" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/f1ed4b4a-5d9a-43ea-8a9f-31d61a9fb310" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/bd0b4e7b-80aa-476a-b17e-f795f3bb5e27" width="100%" /></td>
  </tr>
  <tr>
    <td><b>Location Search Example</b></td>
    <td><b>Search Results for Walmart</b></td>
    <td><b>Adding a Custom Marker</b></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/9e2eb25c-190a-42eb-b2aa-a75f72a3cfb5" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/8482aaf4-5aed-4c94-9ef2-d12fc418ee58" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/ecb965db-3c7f-4e22-bb9b-b147867b8185" width="100%" /></td>
  </tr>
  <tr>
    <td><b>Custom Marker Successfully Added</b></td>
    <td><b>Reminder History & Editing</b></td>
    <td><b>Test Location Marker Example</b></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/e206ad12-4839-4019-b675-822bdd5f7f11" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/d5246804-8e45-4fd8-b5d6-14019a288a4a" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/1363bfbf-8a9d-4c65-b418-34a0ef2e1eb5" width="100%" /></td>
  </tr>
  <tr>
    <td><b>Reminder Sorting Options</b></td>
    <td><b>Adding a New Reminder</b></td>
    <td><b>Search & Select Reminder Location</b></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/4f0866b4-e36d-441c-a58d-72dcccc18429" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/750887f5-ff0e-414f-84f8-e376a77e9097" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/a1b94f84-1444-46ff-a139-c13fe1b2281b" width="100%" /></td>
  </tr>
</table>

### Installation

Since the app has not been deployed to an app store, you can run it locally by following these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/ConnorHames/LocationReminderApp-COMP4990.git
   ```

2. Navigate to the app folder:

   ```bash
   cd LocationReminderApp-COMP4990/location-based-reminder-app-main
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. To use location search, add your own Google Maps API key, with the Places API enabled, after `&key=` in `src/components/bottomSheet/BottomSheetSearch.js`. Don't commit your key.

5. Start the development server:

   ```bash
   npm start
   ```

### Usage

1.  Login/Register: Use the login or register buttons to access your account.

2.  Set Reminders: Navigate to the reminder settings screen and input the location and task details.

3.  Manage Reminders: View, edit, or delete your reminders from the reminder management screen.

4.  Search Locations: Find locations using the integrated search functionality before setting reminders.

5.  Organize Reminders: Sort reminders alphabetically, by completion status, or most recently added.

### Contributing
Contributions are welcome! Please follow these steps to contribute:

1.  Fork the repository.

2.  Create a new branch (git checkout -b feature-branch).

3.  Make your changes and commit them (git commit -m 'Add new feature').

4.  Push to the branch (git push origin feature-branch).

5.  Open a pull request.

### Contact
For any questions or feedback, please contact Connor Hames at hamesc@uwindsor.ca.
