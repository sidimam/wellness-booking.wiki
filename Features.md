# Features

> **1.2 (build 26)**: **People of the club** (MOVEs leaderboard, classmates, member cards, class participants), gateway rules
> with validity date, weekly limit and a second attempt, and the **Headers** page for Cloudflare Access and other headers.
>
> **1.1 (build 2)**: **home server** mode (wellness-gateway): multiple profiles, 24/7 booking, cancelling bookings made on
> mywellness too, syncing external cancellations, APNs push. Class images. iPhone + Apple Watch only (no iPad).

## Classes
- After signing in the app shows **all** the centre's classes for the next N days (default 14), grouped by day, with time,
  instructor, room, free places and status: *Booked*, *On waiting list*, *Full · waiting list*, *Opens Sat 10 Oct at 05:00*,
  *Not bookable online*.
- Search by name, instructor or room; "Bookable online only" filter.
- **Tap a class** to open its card with the **scheduler** (when the app will book) and turn on automatic booking *for that date
  only* or *every week* (same day and time).
- **Tap the circle** on the left to select several and add them together.

## Scheduler
- Books at the opening time the centre gives for each class (`bookingOpensOn`; for Wellness Town 3 days before at 05:00).
- **Days before** and **opening time** can be set in More → Scheduler; with "Follow the centre's schedule" off the app uses only
  the values you set.
- Lead time in milliseconds (default 300 ms) and how long to keep retrying right after opening (default 120 s, every 1.5 s).
- Reminder 3 minutes before opening (high-priority notification).

## Watching (formerly "watchdog")
- The mywellness waiting list **does not book by itself**: it only notifies (and whoever is on the list rushes to book). With the
  home server (gateway ≥ 0.1.15) watching reads free places from the **public calendar**, without using your account, every 15 s
  and every 3 s in the last 4 hours (each user can change these in More → Scheduler and watching: they are personal settings, the
  administrator sets the defaults), and calls `Book` the moment a place appears, with 3 quick attempts. In local mode (app without
  the gateway) the interval is the one set in the app.
- **High-priority** (Time Sensitive) notification when a booking succeeds and when a free place appears.

## Active booking limit
- Default 5 (Wellness Town's rule), editable in More → Centre (or per profile on the gateway).
- Classes covered by a rule with its own maximum (e.g. Reformer 3) have a **separate quota** and do not count towards the limit of
  5. The counter shows "Active bookings x/5 · Reformer a/3 (week b/2)".
- **Weekly limit** per rule (e.g. Reformer: at most 2 a week, Monday–Sunday, also counting bookings made in the Technogym app).
- **Rules with a start date**: from 1 November 2026 Reformer still opens 3 days before but at **07:00** instead of 05:00. The
  gateway has two Reformer rules (05:01 always, 07:01 from 1/11): the one with the latest date already reached on the opening
  day applies. In addition, the gateway never tries before the opening time given by the centre.
- The count includes bookings made directly on mywellness too: the calendar is read with the user's sign-in and every class
  reports `isParticipant`.

## People at the centre (with the home server, since 1.2.0)
- In a class card, the **Participants** section: attendees read live from mywellness with photo, nickname, when they signed up,
  station, and "seen N times" from the gateway's history; private profiles stay anonymous.
- In More → **People at the centre**: the centre's weekly and monthly **MOVEs leaderboard** (the same as in the Technogym app →
  Challenges, with past periods) and the **classmates** seen in the classes you follow, with search; tapping a person opens a card
  with the classes they attend, leaderboard positions and recorded attendance.
- The data is mywellness public data (nickname, photo, private profile) and stays in the gateway's SQLite database on the NAS
  (`people.db`); the gateway reads it at low frequency, without touching booking.

## Recurrences
- With the home server, *Remove* and *Stop recurrence* also cancel on mywellness (booking or waiting list) the removed classes,
  after confirmation.
- A weekly rule (name + day + time) automatically picks up new occurrences as soon as they appear in the calendar.

## Notifications
- Normal and high-priority (Time Sensitive: they pass through Focus and Do Not Disturb and show on Apple Watch). Test
  notification in More → Notifications.

## Apple Watch
- Status of followed classes, Start/Stop and Refresh buttons (WatchConnectivity). Notifications reach the wrist through iOS
  mirroring.

## Widgets
- Home Screen: small, medium, large. Lock Screen / StandBy: circular, rectangular, inline. They show upcoming classes, status and
  the booking counter.

## Siri, Shortcuts, Action Button
- App Intents: *Start automatic booking*, *Stop*, *Booking status*, *Refresh class calendar*. Phrases: "Avvia Wellness Booking",
  "Stato prenotazioni Wellness Booking".
- Quick actions from the Home Screen icon (long press): Start/Stop, Bookings, Classes.

## More
- mywellness account (Keychain, compatible with iCloud Passwords AutoFill).
- App colour with alternate icon (7 colours, Icon Composer for iOS 26+), light/dark/system theme, language (Italian, English,
  Spanish, French, German).
- iCloud sync of settings and classes (not the password).
- Exportable activity log, walkthrough, version and build.
- **Headers** (with the home server): headers sent to the gateway on every request. `CF-Access-Client-Id` and
  `CF-Access-Client-Secret` are ready for Cloudflare Access; add more with **+**. See [Home server](Home-server).
- **My mywellness profile** (with the home server): photo, first and last name, nickname, email, gender, date of birth with age,
  language, units, member since, time zone, all formatted in the app's language; the user ID and other technical fields are in a
  collapsible *Technical data* section. A button signs in again and refreshes the data. The same card appears in the gateway's
  web UI, in the user's window.
- **Several Technogym centres** for the same mywellness account: the profile card's *Centres* section lists the linked centres
  (counters per centre), with **Add centre** (widget URL, e.g. `wellnesstown`) and swipe to remove; when there is more than one
  centre, Classes and Bookings show a menu at the top to switch centre. Each centre has its own calendar, followed classes and
  limit.
