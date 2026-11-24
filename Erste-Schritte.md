# Erste Schritte

Vom ersten Login bis zum laufenden Spiel. Die Oberfläche ist auf Englisch,
die Namen der Knöpfe stehen deshalb hier so, wie sie angezeigt werden.

## 1. Registrieren und einloggen

Unter **Register** Benutzername, E-Mail und Passwort eingeben. Danach mit
Benutzername und Passwort einloggen. Die Anmeldung bleibt bis zu 7 Tage
bestehen.

## 2. Das Dashboard

Nach dem Login landet man im Dashboard:

| Bereich | Wofür |
|---|---|
| **VPN Settings** | eigene WireGuard-Adresse und Download der VPN-Config, siehe [VPN einrichten](VPN-einrichten) |
| **Ranking** | Punkte der eigenen Freunde und von einem selbst |
| **Game** | eigene Spiele und **+ Create Game** |
| **Add Friends**, **Incoming Requests**, **My Friends** | Freunde verwalten |

## 3. Freunde hinzufügen

In ein Spiel kann man nur Freunde einteilen. Deshalb zuerst:

1. Unter **Add Friends** den Benutzernamen eingeben und die Anfrage senden.
2. Die andere Person nimmt die Anfrage unter **Incoming Requests** an.
3. Danach steht sie unter **My Friends**.

## 4. Ein Spiel erstellen

1. **+ Create Game** öffnen und einen **Game Name** vergeben.
2. Mit **+ Add Team** mindestens zwei Teams anlegen. Für jedes Team:
   - einen **Team Name**,
   - eine **Challenge**, also das Image, aus dem der Container des Teams
     gestartet wird. Die Teams können dieselbe oder verschiedene Challenges
     bekommen,
   - die **Players** aus der eigenen Freundesliste (man kann sich auch selbst
     einteilen).
3. **Create Game**. Das Spiel steht jetzt als **Pending** im Dashboard.

## 5. Das Spiel starten

Nur wer das Spiel erstellt hat, sieht in der Spielansicht **Start Game**. Alle
anderen sehen „Waiting for the game creator to start the game...“.

Beim Start bekommt jedes Team seinen Container mit einer eigenen Flag und
einem eigenen Root-Passwort, und alle Spieler werden für das Netzwerk des
Spiels freigeschaltet. Der Status wechselt auf **Running**; die Ansicht
aktualisiert sich alle 5 Sekunden.

Schlägt der Start fehl, wird nichts halb gestartet: Das Spiel bleibt
**Pending** und kann erneut gestartet werden.

## 6. Während des Spiels

Die Spielansicht zeigt:

| Bereich | Inhalt |
|---|---|
| **Your Machine Credentials** | IP-Adresse und Root-Passwort des **eigenen** Containers |
| **Submit Flag** | Eingabefeld für erbeutete Flags (`HAS{...}`) |
| **Leaderboard** | alle Teams mit IP-Adresse, Challenge, Punkten und Status (Secured, Active, Defeated, Disqualified) |
| **Defeat Log** | wer wann wen besiegt hat |

Wie man angreift und verteidigt: [Angreifen und Verteidigen](Angreifen-und-Verteidigen).

## 7. Das Spiel endet

- automatisch, sobald nur noch ein Team übrig ist, oder
- wenn der Ersteller **Stop Game** drückt. Dann gewinnt das verbleibende Team
  mit den meisten Punkten; bei Gleichstand ist es ein **Draw**.

Danach erscheint **Game Over** mit dem Sieger. Container und Netzwerk werden
gelöscht, der VPN-Zugang zum Spiel endet. Mit **Dismiss from Dashboard**
entfernt man das Spiel aus der eigenen Liste; sobald es alle Spieler entfernt
haben, wird es gelöscht.
