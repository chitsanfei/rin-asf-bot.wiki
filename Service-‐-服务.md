# 通过服务部署

在前者的基础上，可以通过服务的方式将Rinbot协同系统一块启动，以Ubuntu为例。

## 编写服务

- 在`/lib/systemd/system`，新建一个asf.service

- 写入如下内容：
```
[Install]
WantedBy=multi-user.target

[Service]
EnvironmentFile=-/etc/asf/root
ExecStart=/opt/ASF/ArchiSteamFarm --no-restart --process-required --service --system-required
Restart=on-success
RestartSec=1s
SyslogIdentifier=asf-root
User=root

# ASF security hardening, all of the below entries are optional, but their existence improves security of your system
CapabilityBoundingSet=
DevicePolicy=closed
LockPersonality=yes
NoNewPrivileges=yes
PrivateDevices=yes
PrivateIPC=yes
PrivateMounts=yes
PrivateUsers=yes
ProcSubset=pid
ProtectClock=yes
ProtectControlGroups=yes
ProtectHome=read-only
ProtectHostname=yes
ProtectKernelLogs=yes
ProtectKernelModules=yes
ProtectKernelTunables=yes
ProtectProc=invisible
ProtectSystem=strict
ReadWritePaths=/opt/ASF /tmp
RemoveIPC=yes
RestrictAddressFamilies=AF_INET AF_INET6 AF_NETLINK AF_UNIX
RestrictNamespaces=yes
RestrictRealtime=yes
RestrictSUIDSGID=yes
SystemCallArchitectures=native
UMask=0077

#SecureBits=noroot-locked
#SystemCallFilter=@system-service
#SystemCallFilter=~@privileged

[Unit]
After=network.target
Description=ArchiSteamFarm Service (on root)
Documentation=https://github.com/JustArchiNET/ArchiSteamFarm/wiki

```
- 保存。

## 移动ASF位置
- 将ASF文件夹改名为`ASF`。
- 移动ASF文件夹到`/opt/`文件夹下。
- 给予相应的权限。

## 启动服务
- 启动服务（开机自启）
```
sudo systemctl enable asf
```
- 禁用服务（关闭开机自启）
```
sudo systemctl disable asf
```
- 运行服务
```
sudo systemctl start asf
```
- 关闭服务
```
sudo systemctl stop asf
```
- 查看服务状态
```
sudo systemctl status asf
```