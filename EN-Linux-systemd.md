# Linux: systemd user service

Recommended option: `systemd --user`.

## One-time setup

```sh
npm install -g copilot-relay@latest
copilot-relay auth
command -v copilot-relay
```

## Create the user service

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

## Enable and start

```sh
systemctl --user daemon-reload
systemctl --user enable --now copilot-relay.service
```

## Verify

```sh
systemctl --user status copilot-relay.service
journalctl --user -u copilot-relay.service -n 100 --no-pager
curl http://127.0.0.1:4142/healthz
tail -n 80 ~/.copilot-relay/logs/copilot-relay.log
```

## Optional: start before login

```sh
sudo loginctl enable-linger "$USER"
```

## Stop, disable, restart

```sh
systemctl --user stop copilot-relay.service
systemctl --user disable --now copilot-relay.service
systemctl --user restart copilot-relay.service
```

