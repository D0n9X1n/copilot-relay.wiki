# Windows: run in the background

Recommended built-in option: Task Scheduler.

## One-time setup

Run PowerShell as your normal user:

```powershell
npm install -g copilot-relay@latest
copilot-relay auth
```

## Create the scheduled task

```powershell
$relay = (Get-Command copilot-relay).Source
$action = New-ScheduledTaskAction `
  -Execute "powershell.exe" `
  -Argument "-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -Command `"& '$relay' start`""
$trigger = New-ScheduledTaskTrigger -AtLogOn
$settings = New-ScheduledTaskSettingsSet `
  -StartWhenAvailable `
  -RestartCount 999 `
  -RestartInterval (New-TimeSpan -Minutes 1) `
  -AllowStartIfOnBatteries `
  -DisallowStartIfOnBatteries:$false

Register-ScheduledTask `
  -TaskName "copilot-relay" `
  -Action $action `
  -Trigger $trigger `
  -Settings $settings `
  -Description "Run copilot-relay for Claude Code" `
  -Force

Start-ScheduledTask -TaskName "copilot-relay"
```

## Verify

```powershell
curl.exe http://127.0.0.1:4142/healthz
Get-ScheduledTask -TaskName "copilot-relay"
Get-ScheduledTaskInfo -TaskName "copilot-relay"
Get-Content "$env:USERPROFILE\.copilot-relay\logs\copilot-relay.log" -Tail 80
```

## Stop or remove

```powershell
Stop-ScheduledTask -TaskName "copilot-relay"
Unregister-ScheduledTask -TaskName "copilot-relay" -Confirm:$false
```

## Best practice

Use a per-user task. Do not run as `SYSTEM` unless you deliberately manage a
separate home directory and token cache.

