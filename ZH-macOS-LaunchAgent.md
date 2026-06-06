# macOS：LaunchAgent 后台保活

推荐使用当前用户的 LaunchAgent。

## 一次性准备

```sh
npm install -g copilot-relay@latest
copilot-relay auth
which copilot-relay
```

## 创建 plist

创建文件：

```text
~/Library/LaunchAgents/com.d0n9x1n.copilot-relay.plist
```

按你的机器替换可执行文件路径和 home 目录：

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

## 加载并启动

```sh
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.d0n9x1n.copilot-relay.plist
launchctl enable "gui/$(id -u)/com.d0n9x1n.copilot-relay"
launchctl kickstart -k "gui/$(id -u)/com.d0n9x1n.copilot-relay"
```

## 验证

```sh
launchctl print "gui/$(id -u)/com.d0n9x1n.copilot-relay"
curl http://127.0.0.1:4142/healthz
tail -n 80 ~/.copilot-relay/logs/copilot-relay.log
```

## 停止或重启

```sh
launchctl bootout "gui/$(id -u)" ~/Library/LaunchAgents/com.d0n9x1n.copilot-relay.plist
launchctl kickstart -k "gui/$(id -u)/com.d0n9x1n.copilot-relay"
```

