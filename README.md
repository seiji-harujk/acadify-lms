# Acadify

**Your classroom, wherever you go.**

Acadify is an offline-first Android learning management application developed by Group 10 as a final project for COMP401 and INTE401. The project brings course presentations, lecture discussions, practical activities, multimedia learning resources, and assessments together in a single mobile application, allowing students to learn at their own pace.

## Courses

- **Cloud Computing:** Containers and Containerization
- **Information Assurance and Security:** Metasploit Framework

## Features

- Structured course outlines and individual lessons
- Slide-by-slide presentations with detailed explanations and key takeaways
- Bookmarks, learning progress tracking, and resume learning
- Practical activity manuals and interactive quizzes with automatic scoring
- Demonstration video playback and supplementary YouTube links
- Light and dark themes
- Offline access to bundled materials; YouTube videos require internet access

## Technology stack

- Java and Android Studio
- Android WebView and AndroidX WebKit
- HTML, CSS, and JavaScript
- JSON-based learning content and local storage

## Submission files

- `Acadify.apk` — Installable Android application with the complete classroom learning materials.
- `Acadify-Source-Code.zip` — Complete Android Studio project, including bundled classroom learning materials.
- `README.md` — Project documentation, installation instructions, and source code information.

## Download and install the app

**Requirements:** An Android phone or tablet running Android 7.0 (Nougat) or later (minimum SDK 24), and sufficient free storage. The APK is for Android devices, not iOS.

1. Open the Google Drive submission folder and download `Acadify.apk` directly to your Android device. If Google Drive cannot preview the APK, use its Download option instead.
2. Once the download finishes, open the APK from the download notification or the Downloads folder in your device's file manager.
3. If Android asks for permission to install unknown apps, open the prompted Settings screen and allow installation from the specific app you are using (such as your browser or file manager). Only proceed if you trust the submitted APK.
4. Return to the installer and tap **Install**.
5. Once installation completes, tap **Open**, or launch **Acadify** from the app drawer. You may turn off the installation permission again afterward.
6. Select a course to begin learning. The bundled presentations, discussions, activities, quizzes, and demonstration videos can be accessed offline. Supplementary YouTube videos require an internet connection.

No account, Android Studio, or source code download is required to use the installed application.

**Installation note:** If an earlier beta APK was installed using a different signing key, Android may reject the update. If necessary, uninstall the beta before installing the final APK. Uninstalling the previous app will remove locally saved progress, bookmarks, and preferences.

## Source code and GitHub repository

**GitHub:** [https://github.com/seiji-harujk/acadify-lms](https://github.com/seiji-harujk/acadify-lms)

The public GitHub repository contains the application source code and sample learning data. The original classroom slides, detailed course content, activities, quizzes, and demonstration recordings are excluded from the public repository. The source code ZIP in the Google Drive submission includes these resources in `app/src/main/assets/classroom/` for academic evaluation.

## Run the source code locally

1. Download and extract `Acadify-Source-Code.zip` from the Google Drive submission folder. For the public sample edition, clone or download the GitHub repository instead.
2. Open the extracted project root (the folder containing `settings.gradle.kts`) in Android Studio.
3. Allow Gradle to sync and install any required SDK components. The current project uses Android SDK API 37 for compilation. Initial setup requires internet access.
4. Select an Android emulator or a connected Android device, then run the `app` configuration.
5. To preview the frontend in a browser, open `app/src/main/assets/index.html` using VS Code Live Server. Native Android features may not be available in the browser preview.

## Build the APK (optional)

In Android Studio, select **Build > Generate App Bundles or APKs > Generate APKs** (menu wording may vary). The debug APK is normally located at `app/build/outputs/apk/debug/app-debug.apk`.

To create a signed release APK, use **Build > Generate Signed App Bundle or APK > APK**, and sign with your own keystore. The original private release signing key and its passwords are not part of the source code submission. A locally rebuilt APK signed with a different key cannot replace the original installed release without uninstalling it first.

Distribute the complete classroom edition privately unless permission to share its contents publicly has been obtained.

## Group Members

- Agapito, Johannah
- Castro, Stephanie Lorraine
- Dampios, Cherry Mae
- Roca, Ashley
- Tobias, Jose Marie

## Learning materials and credits

Course content is based on the group's presentations, reporting discussions, exercise manuals, and quizzes. Supplementary videos remain attributed to their original creators. Original classroom materials are not included in the public source repository.
