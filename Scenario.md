# Normalablauf
* Besucher kommt rein, sieht den Hinweis am Tisch über die coole Webseite
* Besucher scannt QR Code, gelangt auf webpage z.B. www.xcuseme.de/verify/[restaurantid]/[tableid]
* Website zeigt Info über Verifizierung an; Backend generiert verfication Code und schickt an Raspberry PI zum anzeigen
* Besucher gibt verification code ein, gelangt dann zu Restaurant menü
* Besucher gibt Bestellungen ein und klickt bestellen
* Bestellbestätigung wird angezeigt
* Nachdem diese bestätigt wird geht REST call an Backend mit Bestellung; Notification an Restaurant für neue Bestellung
* Essen wird zubereitet und an den Kunden geliefert
* Bestellung wird auf Geliefert gesetzt
* Mampfen!
* Nutzer will bezahlen (evtl paypal) und gibt der Kassiererin Bescheid
* Kassiererin kommt und knöpft Geld ab und setzt den Tisch als erledigt
* Besucher gehen