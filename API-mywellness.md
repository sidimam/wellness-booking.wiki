# API mywellness

Endpoint ricavati dal bundle JavaScript del widget ufficiale (`widgets.mywellness.com`). Header su ogni chiamata: `X-MWAPPS-APPID: EC1D38D7-D359-48D0-A60C-D8C0B8FB9DF9`, `X-MWAPPS-CLIENT: enduserweb`, `X-MWAPPS-CLIENTVERSION`, query `_c=it-IT`; dopo il login `Authorization: Bearer <token>`.

| Scopo | Endpoint | Note |
|---|---|---|
| Login | `POST https://core.mywellness.com/v2/enduser/authentication/login` | body `{username, password, keepMeLoggedIn}` → `token`, `userContext.id` |
| Centro | `GET https://core.mywellness.com/v2/enduser/facility/detail?facilityUrl=wellnesstown` | `id`, `name` |
| Calendario | `GET https://calendar.mywellness.com/v2/enduser/class/Search?eventTypes=Class&facilityId=…&fromDate=YYYY-MM-DD&toDate=…` | pubblico; con token popola `isParticipant`, `isInWaitingList` |
| Prenota | `POST https://calendar.mywellness.com/v2/enduser/class/Book` | body `{partitionDate: 20261006, userId, classId, station: null}` → `result` ∈ `Booked`, `UserAddedToWaitingList`, `PlaceNotAvailable`, `ToMuchParticipants`, `Failed` |
| Disdici | `POST https://calendar.mywellness.com/v2/enduser/class/Unbook` | stesso body |

Campi utili di ogni lezione: `id`, `partitionDate`, `startDate`, `name`, `room`, `assignedTo`, `maxParticipants`, `numberOfParticipants`, `availablePlaces`, `isParticipant`, `isInWaitingList`, `bookingInfo.bookingOpensOn`, `bookingInfo.bookingAvailable`, `bookingInfo.cancellationMinutesInAdvance`, `bookingInfo.bookingCloseMinutesInAdvance`.
