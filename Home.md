# copilot-relay Wiki

Choose a language:

## English

- [How copilot-relay works](EN-How-It-Works)
- [Configuration](EN-Configuration)
- [Logs and troubleshooting](EN-Logging-Troubleshooting)
- Run as a long-lived background service — setup, verification, shutdown:
  - [Windows Task Scheduler](EN-Windows-Service)
  - [macOS LaunchAgent](EN-macOS-LaunchAgent)
  - [Linux systemd user service](EN-Linux-systemd)

Each service page covers registering the relay so it survives reboots, a
three-layer check for whether it is *actually* working rather than merely
listening, and how to stop it — including how `copilot-relay stop` interacts with
the platform's own restart policy.

## 中文

- [运行原理](ZH-How-It-Works)
- [配置说明](ZH-Configuration)
- [日志与问题排查](ZH-Logging-Troubleshooting)
- 后台长期运行 —— 注册、验证、停止：
  - [Windows 任务计划程序](ZH-Windows-Service)
  - [macOS LaunchAgent](ZH-macOS-LaunchAgent)
  - [Linux systemd 用户服务](ZH-Linux-systemd)

每个平台页面都包含：如何注册成重启后仍然存活的服务、如何用三层检查确认它**真的**能用
（而不只是端口在监听）、以及如何停止它 —— 包括 `copilot-relay stop` 与平台自身重启策略
之间的关系。
