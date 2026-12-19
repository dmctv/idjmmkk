# Hello Apple

A minimal SwiftUI app with iOS and Apple TV (tvOS) targets. Both launch into a screen that displays **Hello**.

## Build locally

Open `HelloApple.xcodeproj` in Xcode and select the `iOS` or `tvOS` scheme.

From a Mac with Xcode installed:

```sh
xcodebuild -project HelloApple.xcodeproj -scheme iOS -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
xcodebuild -project HelloApple.xcodeproj -scheme tvOS -destination 'generic/platform=tvOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

GitHub Actions builds both simulator targets on pushes, pull requests, and manual runs.
