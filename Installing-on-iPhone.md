# Installing on iPhone

## TestFlight (recommended)
1. In Xcode: *Product → Archive → Distribute App → TestFlight & App Store*.
   From the terminal: `xcodebuild archive` + `xcodebuild -exportArchive -exportOptionsPlist ExportOptions.plist` +
   `xcrun altool --upload-app`.
2. In App Store Connect add your Apple ID as an internal tester.
3. Install TestFlight on the iPhone and accept the invitation. Builds last 90 days.

## Straight from Xcode (7 days with a free account, 1 year with the Developer Program)
```bash
xcodegen generate
xcodebuild -project WellnessBooking.xcodeproj -scheme WellnessBooking \
  -destination 'platform=iOS,id=<UDID>' -allowProvisioningUpdates build
xcrun devicectl device install app --device <UDID> "<DerivedData>/Build/Products/Debug-iphoneos/Wellness Booking.app"
```

## First launch
1. The walkthrough explains the scheduler and watching; on the last page enter your **mywellness email and password** (tap the
   field and use the key icon on the keyboard to pick them from iCloud Passwords).
2. Allow **notifications** (including high-priority ones).
3. In **Classes** tap a class → *Book automatically* (once or every week). The engine starts by itself.
4. In **Bookings** you see the status: Waiting → Booking in progress → Booked, or Watching/Waiting list.

## Apple Watch
Install the companion from the Watch app → "Available apps". High-priority notifications reach the wrist too.
