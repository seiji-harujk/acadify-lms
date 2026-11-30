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

## Run locally

1. Clone or fork this repository.
2. Open the project root in Android Studio and sync Gradle.
3. Select an Android emulator or connected Android device and run the `app` configuration.
4. To preview the frontend in a browser, open `app/src/main/assets/index.html` using VS Code Live Server.

The public repository uses sample learning data. The original classroom slides, detailed course content, activity materials, quizzes, and demonstration recordings are kept in `app/src/main/assets/classroom/` locally and are excluded from version control. Authorized group members can obtain these files privately to build the complete classroom edition. The public preview may not include every learning resource.

## Build the APK

In Android Studio, select **Build > Generate App Bundles or APKs > Generate APKs** (menu wording may vary). The debug APK is normally located at `app/build/outputs/apk/debug/app-debug.apk`. Install it on an Android device to test the build. Distribute the classroom APK privately unless permission to share its contents publicly has been obtained.

## Group Members

- Agapito, Johannah
- Castro, Stephanie Lorraine
- Dampios, Cherry Mae
- Roca, Ashley
- Tobias, Jose Marie

## Learning materials and credits

Course content is based on the group's presentations, reporting discussions, exercise manuals, and quizzes. Supplementary videos remain attributed to their original creators. Original classroom materials are not included in the public source repository.
