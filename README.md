# SpagettiMuhendisiIOS

Codemagic config for building Spaghetti Engineer: Snap! for TestFlight without a Mac.

1. Unity: **Spagetti > iOS: Build Xcode Project (for TestFlight)** → `C:\Projeler\SpagettiMuhendisiIOS\upload\spagetti-xcode.zip` (also copied to Dropbox iosUpload)
2. The Dropbox link of that zip (ending with `dl=1`) is XCODE_ZIP_URL (group "spagetti")
3. Codemagic → **Start new build** → downloads the zip, signs, builds and uploads to TestFlight.

App Store Connect
- App: "Spaghetti Engineer: Snap!" (Apple ID 6834581762), Bundle ID: `com.cemgoken.spagettimuhendisi`
- In-app purchases: `spaghetti.noads` (non-consumable), `spaghetti.hints_5`, `spaghetti.hints_25`, `spaghetti.budget_5` (consumable)
- Game Center: `spaghetti.total_score`, `spaghetti.total_kg`
