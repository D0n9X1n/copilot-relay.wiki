# Run copilot-relay as a background service

This page explains how to keep `copilot-relay` running in the background on
Windows, macOS, and Linux.

## Before creating a service

Run these once in an interactive shell:

```sh
npm install -g copilot-relay@latest
copilot-relay auth
copilot-relay start
```

Then verify:

```sh
curl http://127.0.0.1:4142/healthz
curl http://127.0.0.1:4142/v1/models
```

Stop the foreground process after the check. The service manager will start it
again.

Runtime files live in:

```text
~/.copilot-relay/
  config.yaml
  github_token
  copilot_token.json
  logs/copilot-relay.log
```

Keep `host: 127.0.0.1` unless you explicitly want other machines to reach the
relay.

## Best practices

- Prefer a per-user background service. Tokens and Claude Code settings are
  user-scoped, so root/system services usually create permission and home
  directory problems.
- Always run `copilot-relay auth` interactively before enabling the service.
- Use absolute paths in service definitions. Service managers do not load your
  interactive shell profile or PATH reliably.
- Keep `logLevel: info` for normal use. Switch to `debug` only while diagnosing
  a problem, then switch back.
- Do not run multiple relay instances on the same port.
- After changing `host` or `port`, restart the service. Other config values
  hot-reload.
- Use the health endpoint for checks:

  ```sh
  curl http://127.0.0.1:4142/healthz
  ```

- App logs are always in `~/.copilot-relay/logs/copilot-relay.log`. The platform
  service logs are useful for process startup failures.

## Windows: Task Scheduler

Recommended built-in option: a per-user scheduled task that starts at logon and
restarts on failure.

Run PowerShell as your normal user:

```powershell
npm install -g copilot-relay@latest
copilot-relay auth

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

Verify:

```powershell
curl.exe http://127.0.0.1:4142/healthz
Get-ScheduledTask -TaskName "copilot-relay"
Get-ScheduledTaskInfo -TaskName "copilot-relay"
Get-Content "$env:USERPROFILE\.copilot-relay\logs\copilot-relay.log" -Tail 80
```

Stop:

```powershell
Stop-ScheduledTask -TaskName "copilot-relay"
```

Remove:

```powershell
Unregister-ScheduledTask -TaskName "copilot-relay" -Confirm:$false
```

If you need a real Windows Service before user logon, use a service wrapper such
as WinSW or NSSM and run it as the same user that owns `~/.copilot-relay`. For
Claude Code desktop use, Task Scheduler is usually simpler and safer.

## macOS: launchd LaunchAgent

Recommended option: a per-user LaunchAgent.

Find the executable path:

```sh
which copilot-relay
```

Create `~/Library/LaunchAgents/com.d0n9x1n.copilot-relay.plist`. Replace
`/opt/homebrew/bin/copilot-relay` if `which copilot-relay` prints a different
path, and replace `/Users/YOUR_USER` with your home directory:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.d0n9x1n.copilot-relay</string>

  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/copilot-relay</string>
    <string>start</string>
  </array>

  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>

  <key>WorkingDirectory</key>
  <string>/Users/YOUR_USER</string>

  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
  </dict>

  <key>StandardOutPath</key>
  <string>/Users/YOUR_USER/.copilot-relay/logs/launchd.out.log</string>
  <key>StandardErrorPath</key>
  <string>/Users/YOUR_USER/.copilot-relay/logs/launchd.err.log</string>
</dict>
</plist>
```

Load and start:

```sh
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.d0n9x1n.copilot-relay.plist
launchctl enable "gui/$(id -u)/com.d0n9x1n.copilot-relay"
launchctl kickstart -k "gui/$(id -u)/com.d0n9x1n.copilot-relay"
```

Verify:

```sh
launchctl print "gui/$(id -u)/com.d0n9x1n.copilot-relay"
curl http://127.0.0.1:4142/healthz
tail -n 80 ~/.copilot-relay/logs/copilot-relay.log
```

Stop and unload:

```sh
launchctl bootout "gui/$(id -u)" ~/Library/LaunchAgents/com.d0n9x1n.copilot-relay.plist
```

Restart after update or config socket changes:

```sh
launchctl kickstart -k "gui/$(id -u)/com.d0n9x1n.copilot-relay"
```

## Linux: systemd user service

Recommended option: a per-user `systemd --user` service.

Find the executable path:

```sh
command -v copilot-relay
```

Create the unit file:

```sh
mkdir -p ~/.config/systemd/user
RELAY_BIN="$(command -v copilot-relay)"

cat > ~/.config/systemd/user/copilot-relay.service <<EOF
[Unit]
Description=copilot-relay for Claude Code
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=${RELAY_BIN} start
WorkingDirectory=%h
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
EOF
```

Enable and start:

```sh
systemctl --user daemon-reload
systemctl --user enable --now copilot-relay.service
```

Verify:

```sh
systemctl --user status copilot-relay.service
journalctl --user -u copilot-relay.service -n 100 --no-pager
curl http://127.0.0.1:4142/healthz
tail -n 80 ~/.copilot-relay/logs/copilot-relay.log
```

Start at boot before login, if desired:

```sh
sudo loginctl enable-linger "$USER"
```

Stop:

```sh
systemctl --user stop copilot-relay.service
```

Disable:

```sh
systemctl --user disable --now copilot-relay.service
```

Restart after update or config socket changes:

```sh
systemctl --user restart copilot-relay.service
```

## Updating copilot-relay

```sh
npm install -g copilot-relay@latest
```

Then restart your service:

- Windows: `Stop-ScheduledTask` then `Start-ScheduledTask`
- macOS: `launchctl kickstart -k "gui/$(id -u)/com.d0n9x1n.copilot-relay"`
- Linux: `systemctl --user restart copilot-relay.service`

## Debugging background startup

1. Check the service manager status:
   - Windows: `Get-ScheduledTaskInfo -TaskName "copilot-relay"`
   - macOS: `launchctl print "gui/$(id -u)/com.d0n9x1n.copilot-relay"`
   - Linux: `systemctl --user status copilot-relay.service`

2. Check application logs:

   ```sh
   tail -n 120 ~/.copilot-relay/logs/copilot-relay.log
   ```

3. If startup fails, search for:

   ```sh
   grep -n "Startup preflight failed\|Invalid logLevel\|Failed to refresh Copilot token" ~/.copilot-relay/logs/copilot-relay.log
   ```

4. Temporarily enable debug logging in `~/.copilot-relay/config.yaml`:

   ```yaml
   logLevel: debug
   ```

   Restart only if you changed `host` or `port`; log level hot-reloads.
