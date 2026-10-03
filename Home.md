# Wellness Booking

**Wellness Booking** è un'app nativa per **iPhone e iPad** (con companion **Apple Watch** e widget) che prenota da sola le lezioni di un centro **Technogym mywellness** (ad esempio Wellness Town, Roma) nell'istante in cui si aprono le prenotazioni e, quando una classe è piena, tiene un'**osservazione** continua per prendere al volo i posti che si liberano.

L'app usa le stesse API della web app ufficiale (`widgets.mywellness.com`) con le credenziali mywellness dell'utente. Non contiene cataloghi, server intermedi o pubblicità.

## Indice wiki

- **[Funzioni](Funzioni)** — cosa fa l'app: lezioni, scheduler, osservazione, limite prenotazioni, notifiche, Watch, widget, Siri
- **[Come funziona la prenotazione](Come-funziona-la-prenotazione)** — regole di mywellness (apertura, lista d'attesa, limite) e strategia dell'app
- **[Installazione su iPhone](Installazione-su-iPhone)** — Xcode, TestFlight, primo avvio e login
- **[Build e firma](Build-e-firma)** — compilare dal sorgente con XcodeGen e Xcode 27
- **[Limiti di iOS in background](Limiti-di-iOS-in-background)** — perché l'app chiede di restare in primo piano all'apertura e quali alternative esistono
- **[API mywellness](API-mywellness)** — endpoint ricavati dal widget ufficiale
- **[Privacy](Privacy)** — quali dati tratta l'app e dove li salva
- **[FAQ](FAQ)**

Codice: <https://github.com/sidimam/wellness-booking> · Licenza MIT.
