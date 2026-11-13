# 网络与后台运行故障排查

[English](Troubleshooting) · [首页](Home)

先区分配置装载、VPN 建立、DNS 解析与上游连接。首页状态、日志和实际请求共同构成判断依据；VPN 图标存在不代表数据面可用。

## 启动与恢复

首页保留启动失败详情。原生库就绪只表示 FFI 可调用，配置还必须通过校验并装载；必要规则集缺失、出口不存在或规则类型不支持会阻止启动。诊断时记录首次错误，避免只保留后续清理错误。

Android VPN 由前台服务持有，活动隧道持有部分唤醒锁。恢复信息存放在私有 `noBackupFilesDir`，包含配置、节点选择、路由模式和本地递归 DNS 状态。主动断开或撤销 VPN 权限会禁用恢复。强行停止与厂商省电策略仍由系统控制，详见 [Android Doze 说明](https://developer.android.com/training/monitoring-device-state/doze-standby)。

## DNS 与 TLS

默认遵循订阅 DNS。“优先加密 DNS”只升级已知解析器并保留其他地址；“禁止明文 DNS”另行约束所有上游、引导解析器和域名策略。TLS 证书校验必须保持开启。`NXDOMAIN` 是域名不存在，不能改写为成功或静默切换系统 DNS。

| 现象 | 检查方向 |
| --- | --- |
| `Interrupted system call` | 转发层应重试并检查取消状态；结合后续日志判断是否恢复 |
| `no salt received` | 对端未返回 Shadowsocks 响应；核对节点 cipher、plugin、上游与同节点对照结果 |
| DNS 超时 | 分别检查引导地址、路由、上游和查询预算；不要把单次交换期限误作整组上游期限 |
| VPN 有图标但 HTTPS 不通 | 使用普通应用 UID 测试；ADB root 流量可能绕过 VPN |
| 锁屏测试无输出 | 分别检查诊断进程和 VPN 服务；测试进程冻结不等于隧道断开 |

## 真机诊断

在手机启动 VPN 后运行：

```sh
python scripts/verify_android_device.py --rounds 3
```

脚本安装独立诊断 APK，以普通应用 UID 检查 VPN 归属、DNS 与 HTTPS，结果默认保存到 `.build/android-validation/report.json`。首次安装的诊断包在结束时移除；已有诊断包保留。脚本不读取订阅、不更改节点，TLS 校验保持开启。多设备使用 `--serial`；`--delay 300` 留出锁屏观察时间。

## 历史问题

2026-11-12 的 Android 17 蜂窝网络记录中，本地递归查询 `jpushsc.m.jd.com` 的 20 次结果为 13 次 NXDOMAIN、7 次 SERVFAIL，同机 AliDNS DoH 对照成功 20 次。该设备随后关闭本地递归、改用 AliDNS DoH；这是特定网络的配置处理，不能作为所有网络的默认修复，也不证明递归根因已消除。

同期排查涉及 TLS 1.2 能力声明、降级标记、X25519 路径，以及 TUN 未确认数据保留、接收窗口、重传、零窗口探测和 FIN 顺序。相关实现属于 Courierust、Corduit 依赖；定位回归时必须核对锁文件中的实际版本，不能仅凭应用版本判断是否包含修复。旧 README 中的本机路径和临时源码覆盖不构成正式发布要求。
