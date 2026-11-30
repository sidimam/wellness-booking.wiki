# Changelog

App versions as uploaded to TestFlight (version and build). The repository keeps the detailed log of every commit in
[`changelog.md`](https://github.com/sidimam/wellness-booking/blob/main/changelog.md).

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
