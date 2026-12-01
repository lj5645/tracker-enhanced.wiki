# Aquatic Tracker 增强版

高性能 BitTorrent Tracker，支持 **UDP / HTTP / WebSocket** 三种协议，在
[aquatic](https://github.com/greatest-ape/aquatic) 基础上增加了生产环境所需的
封禁、过滤、监控与运维能力。

## 语言

- **中文**（当前）
- [English](Home)

## 导航

| 页面 | 内容 |
|---|---|
| [快速开始](Getting-Started-zh) | 下载、环境要求、从零安装（systemd）、常见问题 |
| [配置说明](Configuration-zh) | **全部配置项**（默认值、启动校验、完整示例、使用方法与排错） |
| [增强功能](Features-zh) | IP 封禁、客户端封禁、请求过滤、自动封禁 |
| [监控](Monitoring-zh) | Prometheus 指标与 Grafana 面板 |
| [性能调优](Performance-Tuning-zh) | 内核参数、NOTRACK、多发行版调优脚本 |
| [部署](Deployment-zh) | systemd 单元、升级流程、日志 |
| [更新日志](Changelog-zh) | 版本历史 |

## 特性一览

- **协议**：UDP、HTTP、WebSocket（WebTorrent）三种，一个二进制
- **性能**：单机百万级 peers、UDP 百万 QPS 量级（视硬件）
- **封禁**：IP / CIDR 封禁、吸血客户端封禁、非标 peer_id 检测、自动封禁
- **过滤**：SQL 注入、路径遍历、爬虫 UA、缺 UA、私网地址
- **监控**：Prometheus 指标 + 自带 Grafana 面板
- **运维**：配置热重载、多发行版内核调优脚本、systemd 单元

## 来源

上游项目：[greatest-ape/aquatic](https://github.com/greatest-ape/aquatic)（Apache-2.0）。
本仓库的增强改动与上游差异见 [更新日志](Changelog-zh)。
