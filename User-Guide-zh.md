# 配置与路由

[English](User-Guide) · [首页](Home)

ArcadiaPlus 读取 Clash 形态的配置。导入订阅或本地文件后，选择配置、选择节点，再启动连接。节点、订阅与服务器由使用者自行提供。

## 规则

规则表由配置转换逐条翻译给引擎，支持的类型与语义：

| 类型 | 语义 |
| --- | --- |
| `DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD` / `DOMAIN-REGEX` | 域名匹配；正则原样交给引擎编译，`(?-i)` 之类内联标志按 Clash 语义生效 |
| `GEOIP` | 国家码匹配；`LAN` / `PRIVATE` 不需要数据库，其余需要 `Country.mmdb`（随包分发，缺失时记录原因，规则不会命中） |
| `IP-CIDR` / `IP-CIDR6` / `SRC-IP-CIDR` | 地址段匹配；`no-resolve` 原样透传，带该标志的规则只看客户端给的地址，不触发解析 |
| `DST-PORT` / `SRC-PORT` / `IN-PORT` | 端口与端口区间（`80,443,1000-2000`） |
| `IN-TYPE` / `IN-NAME` / `IN-USER` | 连接从哪个 inbound 进来、用什么协议、以哪个用户通过认证（比较时忽略大小写） |
| `PROCESS-NAME` / `PROCESS-PATH` | 进程匹配 |
| `NETWORK` | `tcp` / `udp` |
| `RULE-SET` | 引用 `rule-providers`；引擎只读本地文件，下载、校验、缓存与刷新都在 Dart 侧完成 |
| `GEOSITE` | 按同名 provider 匹配；`cn`、`geolocation-!cn`、`category-ads-all`、`private` 可补齐对应的 Loyalsoldier 数据，其余类别需提供兼容规则集 |
| `AND` / `OR` / `NOT` | 逻辑组合，支持括号嵌套，如 `AND,((DOMAIN-SUFFIX,a.com),(NETWORK,tcp)),PROXY` |
| `MATCH` / `FINAL` | 兜底规则 |

运行配置遇到不支持的规则（例如 `SCRIPT`、`PROCESS-PATH-REGEX`、`SUB-RULE`）会给出错误并停止加载；不支持的二进制规则集也不会被当作文本装载。更新下载失败时保留最近一次有效缓存，没有有效缓存的必要规则集必须先补齐。

## 协议状态

| 协议 | 实现来源 | 说明 |
| --- | --- | --- |
| HTTP / SOCKS5 | corduit | 出入站路径均在引擎内 |
| Shadowsocks | corduit | 含 AEAD 与流密码路径；SIP003 插件 `obfs`（simple-obfs http/tls）、`v2ray-plugin`（websocket + mux 帧化，默认开——与参考服务端/mihomo 一致，`mux: false` 关闭；`skip-cert-verify` 与自定义 `headers` 均透传）与 `shadow-tls`（v3）均为原生实现，带插件的节点照常转换（未实现的插件与选项按名字拒绝）；插件只塑形 TCP，因此带插件的节点自动关闭 UDP |
| ShadowsocksR | corduit | 流密码 + protocol/obfs 插件层；`auth_chain_*`、`random_head`、AEAD 方法与异域块密码明确拒绝并给出原因 |
| VMess / VLESS / Trojan | corduit | 含 WebSocket、gRPC、TLS 传输 |
| Hysteria 1 / Hysteria 2 / TUIC | corduit（`hysteria`、`hysteria2`、`tuic` feature） | QUIC 路径，本构建全部启用 |
| Snell | corduit | v4/v5 记录协议；`obfs: http` 与 `obfs: tls` 均按参考实现（TLS 混淆的 ClientHello 与记录分帧逐字节对齐 sing-snell / Surge 6.4.4），v6 与 v4 以下按名字拒绝 |
| WireGuard | corduit（`wireguard` feature） | 隧道路径，本构建启用 |
| ShadowTLS | corduit（`shadowtls` feature） | v3 隧道：手写引擎配置可用 `type: shadowtls`，订阅侧的 `plugin: shadow-tls` 同样可用——插件路径复用同一套握手与帧实现 |
| shadowquic / `ssh` 类 | 不支持 | 桥接层在配置转换时丢弃该节点并回落引用，同时上报警告 |

协议进入“已支持”状态至少需要：官方/主流服务端互操作测试、TCP 与 UDP 测试、认证失败测试、断线重连测试，以及各目标平台上的集成测试。

## 路由模式

全局模式使用代理页的 `GLOBAL` 选择组，选择按配置独立保存。订阅未定义该组时，应用用可用节点生成，不把排在首位的国内直连组当作全局出口；无可用节点时拒绝流量。订阅显式定义的 `GLOBAL` 保留其成员和选择，包括用户自行配置的 `DIRECT`。

RecurseX 0.2.6 的 DoH、DoH3 适配器当前要求连接 IP 与证书 IP 身份一致，不支持独立的域名身份覆盖；升级 Courierust 不会改变这层适配约束。默认使用支持 IP 证书的阿里 DoH 地址。已知公共 DNS 的旧写法转换为同一服务商的兼容加密端点，并记录转换警告；未知私有 DoH 配置会明确报错，需使用该服务商支持的 IP 端点或 DoT/DoQ，不能通过关闭证书校验绕过。

`rule` / `global` / `direct` 的判定全部在引擎里完成：inbound、TUN 数据面与 Android VPN 都把连接交给同一个路由器，所以切换模式从不需要重建隧道。

| 平台 | 切换模式时做什么 | 说明 |
| --- | --- | --- |
| Android | `set_android_proxy_mode`（引擎运行时模式）+ 通知文案 | VPN 路由固定 `0.0.0.0/0`，模式由引擎在拨号时决定；进隧道的 53 端口查询统一由 netstack 的 fake-IP 解析器应答 |
| Windows | `set_windows_proxy_mode` | TUN 保持捕获，模式仅改变引擎分流；切换不再重建路由 |
| Linux / macOS | `set_proxy_mode`（引擎运行时模式） | Linux TUN 开启时仅允许 global；macOS 尚无 TUN 实现，系统代理仍支持引擎分流 |
| 系统代理 | 与模式无关 | 指向本地 mixed 端口；Linux 逐条校验 `gsettings` 退出码，Windows 启用前会快照原代理设置并在关闭时恢复 |

规则集在构建引擎、profile 更新时检查；服务运行期间恢复前台或每隔 15 分钟进行到期检查。仅打开已停止服务的首页不会构建引擎或下载规则集。支持手动强制更新；常规检查只请求已经到期的规则集，并使用 ETag / Last-Modified 条件请求。下载失败保留上次有效内容；下载成功后重新加载引擎。HarmonyOS 当前通过重启 VPN 扩展更新配置，会中断已有连接。尚未实现系统后台定时更新任务。

### 策略组语义

profile 里的 `proxy-groups` 是嵌套结构：一个 `select` 组的成员既可以是节点，也可以是另一个组，转发时引擎沿这条链逐层下钻（深度上限 10）。由此有两条必须知道的结论：

- **只有被规则引用的组才会决定出口。** 一个组如果没有任何规则指向它、也没有被别的组引用，改变它的选中项不会影响任何流量。典型机场配置会定义十几个组（流媒体、Steam、Cloudflare 等），其中绝大多数只服务特定规则。
- **组的默认成员是成员列表的第一个。** 在用户做出选择之前，引擎按 Clash 语义使用首成员，因此“首次连接走到了列表第一个节点”是配置的默认行为，不是选择丢失。应用把每个组的选择持久化，并在引擎就绪后重新下发全部组，切换 profile 时同样重新下发。

排查「出口与预期不符」时按此顺序确认：目标流量被哪条规则匹配 → 该规则的组 → 该组的选中成员 → 该成员是不是节点（也可能是嵌套组）。应用在每次下发选择后都会向引擎读回实际生效的成员，不一致时记录 `Selection mismatch` 并重试。
