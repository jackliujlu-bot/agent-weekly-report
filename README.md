# Agent 工作周报

一个基于 Python 的本机 AI Agent 工作记录收集与周报生成工具。包含上报 Skill、客户端、本机 SQLite 服务、中文周报网页和安装器。

## 界面预览

![Agent 工作周报页面截图](agent-weekly-report-example.jpg)

页面展示周次切换、完成/进行中/阻塞统计和工作记录卡片。

## 功能

- 收集已配置终端提交的工作记录与心跳，并在本机 SQLite 台账中去重保存。
- 按项目、任务和周次查看完成事项、进行中事项与阻塞。
- 为 Codex、Claude Code、Cursor 等支持终端配置上报规则。
- 提供 macOS、Linux、Windows 安装流程；仅使用 Python 标准库。

## 快速开始

电脑需安装 Python 3.10 或以上。下载并解压[完整部署包](downloads/agent-weekly-report-full.zip)，进入 `agent-weekly-report` 目录后运行：

```bash
# macOS / Linux
python3 install.py

# Windows
py -3 install.py
```

安装完成后按终端输出中的地址打开周报页面。更多安装、升级、卸载和故障处理说明见[部署指南](agent-weekly-report/README.md)和[接入说明](agent-weekly-report/references/setup.md)。

## 当前范围

默认服务只监听本机回环地址（`127.0.0.1`），其他电脑和云主机不能直接访问。跨设备接入需要额外配置可达且有访问控制的通道；本项目当前不提供云端中继、飞书日报/周报/月报写入或云端任务自动采集。工作记录按来源提交内容整理，心跳和上报回执不能单独证明业务成果完成。

## 源码

[查看 Skill 与完整源码](agent-weekly-report/)
