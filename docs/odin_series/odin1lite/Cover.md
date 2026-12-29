---
layout: default
title: Odin1 Lite 在线文档导览
parent: Odin1Lite
nav_order: 1
---

# Odin1 Lite 在线文档导览

> Odin1 Lite 完整产品文档通过 Wiki 持续更新。快速启动手册 PDF 可在下方下载；完整说明请使用本页目录或左侧导航查阅在线文档。

欢迎使用 MindPalace **Odin1 Lite** 官方 Wiki。本文档覆盖产品硬件、安装部署、数据接口、算法使用、固件升级与常见问题等完整内容。

> Odin1 Lite 是一款集 LiDAR + RGB 相机 + IMU 于一体的紧凑型空间记忆模组（**单目 RGB**），采用 **以太网连接**（出厂 IP `192.168.1.251`），提供 ROS1 / ROS2 驱动及 HTTP Dashboard。

---

## 快速入门

1. 设备上电 → 网线接 PC → PC 设为 `192.168.1.x/24`
2. 浏览器访问 `http://192.168.1.251:8080` 查看设备状态
3. 部署驱动：参见 [7. Odin1 Lite 快速启动（Ubuntu）](7.%20Odin1Lite%20Quick%20start%20for%20ubuntu)

---

## 资源获取

| 资源 | 获取方式 |
|:--|:--|
| 快速启动手册 | [下载中文 PDF：V3.6](assets/pdf/O1Lite快速启动手册-v3.6.pdf) |
| 驱动仓库（ROS1 / ROS2） | [odin\_ros\_driver2](https://git.manifoldtech.cn/manifoldtech-sdk/odin_ros_driver2)，需官方 GitLab 账号，申请流程见 [7. Odin1 Lite 快速启动（Ubuntu）](7.%20Odin1Lite%20Quick%20start%20for%20ubuntu) |
| 固件包 | [Odin1 Lite 固件下载](https://version.manifoldtech.cn/download/o1l)，升级步骤见 [8. 固件升级](8.%20Firmware%20Upgrade) |
| 客户问题反馈登记表 | 前往 [客户问题反馈登记表]({{ '/contact.html' | relative_url }}) 页面提交 |

---

## 文档目录

| 章节 | 页面 |
|:--|:--|
| 1 | [产品概述](1.%20Product%20Overview_) |
| 2 | [硬件说明](2.%20HW%20Description_) |
| 3 | [安装指南](3.%20Installation%20Guide_) |
| 4 | [电源与连接](4.%20Power%20connection) |
| 5 | [数据输出](5.%20Data%20output_) |
| 6 | [建图与重定位建议调用流程](6.%20map%20and%20relocalizaiton%20api) |
| 7 | [Odin1 Lite 快速启动（Ubuntu）](7.%20Odin1Lite%20Quick%20start%20for%20ubuntu) |
| 8 | [固件升级](8.%20Firmware%20Upgrade) |
| 9 | [重定位功能使用说明](9.%20Relocalization%20Usr%20Guide) |
| 10 | [重定位地图获取手册](10.%20Relocalization%20Map%20Acquisition%20Guide) |
| 11 | [维护与故障排除](11.%20Maintenance) |
| 12 | [技术参数](12.%20Technical%20Specifications_) |
| 13 | [常见问题 FAQ](13.%20FAQ) |
| 14 | [PTP 时间同步](14.%20Time%20Synchronization) |

