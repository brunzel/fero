# Debian, Ubuntu, Raspberry Pi OS and Fedora

The packages set up a service that starts with the computer. For ARM (Raspberry Pi), replace `x64` with `arm64`.

## Installing

Debian, Ubuntu, Raspberry Pi OS:

```bash
curl -fLO https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-x64.deb
sudo apt install ./fero-server-linux-x64.deb
```

Fedora:

```bash
sudo dnf install https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-x64.rpm
sudo systemctl enable --now fero
```

The dashboard is then at `http://localhost:5170`. No screen on that computer? See [Administration from another device](README.md#administration-from-another-device).

If a firewall is active:

```bash
sudo ufw allow 5179:5199/tcp                                                            # Ubuntu
sudo firewall-cmd --permanent --add-port=5179-5199/tcp && sudo firewall-cmd --reload    # Fedora
```

Only if you use the dashboard from other devices without an SSH tunnel:

```bash
sudo ufw allow 5170/tcp                                                                 # Ubuntu
sudo firewall-cmd --permanent --add-port=5170/tcp && sudo firewall-cmd --reload         # Fedora
```

## Service

```bash
systemctl status fero
sudo systemctl restart fero
sudo journalctl -u fero -f
```

Options are in `/etc/default/fero`, for example `FERO_OPTIONS="--offline"`. For an admin password, add the line `FERO_ADMIN_PASSWORD=...` there and run `sudo chmod 600 /etc/default/fero`, so that nobody else on the computer can read it. Restart the service after a change. To change that password, change it there: one set on the page only lasts until the next start. The worlds are in `/var/lib/fero`.

`restart` saves all worlds. Players wait and join again by themselves.

`journalctl` shows the output of the dashboard. That of each server is next to its world, for example in `/var/lib/fero/worlds/my-server/world.json.log`. After a crash, what came before it is in `world.json.log.alt`. "Output" on the card of a server in the dashboard shows the last lines of both.

If an option is wrong, the service stays off and `journalctl` says which one. Correct it and restart the service. If it still refuses after many failed starts, run `sudo systemctl reset-failed fero` first.

## Backup

```bash
sudo systemctl stop fero
sudo cp -a /var/lib/fero ~/fero-backup-$(date +%F-%H%M)
sudo systemctl start fero
```

Every backup gets a folder of its own, for example `fero-backup-2026-12-29-1830`. To restore one, put its date in place of `<date>`. The files have to belong to the service again:

```bash
sudo systemctl stop fero
sudo cp -R ~/fero-backup-<date>/. /var/lib/fero
sudo chown -R fero: /var/lib/fero
sudo systemctl start fero
```

## Updating

Click "Update now" in the dashboard, or install the new package in the same way as the first one. The newer of the two versions runs.

If a package brings the new version, the dashboard first copies all worlds to `/var/lib/fero/backups`, one folder for each version, and keeps the last three. To go back, stop the service, install the older package, copy the world from there back to its place, run the `chown` command from above and start the service.

## Removing

```bash
sudo apt remove fero-server    # Fedora: sudo dnf remove fero-server
```

The worlds stay in `/var/lib/fero`. Delete the folder yourself if you no longer need them.
