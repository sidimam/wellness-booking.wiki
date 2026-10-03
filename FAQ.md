# FAQ

**Perché alle 5 la prenotazione non è partita?** iOS non esegue l'app in background a orari precisi: all'apertura l'app deve essere in primo piano (vedi [Limiti di iOS in background](Limiti-di-iOS-in-background)). Ricevi comunque un promemoria 3 minuti prima.

**La classe è piena, che succede?** L'app ti mette in lista d'attesa e passa in osservazione: controlla i posti ogni N secondi e prenota appena se ne libera uno, avvisandoti con una notifica prioritaria.

**Posso prenotare più di 5 lezioni?** No: è il limite del centro. Lo puoi cambiare in Altro → Centro se la palestra lo modifica.

**L'app funziona con altri centri mywellness?** Sì: in Altro → Centro inserisci l'URL del widget (la parte dopo `facility/`). Le regole di apertura vengono lette dall'API.

**Serve il login?** Sì, per prenotare e per sapere quali lezioni hai già prenotato. Il calendario è visibile anche senza login.

**L'account ha la verifica in due passaggi.** Il login API restituisce `MfaRequired`: al momento non è supportato.
