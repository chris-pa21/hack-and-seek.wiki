# Hack & Seek – Wiki

**Hack & Seek** is an attack-defense CTF platform: every team gets its own
deliberately vulnerable container, secures it and attacks the other teams'
containers to capture their flags. Every game runs in its own network,
isolated through WireGuard.

## For players

| Page | About |
|---|---|
| [Getting Started](Getting-Started) | register, add friends, create and start a game |
| [VPN Setup](VPN-Setup) | download the WireGuard config and connect on any device |
| [Attack and Defense](Attack-and-Defense) | secure your container, attack others, submit flags |
| [FAQ](FAQ) | points, disqualification and common problems |

## For developers and operators

The technical documentation lives in the repository, so it is versioned
together with the code:

| Document | Content |
|---|---|
| [README](https://github.com/chris-pa21/hack-and-seek/blob/main/README.md) | overview and quick start |
| [Architecture](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/architecture.md) | services, backend, data model, frontend |
| [Game lifecycle](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/game-lifecycle.md) | course of a game, points, monitoring, permissions |
| [VPN and isolation](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/vpn-and-isolation.md) | keys, firewall rules, recovery |
| [Development](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/development.md) | local development, tests, troubleshooting |
| [Challenges](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/challenges.md) | included challenges, labels, healthcheck |
| [Creating challenges](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/creating-challenges.md) | step-by-step guide |
| [Known limitations](https://github.com/chris-pa21/hack-and-seek/blob/main/docs/known-limitations.md) | deliberate trade-offs and possible fixes |
