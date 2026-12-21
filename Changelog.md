# Changelog

App versions as uploaded to TestFlight (version and build). The repository keeps the detailed log of every commit in
[`changelog.md`](https://github.com/sidimam/wellness-booking/blob/main/changelog.md).

## 1.3.0 (42) — 2026-12-21
- **UNBOOK in the class card.** Since the club-style look (build 28) the class card had no way to cancel a booking (only
  *Remove* for followed classes, nothing for bookings made in the Technogym app), and swiping a row in Bookings was the only,
  hidden, way. Now a booked class that has not ended shows a red **UNBOOK** button with a confirmation; for a recurring class
  the confirmation also offers *Cancel and stop recurrence*. A spinner shows until the gateway answers, then the card closes.
- **Bookings rows open the card** on tap; long press shows an *Unbook* menu; the swipe button is red; VoiceOver reads each
  booking as one button. Followed classes open their card (selected profile) and have a menu with *Unbook* and *Remove*.
- **Cancelling uses the class's profile**: in the list with several profiles it used to send the selected profile.
- Three new strings translated into the five languages.

## 1.3.0 (41) — 2026-12-19
- **More is laid out like Settings.** On iPhone: a list of topics with coloured icons (a card with the user and the
  gateway at the top, then the gateway topics, the app topics, the log and Information); each topic opens its own page and
  can drill down further. On iPad: two columns like iPad Settings, topics on the left and the page on the right, drilling
  down inside the right column. Values next to the topics (vacations, security score, theme, language, iCloud). Without
  the home server: mywellness account, Club, Scheduler and watching. New strings translated into the five languages.
- **The app runs natively on iPad.** Until build 40 it was iPhone-only (`TARGETED_DEVICE_FAMILY` 1) and iPadOS showed it in
  an iPhone-sized window, so the two columns could never appear. The app and the widget now target iPhone and iPad, with
  all four orientations on iPad (needed by iPadOS windowing); iPhone stays portrait. Classes, Bookings, Club and the class
  sheet were checked at full width, in landscape and in dark mode on the iPad Pro 13 simulator.

## 1.3.0 (40) — 2026-12-16
- **The log bell is easier to see**: a white outline and a thin shadow, darker green and orange, so it reads on the light
  glass of the bar with every app colour — the same icon as the gateway web UI since 0.2.28. The bell is now drawn as an
  image (`BellIcon`), because a symbol inside the bar's single `Text` can only have one colour.

## 1.3.0 (39) — 2026-12-16
- **The log bell is green when everything is fine** (it was blue), orange with warnings, red with errors — the same colours
  as the gateway web UI since 0.2.27. Background and count are unchanged.

## 1.3.0 (38) — 2026-12-16
- **Vacations and suspended subscriptions** (home server, gateway ≥ 0.2.26). *More → Vacanze e sospensioni* (also linked at
  the bottom of the Club tab) lists your periods with a date tile (blue for vacation, orange for subscription suspended),
  days, people and paused classes; **+** adds one (type, first and last day, note, and who it is for when you see more than
  one profile), a tap edits it, a swipe removes it. On those days the gateway does not book your classes: they show
  **In vacanza** / *On holiday* or **Abbonamento sospeso** / *Membership paused* (with the note) instead of *Club closed* in Classes, class details, Bookings,
  on the Watch and in the widget, and go back to waiting when the period is removed. Classes already booked inside the period
  are not cancelled automatically: they are listed with **Disdici**, and saving a period that contains some shows a notice.
- With an older gateway the page says it needs 0.2.26.

## 1.3.0 (37) — 2026-12-14
- **Classes no longer stutters when the filters appear.** In build 36 the position of the sliding bar was state of the whole
  Classes page, so every scroll step with the bar moving redrew the page (filters, days, counts, list): with ~400 classes
  one pull re-evaluated it 11 times at ~200 ms each in a Debug build. The position now lives in an observable object that
  only the bar reads.
- **Lighter redraws everywhere.** Class start and end dates parsed from text are cached, the club calendar is created once
  and date formatters are reused per language and format, instead of being rebuilt on every access. One redraw of
  Classes went from ~200 ms to 6–9 ms (Debug, simulator); the Filters sheet time slider and the automatic refresh every
  20 seconds no longer freeze scrolling either.

## 1.3.0 (36) — 2026-12-14
- **Classes: filters and days hide while you scroll, like the club's app.** At the top of the list they sit in place;
  scrolling down slides them under the coloured bar, pulling down brings them back wherever you are in the list, following
  the finger and finishing the movement when you let go (iOS 18 and later; on iOS 17 they stay pinned as before).
- **Log bell without the coloured capsule**: the button has the bar's background and only the bell icon changes colour
  (blue, orange, red); the count has the colour of the other bar buttons.

## 1.3.0 (35) — 2026-12-12
- **Classes filters like the club's app.** Each chip opens its own sheet with *Clear* and *Apply*: *Start time* with a
  two-handle slider (From 00:00 – To 23:50, 10-minute steps), *Trainer* with a grid of the club's trainers and their
  photos (from the gateway, initials when there is no photo), *Room* with checkboxes. Chips read *07:20–14:20*, the
  trainer's name or *2 Trainers*, *1 Room* / *2 Rooms*. The chosen day is filled with the app colour, today is grey.
- **Sign in with Pocket ID** (gateway 0.2.25): the server form asks the gateway what it accepts at that address; from the
  internet it hides user name and password and shows *Sign in with Pocket ID* (passkey in an in-app web session, PKCE);
  at home and over the VPN the password form stays. More → Home server → *Pocket ID* shows whether the account is linked,
  with *Link* and *Unlink*.
- **Home server on Watch, widget, Siri and quick actions**: with the gateway they show *Home gateway active* /
  *Gateway unreachable* instead of the iPhone engine (which stays off in server mode), without Start/Stop.
- 21 new strings in en/es/fr/de.

## 1.3.0 (34) — 2026-12-12
- **Classes: day picker and filters like the club's app.** At the top, pinned while the list scrolls: the filter button
  (with the number of active filters) and three menus, *Start time* (morning before 12, afternoon 12–18, evening from 18),
  *Trainer* and *Room*, built from the classes in the calendar. Below, a strip of days (SAT 12, SUN 13…): days with no
  classes for the chosen filters are dimmed, a dot marks days with classes you follow (purple when the club is closed).
- The list shows only the chosen day. An empty day says so and offers *Clear filters*; after a search or a filter leaves
  the chosen day empty, the view moves to the next day with results.
- The filter sheet holds *Bookable online only* (it used to be a toolbar button), start time, trainer and room, *Clear
  filters* and *Done*. Multiple selection works across days.
- Debug builds started with `-mockGateway` never use the saved mywellness session, sign in or read the calendar directly.
- 17 new strings in en/es/fr/de (519 in the catalogue).

## 1.3.0 (33) — 2026-12-08
- **People: where the data comes from is behind an (i)**, like the gateway's web UI (0.2.24): the fixed note under
  *Classmates* is gone. The (i) button next to the header opens a popover (a popover on iPhone too) with the same text as
  the web UI — attendees of the classes you follow or booked, public profile only, everything in the gateway's `people.db` —
  plus "People you met most often come first."
- 3 new strings in en/es/fr/de, the old note removed (502 in the catalogue).

## 1.3.0 (32) — 2026-12-07
- **Log status bell** at the top of the four tabs (Classes, Bookings, Centre, More), like the gateway's web UI (0.2.24):
  blue = no warnings or errors, orange = warnings, red = errors, with the number of lines since you last opened the log on
  this device (at most 24 h). Tapping it opens the log in a sheet; opening the log turns it blue.
- With the home server it reads the new `GET /api/v1/log/summary` of gateway 0.2.24 (with an older gateway the bell is
  hidden); without a server it counts the app's own log.
- 4 new strings in en/es/fr/de (500 in the catalogue).

## 1.3.0 (31) — 2026-12-07
- **People without the leaderboard** ("I don't want to see it any more, neither on the web nor in the app"): the MOVEs
  leaderboard section, its (i) popover and the 🏆 badge next to a member's name are gone, and so is the *MOVEs leaderboard*
  section of a member card. mywellness always returned an empty leaderboard for Wellness Town.
- The app no longer decodes `bestWeekPosition`, `bestMonthPosition` or a member card's `leaderboard`; the gateway (0.2.23)
  keeps sending them so builds 29 and 30 keep working.
- 16 strings removed from the catalogue (496 left).

## 1.3.0 (30) — 2026-12-07
- **People**: weekly MOVEs leaderboard only; the week/month switch is gone ("it isn't needed"). The past-weeks picker stays
  when the gateway has saved periods. Header *Weekly MOVEs leaderboard · centre*.
- **Empty leaderboard behind an (i)**: a short row (*No leaderboard saved yet*, *Last read failed* or *Empty leaderboard*)
  and an (i) button with a popover (also on iPhone) explaining the gateway's last hourly read: time, error, or the empty
  answer from mywellness for this centre. Uses `lastRead` from `/people/leaderboard` (gateway ≥ 0.2.20); older gateways
  show *No leaderboard saved yet*.
- 9 new strings in en/es/fr/de, 5 old ones removed.

## 1.3.0 (29) — 2026-12-06
- **Header that scrolls with the page** (iOS 18+): the coloured band moves up with the large title and the content; once the
  title collapses a compact bar in the same colour stays at the top and the cards slide under it. On iOS 17 the band stays as
  before.
- New app colour **Black**: dark header with teal titles and toolbar buttons, and an alternate icon in black with a teal
  calendar (light, dark and tinted variants, plus the Icon Composer file for iOS 26+).
- **Gateway security** (admins, gateway ≥ 0.2.14): More → Security shows the gateway's level and score; the page lists the
  checks by area with their score, and each check opens its detail and what to do. Same data as the *Security level* card in
  the web UI's Settings (`GET /api/v1/security`).
- 20 new strings in en/es/fr/de.

## 1.3.0 (28) — 2026-12-06
- **Look of the club's app**: gradient header in the app colour with large white titles (Classes, Bookings, Club, More),
  classes as cards with image, time chip, duration chip and a **BOOK** button (*this class only* / *every Monday at 16:30*),
  status chips on followed classes; class card with large image, participants, *With INSTRUCTOR*, *Information* and a bottom
  bar *Maximum N participants*.
- **Club tab**: club notices with closures and Italian national holidays from gateway 0.2.16; admins add closures (days or a
  time window), remove them and mark a holiday as open. With an older gateway the tab says it needs 0.2.16.
- New **Club closed** state (purple) in Bookings (own section), Watch and widget; it does not count in the Bookings badge.
  Closed days are greyed in Classes with a banner, and hidden by *Bookable online only*.
- Fix: in home-server mode Classes did not recognise classes already followed (local id compared with the gateway id).
- Bookings notes are transparent rows (the plain-list footer had a full-width white band); 67 new strings in
  en/es/fr/de.

## 1.2.0 (27) — 2026-12-06
- Keychain items (mywellness credentials, gateway token, headers, push token) are now **this device only**: still readable in
  the background after the first unlock, but no longer in backups or on the next iPhone. Items from older builds are converted
  at launch. Restoring a backup on a new iPhone means connecting to the gateway again.
- **Redirects to the gateway are not followed** (they would resend the custom headers and the Bearer token to the new address):
  a 3xx is an error, with a Cloudflare Access message for `*.cloudflareaccess.com`.
- Start/Stop booking from Siri, the Action Button and Shortcuts asks for Face ID or the passcode when the iPhone is locked.

## 1.2.0 (26) — 2026-11-30
- **Headers page** (More → Headers, and in the server form): the two default headers `CF-Access-Client-Id` and
  `CF-Access-Client-Secret` for Cloudflare Access, plus any other header added with **+** or *Add header*; swipe left to
  remove one. No on/off switch: every header with a name and a value is sent, empty ones are not. Warnings for missing or
  invalid names, headers the app sets itself and duplicates. The service token saved by builds up to 25 becomes the two
  default rows.
- Fix: in the welcome walkthrough the two Cloudflare rows were missing on a fresh install (the list loaded only when the
  off-screen *Connect to the gateway* button appeared); the server form there is also taller.

## Repository (2026-11-07 – 2026-11-30)
- 2026-11-30: README ("Novità 1.2") and the Features page describe 1.2 and the Headers page.
- `scripts/release.sh` finds the App Store Connect kit relative to the repository instead of a fixed path.
- `changelog.md` in the repository, rebuilt from the git history: from now on every commit adds its entry there.

## 1.2.0 (25) — 2026-10-31
- Both opening attempts of a gateway rule are shown ("Prenoto … e alle …") and the second time can be edited in the rule editor.
- Today's classes stay visible until midnight; ended ones are greyed and only open their participants.
- Member card: upcoming and past classes, each opening its participants, from which you open another member (cyclic navigation).
- Debug launch argument `-mockGateway http://localhost:8599` connects the simulator build to the gateway mock for regression tests.

## 1.2.0 (24) — 2026-10-29
- Tap a member photo to enlarge it (pinch or double tap to zoom); first and last name as headline, nickname below.
- Debug `-demoParticipants` screen for simulator tests.

## 1.2.0 (23) — 2026-10-29
- Members show their first and last name from the gateway (public mywellness profiles only); search by name.

## 1.2.0 (22) — 2026-10-29
- The expected booking time is estimated like the gateway does, never before the opening reported by the club.

## 1.2.0 (21) — 2026-10-29
- Gateway rules with a validity date and a weekly limit (Reformer at 07:01 from 1 November, at most 2 per week); the class sheet shows the time expected from the gateway rules.

## 1.2.0 (20) — 2026-10-12
- **People of the club**: weekly and monthly MOVEs leaderboard, classmates, member card with history.
- **Participants** section in the class sheet.

## 1.1.0 (19) — 2026-10-10
- Readable profile card: name and surname together, formatted dates and language, translated units, IDs and technical data behind a disclosure.

## 1.1.0 (18) — 2026-10-09
- *Remove* also cancels on mywellness (booking or waiting list), with a confirmation and a summary; *Stop recurrence* cancels the future ones.

## 1.1.0 (14–17) — 2026-10-08
- (17) Scheduler settings are personal for every user, editable by everyone, with *Back to defaults*.
- (16) The gateway Scheduler form scrolls for non-admin users too (only the controls are disabled).
- (15) Labels for the real mywellness profile fields (account name, language, regional settings, time zone); technical IDs hidden.
- (14) Several Technogym clubs per account: club switcher, Clubs section in the profile, add or remove a club. Releases uploaded with the App Store Connect API key.

## 1.1.0 (13) — 2026-10-08
- *My mywellness profile* page with all the Technogym data; watching settings (normal and near the class); texts for the separate Reformer quota.

## 1.1.0 (12) — 2026-10-07
- Stable gateway connection: refresh when the app returns to the foreground, double health check, no logout on sporadic 401s, polling even when started offline.

## 1.1.0 (10–11) — 2026-10-04
- (11) User isolation (self-only login), gateway status only in *Altro*, counters in the footer, version shown.
- (10) Per-rule limits with counters; the rule time is always applied. Gateway scheduler minimum interval 15 s.

## 1.1.0 (3–9) — 2026-10-03
- (9) Fix: removing classes failed (double-encoded id); "only bookable" filter in the toolbar; named rules take priority.
- (8) mywellness identity and profile photo, avatars; profile menu only for administrators.
- (7) Leave the waiting list; show/hide toggle on password fields.
- (6) Own profile selected by default (unless chosen otherwise), items filtered by profile, gateway online check via `/healthz`, gateway card only in *Altro*.
- (5) Invitation to link your own mywellness account; warning when viewing someone else's profile.
- (4) Connection through Cloudflare Access (service token) with clear Access error messages.
- (3) The gateway user's own profile is selected by default; "This is my mywellness account" toggle.

## 1.1.0 (2) — 2026-10-03
- **Home server mode** with [wellness-gateway](https://github.com/sidimam/wellness-gateway): several profiles, bookings around the clock, cancellation of bookings made elsewhere too, cancellation sync, APNs push notifications.
- Class images, iPhone and Apple Watch only, plain http on the local network, translations.

## 1.0.0 (1) — 2026-10-03
- First TestFlight build: iOS app with Apple Watch companion that books mywellness classes automatically.
- Class sheet with scheduler, adjustable days in advance, limit of 5 active bookings, *Osservazione* (watching for a free place), full class list.
- Widgets in several sizes, App Intents, quick actions, English, Spanish, French and German, per-class opening rules, Password AutoFill, background tasks, MIT licence.
- `scripts/release.sh`: archive, export and upload to TestFlight.
