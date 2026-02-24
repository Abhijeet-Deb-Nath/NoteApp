# 2107083 Note App

A secure, cloud-synced note-taking application for iOS built with SwiftUI and Firebase.

## 📱 Overview

This iOS application provides a clean and intuitive interface for creating, managing, and organizing personal notes. All notes are securely stored in Firebase Firestore and are associated with individual user accounts, ensuring privacy and data persistence across devices.

## ✨ Features

### Authentication
- **User Registration**: Create a new account with email and password
- **Secure Sign In**: Access your notes from any device
- **Session Management**: Automatic authentication state handling
- **Sign Out**: Securely log out when needed

### Note Management
- **Create Notes**: Quick note creation with title and content
- **Edit Notes**: Update existing notes seamlessly
- **Delete Notes**: Remove notes with confirmation dialog
- **Real-time Sync**: Notes automatically sync across all your devices
- **Timestamp Tracking**: Automatic creation timestamp for each note

### User Interface
- **Search Functionality**: Quickly find notes by searching title or content
- **Empty State**: Helpful guidance when no notes exist
- **Swipe Actions**: Intuitive swipe-to-delete and swipe-to-edit gestures
- **Context Menu**: Long-press to access edit and delete options
- **Responsive Design**: Optimized for all iOS device sizes
- **Dark Mode Support**: Automatic adaptation to system appearance

### Data Security
- **Firebase Authentication**: Industry-standard security
- **User-Scoped Data**: Notes are private to each user account
- **Cloud Backup**: Notes are safely stored in the cloud

## 🏗️ Architecture

The app follows the **MVVM (Model-View-ViewModel)** architecture pattern:

### Project Structure
```
2107083_note_app/
├── _107083_note_appApp.swift     # App entry point with Firebase configuration
├── Models/
│   └── NoteViewModel.swift       # Note model and Firestore manager
├── Views/
│   ├── AuthView.swift            # Authentication UI
│   ├── ContentView.swift         # Main notes list view
│   └── AddNoteView.swift         # Note creation/editing view
├── ViewModels/
│   └── AuthViewModel.swift       # Authentication state management
└── Resources/
    └── GoogleService-Info.plist  # Firebase configuration
```

### Key Components

#### Models
- **Note**: Represents a note with id, title, content, and timestamp
- **FirestoreManager**: Handles all Firestore operations (CRUD)

#### ViewModels
- **AuthViewModel**: Manages user authentication state and operations
- **FirestoreManager**: Manages notes data and Firebase Firestore interactions

#### Views
- **AuthView**: Login and registration interface
- **ContentView**: Main notes list with search and actions
- **AddNoteView**: Form for creating or editing notes
- **NoteCardView**: Individual note display component

## 🛠️ Technologies & Frameworks

### Core Technologies
- **SwiftUI**: Modern declarative UI framework
- **Swift**: Version 5.0+
- **Xcode**: Version 14.0 or later

### Firebase Services
- **Firebase Authentication**: User management and authentication
- **Cloud Firestore**: NoSQL cloud database for storing notes
- **Firebase iOS SDK**: Version 9.6.0

### Swift Package Dependencies
- firebase-ios-sdk (v9.6.0)
- GoogleUtilities
- GoogleDataTransport
- gRPC
- Promises

## 📋 Requirements

- **iOS**: 15.0 or later
- **Xcode**: 14.0 or later
- **macOS**: Monterey (12.0) or later for development
- **Firebase Account**: Free Firebase account required
- **Internet Connection**: Required for authentication and data sync

## 🚀 Getting Started

For detailed setup instructions, see [QUICKSTART.md](QUICKSTART.md).

### Quick Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd 2107083_note_app
   ```

2. **Open in Xcode**
   ```bash
   open 2107083_note_app.xcodeproj
   ```

3. **Configure Firebase**
   - Add your `GoogleService-Info.plist` file to the project
   - Enable Authentication and Firestore in Firebase Console

4. **Build and Run**
   - Select your target device or simulator
   - Press `Cmd + R` to build and run

## 🔧 Configuration

### Firebase Setup

1. **Create Firebase Project**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or select existing one

2. **Register iOS App**
   - Add an iOS app to your Firebase project
   - Use bundle identifier: `com.yourcompany.2107083-note-app`
   - Download `GoogleService-Info.plist`

3. **Enable Services**
   - **Authentication**: Enable Email/Password sign-in method
   - **Firestore Database**: Create database in production or test mode

4. **Firestore Security Rules**
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

### Firestore Data Structure

```
users/
  └── {userId}/
      └── notes/
          └── {noteId}/
              ├── title: String
              ├── content: String
              └── createdAt: Timestamp
```

## 📖 Usage Guide

### Creating Your First Note

1. **Sign Up/Sign In**
   - Launch the app
   - Create an account or sign in with existing credentials

2. **Add a Note**
   - Tap the floating "+" button
   - Enter a title (required)
   - Add content (optional)
   - Tap "Save"

3. **Edit a Note**
   - Tap on any note card
   - Modify title or content
   - Tap "Update"

4. **Delete a Note**
   - Swipe left on a note
   - Tap "Delete"
   - Confirm deletion

5. **Search Notes**
   - Pull down on the notes list to reveal search bar
   - Type to search through titles and content

## 🔒 Security & Privacy

- All notes are user-scoped and private
- Firebase Authentication ensures secure access
- Firestore security rules prevent unauthorized access
- No data is shared with third parties
- All communication is encrypted in transit

## 🐛 Troubleshooting

### Common Issues

**Build Errors**
- Ensure all Swift packages are resolved
- Clean build folder: `Cmd + Shift + K`
- Reset package cache: File → Packages → Reset Package Caches

**Firebase Configuration**
- Verify `GoogleService-Info.plist` is in the project
- Check bundle identifier matches Firebase console
- Ensure Firebase services are enabled

**Authentication Errors**
- Verify email/password authentication is enabled in Firebase
- Check internet connection
- Review Firebase Authentication console for error logs

**Notes Not Syncing**
- Check internet connection
- Verify Firestore database is created
- Review Firestore security rules
- Check Firebase console for quota limits

## 📝 Testing

### Unit Tests
```bash
Cmd + U
```

Test files are located in:
- `2107083_note_appTests/`
- `2107083_note_appUITests/`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## 📄 License

This project is created as an educational assignment (Student ID: 2107083).

## 📧 Contact & Support

For questions, issues, or suggestions, please contact the development team or create an issue in the repository.

## 🎯 Future Enhancements

Potential features for future releases:
- [ ] Note categories and tags
- [ ] Rich text formatting
- [ ] Image attachments
- [ ] Note sharing functionality
- [ ] Offline mode with sync
- [ ] Note export (PDF, Text)
- [ ] Widget support
- [ ] iCloud sync option
- [ ] Biometric authentication
- [ ] Note templates

## 🙏 Acknowledgments

- Firebase for backend infrastructure
- SwiftUI for modern iOS development
- Apple Developer Documentation

---

**Version**: 1.0.0  
**Last Updated**: February 2026  
**Student ID**: 2107083
