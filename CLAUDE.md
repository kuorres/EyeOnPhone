# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

EyeOnPhone is a native Android app (Kotlin) that uses the front camera and ML Kit face detection to estimate where a user is looking on screen and renders a persistent gaze highlight via a WindowManager overlay. It runs as a foreground service so tracking continues while other apps are in use.

## Build & Run Commands

This is a standard Android Gradle project. Use the Gradle wrapper:

```bash
# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Install to connected device/emulator
./gradlew installDebug

# Run Android lint
./gradlew lint

# Clean build artifacts
./gradlew clean
```

**No tests are configured** — `sourceSets` in `app/build.gradle` explicitly excludes `test/` and `androidTest/` directories.

## Architecture

### Data Flow

```
MainActivity
  └─ [Permissions: CAMERA, SYSTEM_ALERT_WINDOW, POST_NOTIFICATIONS]
       └─ startForegroundService(EyeTrackingService)
            └─ CameraX (front camera, 30fps)
                 └─ ML Kit FaceDetector
                      └─ headEulerAngleX/Y (pitch/yaw)
                           └─ normalize → CalibrationManager.applyCalibration()
                                └─ EMA smoothing (α=0.2)
                                     └─ GazeOverlayView.updateGaze(x, y)
                                          └─ WindowManager overlay draw
```

### Calibration Flow

```
MainActivity → CalibrationActivity
  └─ CameraX preview + CalibrationTargetView (3×3 grid, 9 points)
       └─ 15 samples/point × 100ms delay
            └─ CalibrationManager.addCalibrationPoint()
                 └─ CalibrationData.computeTransformation()
                      └─ Affine matrix [2×3] via least-squares (Gaussian elimination)
                           └─ Quality score from residual error
```

### Key Components

| File | Role |
|------|------|
| `EyeTrackingService.kt` | Foreground service owning CameraX + ML Kit pipeline; manages GazeOverlayView lifecycle |
| `GazeOverlayView.kt` | Full-screen transparent WindowManager overlay; draws radial gradient spotlight with fade animations |
| `CalibrationData.kt` | Math-only class: stores 9 point pairs, solves affine transform via least squares |
| `CalibrationManager.kt` | Singleton: persists calibration state across activities; exposes listener callbacks |
| `CalibrationActivity.kt` | Full-screen calibration UI; drives CalibrationTargetView through 9 points |
| `MainActivity.kt` | Permission orchestration, service start/stop, UI controls (sensitivity, radius, color) |
| `FoldableDeviceHelper.kt` | Monitors display size changes to detect fold/unfold events |

### Static Configuration on EyeTrackingService

Sensitivity, highlight radius, and color are stored as `companion object` properties on `EyeTrackingService` and mutated directly by `MainActivity` before starting or while the service is running. There is no shared preferences or database — all state is in-memory and resets on app close (including calibration).

## Key Technical Details

- **Min SDK 26** (Android 8.0) — required for `FOREGROUND_SERVICE_CAMERA` and CameraX
- **ML Kit model** downloads automatically on first run; no bundled model assets
- **EMA smoothing** uses α=0.2 applied to normalized `[0,1]` screen coordinates
- **Overlay type**: `TYPE_APPLICATION_OVERLAY` — requires `SYSTEM_ALERT_WINDOW` permission granted via Settings
- **Calibration persistence**: none — data lives only in `CalibrationManager` singleton for the process lifetime
- **Front camera** is the only supported camera (`CameraSelector.DEFAULT_FRONT_CAMERA`)
