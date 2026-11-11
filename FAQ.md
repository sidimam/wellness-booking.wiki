# FAQ

**Why didn't the booking start at 5 o'clock?** iOS does not run the app in the background at precise times: at opening time the
app must be in the foreground (see [iOS background limits](iOS-background-limits)). You still get a reminder 3 minutes before.
With the [home server](Home-server) this does not apply.

**The class is full, what happens?** The app puts you on the waiting list and starts watching: it checks the places every N
seconds and books as soon as one frees up, telling you with a high-priority notification.

**Can I book more than 5 classes?** No: that is the centre's limit. You can change it in More → Centre if the gym changes it.

**Does the app work with other mywellness centres?** Yes: in More → Centre enter the widget URL (the part after `facility/`).
Opening rules are read from the API.

**Do I need to sign in?** Yes, to book and to know which classes you have already booked. The calendar is visible without signing
in.

**My account has two-step verification.** The sign-in API returns `MfaRequired`: this is not supported yet.
