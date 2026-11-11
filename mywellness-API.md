# mywellness API

Endpoints derived from the JavaScript bundle of the official widget (`widgets.mywellness.com`). Headers on every call:
`X-MWAPPS-APPID: EC1D38D7-D359-48D0-A60C-D8C0B8FB9DF9`, `X-MWAPPS-CLIENT: enduserweb`, `X-MWAPPS-CLIENTVERSION`, query `_c=it-IT`;
after sign-in `Authorization: Bearer <token>`.

| Purpose | Endpoint | Notes |
|---|---|---|
| Sign in | `POST https://core.mywellness.com/v2/enduser/authentication/login` | body `{username, password, keepMeLoggedIn}` → `token`, `userContext.id` |
| Centre | `GET https://core.mywellness.com/v2/enduser/facility/detail?facilityUrl=wellnesstown` | `id`, `name` |
| Calendar | `GET https://calendar.mywellness.com/v2/enduser/class/Search?eventTypes=Class&facilityId=…&fromDate=YYYY-MM-DD&toDate=…` | public; with a token it fills `isParticipant`, `isInWaitingList` |
| Book | `POST https://calendar.mywellness.com/v2/enduser/class/Book` | body `{partitionDate: 20261006, userId, classId, station: null}` → `result` ∈ `Booked`, `UserAddedToWaitingList`, `PlaceNotAvailable`, `ToMuchParticipants`, `Failed` |
| Cancel | `POST https://calendar.mywellness.com/v2/enduser/class/Unbook` | same body |

Useful fields of each class: `id`, `partitionDate`, `startDate`, `name`, `room`, `assignedTo`, `maxParticipants`,
`numberOfParticipants`, `availablePlaces`, `isParticipant`, `isInWaitingList`, `bookingInfo.bookingOpensOn`,
`bookingInfo.bookingAvailable`, `bookingInfo.cancellationMinutesInAdvance`, `bookingInfo.bookingCloseMinutesInAdvance`.
