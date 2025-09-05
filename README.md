# Snapchat Replica

This project is a Java-based mobile application that replicates core Snapchat features, designed to help learn about mobile app development and building interactive UI/UX experiences. It is an old app that I have re-uploaded (originally from 2021)

<p align="center">
  <img src="https://img.icons8.com/?size=256&id=13679&format=png" alt="Java" height="100">
  <img src="https://img.icons8.com/?size=96&id=EgOU93v1DHjU&format=png" alt="Android Studio" height="100">
</p>

## Features
* User authentication (sign up and login)
* Capture and share photos (Snaps) with other users
* Snapchat-style UI with stories and ephemeral messages
* Basic backend handling using Java
* Simple notifications for new Snaps

## Requirements
* Java 11 or newer
* Android Studio (or compatible IDE)
* Gradle

### Install dependencies - handled via Gradle:
```bash
./gradlew build
```

## Usage
1. Clone the repo:
```
git clone https://github.com/deyanaaliyah/snapchat-replica.git
```
2. Open the project in Android Studio.
3. Run the app on an emulator or a physical Android device.
4. Sign up or log in and start sending Snaps : )

## Configuration
* `BackendServer.java` – Contains basic backend logic for handling users and Snaps. For production, replace with a secure database and API.
* `AppUI/` – Android XML layouts for app screens. Can be extended with custom themes.
* `Assets/` – Placeholder images and icons. Replace with real assets as needed.

## Note
This app is intended for learning and experimental purposes.
For production-grade apps, implement secure authentication, cloud storage, and proper data encryption.
