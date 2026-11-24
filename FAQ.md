# FAQ

### Wer darf ein Spiel starten oder stoppen?
Nur wer es erstellt hat. Verlässt der Ersteller ein beendetes Spiel, übernimmt
ein anderer Spieler die Rolle.

### Warum kann ich jemanden nicht in mein Team einteilen?
In Teams kann man nur Freunde einteilen. Erst eine Freundschaftsanfrage
schicken und annehmen lassen, siehe [Erste Schritte](Erste-Schritte#3-freunde-hinzufügen).

### Wie bekomme ich Punkte?
Für jede erbeutete fremde Flag bekommt jedes Mitglied des Teams die Punkte der
Challenge. Bei einer Disqualifikation verliert jedes Mitglied 50 Punkte. Die
Punkte zählen über alle Spiele und erscheinen im **Ranking**.

### Warum wurden wir disqualifiziert?
Eine der Prüfungen alle 30 Sekunden ist fehlgeschlagen: Die Flag war
verändert oder weg, der Webdienst hat nicht geantwortet, oder der Healthcheck
der Challenge ist fehlgeschlagen. Häufige Ursache ist ein Patch, der den Dienst
mit kaputt macht. Siehe [Angreifen und Verteidigen](Angreifen-und-Verteidigen#spielregeln).

### Was passiert, wenn mein Team besiegt ist?
Der Container wird entfernt, und das Team kann keine Flags mehr abgeben. Das
Spiel läuft für die anderen weiter.

### Ich bin plötzlich ausgeloggt.
Das Backend wurde neu gestartet; dabei gehen alle Anmeldungen verloren. Einfach
neu einloggen, laufende Spiele sind nicht betroffen.

### Mein VPN geht nicht mehr.
Siehe [VPN einrichten → Probleme](VPN-einrichten#probleme). Meist hilft es,
kurz zu warten oder die Config neu herunterzuladen.

### Brauche ich für jedes Spiel eine neue VPN-Config?
Nein. Die Config gilt für alle Spiele; freigeschaltet wird man automatisch für
das Spiel, in dem man gerade ist.

### Wie lange bleibe ich eingeloggt?
Bis zu 7 Tage, solange das Backend nicht neu gestartet wird.
