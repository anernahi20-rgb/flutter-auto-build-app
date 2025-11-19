# Flutter Auto Build App 🚀

A Flutter application with automated APK builds using GitHub Actions.

## Features

✅ **Automatic APK Builds** - Every push to main branch triggers an APK build
✅ **GitHub Releases** - APKs are automatically uploaded as GitHub releases
✅ **Artifacts** - Build artifacts available in Actions tab
✅ **CI/CD Pipeline** - Automated testing and building

## How It Works

This repository uses GitHub Actions to automatically:
1. Build the Flutter app
2. Run tests
3. Generate release APK
4. Upload APK to Artifacts
5. Create a GitHub Release with the APK

## Getting Your APK

### Method 1: GitHub Releases
1. Go to the [Releases](https://github.com/anernahi20-rgb/flutter-auto-build-app/releases) page
2. Download the latest `app-release.apk`

### Method 2: Actions Artifacts
1. Go to the [Actions](https://github.com/anernahi20-rgb/flutter-auto-build-app/actions) tab
2. Click on the latest workflow run
3. Scroll down to "Artifacts"
4. Download `app-release`

## Building Locally

```bash
# Get dependencies
flutter pub get

# Run the app
flutter run

# Build APK
flutter build apk --release
```

## Workflow Triggers

The GitHub Action builds run on:
- Every push to `main` branch
- Pull requests to `main` branch
- Manual trigger from Actions tab

## Project Structure

```
├── .github/
│   └── workflows/
│       └── build-apk.yml    # GitHub Actions workflow
├── android/                  # Android configuration
├── lib/
│   └── main.dart            # Main Flutter app
├── test/                     # Unit tests
└── pubspec.yaml             # Dependencies
```

## Requirements

- Flutter SDK 3.24.0 or higher
- Java 17
- Android SDK

## License

MIT License - Feel free to use this template for your projects!
