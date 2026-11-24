# Angreifen und Verteidigen

Jedes Team hat einen Container mit einem verwundbaren Dienst und einer Flag.
Ziel: die Flags der anderen erbeuten und die eigene schützen. Hier stehen
allgemeine Tipps; die Schwachstellen selbst findet man im Spiel.

Voraussetzung ist ein verbundenes VPN, siehe [VPN einrichten](VPN-einrichten).

## Spielregeln

| Erlaubt und erwünscht | Verboten, führt zur Disqualifikation |
|---|---|
| Schwachstellen im eigenen Container finden und beheben | den Webdienst abschalten oder unerreichbar machen |
| Passwörter ändern, Rechte einschränken, Code reparieren | die Flag löschen, verschieben oder verändern |
| die Container der anderen Teams angreifen | den Dienst so „patchen“, dass er seine Funktion verliert |

Alle 30 Sekunden prüft die Plattform jeden Container: ob die Flag unverändert
da ist, ob der Webdienst antwortet und ob er noch funktioniert. Schlägt eine
Prüfung fehl, ist das Team disqualifiziert: −50 Punkte für jedes Mitglied,
der Container wird entfernt.

## Verteidigen

### Einloggen

Unter **Your Machine Credentials** stehen IP-Adresse und Root-Passwort des
eigenen Containers:

```bash
ssh root@<eigene IP>
```

Nach drei falschen Passwörtern trennt der Server die Verbindung.

### Erste Schritte

1. **Überblick verschaffen:** Welche Dienste laufen (`ps aux`), welche Ports
   sind offen (`netstat -tlnp`)?
2. **Benutzer und Passwörter:** Welche Benutzer gibt es (`/etc/passwd`)? Haben
   sie schwache oder Standard-Passwörter?
3. **Webdienst lesen:** Der Code liegt meist unter `/var/www/`. Wo werden
   Eingaben ungeprüft verwendet?
4. **Rechte prüfen:** Wem gehören Dateien, wer darf was lesen? Was darf der
   Benutzer, unter dem der Webdienst läuft (`sudo -l`)?
5. **Logs beobachten:** `/var/log/nginx/access.log` zeigt, was die anderen
   Teams versuchen.

Nach jeder Änderung prüfen, dass der Webdienst noch normal funktioniert,
z. B. mit `curl http://localhost/`.

## Angreifen

1. **Ziele finden:** Im **Leaderboard** stehen die IP-Adressen der anderen
   Teams, in der Spalte **Challenge** steht, welcher Dienst dort läuft.
2. **Den eigenen Container verstehen:** Hat ein Gegner dieselbe Challenge,
   sind die Schwachstellen, die man beim Verteidigen findet, auch seine,
   solange er sie nicht gepatcht hat.
3. **Webdienst untersuchen:** im Browser über das VPN `http://<IP>/` öffnen.
4. **Flag finden:** Sie hat das Format `HAS{...}` und liegt irgendwo im
   Dateisystem des Ziels.
5. **Abgeben:** unter **Submit Flag** eintragen.

## Punkte

| Ereignis | Punkte |
|---|---|
| fremde Flag erbeutet | Punkte der Challenge (meist 100) für jedes Mitglied des Teams |
| Disqualifikation | −50 für jedes Mitglied |

Eine erbeutete Flag besiegt das andere Team: Sein Container wird entfernt und
es kann keine Flags mehr abgeben. Jede Flag zählt nur einmal. Das letzte Team,
das übrig bleibt, gewinnt.
