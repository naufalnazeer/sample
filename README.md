# Workspace ONE SDK Integration (iOS)

Follow these steps to integrate the **Workspace ONE SDK** into your React Native iOS project.

---

## 1. Install the npm package

Install the Workspace ONE React Native SDK from npm:

```bash
npm install ws1-react-native-sdk
```

Or in package.json:

```json
"ws1-react-native-sdk": "^25.2.1"
```
```bash
npm package URL: https://www.npmjs.com/package/ws1-react-native-sdk
```

2. Add postinstall script in package.json

Inside the "scripts" section of your package.json, add:

```json
"postinstall": "mv node_modules/ws1-react-native-sdk/ws1-sdk-react-native.podspec node_modules/ws1-react-native-sdk/ws1-react-native-sdk.podspec"
```

3. Update Podfile

In your iOS Podfile, add the following inside the post_install block:

```swift
$WSRN.post_install(installer)
react_native_post_install(installer)
```

4. Add Workspace ONE SDK via Swift Package Manager (Xcode)

Open Xcode → select your project → Project Name → Package Dependencies.

Click the + button and search for:

```bash
https://github.com/euc-releases/iOS-WorkspaceONE-SDK.git
```
When adding the package:

Set Dependency Rule to Exact Version.

Change the version to:
```bash
25.2.1
```
5. Update Pods dependencies

Repeat the same process in Pods → Package Dependencies inside Xcode to ensure the Workspace ONE SDK is also set to Exact Version 25.2.1.Is not there add the dependency by following the 4th step. 