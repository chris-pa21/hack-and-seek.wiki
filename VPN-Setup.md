# VPN Setup

The challenge containers are only reachable through the VPN. Every player has
their own WireGuard config with a fixed address `10.8.19.x`. You set it up
once and it works for every game.

## 1. Download the config

On the dashboard under **VPN Settings** click **Download \<name\>-wg.conf**.
Your address is shown there too (**Assigned WireGuard IP**).

The file contains your private key. It belongs to you alone; don't share it.

If it says "VPN configuration is being set up" or "VPN config is not ready
yet", the VPN server is not running or still starting. Wait a moment and
reload the page.

## 2. Connect

The VPN only routes traffic to the games (`10.8.19.0/24` and
`10.200.0.0/16`) through the tunnel. The rest of your internet traffic is
unchanged.

### Windows and macOS

1. Install the WireGuard app from [wireguard.com/install](https://www.wireguard.com/install/).
2. **Import tunnel(s) from file** and pick the downloaded `.conf`.
3. **Activate**.

### Linux

```bash
sudo apt install wireguard        # or your distribution's package
sudo cp <name>-wg.conf /etc/wireguard/hns.conf
sudo wg-quick up hns              # connect
sudo wg-quick down hns            # disconnect
```

The file name (here `hns`) becomes the interface name and may be at most 15
characters long.

### Android and iOS

Install the WireGuard app from the store, tap **+** → **Import from file**
and pick the `.conf`.

## 3. Check

As long as no game is running there is nothing to reach. In a running game:

```bash
ping <IP of a container from the leaderboard>
```

If the container answers, the tunnel works. On Linux `sudo wg show` also shows
when data was last exchanged with the server (`latest handshake`).

## Problems

| Problem | Fix |
|---|---|
| no `latest handshake` | server unreachable: are you on the right network (e.g. the school network)? Is a firewall blocking the UDP port? |
| handshake works, but containers don't answer | you are not in this game, or the game is over. After a VPN server restart wait about 20–30 seconds. |
| tunnel used to work, now nothing | the server got new keys. Download the config again and re-import it. |
| download fails | the VPN server is not running; try again later. |
| ping and web pages work, but SSH hangs or says "Connection closed" | the tunnel packets are too large for your connection (common with DSL and mobile). Download the config again (it contains `MTU = 1280`) and re-import it, or add `MTU = 1280` under `[Interface]` yourself. |
