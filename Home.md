# Hack & Seek – Wiki

**Hack & Seek** ist eine Attack-Defense-CTF-Plattform: Jedes Team bekommt
einen identischen, absichtlich verwundbaren Container, sichert ihn ab und
greift die Container der anderen Teams an, um deren Flags zu erbeuten. Jedes
Spiel läuft in einem eigenen, über WireGuard isolierten Netzwerk.

## Für Spieler

| Seite | Worum es geht |
|---|---|
| [Erste Schritte](Erste-Schritte) | Registrieren, Freunde hinzufügen, ein Spiel erstellen und starten |
| [VPN einrichten](VPN-einrichten) | WireGuard-Config herunterladen und auf jedem Gerät verbinden |
| [Angreifen und Verteidigen](Angreifen-und-Verteidigen) | den eigenen Container absichern, andere angreifen, Flags abgeben |
| [FAQ](FAQ) | Punkte, Disqualifikation und häufige Probleme |

## Für Entwickler und Betreiber

Die technische Dokumentation liegt im Repository, damit sie mit dem Code
zusammen versioniert wird:

| Dokument | Inhalt |
|---|---|
| [README](https://github.com/chris-pa21/hack-and-seek/blob/main/README.md) | Überblick und Schnellstart |
| [Architektur](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/architektur.md) | Dienste, Backend, Datenmodell, Frontend |
| [Spielablauf](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/spielablauf.md) | Lebenszyklus eines Spiels, Punkte, Monitoring, Berechtigungen |
| [VPN und Isolation](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/vpn-und-isolation.md) | Schlüssel, Firewall-Regeln, Wiederherstellung |
| [Entwicklung](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/entwicklung.md) | lokal entwickeln, testen, Fehlersuche |
| [Challenges](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/challenges.md) | mitgelieferte Challenges, Labels, Healthcheck |
| [Eigene Challenge erstellen](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/eigene-challenge-erstellen.md) | Schritt-für-Schritt-Anleitung |
| [Bekannte Einschränkungen](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/bekannte-einschraenkungen.md) | bewusste Kompromisse und mögliche Lösungen |
