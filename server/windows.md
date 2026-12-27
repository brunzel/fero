# Windows

For Windows 10 and 11, 64-bit. All commands are for PowerShell.

## Installing

```powershell
mkdir $HOME\fero; cd $HOME\fero
curl.exe -fL -o fero-server.exe https://github.com/brunzel/fero/releases/latest/download/fero-server-windows.exe
.\fero-server.exe --dashboard
```

Open `http://localhost:5170`. If Windows asks about the firewall, allow access on private networks. If Windows warns about an unknown publisher, choose "More info", then "Run anyway": the program is not signed.

Ctrl+C saves all worlds and stops the servers.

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

Click "Update" in the dashboard.

## Removing

Click "Stop everything" in the dashboard, then:

```powershell
Unregister-ScheduledTask -TaskName Fero -Confirm:$false
Remove-Item $HOME\fero\fero-server.exe
```

The worlds stay in the folder.
