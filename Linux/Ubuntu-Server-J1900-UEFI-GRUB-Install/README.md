# Intel J1900 小型 NAS：Ubuntu Server 26.04.1 安装、网络与 SSH 配置记录

> **记录日期：** 2026-11-23 至 2026-12-06  
> **阶段状态：** Ubuntu Server 26.04.1 LTS 已从内部 SSD 启动；`enp1s0` 已通过 DHCP 获取 `192.168.1.113`；OpenSSH 已安装并验证可从 Windows SSH 登录；路由器 DHCP 静态绑定已由用户确认完成。系统批量升级及 Docker、Samba 等 NAS 应用尚未完成。  
> **关键结论：** 安装阶段的 GRUB 故障通过 `grub-install --no-nvram --removable` 绕开 UEFI NVRAM 写入并验证启动；后续修复了 Netplan DHCP 与 APT 软件源，完成 SSH 远程登录，并将 NAS 的 MAC 地址绑定到固定 DHCP 地址。  
> **适用边界：** 本文基于这台设备的现场截图、安装日志和实测反馈整理；不是所有 J1900 主板的通用 BIOS 设置。文中区分**已执行/已验证**、**用户确认**与**待办/建议**。文中不包含账户密码。

## 1. 目的与环境

计划把一台老款 Intel NAS 小主机改造为 Ubuntu Server 服务器，后续在路由器就绪后配置 SSH、文件共享和容器环境；安装时希望清除原 SSD 上的旧系统。

| 项目 | 本次信息 |
| --- | --- |
| CPU | Intel Celeron J1900（64 位 x86 架构） |
| BIOS | AMI Aptio Setup Utility（界面标注 2017），`UEFI Boot = Enabled` |
| 系统镜像 | `ubuntu-26.04.1-live-server-amd64.iso` |
| 安装工具 | Windows 端 Rufus，制作可启动 U 盘 |
| 安装 U 盘 | aigo U330，安装环境中约 58.59 GiB，标记 `UBUNTU-SERV` |
| 目标系统盘 | BIWIN SSD，安装向导识别容量 29.50 GB（约 32 GB 级别） |
| 网络接口 | `enp1s0`：Realtek 千兆网卡；安装时另识别 `usb0`：小米手机 RNDIS USB 共享 |
| 最终本地账户 | `nasadmin`（现场手动创建） |
| 网络现状 | 安装阶段未联网；2026-12-06 已接入路由器，通过 DHCP 获取 `192.168.1.113`，并完成路由器 DHCP 静态绑定 |

**未确认信息：** Rufus 最终采用的具体分区方案（MBR/GPT）、整机内存容量、主板精确型号均没有现场验证记录；不凭 CPU 型号推断这些配置。

## 2. 安装流程与正常步骤

### 2.1 U 盘启动与 BIOS

最初 BIOS 中仅有旧系统相关入口，例如 `ubuntu (P0: BIWIN SSD)`、`UEFI OS (P0: BIWIN SSD)`，没有看到 U 盘入口。插入制作好的爱国者 U330 后，BIOS 出现：

- `UEFI: aigo U330 PMAP`：U 盘的 UEFI 启动入口；
- `aigo U330 PMAP`：传统启动入口；
- `P0: BIWIN SSD` 等：内部 SSD。

**已执行并验证：** 把 `UEFI: aigo U330 PMAP` 设为优先启动项并保存，随后成功进入 Ubuntu Server 安装器的语言选择界面。无需重新制作 U 盘。

### 2.2 安装类型与网络

安装器选择标准 `Ubuntu Server`，未选择 `Ubuntu Server (minimized)`，第三方驱动搜索未启用。

网络配置页实际识别：

```text
enp1s0   Realtek ... Gigabit Ethernet   not connected / autoconfiguration failed
usb0     Xiaomi Mi/Redmi (RNDIS)        DHCPv4（没有成功获得 IP）
```

USB 共享网卡能被识别，**不代表 DHCP 已成功或外网可用**。尝试使用手机 USB 网络共享时未获得 IP，因此继续离线安装；`Proxy address` 留空，软件源没有通过可用网络完成在线操作。

> 这次的联网问题与后续确定的 GRUB 错误是两个独立事项。日志中的 GRUB 直接错误是 UEFI 变量写入失败，不能再笼统归因为“没有网络”。

### 2.3 整盘安装与分区方案

用户明确要清空旧系统，因此在 `Guided storage configuration` 中选择 `Use an entire disk`，目标为 **BIWIN SSD（29.50 GB）**；取消 `Set up this disk as an LVM group`，未启用 LUKS。

分区预览显示：

| 目标设备 | 分区 | 大小 | 文件系统 | 挂载点 | 本次动作 |
| --- | --- | --- | --- | --- | --- |
| BIWIN SSD | Partition 1 | 1.049 GB | FAT32（ESP） | `/boot/efi` | 新建、格式化 |
| BIWIN SSD | Partition 2 | 28.448 GB | ext4 | `/` | 新建、格式化 |
| aigo U330 | Partition 1 | 约 58.59 GiB | FAT32 | 安装介质 | **未选择格式化** |

确认 `Confirm destructive action → Continue` 后，安装器执行了 SSD 分区、格式化、系统镜像解压等步骤。

**重要：** 整盘重装会丢失 SSD 上原有文件，但不等同于对 SSD 进行安全擦除。执行前必须辨认磁盘，不能仅凭 `/dev/sda` 这个名字照抄到其他机器。

## 3. 故障现象与定位

### 3.1 表现

安装器在 `Installing system` 阶段后期弹出：

```text
Sorry, there was a problem completing the installation.
```

安装日志停在配置启动引导附近：

```text
installing target system boot loader
installing grub to target devices
```

### 3.2 进入安装环境终端并找日志

从安装失败界面按 `Ctrl + Alt + F2`，进入安装 U 盘的临时系统终端（提示符类似 `ubuntu-server@ubuntu-server:~$`）。

```bash
ls /var/log/installer/
sudo tail -n 40 /var/log/installer/curtin-install.log
```

当时存在 `curtin-install.log`、`subiquity-server-debug.log`、`subiquity-traceback.txt` 等文件。**注意：** `ls` 的首字母是小写字母 L，不是数字 1；当时曾因输成 `1s` 出现 `command not found`，并非系统故障。

其他可选筛查命令（用于复查，并非每条都已实际执行）：

```bash
sudo grep -inE 'error|failed|grub|efibootmgr' /var/log/installer/curtin-install.log | tail -n 30
sudo tail -n 40 /var/log/installer/subiquity-traceback.txt
```

### 3.3 日志中的决定性错误

```text
Installing grub to /boot/efi.
Installing for x86_64-efi platform.
grub-install: warning: Cannot set EFI variable Boot0015.
grub-install: warning: efivarfs_set_variable: writing to fd 9 failed: Input/output error.
grub-install: error: failed to register the EFI boot entry: Input/output error.
Exit code: 1
```

解释：

1. 安装程序已进入 x86_64 UEFI GRUB 引导安装阶段；
2. GRUB 尝试将启动项注册到主板 UEFI NVRAM（`Boot0015`）；
3. 固件变量写入返回 `Input/output error`，导致该命令以非零状态退出；
4. **能确定的是“EFI 启动项注册失败”**；主板固件实现、NVRAM 容量或其他底层因素哪个才是根本硬件原因，本次没有进一步证实。

同一段日志里出现了 Perl locale 警告（如 `Setting locale failed`），但它不是本次已确认的导致安装中断的直接错误。

## 4. 现场修复：不写 NVRAM，使用 EFI 回退路径

> **本节是本次实际执行并成功的流程。** 操作位置是从安装 U 盘启动的临时 Ubuntu，**不是**新系统已经正常启动后的终端。以下设备名、挂载目录仅对应本次现场状态；迁移到其他设备之前必须重新核实。

### 4.1 核实目标 SSD 和挂载点

```bash
lsblk -f
findmnt /target
findmnt /target/boot/efi
```

实际验证结果：

```text
/dev/sda1  vfat  FAT32  → /target/boot/efi  （BIWIN EFI 分区）
/dev/sda2  ext4         → /target           （BIWIN 根分区）
/dev/sdb1  vfat  FAT32  → 安装 U 盘（UBUNTU-SERV）
```

若 `/target`、`/target/boot/efi` 不是目标系统的正确分区，**必须停止**，不能直接执行后续 GRUB 命令。

### 4.2 `curtin` 不在当前 Shell 的 PATH：改为 chroot

曾尝试：

```bash
sudo curtin in-target --target=/target -- grub-install --target=x86_64-efi --efi-directory=/boot/efi --no-nvram --removable
```

实际返回：

```text
sudo: 'curtin': command not found
```

这说明当前终端无法直接调用 `curtin`，**不是 GRUB 再次安装失败**。

先确认目标系统中 GRUB 程序存在：

```bash
ls -l /target/usr/sbin/grub-install
```

本次检查显示文件存在。

然后准备 chroot 需要的设备与虚拟文件系统（逐行执行）：

```bash
sudo mount --rbind /dev /target/dev
sudo mount --make-rslave /target/dev
sudo mount -t proc proc /target/proc
sudo mount --rbind /sys /target/sys
sudo mount --make-rslave /target/sys
sudo mount --rbind /run /target/run
sudo mount --make-rslave /target/run
```

本次过程中一度因输错命令出现 `mount: /target/sys: can't find in /etc/fstab`，修正后验证：

```bash
findmnt /target/sys
findmnt /target/run
```

两者均有挂载信息。

### 4.3 真正有效的修复命令

```bash
sudo chroot /target /usr/sbin/grub-install --target=x86_64-efi --efi-directory=/boot/efi --no-nvram --removable
```

参数含义：

- `--target=x86_64-efi`：安装 64 位 UEFI 版本的 GRUB；
- `--efi-directory=/boot/efi`：目标系统中 EFI 分区的挂载点；
- `--no-nvram`：**不尝试写入主板 UEFI 启动变量**，绕开此次报错环节；
- `--removable`：使用标准 UEFI 回退启动路径 `EFI/BOOT/BOOTX64.EFI`（虽然选项名为 removable，也可以用于这里的 SSD 分区）。

**现场返回：**

```text
Installing for x86_64-efi platform.
Installation finished. No error reported.
```

继续执行：

```bash
sudo chroot /target update-grub
sudo ls -l /target/boot/efi/EFI/BOOT/BOOTX64.EFI
```

实际观察到：

```text
Found linux image: /boot/vmlinuz-7.0.0-30-generic
Found initrd image: /boot/initrd.img-7.0.0-30-generic
done
/target/boot/efi/EFI/BOOT/BOOTX64.EFI  （文件存在）
```

`update-grub` 的 `os-prober will not be executed` 提示并非本次修复失败。

**修复局限：** 只是绕开 NVRAM 启动项写入，**没有修好主板固件写 NVRAM 的能力**；以后更换 SSD、重装或调整 GRUB/UEFI 入口时仍应留意这一点。主板是否会从回退路径自动启动，需要通过实际重启测试。

## 5. 安装中断后的账户补救与重启验证

原安装流程在 GRUB 阶段异常退出，尚未完成所有后续步骤。现场检查发现：

```bash
sudo ls /target/home
sudo chroot /target dpkg -s openssh-server | grep Status
sudo chroot /target getent passwd 1000
sudo find /target/var/lib/cloud/seed -maxdepth 3 -type f -name user-data -print 2>/dev/null
```

**观察：**

- `/target/home` 当时为空（初次还误把路径输入为 `/target/hone`）；
- `openssh-server` 返回 `is not installed`；
- 未观察到 UID 1000 用户；所检查的位置未找到 cloud-init `user-data`。

于是**手动执行**：

```bash
sudo chroot /target useradd -m -s /bin/bash -G sudo nasadmin
sudo chroot /target passwd nasadmin
```

现场返回：

```text
passwd: password updated successfully
```

密码仅在设备本地设置，**未存入仓库**。

随后建议并执行正常重启流程（相关对话给出的命令）：

```bash
sudo sync
sudo reboot
```

拔出安装 U 盘后，**实际拍照确认**内部 SSD 能启动到：

```text
Ubuntu 26.04.1 LTS localhost.localdomain tty1
localhost login:
```

以 `nasadmin` 登录成功；执行 `id` 显示：

```text
uid=1000(nasadmin) gid=1000(nasadmin) groups=1000(nasadmin),27(sudo)
```

并已通过 `cat /etc/os-release` 验证为 Ubuntu 26.04.1 LTS（Resolve Raccoon）。这证明**基础系统已从 SSD 启动、账户可登录、sudo 组存在**，但不等于所有安装器后续任务都已完成。

## 6. 首次启动后的初始网络检查（2026-11-23，历史状态）

首次成功登录后的现场命令：

```bash
ip -br addr
ls /etc/netplan
```

实际结果要点：

```text
lo       UNKNOWN  127.0.0.1/8 ::1/128
enp1s0   DOWN     （无 IPv4 地址）
/etc/netplan/00-installer-config.yaml
```

后续曾讨论 Windows 与 NAS **网线直连的备选示例地址**：

| 设备 | 建议地址（未实施） |
| --- | --- |
| Windows 有线网卡 | `192.168.50.1/24` |
| NAS `enp1s0` | `192.168.50.2/24` |

**注意：** 该静态 IP 方案**并未实际写入 Netplan，也未做 Ping 或 SSH 验证**。用户最后决定先不配置网络，等路由器安装好后再处理；后续联网优先确认路由器 DHCP，再根据实际网络考虑 DHCP 保留或静态 IP，不要机械套用上述示例网段。

已提供安全关机命令：

```bash
sudo poweroff
# 或 sudo shutdown -h now
```

对话没有获得最终关机命令执行输出，因此只记录为**已提供操作方法**，不宣称已验证关机过程。

## 7. 当前待办清单（截至 2026-12-06）

- [x] **基础系统安装与 UEFI 启动：** Ubuntu Server 26.04.1 LTS 已从 BIWIN SSD 启动，`nasadmin` 本地登录成功。
- [x] **有线网络与 DHCP：** `enp1s0` 已通过 DHCP 获取 `192.168.1.113/24`，默认网关为 `192.168.1.1`。
- [x] **路由器 DHCP 静态绑定：** 用户已确认将网卡 MAC `00:E0:70:7E:E0:32` 绑定到 `192.168.1.113`。
- [x] **APT 软件源：** 恢复在线 Ubuntu 软件源并停用安装介质 CD-ROM 源；`sudo apt update` 已成功。
- [x] **软件包状态检查：** `sudo dpkg --audit` 未报告待处理问题。
- [x] **SSH：** 已安装 `openssh-server`，启用 `ssh.socket`，并从 Windows 成功登录。
- [ ] **系统升级：** MOTD 后续提示有 210 项更新（其中 162 项为标准安全更新）；尚无执行 `sudo apt upgrade` 并完成重启验证的记录。
- [ ] **DHCP 绑定持久性复核：** 用户已确认路由器绑定条目创建成功；建议在 NAS 重启或重新获取租约后，再次确认仍获得 `192.168.1.113`。该次重启验证尚未记录。
- [ ] **主机名：** 当前会话仍显示 `localhost` / `localhost.localdomain`；曾建议改为 `ubuntu-nas`，但未确认已执行。
- [ ] **NAS 应用：** Docker、Samba、Cockpit、Portainer 等均未在本记录中安装或验证。
- [ ] **后续维护：** 根据实际需求完成系统更新、备份、存储健康检查及必要的安全加固。

> 早期提出的 Windows 与 NAS 网线直连示例地址 `192.168.50.1/24`、`192.168.50.2/24` 仅为备选方案，未实施；当前实际网络应以路由器 DHCP 地址 `192.168.1.0/24` 为准。

## 8. 复现要点与结论

| 事项 | 证据等级 | 结论 |
| --- | --- | --- |
| U 盘从 UEFI 入口启动 | 已验证 | 进入 Ubuntu Server 安装器 |
| 整盘写入 BIWIN SSD | 安装器日志和分区记录 | 分区、格式化、系统文件解压已执行 |
| 最初安装中断 | 已验证 | `grub-install` 注册 EFI 启动项时 I/O 错误 |
| `--no-nvram --removable` 修复 | 已验证 | GRUB 返回成功，回退启动文件存在 |
| 从 SSD 启动并登录 | 已验证 | `nasadmin` 正常登录，属于 sudo 组 |
| 网络与 SSH | 已验证 | DHCP 获取地址正常，OpenSSH 监听 22 端口，Windows SSH 登录成功 | 
| 路由器 DHCP 静态绑定 | 用户确认完成 | `00:E0:70:7E:E0:32` → `192.168.1.113`；绑定后的重启续租验证待补充 | 
| NAS 应用 | 未完成 | Docker、Samba 等尚未安装 |

**本次最有价值的经验：** Ubuntu Server 安装器在末尾报错时，不应立即认定磁盘或系统镜像整体损坏。优先从 `/var/log/installer/curtin-install.log` 确认具体失败命令；对于 `failed to register the EFI boot entry: Input/output error`，在核实目标盘及挂载点后，可尝试 `chroot` 中的 `grub-install --no-nvram --removable`，再以实际开机验证。切勿把这些命令无差别应用到其他设备。


## 9. 接入路由器并配置 Netplan DHCP（2026-12-06）

### 9.1 网卡与地址确认

重新接入路由器后，在 NAS 本机执行：

```bash
whoami
ip -br addr
ip route
```

本次确认的关键结果：

- 当前用户：`nasadmin`；
- 有线网卡：`enp1s0`，状态为 `UP`；
- IPv4 地址：`192.168.1.113/24`；
- 默认网关：`192.168.1.1`；
- 网卡 MAC 地址：`00:e0:70:7e:e0:32`。

### 9.2 Netplan 配置

配置文件为：

```text
/etc/netplan/00-installer-config.yaml
```

本次使用的关键配置如下（以网卡 MAC 匹配物理网卡，并通过 DHCP 获取 IPv4 地址）：

```yaml
network:
  ethernets:
    enp1s0:
      match:
        macaddress: 00:e0:70:7e:e0:32
      set-name: enp1s0
      dhcp4: true
      optional: true
  version: 2
```

配置权限并生成、应用 Netplan：

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan generate
sudo netplan apply
ip -br addr
ip route
```

应用后已观察到 `enp1s0` 处于 `UP` 状态并获得 `192.168.1.113/24`，默认路由指向 `192.168.1.1`。以上地址与接口状态有终端输出及后续截图支持。配置文件内容按当时操作记录整理，未在本次归档时从 NAS 再次逐字读取校验。

## 10. 修复 APT 软件源并检查软件包状态

### 10.1 问题现象

首次安装时选择离线安装，安装后的软件源目录中存在：

```text
/etc/apt/sources.list.d/cdrom.sources
/etc/apt/sources.list.d/ubuntu.sources.curtin.orig
```

同时 `/etc/apt/sources.list` 为空。此时需要恢复在线 Ubuntu 软件源，并避免 APT 继续尝试从安装 U 盘读取软件包。

### 10.2 恢复在线软件源

进入软件源目录：

```bash
cd /etc/apt/sources.list.d/
```

将安装器保留的 Ubuntu 源配置恢复为 APT 默认读取的文件名，并停用 CD-ROM 源：

```bash
sudo cp ubuntu.sources.curtin.orig ubuntu.sources
sudo mv cdrom.sources cdrom.sources.bak
```

随后更新软件包索引：

```bash
sudo apt update
```

**实际结果：** `apt update` 成功下载约 36.0 MB 软件包索引，输出速度约 544 kB/s；当时提示有 203 个软件包可升级。后续登录提示中升级数量显示为 210（其中 162 项为标准安全更新），属于不同检查时点的提示数量。

检查 dpkg 状态：

```bash
sudo dpkg --audit
```

**实际结果：** 未报告待处理或不完整的软件包状态。

**注意：** 本次记录确认完成了软件源修复、`apt update` 和 `dpkg --audit`；没有执行完整系统升级的确认记录，不应将“更新索引成功”误写成“所有系统更新已安装”。

### 10.3 与 APT 更新无关的 MOTD 提示

后续登录提示中出现：

```text
Failed to connect to https://changelogs.ubuntu.com/meta-release-lts.
Check your Internet connection or proxy settings.
```

该提示来自 Ubuntu 发行版信息检查。它与前述 `apt update` 成功、SSH 登录成功是不同的请求；当前证据不足以认定它导致 APT 软件源不可用，也没有记录到进一步修复该提示的操作。

## 11. 安装并启用 OpenSSH

### 11.1 安装服务端

```bash
sudo apt install openssh-server
```

安装完成后启用并启动 SSH socket：

```bash
sudo systemctl enable --now ssh.socket
```

检查状态：

```bash
systemctl status ssh.socket
ss -lntp
```

**实际验证结果：**

- `ssh.socket` 状态为 `active (listening)`，并已设置为 enabled；
- TCP 22 端口监听在 `0.0.0.0:22` 与 `[::]:22`；
- 从 Windows PowerShell 执行下列命令，已成功登录 NAS：

```powershell
ssh nasadmin@192.168.1.113
```

这证明当前局域网内的 SSH 远程登录可用。本文不记录登录密码或其他认证凭据。

## 12. 路由器 DHCP 静态地址绑定

用户随后在路由器管理后台完成 DHCP 静态地址绑定，并明确反馈绑定已完成。

| 路由器绑定项目 | 值 |
| --- | --- |
| 设备备注（建议名称） | `Ubuntu-NAS` |
| MAC 地址 | `00:E0:70:7E:E0:32` |
| 保留 IPv4 地址 | `192.168.1.113` |
| 默认网关 | `192.168.1.1` |
| 子网 | `192.168.1.0/24` |

绑定依据是 NAS 网卡 `enp1s0` 的 MAC 地址。通过路由器 DHCP 保留地址，使 NAS 继续使用 DHCP 自动获取网络参数，同时让路由器始终向该网卡分配同一个 IPv4 地址。

**状态边界：** 用户已确认路由器中绑定配置完成；当前对话没有提供绑定后 NAS 重启、DHCP 续租并再次核验地址的结果。因此，绑定条目已完成，但持久性复核仍列为待办。

## 13. 2026-12-06 当前运行状态与资源检查

本次终端截图中执行了：

```bash
whoami
ip -br addr
free -h
```

观察结果：

| 项目 | 现场结果 |
| --- | --- |
| 登录用户 | `nasadmin` |
| 网卡 | `enp1s0 UP` |
| IPv4 | `192.168.1.113/24` |
| 系统负载 | 约 0.04 |
| CPU 温度 | 约 42 ℃ |
| 进程数 | 141 |
| 根分区使用率 | 24.4%（约 27.83 GB 文件系统） |
| 内存 | 总计约 3.2 GiB；已用约 493 MiB；可用约 2.7 GiB |
| Swap | 约 3.7 GiB，截图中未使用 |

该截图证明系统当前已正常登录、有线网络处于连接状态，资源占用较低。MOTD 显示 210 项可立即应用的更新，其中 162 项为标准安全更新；尚未记录完成这些更新的操作。

---

**阶段状态总结（2026-12-06）：** Ubuntu 安装、UEFI GRUB 回退启动修复、DHCP 网络配置、APT 在线源恢复、OpenSSH 安装与 Windows SSH 登录均已完成；路由器 DHCP 静态绑定由用户确认完成。系统升级、绑定后重启续租复核、主机名调整和 NAS 应用部署仍待后续处理。


---

**维护标记：** 此文已记录 **第 1 阶段：系统安装与 UEFI 引导修复**，以及 **第 2 阶段：DHCP 网络、APT 软件源与 SSH 配置**。后续完成系统升级、DHCP 绑定后的重启复核或 NAS 应用部署时，继续更新本文件并补充验证证据。
