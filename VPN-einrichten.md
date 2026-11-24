# VPN einrichten

Die Challenge-Container sind nur über das VPN erreichbar. Jeder Spieler hat
eine eigene WireGuard-Config mit einer festen Adresse `10.8.19.x`. Sie wird
einmal eingerichtet und gilt für alle Spiele.

## 1. Config herunterladen

Im Dashboard unter **VPN Settings** auf **Download \<name\>-wg.conf** klicken.
Dort steht auch die eigene Adresse (**Assigned WireGuard IP**).

Die Datei enthält den privaten Schlüssel. Sie gehört nur einem selbst und wird
nicht weitergegeben.

Steht dort „VPN configuration is being set up“ oder „VPN config is not ready
yet“, läuft der VPN-Server gerade nicht oder startet noch. Kurz warten und die
Seite neu laden.

## 2. Verbinden

Das VPN leitet nur den Verkehr zu den Spielen (`10.8.19.0/24` und
`10.200.0.0/16`) durch den Tunnel. Der restliche Internetverkehr bleibt
unverändert.

### Windows und macOS

1. Die WireGuard-App von [wireguard.com/install](https://www.wireguard.com/install/) installieren.
2. **Tunnel aus Datei importieren** und die heruntergeladene `.conf` wählen.
3. **Aktivieren**.

### Linux

```bash
sudo apt install wireguard        # bzw. das Paket der eigenen Distribution
sudo cp <name>-wg.conf /etc/wireguard/hns.conf
sudo wg-quick up hns              # verbinden
sudo wg-quick down hns            # trennen
```

Der Name der Datei (hier `hns`) wird zum Namen des Interfaces und darf
höchstens 15 Zeichen haben.

### Android und iOS

WireGuard-App aus dem Store installieren, **+** → **Aus Datei importieren**
und die `.conf` auswählen.

## 3. Prüfen

Solange kein Spiel läuft, gibt es nichts zu erreichen. In einem laufenden
Spiel:

```bash
ping <IP eines Containers aus dem Leaderboard>
```

Antwortet der Container, funktioniert der Tunnel. Unter Linux zeigt
`sudo wg show` außerdem, wann zuletzt Daten mit dem Server ausgetauscht
wurden (`latest handshake`).

## Probleme

| Problem | Lösung |
|---|---|
| kein `latest handshake` | Server nicht erreichbar: im richtigen Netz (z. B. Schulnetz)? Blockiert eine Firewall den UDP-Port? |
| Handshake da, aber Container antworten nicht | Man ist nicht in diesem Spiel, oder das Spiel ist schon vorbei. Nach einem Neustart des VPN-Servers bis zu 15 Sekunden warten. |
| Tunnel ging bisher, jetzt gar nicht mehr | Der Server hat neue Schlüssel bekommen. Config neu herunterladen und neu importieren. |
| Download schlägt fehl | VPN-Server läuft nicht; später erneut versuchen. |
