# Custom Downloader for Unencrypted URLs (iOS / Swift)

An iOS client built with **Swift**, **UIKit**, and **Xcode** (`custom downloader.xcodeproj`) that handles file downloads from unencrypted (`http://`) endpoints alongside dedicated unit and UI test suites.

> **Security & Transport Note:** Unencrypted HTTP connections (`http://`) do not protect data in transit against interception or tampering on untrusted networks. In production iOS apps, prefer HTTPS (`https://`) and scoped App Transport Security (ATS) exception domains over broad `NSAllowsArbitraryLoads` rules.

## Overview & Engineering Highlights

This repository showcases practical iOS engineering fundamentals across networking, UI coordination, and automated testing:

- **Decoupled MVC Architecture:** Separates download logic (`DownloadManager.swift`) from UI state and user interaction (`ViewController.swift`) and application/scene lifecycle management (`AppDelegate.swift`, `SceneDelegate.swift`).
- **Transport Security Configuration:** Configures `Info.plist` for custom HTTP endpoint testing while keeping security trade-offs explicit.
- **Automated Verification:** Includes both unit test (`try_to_downloadTests`) and UI/launch test (`try_to_downloadUITests`) targets so behavior can be verified directly in Xcode.

## Architecture & Project Structure

```text
Custom-Downloader-Unencrypted-URLs/
├── custom downloader.xcodeproj/
│   ├── project.pbxproj
│   └── project.xcworkspace/
├── try to download/
│   ├── AppDelegate.swift                # Application lifecycle hooks
│   ├── SceneDelegate.swift              # Scene & window initialization
│   ├── Controller/
│   │   └── ViewController.swift         # View controller & user actions
│   ├── Model/
│   │   └── DownloadManager.swift        # Download request & transfer logic
│   ├── View/
│   │   └── Base.lproj/
│   │       ├── Main.storyboard          # Main UI layout
│   │       └── LaunchScreen.storyboard  # Launch screen layout
│   ├── Assets.xcassets/                 # App icon, accent color & image assets
│   └── Info.plist                       # Bundle & App Transport Security config
├── try to downloadTests/
│   └── try_to_downloadTests.swift       # Unit test suite
└── try to downloadUITests/
    ├── try_to_downloadUITests.swift     # UI interaction tests
    └── try_to_downloadUITestsLaunchTests.swift
```

## Tech Stack

- **Language:** Swift
- **UI & App Framework:** UIKit, Storyboards, `SceneDelegate` / `AppDelegate`
- **Tooling & Testing:** Xcode, XCTest (`try_to_downloadTests`, `try_to_downloadUITests`)

## Getting Started

### Prerequisites

- macOS with **Xcode** installed
- An iOS Simulator runtime or physical iOS test device

### Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/rhythm-singla/Custom-Downloader-Unencrypted-URLs.git
   cd Custom-Downloader-Unencrypted-URLs
   ```
2. Open `custom downloader.xcodeproj` in **Xcode**.
3. Confirm transport/ATS settings in `try to download/Info.plist` for any target test URLs.
4. Select a simulator or connected device and press **Cmd + R** to build and run.

### Running Tests

- Run unit and UI tests in Xcode with **Cmd + U**, or inspect results in the **Test Navigator**.

## Future Roadmap & Improvements

- Add download progress reporting, cancellation/retry handling, and file-save/storage feedback in `DownloadManager.swift` and `ViewController.swift`
- Expand `try_to_downloadTests` with mock network responses and error-path assertions
- Add a standard `.gitignore` to keep local Xcode user state (`xcuserdata/`) out of version control

## Author

**Rhythm Singla** — Software Development Engineer  
- GitHub: [github.com/RhythmSingla](https://github.com/RhythmSingla)
- LinkedIn: [linkedin.com/in/rhythmsingla](https://www.linkedin.com/in/rhythmsingla)
