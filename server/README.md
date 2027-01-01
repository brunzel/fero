# Fero server

Play together: one computer runs the server, everybody else opens its address in a browser. One factory, 2 to 8 people.

## Installing

| System | Guide |
|---|---|
| Debian, Ubuntu, Raspberry Pi OS (64-bit), Fedora | [packages.md](packages.md) |
| Other Linux systems | [linux.md](linux.md) |
| macOS (Apple silicon) | [macos.md](macos.md) |
| Windows | [windows.md](windows.md) |

Just trying it out? Download the program for your system from the [latest release](https://github.com/brunzel/fero/releases/latest) and start it with `--dashboard`. It is a single file, the game is built in.

## First steps

1. Open the dashboard: `http://localhost:5170` on the server's computer. For each world it shows a map of the main factory and statistics, renewed with every save.
2. Create a server. It gets its own world and port, the first one is 5179.
3. Everybody opens `http://<address of the computer>:5179` and joins. On most networks `http://fero.local:5179` works too.

You need one CPU core and about 100 MB of memory per world.

**Firewall:** allow TCP 5179 to 5199 for the game and 5170 for the dashboard. UDP 5177 and 5353 are only for finding games on the network.

## Administration from another device

From other devices the dashboard and the admin pages are locked. There are two ways:

- **Admin password:** set it in the dashboard on the server's computer, or at startup with `--admin-password` or the environment variable `FERO_ADMIN_PASSWORD`. A password given at startup counts again after every start, so change it there and not on the page. Other users of the computer can read the option in the list of processes, but not the variable.
- **SSH tunnel**, if the server has no screen. Then open `http://localhost:5170`:

```bash
ssh -L 5170:localhost:5170 -L 5179:localhost:5179 user@server
```

With `--proxy` the tunnel needs the admin password too.

In the game, other devices need an admin password as well to open another factory, open an earlier world or start anew. That is the one of the server itself, not the one of the dashboard: click "Manage" next to the server in the dashboard and set it under "Access from other devices". The password for joining is not enough. Without the server's own admin password this only works on its computer, and nowhere with `--proxy` or in Docker.

## Who can play

Choose on the admin page of a server ("Manage" in the dashboard), under "Who can play":

| Setting | Who gets in |
|---|---|
| everybody on the network | everybody who knows the address |
| with the password | everybody who knows the password |
| only with an access link | people you have invited |

People who have played on the server before can still get in, with one exception: "with the password" asks everybody who did not come by an access link.

**Access links** replace accounts. Create one next to a player or under "Invite a new person" and pass it on, as a link or a QR code. It works once, within seven days. After that the server recognizes the browser.

**Another device:** in the game, open the menu (Esc) and click "Another device". Scan the code with a phone or tablet. On a computer, open the link or type the twelve characters on the join page. The code is valid for ten minutes. You can sign in on several devices and play on one at a time; the one that joined last takes over.

**Lost a device?** "Sign out devices" on the admin page locks all devices of that person. Their Fero stays, a new access link brings them back. Going back to an earlier save does not let the lost device in again.

**Wrong name?** "Rename" on the admin page gives a person another one, also while they are playing.

**No place left?** A saved game keeps a place for 100 people. "Free the place" on the admin page gives the one of somebody who is no longer coming to the next new person.

**Banned somebody?** A banned person still knows the password. Change it after the ban, or let people in with access links only.

**Too many attacks?** Set "Skarn" to "peaceful" in the settings on the admin page. It takes effect at once, and you can switch it back at any time.

## Going back

The admin page lists the saves of a world under "Latest saved games": the last 10, one per hour for the last 24 hours and one for each of the last 14 days of play. "Restore" saves the current state first, then everybody continues from the chosen save by themselves.

If a world file is damaged, for example after a power failure, the dashboard says so and offers "Start with the latest saved game". The damaged file is kept with the ending `.alt`.

If a server does not start or is stopped, click "Latest saved games …" on its card in the dashboard, choose one and start the server. The current world is kept next to it.

## Stopping and restarting

If somebody is playing, "Stop" and "Restart" in the dashboard also offer "In 5 minutes, announced in the game". Until then you can cancel it there.

## Updates

The dashboard looks for a new version every six hours and shows a note. **Nothing is installed until you click "Update now".** Players are told in advance and come back by themselves.

Before an update all worlds are copied to `backups/`. If a world does not start with the new version, the previous version and the copies come back. A package or a Docker image that brings the new version also gets these copies, but not the way back by itself.

`--offline` turns the check off.

## Backups

Everything is in one folder; the guide for your system says where. Stop the server, copy the folder, done. The kept saves take up to 47 times the size of a world. On the admin page of a server ("Manage" in the dashboard) you can also download its world while it runs.

**Restoring a backup:** stop the server, copy the folder back, start the server. The files have to belong to the user the server runs as. Otherwise it does not start and says which file it cannot read. With a package or as a service: `sudo chown -R fero: /var/lib/fero`.

If saving fails or the disk is almost full, the admin page says so in red at the top. The dashboard shows it on the card of that server. Monitoring tools can look for `"gut":true` in `http://<address of the computer>:5179/info`. It turns to `false` if the last attempt to save failed. `gesichert` is the time of the last save in milliseconds since 1970, `spieler` the number of people playing.

## Security

The connection is not encrypted. Use the server on your own network or a VPN. On the internet, put a web server with HTTPS in front of it and start Fero with `--proxy` and an admin password. Without `--proxy`, strangers count as sitting at the server's computer. With it nobody does, so without an admin password nobody gets into the dashboard and the admin pages, not even there. That web server has to pass on the address of the visitor, so that wrong passwords only slow down the one who enters them. Caddy does it by itself, nginx needs these lines:

```
location / {
  proxy_pass http://127.0.0.1:5179;
  proxy_http_version 1.1;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection "upgrade";
  proxy_set_header Host $http_host;
  proxy_set_header X-Forwarded-For $remote_addr;
  client_max_body_size 96m;
}
```

`Upgrade`, `Connection` and `Host` let players join. Without the last line nginx refuses factories that players upload.

With the dashboard, every server needs a name of its own there. Enter it as the "Public address" of the server, then "Play" and "Manage" lead to it. With Caddy it looks like this:

```
dash.example.org {
	reverse_proxy 127.0.0.1:5170
}
fero.example.org {
	reverse_proxy 127.0.0.1:5179
}
```

`SHA256SUMS` in the release contains the checksums of all files.
