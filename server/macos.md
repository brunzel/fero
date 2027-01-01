# macOS

For Macs with Apple silicon.

## Installing

In the terminal:

```bash
mkdir -p ~/fero && cd ~/fero
curl -fL -o fero-server https://github.com/brunzel/fero/releases/latest/download/fero-server-mac
chmod +x fero-server
./fero-server --dashboard
```

Open `http://localhost:5170`. If macOS asks whether the program may find devices on the local network or accept connections, allow it. Ctrl+C saves all worlds and stops the servers.

Download it with `curl` as shown. macOS blocks the file if it comes from a browser, because it is not signed by Apple.

## Starting at login

```bash
mkdir -p ~/Library/LaunchAgents
cat > ~/Library/LaunchAgents/fero.plist <<END
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>fero</string>
  <key>ProgramArguments</key><array><string>$HOME/fero/fero-server</string><string>--dashboard</string></array>
  <key>WorkingDirectory</key><string>$HOME/fero</string>
  <key>StandardOutPath</key><string>$HOME/fero/fero.log</string>
  <key>StandardErrorPath</key><string>$HOME/fero/fero.log</string>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><dict><key>SuccessfulExit</key><false/></dict>
  <key>ExitTimeOut</key><integer>120</integer>
</dict></plist>
END
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/fero.plist
```

Restart: `launchctl kickstart -k gui/$(id -u)/fero`. The worlds are in `~/fero`. While the Mac sleeps, nobody can play.

## Updating

Click "Update now" in the dashboard.

## Removing

```bash
launchctl bootout gui/$(id -u)/fero
rm ~/Library/LaunchAgents/fero.plist ~/fero/fero-server
```

The worlds stay in `~/fero`.
