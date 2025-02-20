# Pet Adoption App

Welcome to the Pet Adoption App repository! This project aims to simplify and streamline the pet adoption process by connecting shelters, rescues, and potential adopters through a user-friendly platform.

## **Home Page:**

The Pet Adoption App is a mobile and web-based application designed to facilitate pet adoptions by allowing users to browse adoptable pets, submit applications, and communicate with shelters. The app prioritizes ease of use, accessibility, and efficiency.

## **Main Features:**
* Pet Listings – Browse available pets with photos, descriptions, and shelter details.
* Advanced Search & Filters – Find pets based on species, breed, age, location, and other criteria.
* Adoption Application – Submit adoption applications directly through the app.
* Messaging System – Communicate with shelters and rescues.
* Favorites – Save pets to revisit later.
* Notifications – Get updates on application status and new pet listings.

### **Installation Guide:**
This section provides instructions on how to install and set up the project for local development.

## Prerequisites:

Before setting up the project, ensure you have the following dependencies installed:

* Operating System: Windows / macOS / Linux
* Programming Language: Dart (via Flutter SDK)
* Framework: Flutter
* Package Manager: Flutter's built-in package manager (pub)
* Database System: Firebase (for backend and data storage)

## Additional Dependencies:

* Flutter SDK: Download Flutter
* Android Studio or VS Code (with Flutter and Dart plugins installed)
* Firebase CLI (for backend setup)

## Installation Steps

* Clone the Repository
git clone <(https://github.com/uprm-inso4101-2024-2025-s2/semester-project--uprm-pet-adoption.git)>
cd <project_directory>

* Install Flutter SDK and Dependencies

* Follow the Flutter installation guide:

Run the following command to check if Flutter is installed correctly:
`flutter doctor`
Install required dependencies:
`flutter pub get`
Set Up Environment Variables

* Create a .env file in the project root directory and configure Firebase keys and other necessary variables.

* Set Up Firebase (if applicable).

* Connect the Flutter app to Firebase by following the official Firebase setup guide.

* Ensure Firebase authentication and Firestore database are properly configured.

Run the Project
`flutter run`

Verify Installation
Run on a mobile emulator.

**3. Getting Started:**

This section provides a quick start guide for new users to get up and running with the project.
Project Overview
The project is a pet adoption app built using Flutter and Firebase. It aims to connect pet adopters with shelters and rescue organizations by providing detailed pet profiles, geolocation features, and a streamlined adoption process. 

Running the Project Locally

Follow these steps to set up and run the project:

* Ensure all dependencies are installed (Refer to Section 2: Installation Guide).

* Start the Development Server
   `flutter run`

* Access the Application

Open an Android/iOS emulator or connect a real device.

Sign up or log in using Firebase authentication.

Explore the available features such as pet browsing, filtering, and adoption requests.

# Project Structure  

## Directory Overview 

The **Pet Adoption App** follows a structured directory organization to ensure maintainability, modularity, and ease of development. Below is an overview of the key directories and files within the project:  

📂 android - Contains Android-specific project files

📂 fonts - Stores custom fonts and wallpaper assets

📂 images - Stores image assets used in the project

📂 ios - Contains iOS-specific project files

📂 lib - Main directory for Flutter application code

📂 linux - Linux-specific project files

📂 macos - macOS-specific project files

📂 test - Contains test files for navigation and other features

📂 web - Web-specific project files

📂 windows - Windows-specific project files

📄 .gitignore - Specifies files and directories to be ignored by Git

📄 .metadata - Metadata for Flutter project

📄 README.md - Documentation with basic project information

📄 analysis_options.yaml - Dart analysis configuration for linting

📄 devtools_options.yaml - Configuration for Flutter DevTools

📄 pubspec.lock - Dependency lock file to maintain package versions

📄 pubspec.yaml - Defines Flutter project dependencies and settings

## Explanation of Key Directories  

- **`lib/`** – This is the core directory where the main Dart code resides. All application logic and UI components are placed here.  
- **Platform-Specific Folders** – These include `android/`, `ios/`, `linux/`, `macos/`, `web/`, and `windows/`. They contain native code and configurations required for running the app on different platforms.  
- **`test/`** – This folder contains unit and widget tests to ensure code functionality and stability.  
- **Configuration Files** – These include `pubspec.yaml` for managing dependencies and `.gitignore` for excluding unnecessary files from version control. 



