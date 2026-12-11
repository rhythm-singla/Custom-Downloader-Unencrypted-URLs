# Custom Downloader for Unencrypted URLs (iOS / Swift)

[![Swift](https://img.shields.io/badge/Swift-5-orange.svg?logo=swift&logoColor=white)](https://swift.org)
[![Platform](https://img.shields.io/badge/Platform-iOS-lightgrey.svg?logo=apple&logoColor=white)](https://developer.apple.com/ios/)
[![UIKit](https://img.shields.io/badge/Framework-UIKit-blue.svg)](https://developer.apple.com/documentation/uikit)
[![XCTest](https://img.shields.io/badge/Testing-XCTest-green.svg)](https://developer.apple.com/documentation/xctest)

A lightweight native iOS utility built with **Swift** and **UIKit** (`custom downloader.xcodeproj`) designed to download files from unencrypted (`http://`) endpoints—such as local development servers, LAN appliances, and legacy internal endpoints—complete with decoupled MVC architecture and automated unit and UI test suites.

> **Security & App Transport Security (ATS) Note:** Unencrypted `http://` traffic does not protect data in transit against interception or tampering on untrusted networks. This project configures `Info.plist` explicitly for local/testing HTTP endpoints. For production apps, enforce `https://` and scope ATS exceptions strictly via `NSExceptionDomains` rather than broad `NSAllowsArbitraryLoads` flags.

---

## Key Features & Engineering Highlights

- **Decoupled MVC Architecture:** Isolates networking and file-transfer logic (`DownloadManager.swift`) from UI state and user actions (`ViewController.swift`) and lifecycle hooks (`AppDelegate.swift`, `SceneDelegate.swift`).
- **Explicit ATS Handling:** Demonstrates controlled `Info.plist` configuration to permit HTTP transfers for internal or staging URLs without obscuring security trade-offs.
- **Built-In Automated Test Targets:** Ships with dedicated XCTest targets for both unit verification (`try_to_downloadTests`) and UI/launch validation (`try_to_downloadUITests`).
- **Zero Third-Party Dependencies:** Built purely on native Apple frameworks (`Foundation`, `UIKit`, `XCTest`) for fast build times and zero external package overhead.

---

## Project Structure

```text
Custom-Downloader-Unencrypted-URLs/
├── custom downloader.xcodeproj/
│   ├── project.pbxproj
│   └── project.xcworkspace/
├── try to download/
│   ├── AppDelegate.swift                # Application lifecycle management
│   ├── SceneDelegate.swift              # Scene & UIWindow configuration
│   ├── Controller/
│   │   └── ViewController.swift         # UI event handling & view state updates
│   ├── Model/
│   │   └── DownloadManager.swift        # HTTP request & file download logic
│   ├── View/
│   │   └── Base.lproj/
│   │       ├── Main.storyboard          # Primary interface layout
│   │       └── LaunchScreen.storyboard  # Launch screen storyboard
│   ├── Assets.xcassets/                 # App icon, colors & image assets
│   └── Info.plist                       # Bundle metadata & ATS configuration
├── try to downloadTests/
│   └── try_to_downloadTests.swift       # Unit tests for download logic
└── try to downloadUITests/
    ├── try_to_downloadUITests.swift     # End-to-end UI flow tests
    └── try_to_downloadUITestsLaunchTests.swift
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Swift |
| **UI & App Lifecycle** | UIKit, Storyboards, `AppDelegate`, `SceneDelegate` |
| **Networking** | `Foundation` (`URLSession` / `URLRequest`), App Transport Security (`Info.plist`) |
| **Testing & IDE** | Xcode, XCTest (`try_to_downloadTests`, `try_to_downloadUITests`) |

---

## Getting Started

### Prerequisites

- **macOS** with **Xcode** (14.0 or later recommended)
- An **iOS Simulator** runtime or a physical iOS device

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/RhythmSingla/Custom-Downloader-Unencrypted-URLs.git
   cd Custom-Downloader-Unencrypted-URLs
   ```
2. **Open the workspace/project in Xcode:**
   ```bash
   open "custom downloader.xcodeproj"
   ```
3. **Verify ATS settings:** Review `try to download/Info.plist` to confirm that `NSAppTransportSecurity` permits your target local or staging `http://` host.
4. **Build and run:** Select a target simulator or connected iOS device and press **Cmd + R**.

### Running Tests

Run both unit and UI test suites directly in Xcode using **Cmd + U**, or via the command line:

```bash
xcodebuild test \
  -project "custom downloader.xcodeproj" \
  -scheme "try to download" \
  -destination "platform=iOS Simulator,name=iPhone 16"
```

---

## Roadmap

- [ ] **Transfer Controls:** Add real-time progress reporting (`URLSessionDownloadDelegate`), pause/resume, cancellation, and retry handling in `DownloadManager.swift`.
- [ ] **Local File Management:** Surface downloaded file destinations, status alerts, and share/preview actions (`UIDocumentInteractionController`) in `ViewController.swift`.
- [ ] **Mocked Network Tests:** Add `URLProtocol` stubs in `try_to_downloadTests` to test HTTP status codes, timeouts, and malformed URLs deterministically offline.
- [ ] **Repository Hygiene:** Add a Swift/Xcode `.gitignore` to exclude user-specific `xcuserdata/` workspace state.

---

## Author

**Rhythm Singla** — iOS & Backend Software Engineer  
- **GitHub:** [github.com/RhythmSingla](https://github.com/RhythmSingla)  
- **LinkedIn:** [linkedin.com/in/rhythmsingla](https://www.linkedin.com/in/rhythmsingla)
