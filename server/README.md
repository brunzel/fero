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

- **Admin password:** set it in the dashboard on the server's computer or with `--admin-password`.
- **SSH tunnel**, if the server has no screen. Then open `http://localhost:5170`:

```bash
ssh -L 5170:localhost:5170 -L 5179:localhost:5179 user@server
```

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

**Lost a device?** "Sign out devices" on the admin page locks all devices of that person. Their Fero stays, a new access link brings them back.

## Going back

The admin page lists the last 10 saves of a world under "Latest saved games". "Restore" saves the current state first, then everybody continues from the chosen save by themselves.

## Updates

The dashboard looks for a new version every six hours and shows a note. **Nothing is installed until you click "Update".** Players are told in advance and come back by themselves.

Before an update all worlds are copied to `backups/`. If a world does not start with the new version, the previous version and the copies come back.

`--offline` turns the check off.

## Backups

Everything is in one folder; the guide for your system says where. Stop the server, copy the folder, done. The dashboard can also download a single world while it runs.

## Security

The connection is not encrypted. Use the server on your own network or a VPN. On the internet, put a web server with HTTPS in front of it and add `--proxy`, otherwise strangers count as sitting at the server's computer.

`SHA256SUMS` in the release contains the checksums of all files.
