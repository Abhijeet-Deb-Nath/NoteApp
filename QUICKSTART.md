# Quick Start Guide - 2107083 Note App

Get up and running with the iOS Note App in minutes!

## 📋 Prerequisites Checklist

Before you begin, ensure you have:

- [ ] **Xcode 14.0+** installed on your Mac
- [ ] **macOS Monterey (12.0)** or later
- [ ] **iOS 15.0+** device or simulator
- [ ] **Firebase account** (free tier is sufficient)
- [ ] **Internet connection** for Firebase setup
- [ ] **Git** installed (optional, for cloning)

## 🚀 5-Minute Setup

### Step 1: Get the Code (1 minute)

Choose one of the following methods:

**Option A: Clone Repository**
```bash
git clone <repository-url>
cd 2107083_note_app
```

**Option B: Download ZIP**
1. Download the project ZIP file
2. Extract to your desired location
3. Navigate to the project folder

### Step 2: Open Project in Xcode (30 seconds)

```bash
open 2107083_note_app.xcodeproj
```

Or:
1. Launch Xcode
2. Select "Open a project or file"
3. Navigate to `2107083_note_app.xcodeproj`
4. Click "Open"

### Step 3: Firebase Configuration (2 minutes)

#### 3.1 Create Firebase Project

1. Visit [Firebase Console](https://console.firebase.google.com/)
2. Click **"Add project"** or **"Create a project"**
3. Enter project name: `Note App 2107083` (or your choice)
4. Click **Continue**
5. Disable Google Analytics (optional for this app)
6. Click **Create project**
7. Wait for project creation (usually 10-20 seconds)

#### 3.2 Register iOS App

1. In Firebase Console, click the iOS icon (**</> icon**)
2. **Bundle ID**: Enter `com.yourname.2107083-note-app`
   - Find this in Xcode: Project Navigator → Select Project → General Tab → Bundle Identifier
   - Or use any unique identifier
3. **App nickname**: (Optional) "Note App"
4. **App Store ID**: Leave blank
5. Click **Register app**

#### 3.3 Download Configuration File

1. Click **Download GoogleService-Info.plist**
2. In Xcode, right-click on the `2107083_note_app` folder (blue folder icon)
3. Select **Add Files to "2107083_note_app"...**
4. Locate and select your downloaded `GoogleService-Info.plist`
5. **Important**: Check **"Copy items if needed"**
6. Ensure **"Add to targets"** includes `2107083_note_app`
7. Click **Add**

#### 3.4 Enable Firebase Services

**Enable Authentication:**
1. In Firebase Console, click **Authentication** in left sidebar
2. Click **Get started**
3. Click **Sign-in method** tab
4. Click **Email/Password**
5. Enable the first toggle (Email/Password)
6. Click **Save**

**Enable Firestore:**
1. In Firebase Console, click **Firestore Database** in left sidebar
2. Click **Create database**
3. Select **Start in test mode** (for development)
   - Test mode allows access for 30 days
4. Choose a location (select nearest to you)
5. Click **Enable**

#### 3.5 Configure Firestore Security Rules (Optional but Recommended)

1. In Firestore Database, click **Rules** tab
2. Replace default rules with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

3. Click **Publish**

### Step 4: Build and Run (1 minute)

1. In Xcode, select a simulator or connected device from the device menu (top left)
   - Recommended: **iPhone 14 Pro** or **iPhone 15 Pro** simulator
2. Press **`Cmd + R`** or click the **Play button** ▶️
3. Wait for build to complete (first build may take 2-3 minutes)
4. App launches automatically!

### Step 5: Create Your First Account (30 seconds)

1. App opens to the **Authentication screen**
2. Toggle to **"Sign Up"**
3. Enter email: `test@example.com`
4. Enter password: `password123` (6+ characters)
5. Tap **"Create Account"**
6. You're in! 🎉

## ✅ Verification Steps

After setup, verify everything works:

### Test Authentication
- [x] Sign up with a new account
- [x] Sign out from the profile menu
- [x] Sign in with the same credentials

### Test Note Creation
- [x] Tap the floating **"+"** button
- [x] Enter a title: "My First Note"
- [x] Enter content: "This is working!"
- [x] Tap **"Save"**
- [x] Note appears in the list

### Test Note Management
- [x] Tap on a note to edit it
- [x] Modify the content
- [x] Tap **"Update"**
- [x] Swipe left on a note
- [x] Tap **"Delete"** and confirm

### Test Search
- [x] Pull down on notes list to reveal search
- [x] Type part of a note title
- [x] Matching notes appear

## 🎯 Quick Usage Tips

### Creating Notes Faster
- The title field auto-focuses when adding a note
- Tab to move between title and content
- Use keyboard shortcuts: `Cmd + S` to save

### Managing Notes
- **Tap**: Open for editing
- **Swipe left**: Quick delete or edit
- **Long press**: Context menu with options

### Search Tips
- Search works on both title and content
- Search is case-insensitive
- Clear search to show all notes

## 🔧 Common Setup Issues & Solutions

### Issue 1: "GoogleService-Info.plist not found"

**Solution:**
- Verify file is in the project root, not just the folder
- Check file is added to app target: Select file → File Inspector → Target Membership

### Issue 2: "Module 'Firebase' not found"

**Solution:**
1. Go to **File → Packages → Reset Package Caches**
2. Wait for packages to resolve
3. Clean build folder: **Cmd + Shift + K**
4. Rebuild: **Cmd + R**

### Issue 3: Bundle Identifier Mismatch

**Solution:**
1. In Xcode, note your Bundle Identifier (General tab)
2. In Firebase Console, go to Project Settings
3. Ensure iOS app Bundle ID matches exactly
4. If mismatch, delete and re-register the app

### Issue 4: "Firebase App not configured"

**Solution:**
- Ensure `GoogleService-Info.plist` is properly added
- Check the file is in the root of the project
- Verify `FirebaseApp.configure()` is called in app initialization

### Issue 5: Authentication Error "Network Error"

**Solution:**
- Check internet connection
- Verify Email/Password is enabled in Firebase Console
- Try signing out of simulator's network settings and reconnecting

### Issue 6: Notes Not Appearing

**Solution:**
- Check Firestore is created and enabled
- Verify security rules allow user access
- Check Firebase Console → Firestore → Data to see if notes are stored
- Ensure you're signed in with an account

### Issue 7: Build Takes Very Long

**Solution:**
1. First build is always slower (downloading packages)
2. Subsequent builds are much faster
3. Use simulator instead of device for faster iterations
4. Close other apps to free up system resources

## 📱 Running on Physical Device

To run on your iPhone or iPad:

1. **Connect Device**
   - Connect your iOS device via USB
   - Unlock the device
   - Trust your Mac if prompted

2. **Sign App**
   - Select your device in Xcode device menu
   - In Project Settings → Signing & Capabilities
   - Select your Apple ID team
   - Xcode will automatically provision the app

3. **Trust Developer**
   - After first install, go to Settings → General → VPN & Device Management
   - Trust your developer certificate

4. **Run**
   - Press **Cmd + R**
   - App installs and launches on your device

## 🌐 Firebase Console Quick Links

Useful Firebase Console pages:

- **Dashboard**: Overview and quotas
  - [console.firebase.google.com](https://console.firebase.google.com)

- **Authentication**: View users and sign-in methods
  - Console → Authentication → Users

- **Firestore**: View and manage note data
  - Console → Firestore Database → Data

- **Usage**: Monitor your app usage
  - Console → Usage and billing

## 🔑 Test Accounts

For testing purposes, create multiple accounts:

```
Account 1: alice@test.com / password123
Account 2: bob@test.com / password123
```

Each account has separate notes (data isolation).

## 📊 Development Workflow

### Typical Development Cycle

1. **Make Code Changes**
   - Edit Swift files in Xcode

2. **Build & Test**
   ```
   Cmd + R     # Build and run
   Cmd + U     # Run tests
   Cmd + B     # Build only
   ```

3. **Debug**
   - Set breakpoints by clicking line numbers
   - Use debugger console for Firebase logs

4. **Clean Build** (if issues)
   ```
   Cmd + Shift + K     # Clean
   Cmd + R             # Rebuild
   ```

## 📚 Next Steps

Now that you're set up:

1. **Explore the Code**
   - [AuthViewModel.swift](2107083_note_app/AuthViewModel.swift) - Authentication logic
   - [NoteViewModel.swift](2107083_note_app/NoteViewModel.swift) - Note data management
   - [ContentView.swift](2107083_note_app/ContentView.swift) - Main UI

2. **Customize**
   - Change app colors in Asset Catalog
   - Modify UI layouts in SwiftUI views
   - Add new features based on architecture

3. **Read Full Documentation**
   - See [README.md](README.md) for detailed architecture
   - Review Firebase documentation for advanced features

## 💡 Pro Tips

1. **Use Simulator Shortcuts**
   - `Cmd + Shift + H`: Home button
   - `Cmd + K`: Toggle software keyboard
   - `Cmd + L`: Toggle appearance (Dark/Light mode)

2. **Firebase Debugging**
   - Check Xcode console for Firebase logs
   - Use Firebase Console to verify data
   - Enable debug logging if needed

3. **Faster Development**
   - Use SwiftUI previews for quick UI iterations
   - Test on simulator before device
   - Keep Firebase Console open for data inspection

4. **Version Control**
   - Commit `GoogleService-Info.plist` to private repos only
   - Add to `.gitignore` for public repos
   - Use environment-specific config files

## 🆘 Still Having Issues?

1. **Check Xcode Console**
   - Look for error messages
   - Firebase errors are usually descriptive

2. **Verify Firebase Setup**
   - Authentication enabled
   - Firestore created
   - Security rules configured

3. **Clean and Rebuild**
   - Reset package caches
   - Clean build folder
   - Restart Xcode

4. **Check Firebase Status**
   - [Firebase Status Dashboard](https://status.firebase.google.com/)
   - Verify services are operational

5. **Review Full Documentation**
   - See [README.md](README.md) for troubleshooting section
   - Check Firebase documentation

## ✨ You're Ready!

Congratulations! Your Note App is now running. Start creating notes and explore the codebase to understand the architecture.

---

**Need Help?** Check the full [README.md](README.md) or review Firebase documentation.

**Happy Coding!** 🚀
