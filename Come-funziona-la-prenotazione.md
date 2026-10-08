# Come funziona la prenotazione

## Regole del centro (lette dall'API)
| Campo | Wellness Town |
|---|---|
| `bookingTimeInAdvanceValue` / `dayInAdvanceStartHour` | 3 giorni prima, ore 05:00 |
| `cancellationMinutesInAdvance` | disdetta fino a 120 minuti prima |
| `bookingCloseMinutesInAdvance` | prenotazioni chiuse 5 minuti prima |
| `bookingHasWaitingList` | sì |
| Limite prenotazioni attive | 5 (impostazione del centro, non esposta dall'API) |

## Strategia dell'app
1. **Apertura**: alle 05:00 (meno l'anticipo) chiama `Book`. Se la risposta è `Booked` ha finito. Ritenta ogni 1,5 s per la finestra impostata se il server risponde che non è ancora aperta.
2. **Classe piena**: `Book` restituisce `UserAddedToWaitingList` (o `PlaceNotAvailable`). L'app resta in lista d'attesa e passa in **osservazione**.
3. **Osservazione**: interroga `class/Search` per quel giorno ogni N secondi; il gateway lo fa **senza token** (lettura pubblica, 15 s / 3 s nelle ultime 4 ore) più una lettura autenticata al minuto. Quando `availablePlaces > 0`, `numberOfParticipants < maxParticipants` o `bookingInfo.bookingUserStatus = CanBook` chiama subito `Book` (fino a 3 volte) e manda la notifica prioritaria. Se `isParticipant` diventa vero (per esempio perché hai prenotato tu dal sito) la segna come prenotata.
4. **Scadenza**: 5 minuti prima dell'inizio la lezione non è più prenotabile e l'app la segna come scaduta.
5. **Limite**: prima di ogni `Book` controlla il numero di prenotazioni attive (app + mywellness); se è al massimo aspetta che una lezione passi o venga disdetta.
