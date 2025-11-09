# Xcode Setup Instructions

## Adding WebAssets to Your Xcode Project:

1. **Create New Project:**
   - Open Xcode → Create New Project → iOS → App
   - Name: YourAppName
   - Interface: SwiftUI
   - Language: Swift

2. **Add WebAssets Folder:**
   - Drag the `WebAssets` folder into your Xcode project
   - In dialog: 
     - ☑️ "Copy items if needed"
     - ☑️ "Create folder references" (NOT "Create groups")
     - Add to targets: ☑️ Your app target

3. **Replace Code Files:**
   - Delete default `App.swift` and `ContentView.swift`
   - Add provided `WebViewApp.swift` and `ContentView.swift`

4. **Verify Bundle Inclusion:**
   - Select project in navigator
   - Build Phases → Copy Bundle Resources
   - Ensure `WebAssets` folder is listed

## Building:
- Select your device/simulator
- Product → Run (⌘R)
