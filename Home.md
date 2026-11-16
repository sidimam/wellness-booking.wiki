# Wellness Booking

**Wellness Booking** is a native **iPhone and iPad** app (with an **Apple Watch** companion and widgets) that books classes at a
**Technogym mywellness** centre (for example Wellness Town, Rome) on its own or through the home server
[wellness-gateway](https://github.com/sidimam/wellness-gateway), at the very moment bookings open. When a class is full it keeps
**watching** it to grab any place that frees up.

The app uses the same APIs as the official web app (`widgets.mywellness.com`) with the user's mywellness credentials. It has no
catalogues, intermediate servers or ads.

## Wiki contents

- **[Home server](Home-server)** — the wellness-gateway container on Unraid that books 24/7 for the whole family (recommended)
- **[Features](Features)** — what the app does: classes, scheduler, watching, booking limit, notifications, Watch, widgets, Siri
- **[How booking works](How-booking-works)** — mywellness rules (opening, waiting list, limit) and the app's strategy
- **[Installing on iPhone](Installing-on-iPhone)** — Xcode, TestFlight, first launch and sign-in
- **[Building and signing](Building-and-signing)** — building from source with XcodeGen and Xcode 27
- **[iOS background limits](iOS-background-limits)** — why the app asks to stay in the foreground at opening time, and the alternatives
- **[mywellness API](mywellness-API)** — endpoints derived from the official widget
- **[Privacy](Privacy)** — which data the app handles and where it stores it
- **[FAQ](FAQ)**
- **[Changelog](Changelog)** — what changed in every TestFlight build

Code: <https://github.com/sidimam/wellness-booking> · MIT licence.
