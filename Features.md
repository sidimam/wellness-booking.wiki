# Features

> **1.3 (build 42)**: a booked class has a red **UNBOOK** button at the bottom of its card, as in the Technogym app (with
> a confirmation; for a recurring class, cancel just this one or also stop the recurrence). In Bookings a tap opens the
> class card; swipe left (now red) and the long-press *Unbook* menu are still there.
>
> **1.3 (build 41)**: **More is laid out like Settings** (a list of topics with drill-down pages on iPhone, two columns on
> iPad), and the app now runs **natively on iPad** (until build 40 it was iPhone-only and ran in an iPhone-sized window).
>
> **1.3 (build 37)**: Classes no longer stutters when the filters appear, and the whole app is lighter with a full
> timetable (dates, days and times are no longer worked out from scratch on every redraw).
>
> **1.3 (build 36)**: in Classes the filters and the strip of days **hide while you scroll down** and come back when you
> pull down, like the club's app; the log bell keeps the bar's background and only its icon changes colour.
>
> **1.3 (build 35)**: the Classes filters open sheets like the club's app (start-time slider, trainer photos, rooms);
> sign in to the home gateway with **Pocket ID** from the internet.
>
> **1.3 (build 34)**: in Classes a **strip of days** and **filters** (start time, trainer, room) like the club's app; the
> list shows one day at a time.
>
> **1.3 (build 33)**: in People the explanation of where the data comes from sits behind an **(i)** next to *Classmates*,
> like the gateway's web UI.
>
> **1.3 (build 32)**: a **log status bell** at the top of every tab — blue, orange (warnings) or red (errors) with the
> count since you last opened the log; tap it to open the log (gateway 0.2.24 or the app's own log without a server).
>
> **1.3 (build 31)**: the MOVEs leaderboard is gone from People (and from the gateway's web UI, 0.2.23): mywellness always
> returned it empty for this centre. Classmates, search and member cards with attendance stay.
>
> **1.3 (build 29)**: the header scrolls with the page and becomes a compact coloured bar, new **Black** app colour (teal
> titles and icon), **Gateway security** in More for admins.
>
> **1.3 (build 28)**: look of the club's app (gradient header, class cards with image, time, duration and **BOOK**, large
> class card with participants and "Maximum N participants"), new **Club** tab with closures and Italian national holidays:
> on those days the gateway (≥ 0.2.16) does not try to book.
>
> **1.2 (build 26)**: **People of the club** (MOVEs leaderboard, classmates, member cards, class participants), gateway rules
> with validity date, weekly limit and a second attempt, and the **Headers** page for Cloudflare Access and other headers.
>
> **1.1 (build 2)**: **home server** mode (wellness-gateway): multiple profiles, 24/7 booking, cancelling bookings made on
> mywellness too, syncing external cancellations, APNs push. Class images. iPhone + Apple Watch only (no iPad).

## Classes
- After signing in the app shows the centre's classes for the next N days (default 14) with time, instructor, room, free
  places and status: *Booked*, *On waiting list*, *Full · waiting list*, *Opens Sat 10 Oct at 05:00*, *Not bookable online*.
- Since build 34 the top of the list, pinned while it scrolls, has a **strip of days** (SAT 12, SUN 13…) and the **filters**
  *Start time* (morning, afternoon, evening), *Trainer* and *Room*, like the club's app. The list shows the chosen day only.
  Days with no classes for the chosen filters are dimmed; a dot marks days with classes you follow (purple when the club is
  closed). The filter button opens a sheet with *Bookable online only*, the same three filters and *Clear filters*.
- Since build 35 each filter chip opens its own sheet, like the club's app, with *Clear* and *Apply*: **Start time** is a
  two-handle slider (From 00:00 – To 23:50), **Trainer** a three-column grid of the club's trainers with their photos (from
  the gateway 0.2.25; initials when there is no photo), **Room** a checklist. The chosen day is filled with the app colour
  and today, when not chosen, has a grey background.
- Since build 36 the filters and the strip of days are no longer pinned: at the top of the list they sit in place,
  scrolling down hides them under the coloured bar and pulling down brings them back anywhere in the list (iOS 18 and
  later; on iOS 17 they stay pinned). Since build 37 only the bar is redrawn while it moves, so revealing it is smooth
  even with a full timetable.
- Search by name, instructor or room; if the chosen day has no results the view moves to the next day that has some.
- Since 1.3 classes are **cards** in the style of the club's app: image with the start time, name, status, instructor · room,
  duration chip and a **BOOK** button that asks *this class only* or *every Monday at 16:30*. Classes already followed show a
  coloured status chip instead.
- **Tap a class** to open its card: large image, participants, *With INSTRUCTOR*, *Information*, the **scheduler** (when the app
  will book) and a bottom bar with *Maximum N participants* and the button to book *for that date only* or *every week* (same day
  and time).
- **Select** in the top bar to pick several classes and add them together.
- On a day when the club is closed a purple **Club closed** banner heads the day and its classes are greyed without BOOK.

## Club closures (with the home server, gateway ≥ 0.2.16, since 1.3)
- The **Club** tab lists the club notices: each closure with a date tile, reason, time (all day or a time window), source
  (*National holiday*, *Club notice*, *Added by hand*) and how many followed classes it pauses. Holidays more than 60 days away
  are in a collapsed group.
- Italian national holidays are closed automatically (1/1, 6/1, Easter Sunday and Monday, 25/4, 1/5, 2/6, 15/8, 1/11, 8/12,
  25/12, 26/12; no patron saints).
- On closed days the gateway does not try to book or watch: followed classes become **Club closed** (purple, door icon) in
  Bookings, on the Watch and in the widget, and go back to waiting by themselves if the closure is removed. Classes already
  booked are not touched.
- Gateway administrators add a closure with **+** (one or more days, all day or a time window, reason), remove it with a swipe,
  and mark a holiday as open (then close it again).

## Vacations and suspended subscriptions (with the home server, gateway ≥ 0.2.26, since 1.3 build 38)
- *More → Vacanze e sospensioni* (or *Le mie vacanze e sospensioni* at the bottom of the Club tab) lists the upcoming periods
  of your profiles: date tile (blue = vacation, orange = subscription suspended), first and last day with the number of days,
  who it is for and how many followed classes it pauses.
- **+** adds a period: *In vacanza* or *Abbonamento sospeso*, *Dal*, *Più giorni* and *Al*, an optional note and, when you
  see more than one profile, *Per chi*. A tap on a period edits it; a swipe removes it (*Togli*) or edits it.
- On those days the gateway makes no booking attempts for those profiles: followed classes become **In vacanza** / *On holiday*
  (blue, plane) or **Abbonamento sospeso** / *Membership paused* (orange, pause) in Classes, class details, Bookings, on the Watch and in the widget, and go
  back to waiting by themselves when the period is removed. No push notification is sent for this.
- Classes already booked inside a period are **not** cancelled: an orange box under the period lists them with **Disdici**
  (with a confirmation), and saving a period that contains some shows *Lezioni già prenotate*.
- Each person manages their own periods from the app (administrators too); the gateway web UI (*Impostazioni → Vacanze e
  sospensioni*) lets an administrator manage everyone's.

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
- In More → **People at the centre**: the **classmates** seen in the classes you follow or booked, most frequent first, with
  search; tapping a person opens a card with the classes they attend and recorded attendance. Since build 33 the (i) next
  to the *Classmates* header explains where the data comes from (it used to be a note under the list).
- Since build 31 there is no MOVEs leaderboard: mywellness's public service always answered with an empty leaderboard for
  Wellness Town, so the app and the web UI no longer show it. Builds 26–30 still show it; the gateway keeps serving
  `/people/leaderboard` and the `leaderboard` field of a member card for them.
- The data is mywellness public data (nickname, photo, private profile) and stays in the gateway's SQLite database on the NAS
  (`people.db`); the gateway reads it at low frequency, without touching booking.

## Cancelling a booking
- In a class card (from Classes or Bookings), a booked class that has not ended shows **UNBOOK** (red) at the bottom, for
  bookings made by the gateway and in the Technogym app alike. The confirmation offers *Cancel on mywellness* and, for a
  class of a weekly recurrence, *Cancel and stop recurrence* (this class and the future ones of the series).
- In Bookings: tap a booking to open its card, long-press for the *Unbook* menu, or swipe left. Followed classes open
  their card too (selected profile) and have a menu with *Unbook* and *Remove*.
- With the home server the cancellation uses the class's own profile, also in the list that shows several profiles.

## Recurrences
- With the home server, *Remove* and *Stop recurrence* also cancel on mywellness (booking or waiting list) the removed classes,
  after confirmation.
- A weekly rule (name + day + time) automatically picks up new occurrences as soon as they appear in the calendar.

## Notifications
- Normal and high-priority (Time Sensitive: they pass through Focus and Do Not Disturb and show on Apple Watch). Test
  notification in More → Notifications.

## Apple Watch
- Status of followed classes (including *Club closed*), Start/Stop and Refresh buttons (WatchConnectivity). Notifications reach the wrist through iOS
  mirroring.

## Widgets
- Home Screen: small, medium, large. Lock Screen / StandBy: circular, rectangular, inline. They show upcoming classes, status and
  the booking counter.

## Siri, Shortcuts, Action Button
- App Intents: *Start automatic booking*, *Stop*, *Booking status*, *Refresh class calendar*. Phrases: "Avvia Wellness Booking",
  "Stato prenotazioni Wellness Booking".
- Quick actions from the Home Screen icon (long press): Start/Stop, Bookings, Classes.

## More
Since build 41 the More tab is laid out like the **Settings** app. On iPhone it is a list of topics with coloured icons —
at the top a card with the signed-in user and the gateway (like the Apple Account card), then the gateway topics (My
mywellness profile, People at the centre, mywellness profiles, Scheduler and watching, Vacations and suspensions, Gateway
security), then the app (Notifications, Appearance, Language, iCloud), then Activity log and Information — and each topic
opens its own page, which can go one level further (for example Home server → Headers). On iPad it starts in two columns
like iPad Settings: topics on the left, the chosen page on the right, which drills down inside the right column. Values
are shown next to the topics (vacation count, security score, theme, language, iCloud). Without the home server the
gateway topics are replaced by mywellness account, Club and Scheduler and watching. In a narrow iPadOS window More
falls back to the iPhone list.
- mywellness account (Keychain, compatible with iCloud Passwords AutoFill).
- App colour with alternate icon (8 colours, Icon Composer for iOS 26+), light/dark/system theme, language (Italian, English,
  Spanish, French, German). **Black** (since build 29) has a dark header with teal titles and buttons and a black icon with a
  teal calendar. Since build 29 the coloured header scrolls with the page (iOS 18+): once the large title collapses a compact
  bar in the same colour stays at the top.
- **Gateway security** (with the home server, admins only, gateway ≥ 0.2.14, since build 29): the gateway's security level
  and score (e.g. *Medium 88/100*), and a page with the checks grouped by area; tap a check for its detail and what to do.
  Same data as the *Security level* card in the gateway's web UI.
- iCloud sync of settings and classes (not the password).
- Exportable activity log, walkthrough, version and build. Since build 32 a bell at the top of every tab shows the log status (blue / orange warnings / red errors, with the count of new lines) and opens the log; since build 36 only the bell icon is coloured, on the bar's background; since build 39 it is green instead of blue when there are no warnings or errors; since build 40 it has a white outline and a thin shadow, with darker green and orange.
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
