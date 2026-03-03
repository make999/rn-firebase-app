# React Native Firebase App

A mobile app built with React Native (Expo) and Firebase backend.

## Features

- 🔐 **Firebase Authentication** - Email/password login and signup
- 📦 **Cloud Firestore** - Real-time database integration
- 🧭 **React Navigation** - Stack-based navigation
- 📱 **Cross-platform** - Works on iOS, Android, and Web

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- A Firebase project

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/rn-firebase-app.git
cd rn-firebase-app
```

2. Install dependencies:
```bash
npm install
```

3. Configure Firebase:
   - Create a project at [Firebase Console](https://console.firebase.google.com)
   - Enable Email/Password authentication
   - Create a Firestore database
   - Copy your Firebase config to `src/config/firebase.js`

4. Start the development server:
```bash
npm start
```

### Running the App

- **iOS Simulator:** Press `i` in the terminal
- **Android Emulator:** Press `a` in the terminal
- **Web Browser:** Press `w` in the terminal
- **Expo Go App:** Scan the QR code with your phone

## Project Structure

```
rn-firebase-app/
├── src/
│   ├── components/      # Reusable UI components
│   │   ├── Button.js
│   │   └── index.js
│   ├── config/          # Configuration files
│   │   └── firebase.js  # Firebase initialization
│   ├── hooks/           # Custom React hooks
│   │   └── useAuth.js   # Authentication hook
│   ├── navigation/      # Navigation setup
│   │   └── AppNavigator.js
│   └── screens/         # App screens
│       ├── HomeScreen.js
│       ├── LoginScreen.js
│       ├── SignupScreen.js
│       └── index.js
├── App.js               # Main app entry point
├── app.json             # Expo configuration
└── package.json         # Dependencies
```

## Firebase Setup

### Authentication
Enable Email/Password provider in Firebase Console > Authentication > Sign-in method.

### Firestore Rules
Apply these security rules in Firebase Console > Firestore > Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only read/write their own document
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Posts collection (example)
    match /posts/{postId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.authorId;
    }
  }
}
```

## Scripts

- `npm start` - Start Expo development server
- `npm run android` - Run on Android
- `npm run ios` - Run on iOS
- `npm run web` - Run in web browser

## Tech Stack

- **React Native** - Mobile framework
- **Expo** - Development platform
- **Firebase** - Backend services
  - Authentication
  - Cloud Firestore
- **React Navigation** - Navigation library

## License

MIT

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
