# How booking works

## Centre rules (read from the API)
| Field | Wellness Town |
|---|---|
| `bookingTimeInAdvanceValue` / `dayInAdvanceStartHour` | 3 days before, at 05:00 |
| `cancellationMinutesInAdvance` | cancel up to 120 minutes before |
| `bookingCloseMinutesInAdvance` | bookings close 5 minutes before |
| `bookingHasWaitingList` | yes |
| Active booking limit | 5 (centre setting, not exposed by the API) |

## The app's strategy
1. **Opening**: at 05:00 (minus the lead time) it calls `Book`. If the answer is `Booked` it is done. If the server replies that
   booking is not open yet, it retries every 1.5 s for the configured window.
2. **Full class**: `Book` returns `UserAddedToWaitingList` (or `PlaceNotAvailable`). The app stays on the waiting list and
   switches to **watching**.
3. **Watching**: it queries `class/Search` for that day every N seconds; the gateway does this **without a token** (public read,
   15 s / 3 s in the last 4 hours) plus one authenticated read per minute. When `availablePlaces > 0`,
   `numberOfParticipants < maxParticipants` or `bookingInfo.bookingUserStatus = CanBook` it calls `Book` immediately (up to 3
   times) and sends the high-priority notification. If `isParticipant` becomes true (for example because you booked on the
   website) it marks the class as booked.
4. **Expiry**: 5 minutes before the start the class can no longer be booked and the app marks it as expired.
5. **Limit**: before every `Book` it checks the number of active bookings (app + mywellness); at the maximum it waits until a
   class is over or cancelled.
