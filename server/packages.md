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

## Service

```bash
systemctl status fero
sudo systemctl restart fero
sudo journalctl -u fero -f
```

Options are in `/etc/default/fero`, for example `FERO_OPTIONS="--offline"`. Restart the service after a change. The worlds are in `/var/lib/fero`.

## Updating

Click "Update" in the dashboard, or install the new package in the same way as the first one. The newer of the two versions runs.

## Removing

```bash
sudo apt remove fero-server    # Fedora: sudo dnf remove fero-server
```

The worlds stay in `/var/lib/fero`. Delete the folder yourself if you no longer need them.
