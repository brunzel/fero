# Other Linux systems

The program runs on any 64-bit Linux without further packages. The dashboard needs `curl` to find and download updates. For ARM, replace `x64` with `arm64`.

## Trying it out

```bash
mkdir fero && cd fero
curl -fLO https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-x64
chmod +x fero-server-linux-x64
./fero-server-linux-x64 --dashboard
```

Open `http://localhost:5170`. Ctrl+C saves all worlds and stops the servers.

## As a service (systemd)

```bash
sudo install -m 755 fero-server-linux-x64 /usr/local/bin/fero-server
sudo useradd --system --user-group --home-dir /var/lib/fero --no-create-home --shell /bin/false fero
curl -fsSL https://raw.githubusercontent.com/brunzel/fero/main/server/fero.service | sed 's#/usr/bin/#/usr/local/bin/#' | sudo tee /etc/systemd/system/fero.service
sudo systemctl daemon-reload
sudo systemctl enable --now fero
```

Worlds are in `/var/lib/fero`. Options go into `/etc/default/fero`, for example `FERO_OPTIONS="--offline"`. For an admin password, add the line `FERO_ADMIN_PASSWORD=...` there and run `sudo chmod 600 /etc/default/fero`, so that nobody else on the computer can read it. If an option is wrong, the service stays off until you restart it.

`journalctl -u fero` shows the output of the dashboard. That of each server is next to its world in `world.json.log`, and after a crash, what came before it is in `world.json.log.alt`. "Output" on the card of a server in the dashboard shows the last lines of both.

## Updating

Click "Update now" in the dashboard. The new version is stored in `/var/lib/fero/versions`, the installed program stays as it is.

## Removing

```bash
sudo systemctl disable --now fero
sudo rm /etc/systemd/system/fero.service /usr/local/bin/fero-server
sudo userdel fero
sudo groupdel fero 2>/dev/null
```

The worlds stay in `/var/lib/fero`.
