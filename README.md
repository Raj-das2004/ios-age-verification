# iOS Swift project: Age Verification with Anti-Spoofing with the FaceOnLive SDK

## Use case notes

An age-gated action needs a live person, not a photo of one. Return only a pass or fail flag to the front end so no extra personal data leaves the server.

Check that a face belongs to a live person before an age-restricted action is allowed.

A iOS (Swift) starter for age verification with anti-spoofing, built around the FaceOnLive SDK.

## Setup

1. Download the SDK files from [Face-Recognition-SDK-iOS releases](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS).
4. Open the project in Xcode and run it on a test device.

Tip: Add a camera usage description to `Info.plist`, or the system will block the capture.

## Why this starter

- Live capture check before age-gated purchases
- Presentation attack detection for photos and masks
- Simple pass or fail result for your app
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS), written in Swift
- Includes starter Swift source files for the app

## Prerequisites

- Xcode, current stable release
- An iPhone with a front camera
- The FaceOnLive iOS framework from its release page

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Files

```
ios-age-verification/
├── README.md
├── .gitignore
├── App/ContentView.swift
├── App/CaptureModel.swift
└── App/Info.plist
```

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
