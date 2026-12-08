# Attack and Defense

Every team has a container with a vulnerable service and a flag. Goal:
capture the others' flags and protect your own. These are general tips; the
vulnerabilities themselves are for you to find in the game.

You need a connected VPN, see [VPN Setup](VPN-Setup).

## Rules

| Allowed and encouraged | Forbidden, leads to disqualification |
|---|---|
| finding and fixing vulnerabilities in your own container | shutting down the web service or making it unreachable |
| changing passwords, restricting permissions, fixing code | deleting, moving or changing the flag |
| attacking the other teams' containers | "patching" the service so it loses its function |

Every 30 seconds the platform checks every container: whether the flag is
unchanged, whether the web service answers and whether it still works. If a
check fails, the team is disqualified: −50 points for every member, the
container is removed.

## Defend

### Log in

**Your Machine Credentials** shows the IP address and root password of your
own container:

```bash
ssh root@<your IP>
```

After three wrong passwords the server drops the connection.

### First steps

1. **Get an overview:** which services run (`ps aux`), which ports are open
   (`netstat -tlnp`)?
2. **Users and passwords:** which users exist (`/etc/passwd`)? Do they have
   weak or default passwords?
3. **Read the web service:** the code is usually under `/var/www/`. Where is
   input used without checks?
4. **Check permissions:** who owns which files, who may read what? What may
   the user running the web service do (`sudo -l`)?
5. **Watch the logs:** `/var/log/nginx/access.log` shows what the other teams
   are trying.

After every change check that the web service still works normally, e.g.
with `curl http://localhost/`.

## Attack

1. **Find targets:** the **Leaderboard** lists the other teams' IP addresses;
   the **Challenge** column shows which service runs there.
2. **Understand your own container:** if an opponent has the same challenge,
   the vulnerabilities you find while defending are theirs too, as long as
   they haven't patched them.
3. **Explore the web service:** open `http://<IP>/` in the browser over the
   VPN.
4. **Find the flag:** it has the format `HAS{...}` and sits somewhere in the
   target's file system.
5. **Submit it** under **Submit Flag**.

## Points

| Event | Points |
|---|---|
| captured an opponent's flag | the challenge's points (usually 100) for every team member |
| disqualification | −50 for every member |

A captured flag defeats the other team: its container is removed and it can
no longer submit flags. Every flag counts only once. The last team standing
wins.
