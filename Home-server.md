# Home server (wellness-gateway)

Since version 1.1 Wellness Booking can work in two ways:

| | iPhone only | With the home gateway (recommended) |
|---|---|---|
| Who books | the app, only in the foreground | the **wellness-gateway** container on Unraid, 24/7 |
| Watching for free places | only with the app open | continuous, even with the iPhone off |
| Profiles | one (credentials on the iPhone) | the whole family (encrypted credentials on the NAS) |
| Notifications | local | high-priority APNs push, also on Apple Watch |
| Cancelling | yes | yes, including bookings made in the Technogym app or website |

## Connecting
More → **Home server**: address (`https://booking.manieridimambro.it`, or the NAS IP on the LAN, e.g. `http://192.168.0.100:8585`),
gateway user name and password (not the mywellness ones). Signing in issues a token for this iPhone, stored in the Keychain; the
APNs token is registered with the gateway for notifications.

**Pocket ID** (since build 35, with gateway 0.2.25 and Pocket ID configured on it): the form asks the gateway what it accepts at
that address. From the internet (`https://booking.manieridimambro.it`) it shows only **Sign in with Pocket ID**: the Pocket ID
page opens inside the app, you confirm with your passkey and come back signed in (PKCE; the app gets a token for your own
profile only). At home or over the VPN (`http://192.168.0.100:8585`) user name and password stay. Link Pocket ID once,
from the gateway's web UI at home (*Impostazioni → Pocket ID*) or here in More → Home server → **Pocket ID → Link**; the
same row shows *Linked* / *Not linked* and offers **Unlink** (with a confirmation). On iOS 17.4 and later the first request
of that page carries the headers below, so Cloudflare Access with a service token keeps working.

## Cloudflare Access and other headers (optional)
If the gateway's public address is protected by Cloudflare Access, the server form already lists the two headers
`CF-Access-Client-Id` and `CF-Access-Client-Secret`: paste the service token's **Client ID** and **Client Secret**
(Zero Trust → Access → Service Auth) as their values. With **Add header** (or **+** at the top of the page) you add any other
header your proxy needs; swipe left to remove one. There is no on/off switch: every header with a name and a value is sent
on each request to the gateway, empty ones are not. Secret-looking values (secret, token, key, auth, password) are hidden
behind the eye button, and everything stays in this iPhone's Keychain.
Edit them later in More → **Headers** (the row shows how many are active). Without Access (recommended for
`booking.manieridimambro.it`) the gateway sign-in is enough.

## What changes in the app
- **Classes**: list for the selected profile/centre (menu at the top when there is more than one: the family's profiles for the
  administrator, each user's own centres), with images, places and status. "Book this one" / "Every week" create the request on
  the gateway.
- **Bookings**: gateway status (profile, active bookings x/5, next check), classes followed by every visible profile, and the
  **Booked on mywellness** section with every active booking of the profile, including those made in the Technogym app or
  website: swipe left to **cancel**. A cancellation made on mywellness is detected by the gateway (*Cancelled* status, no
  rebooking). **Removing** a followed class (swipe left) **also cancels it on mywellness**: a booked class is cancelled, a
  waiting-list entry is withdrawn; *Stop recurrence* does the same for every future class in the series. The app asks for
  confirmation and shows the result; if cancelling is not possible (for example past the 2-hour limit) the class stays in the list
  with the error.
- **Club** (gateway ≥ 0.2.16, app 1.3): the club's closures and Italian national holidays. On those days the gateway does not
  try to book: followed classes show *Club closed* and resume by themselves if the closure is removed. The administrator adds
  closures (days or a time window), removes them and marks a holiday as open; other users only see them.
- **More**: **My mywellness profile** (card with photo and all the Technogym data of the signed-in user), mywellness Profiles
  for the administrator (add/remove/sign in again), the gateway's Scheduler and watching settings (opening rules with a quota per
  rule, lead time, watching pace normally and close to the class): these are **personal settings of each user**, administrator
  or not, and apply to their own classes; the administrator sets the defaults in the web UI and *Reset to defaults* restores
  them. Also the gateway log and a test notification from the server.
- The local engine stays off: no screen kept on, no reminders.

Container documentation: <https://github.com/sidimam/wellness-gateway/wiki>.
