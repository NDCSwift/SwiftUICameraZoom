# 🔍 SwiftUI Camera Zoom

A SwiftUI app demonstrating how to control `AVCaptureDevice` zoom level programmatically — letting users pinch-to-zoom or use a slider to adjust the camera's video zoom factor in real time.

---

## 🤔 What this is

This project extends a basic `AVCaptureSession` setup to add zoom control: reading `videoZoomFactor` from the active `AVCaptureDevice`, clamping it to the device's supported range, and applying changes via `device.lockForConfiguration()`. It covers both gesture-driven (pinch) and UI-driven (slider) zoom approaches.

## ✅ Why you'd use it

- **videoZoomFactor** — set and read zoom level on `AVCaptureDevice`
- **lockForConfiguration** — proper way to modify capture device settings at runtime
- **MagnificationGesture** — pinch-to-zoom mapped to camera zoom factor
- **Zoom range clamping** — respects `minAvailableVideoZoomFactor` and `maxAvailableVideoZoomFactor`
- **Physical device required** — demonstrates zoom that only works on real hardware

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/hB8MTEJj3CA)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/SwiftUICameraZoom.git
cd SwiftUICameraZoom
```

### 2. Open in Xcode
- Double-click `CameraZoom.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.CameraZoom`).

---

## 🛠️ Notes

- `NSCameraUsageDescription` must be set in Info.plist.
- Camera zoom requires a physical device — the simulator has no camera.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+
- Physical device required

---

📺 [Watch the guide on YouTube](https://youtu.be/hB8MTEJj3CA)
