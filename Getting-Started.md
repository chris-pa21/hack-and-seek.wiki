# Getting Started

From the first login to a running game. Button names are given as the UI
shows them.

## 1. Register and log in

Under **Register** enter a username, e-mail and password, then log in with
username and password. The login lasts up to 7 days.

## 2. The dashboard

After logging in you land on the dashboard:

| Area | For |
|---|---|
| **VPN Settings** | your WireGuard address and the VPN config download, see [VPN Setup](VPN-Setup) |
| **Ranking** | points of your friends and yourself |
| **Game** | your games and **+ Create Game** |
| **Add Friends**, **Incoming Requests**, **My Friends** | manage friends |

## 3. Add friends

You can only put friends into a game, so first:

1. Under **Add Friends** enter the username and send the request.
2. The other person accepts it under **Incoming Requests**.
3. They then appear under **My Friends**.

## 4. Create a game

1. Open **+ Create Game** and enter a **Game Name**.
2. Add at least two teams with **+ Add Team**. For every team choose:
   - a **Team Name**,
   - a **Challenge**, the image the team's container is started from. Teams
     can get the same or different challenges,
   - the **Players** from your friends list (you can add yourself too).
3. **Create Game**. The game now shows up as **Pending** on the dashboard.

## 5. Start the game

Only the creator sees **Start Game** in the game view. Everyone else sees
"Waiting for the game creator to start the game...".

On start every team gets its container with its own flag and root password,
and all players are granted access to the game's network. The status changes
to **Running**; the view refreshes every 5 seconds.

If the start fails, nothing is left half-started: the game stays **Pending**
and can be started again.

## 6. During the game

The game view shows:

| Area | Content |
|---|---|
| **Your Machine Credentials** | IP address and root password of your **own** container |
| **Submit Flag** | input for captured flags (`HAS{...}`) |
| **Leaderboard** | all teams with IP address, challenge, points and status (Secured, Active, Defeated, Disqualified) |
| **Defeat Log** | who defeated whom and when |

How to attack and defend: [Attack and Defense](Attack-and-Defense).

## 7. The game ends

- automatically as soon as only one team is left, or
- when the creator presses **Stop Game**. The remaining team with the most
  points then wins; on a tie it is a **Draw**.

Afterwards **Game Over** shows the winner. Containers and network are deleted
and VPN access to the game ends. **Dismiss from Dashboard** removes the game
from your list; once every player has dismissed it, it is deleted.
