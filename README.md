# InstaArchive

<p align="center">
  <img src="assets/instaarchive-icon.png" alt="InstaArchive Android app icon" width="168" />
</p>

<p align="center">
  <strong>View your Instagram data export on Android.</strong><br />
  Import your Instagram information ZIP and browse the profile, media, messages, connections, and activity saved in your export.
</p>

<p align="center">
  <a href="https://github.com/codingyaari/InstaArchive/releases/latest">Download the latest Android APK</a>
  ·
  <a href="https://github.com/codingyaari/InstaArchive/archive/refs/heads/main.zip">Download source ZIP</a>
</p>

![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
[![License](https://img.shields.io/github/license/codingyaari/InstaArchive)](LICENSE)

InstaArchive is an **Instagram archive viewer for Android**. It helps you read the information you already downloaded from Instagram by importing the ZIP export into the app. You do not need to sign in to Instagram or provide your Instagram password.

## What you can view

The app reads the folders and HTML records in the selected export. Available screens depend on which records are present in that ZIP.

- **Profile:** profile details, links, and saved profile history.
- **Connections:** followers, following, blocked accounts, close friends, and other connection lists included in the export.
- **Messages:** conversations, message text, sender details, and timestamps available in the archive.
- **Posts, reels, and stories:** exported media and its available captions, dates, and interaction details.
- **Saved and archived content:** saved posts, music, collections, archived posts, reposts, and recently deleted content when present.
- **Activity:** comments, story interactions, searches, profile and login activity, and insights records included in the export.
- **Search and original records:** find entries in supported lists and open the source HTML record when available.

## How to use InstaArchive

1. Request and download your Instagram information as a ZIP archive.
2. Open InstaArchive on Android and tap **Select ZIP file**.
3. Choose the downloaded ZIP and let InstaArchive prepare the archive.
4. Browse the sections that match the information included in your export.

InstaArchive reads the ZIP's internal folder structure, so the drive or folder where the ZIP was downloaded does not need to match a preset path.

## Download

- **Android APK:** [GitHub Releases](https://github.com/codingyaari/InstaArchive/releases/latest)
- **Repository source ZIP:** [Download from GitHub](https://github.com/codingyaari/InstaArchive/archive/refs/heads/main.zip)

APK files are distributed as GitHub release assets. If the Releases page has no APK yet, a release still needs to be published.

## Privacy

The selected archive is imported into InstaArchive's private app storage on your device. The app parses the exported records locally and does not upload the ZIP or its parsed messages, posts, or profile details to a developer server. Public profile-photo lookups and links you choose to open can make normal internet requests.

Import only an archive you are allowed to access. Uninstalling the app removes its private app data according to Android's app storage behavior.

## Technology

InstaArchive is built for Android with Kotlin and Jetpack Compose. It uses Jsoup to read supported HTML records from Instagram information exports.

## About

Made by [CodingYari](https://codingyari.com/).

- Developer: [Sameer Khan on LinkedIn](https://www.linkedin.com/in/sameerkhandev/)
- Instagram: [@mr.samyy_09](https://www.instagram.com/mr.samyy_09/)
- Website: [codingyari.com](https://codingyari.com/)

## Search keywords

InstaArchive GitHub, InstaArchive Android app, Instagram data export viewer, Instagram archive viewer for Android, Instagram ZIP viewer, view Instagram information download, Instagram messages export viewer, Instagram posts and reels archive, Instagram data history viewer, local Instagram backup viewer.

## Trademark notice

InstaArchive is an independent archive-viewing app and is not affiliated with, endorsed by, or sponsored by Instagram or Meta. Instagram is a trademark of Meta Platforms, Inc.
