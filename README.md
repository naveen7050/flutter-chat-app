# Chat App

A real-time cross-platform chat application built with Flutter and Firebase. Users can register with a profile photo, exchange messages in real time, and receive push notifications via Firebase Cloud Messaging and Cloud Functions.

## Features

- **Email & Password Authentication**: Sign up and log in using Firebase Authentication (`firebase_auth`).
- **Profile Picture Upload**: Capture a photo with the camera or pick one from the gallery (`image_picker`), then store it in Firebase Storage (`user-images/{uid}.jpg`).
- **Real-Time Messaging**: Stream and send chat messages in real time using Cloud Firestore (`chat` collection ordered by `createdAt`).
- **Grouped Message Bubbles**: Consecutive messages from the same sender are grouped visually, displaying the sender's avatar and username on the first message in each sequence.
- **Push Notifications**: Subscribes authenticated users to the `chat` Firebase Cloud Messaging (FCM) topic and triggers notifications automatically via a Firestore-triggered Cloud Function (`onDocumentCreated`).
- **Auth State Navigation**: Automatically routes between `SplashScreen`, `AuthScreen`, and `ChatScreen` based on `FirebaseAuth.instance.authStateChanges()`.

## Tech Stack

- **Frontend**: Flutter (Dart SDK `^3.7.0`), Material Design
- **Backend & Services**:
  - `firebase_core` (`^3.13.1`)
  - `firebase_auth` (`^5.5.4`)
  - `cloud_firestore` (`^5.6.9`)
  - `firebase_storage` (`^12.4.6`)
  - `firebase_messaging` (`^15.2.7`)
- **Utilities**: `image_picker` (`^1.1.2`), `cupertino_icons` (`^1.0.8`), `flutter_launcher_icons` (`^0.14.4`)
- **Cloud Functions**: Node.js 20, `firebase-functions` (`^4.4.1`), `firebase-admin` (`^11.0.0`)

## Project Structure

```text
chat_app/
├── assets/
│   └── images/
│       └── chat.png                 # App logo and launcher icon asset
├── functions/
│   ├── index.js                     # Cloud Function sending FCM notifications on new chat docs
│   └── package.json                 # Node.js 20 Cloud Functions dependencies
├── lib/
│   ├── screen/
│   │   ├── auth_Screen.dart         # Login & signup screen with profile image & username
│   │   └── chat_screen.dart         # Main chat screen, sign-out action, & FCM topic setup
│   ├── widgets/
│   │   ├── chat_messages.dart       # Real-time Firestore message stream & list
│   │   ├── image_picker.dart        # Camera/gallery image picker bottom sheet
│   │   ├── message_bubble.dart      # First/next message bubble UI
│   │   └── new_messages.dart        # Message input bar & Firestore message submission
│   ├── firebase_options.dart        # FlutterFire configuration (Android & iOS)
│   ├── main.dart                    # App entry point, theme, & auth state stream
│   └── splash_screen.dart           # Loading splash screen
├── firebase.json                    # FlutterFire & Firebase Functions configuration
└── pubspec.yaml                     # Flutter dependencies & asset configuration
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.7.0`)
- [Firebase CLI](https://firebase.google.com/docs/cli) and [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/)
- [Node.js 20](https://nodejs.org/) (for Firebase Cloud Functions)
- An active Firebase project with **Authentication** (Email/Password), **Cloud Firestore**, **Firebase Storage**, **Cloud Messaging**, and **Cloud Functions** enabled

### Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/naveen7050/flutter-chat-app.git
   cd flutter-chat-app
   ```

2. **Install Flutter dependencies:**

   ```bash
   flutter pub get
   ```

3. **Configure Firebase (if using your own Firebase project):**

   ```bash
   flutterfire configure
   ```

   This updates `lib/firebase_options.dart` and platform config files (`android/app/google-services.json`, iOS config).

4. **Install and deploy Cloud Functions:**

   ```bash
   cd functions
   npm install
   firebase deploy --only functions
   ```

5. **Run the Flutter app:**

   ```bash
   flutter run
   ```

## Firestore & Storage Structure

- **`user/{uid}`**: Stores `email`, `username`, and `image_url` for each registered user.
- **`chat/{messageId}`**: Stores `text`, `createdAt`, `userId`, `username`, and `image_url` for each message.
- **Storage `user-images/{uid}.jpg`**: Stores the user's uploaded profile image.
