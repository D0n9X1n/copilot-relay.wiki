# Windows：后台保活

推荐使用系统内置的任务计划程序 Task Scheduler。

## 一次性准备

用普通用户打开 PowerShell：

```powershell
npm install -g copilot-relay@latest
copilot-relay auth
```

## 创建任务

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

## 验证

```powershell
curl.exe http://127.0.0.1:4142/healthz
Get-ScheduledTask -TaskName "copilot-relay"
Get-ScheduledTaskInfo -TaskName "copilot-relay"
Get-Content "$env:USERPROFILE\.copilot-relay\logs\copilot-relay.log" -Tail 80
```

## 停止或删除

```powershell
Stop-ScheduledTask -TaskName "copilot-relay"
Unregister-ScheduledTask -TaskName "copilot-relay" -Confirm:$false
```

## 最佳实践

使用“当前用户”的计划任务。不要用 `SYSTEM` 运行，除非你明确管理独立的 home
目录和 token 缓存。

