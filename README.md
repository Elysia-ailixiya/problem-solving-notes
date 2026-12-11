# problem-solving-notes

个人问题排查与解决记录。按软件或使用场景分类，每个问题独立保存，首页用于查找，完整过程放在对应文章中。

## 问题索引

### ChatGPT

| 场景 / 报错 | 记录 | 查阅提示 |
| --- | --- | --- |
| Windows App 反复重连、`os error 10061` | [代理端口不一致与修复](./ChatGPT/Windows-App-os-error-10061/README.md) | 后续已取消固定代理变量，启用 `respect_system_proxy`；第 9 节记录当前方案及验证范围 |
| 无法读取或控制 Chrome、`nodeRepl.fetch request failed` | [Chrome 控制排查](./ChatGPT/Chrome-Control-nodeRepl-fetch-failed/README.md) | 记录当时 CUA Node 代理补丁；含 [修复脚本](./ChatGPT/Chrome-Control-nodeRepl-fetch-failed/Fix-ChatGPTChromeProxy.ps1) 与 [使用说明](./ChatGPT/Chrome-Control-nodeRepl-fetch-failed/USAGE.md) |
| 无法启用远程控制、WebSocket `10060` | [远程控制超时排查](./ChatGPT/Remote-Control-WebSocket-10060/README.md) | 记录当时 TUN 权限失败与显式代理修复；固定端口方案应结合上面的当前配置记录阅读 |

### Windows 与硬件故障

| 场景 / 报错 | 记录 | 内容与当前阶段 |
| --- | --- | --- |
| DiskGenius 系统迁移后黑屏、整机卡死，PCIe 5.0 NVMe SSD 读写异常 | [PCIe 5.0 NVMe 系统盘黑屏与降速排查](./Windows/PCIe5-NVMe-System-Migration-Black-Screen/README.md) | 已验证 M2A 限制 Gen4 后 CHKDSK、新系统启动及测速恢复正常；Gen5 根因待定位 |

### Windows 与设备互联

| 场景 / 报错 | 记录 | 内容 |
| --- | --- | --- |
| iPad 访问 Windows SMB 共享 | [局域网文件共享配置与排查](./Windows-iPad/SMB-LAN-File-Sharing/README.md) | Guest 连接、自定义共享、凭据错误、额外出现 Users 共享等问题 |

### Linux 与 NAS

| 场景 / 报错 | 记录 | 内容与当前阶段 |
| --- | --- | --- |
| Intel J1900 NAS 安装 Ubuntu Server 26.04.1、UEFI GRUB 故障、DHCP 网络与 SSH | [Ubuntu Server 安装、网络与 SSH 配置记录（阶段 1–2）](./Linux/Ubuntu-Server-J1900-UEFI-GRUB-Install/README.md) | 已验证 UEFI 回退启动修复、DHCP 获取地址、APT 在线源恢复及 Windows SSH 登录；路由器 DHCP 静态绑定已由用户确认；系统升级与 Docker/Samba 等待后续 |

## 目录约定

```text
软件或场景/
└── 问题名称或关键报错/
    ├── README.md       # 问题、证据、处理和结果
    ├── USAGE.md        # 有独立工具时再添加
    ├── 修复脚本         # 有必要时再添加
    └── assets/         # 本问题使用的图片等附件，按需创建
```

沿用现有的 `ChatGPT/`、`Windows-iPad/`、`Linux/` 分类与文章路径；Windows 系统及硬件故障归入 `Windows/`。问题较多时再按需增加分类索引，避免首页不断堆叠排查全文。

## 后续维护规则

- **新增问题：** 先查已有记录。同一问题的补充排查、复发或方案更新写入原文章；原因或场景不同的问题再建目录，并更新首页索引。
- **记录结构：** 说明日期与环境、故障现象、实际证据、原因判断、处理步骤、验证结果、适用范围和回滚方式。没有输出或反馈的操作标为建议步骤。
- **方案更新：** 在文章开头标明当前适用方案和旧方案的关系，保留必要历史证据；不要让旧的固定端口命令被误当作当前配置。
- **事实边界：** 区分已执行、已验证、用户反馈与推断；一次诊断通过不写成所有功能或所有代理均已验证。
- **控制体积：** 日志只保存与问题有关的片段；图片和附件放在所属问题目录。安装包、完整运行环境、缓存和可重新生成的大文件通常用下载链接或生成说明代替。
- **信息保留：** 按本仓库所有者要求，可保留实际端口、本机地址和路径；密码、令牌、会话 Cookie、私钥等凭据不进入记录。
- **链接与历史：** 更新时检查相对链接，尽量保持现有路径；确需迁移时更新引用并保留入口。大规模删除或清理 Git 历史另行确认。

> 维护方式：在聊天中提交新问题、解决经过或整理要求后，可由助手读取仓库最新内容，完成归档、索引维护及提交。该约定不代表已启用后台自动监控。
