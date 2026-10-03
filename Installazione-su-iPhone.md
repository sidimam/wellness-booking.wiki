# Installazione su iPhone

## TestFlight (consigliato)
1. In Xcode: *Product → Archive → Distribute App → TestFlight & App Store*.
   Da terminale: `xcodebuild archive` + `xcodebuild -exportArchive -exportOptionsPlist ExportOptions.plist` + `xcrun altool --upload-app`.
2. In App Store Connect aggiungi il tuo Apple ID come tester interno.
3. Installa TestFlight sull'iPhone e accetta l'invito. Le build durano 90 giorni.

## Direttamente da Xcode (7 giorni con account gratuito, 1 anno con Developer Program)
```bash
xcodegen generate
xcodebuild -project WellnessBooking.xcodeproj -scheme WellnessBooking \
  -destination 'platform=iOS,id=<UDID>' -allowProvisioningUpdates build
xcrun devicectl device install app --device <UDID> "<DerivedData>/Build/Products/Debug-iphoneos/Wellness Booking.app"
```

## Primo avvio
1. Il walkthrough spiega scheduler e osservazione; nell'ultima pagina inserisci **email e password mywellness** (tocca il campo e usa l'icona chiave della tastiera per prenderle dalle Password di iCloud).
2. Consenti le **notifiche** (anche quelle prioritarie).
3. In **Lezioni** tocca una classe → *Prenota automaticamente* (singola o ogni settimana). Il motore parte da solo.
4. In **Prenotazioni** vedi lo stato: In attesa → Prenotazione in corso → Prenotata, oppure Osservazione/Lista d'attesa.

## Apple Watch
Installa la companion dall'app Watch → "App disponibili". Le notifiche prioritarie arrivano anche al polso.
