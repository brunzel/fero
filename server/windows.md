# Windows

For Windows 10 and 11, 64-bit. All commands are for PowerShell.

## Installing

```powershell
mkdir $HOME\fero; cd $HOME\fero
curl.exe -fL -o fero-server.exe https://github.com/brunzel/fero/releases/latest/download/fero-server-windows.exe
.\fero-server.exe --dashboard
```

Open `http://localhost:5170`. If Windows asks about the firewall, allow access on private networks, or set the rule below before. If Windows warns about an unknown publisher, choose "More info", then "Run anyway": the program is not signed.

Ctrl+C saves all worlds and stops the servers.

## Firewall

Windows remembers its permission for one program file. After an update the server runs from a folder of its own, so Windows asks again, and nobody can join until somebody clicks. This rule goes by the ports instead and also holds after updates. Set it before the first start, in a PowerShell opened as administrator:

```powershell
New-NetFirewallRule -DisplayName Fero -Direction Inbound -Protocol TCP -LocalPort 5170,"5179-5199" -Action Allow -Profile Private
New-NetFirewallRule -DisplayName Fero -Direction Inbound -Protocol UDP -LocalPort 5177,5353 -Action Allow -Profile Private
```

## Starting at login

```powershell
$a = New-ScheduledTaskAction -Execute "$HOME\fero\fero-server.exe" -Argument "--dashboard" -WorkingDirectory "$HOME\fero"
$t = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$s = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
Register-ScheduledTask -TaskName Fero -Action $a -Trigger $t -Settings $s
Start-ScheduledTask -TaskName Fero
```

To stop it, use "Stop everything" in the dashboard. That saves all worlds; ending the task in the Task Scheduler does not. The worlds are in the folder `fero` in your user folder.

## Updating

Click "Update now" in the dashboard.

## Removing

Click "Stop everything" in the dashboard, then:

```powershell
Unregister-ScheduledTask -TaskName Fero -Confirm:$false
Remove-Item $HOME\fero\fero-server.exe
```

The firewall rule goes in a PowerShell opened as administrator: `Remove-NetFirewallRule -DisplayName Fero`.

The worlds stay in the folder.
