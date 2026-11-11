# iOS background limits

iOS **does not let** an app run code at a precise time while it is in the background: timers are suspended a few seconds after
the app leaves the foreground.

What Wellness Booking does:
- **In the foreground** (app open): millisecond precision, watching at the full interval. A "Keep the screen on" option lets you
  leave it on screen overnight (iPhone charging).
- **In the background**: it asks iOS for a *Background App Refresh* and a *Background Processing Task* as close as possible to the
  opening and the checks. iOS runs them **at its own discretion** (usually within tens of minutes, not to the second). When they
  fire, the app does a full scheduler/watching pass.
- A high-priority **reminder** 3 minutes before every opening, so you can reopen the app.

**Solution adopted (1.1)**: the [home server](Home-server) wellness-gateway on Unraid books and watches 24/7 and sends push
notifications; the app becomes the remote control.

Apple-style alternatives for true background work:
1. **Server + push notifications**: a small always-on service (for example a container on the NAS) runs the scheduler and
   watching itself with the mywellness APIs and sends high-priority APNs notifications to the iPhone and Apple Watch. The app
   stays the interface for choosing classes and seeing the status. This is the most reliable solution.
2. **Silent pushes** that wake the app for ~30 seconds: they still need a server to send them at the right time and iOS limits
   them to a few per hour.
