# Configuration and routing

[中文](User-Guide-zh) · [Home](Home)

ArcadiaPlus reads Clash-style configurations. Import a subscription or local file, select the profile and node, then start the connection. Users supply their own nodes, subscriptions and servers.

## Rules

Conversion translates the profile rule by rule. The vocabulary it can express:

| Type | Semantics |
| --- | --- |
| `DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD` / `DOMAIN-REGEX` | Domain matching; the regular expression is compiled by the engine as written, so inline flags such as `(?-i)` behave the way Clash makes them behave |
| `GEOIP` | Country matching; `LAN` / `PRIVATE` need no database, and every other code needs `Country.mmdb` (shipped with the installer; when it is missing the reason is recorded and the rules never match) |
| `IP-CIDR` / `IP-CIDR6` / `SRC-IP-CIDR` | Address ranges; `no-resolve` travels with the rule, so it only ever sees the address the client supplied and forces no lookup |
| `DST-PORT` / `SRC-PORT` / `IN-PORT` | Ports and port ranges (`80,443,1000-2000`) |
| `IN-TYPE` / `IN-NAME` / `IN-USER` | Which inbound the connection arrived on, which protocol it spoke, and which user it authenticated as (compared case-insensitively) |
| `PROCESS-NAME` / `PROCESS-PATH` | Process matching |
| `NETWORK` | `tcp` / `udp` |
| `RULE-SET` | References a `rule-providers` entry; the engine only reads local files, so downloading, validating, caching, and refreshing happen on the Dart side |
| `GEOSITE` | Matches the provider with the same name; `cn`, `geolocation-!cn`, `category-ads-all` and `private` can use the corresponding Loyalsoldier data; other categories require compatible rule sets |
| `AND` / `OR` / `NOT` | Logical composition with nested conditions, as in `AND,((DOMAIN-SUFFIX,a.com),(NETWORK,tcp)),PROXY` |
| `MATCH` / `FINAL` | Catch-all rule |

Unsupported runtime rules such as `SCRIPT`, `PROCESS-PATH-REGEX` and `SUB-RULE` produce an error and stop loading. Unsupported binary rule sets are never treated as text. Failed refreshes preserve the last valid cache; required rule sets without a valid cache must be supplied before startup.

The Rules page shows live hit counts, conversion warnings and rule-set readiness. Results are paginated. Search runs against the full native table and returns the total count and the first 500 matches.

## Protocol Status

| Protocol | Implementation | Notes |
| --- | --- | --- |
| HTTP / SOCKS5 | corduit | Inbound and outbound paths inside the engine |
| Shadowsocks | corduit | AEAD and stream ciphers; the SIP003 plugins `obfs` (simple-obfs http/tls), `v2ray-plugin` (websocket with mux framing, on by default — matching the reference server and mihomo; `mux: false` turns it off; `skip-cert-verify` and custom `headers` pass through) and `shadow-tls` (v3) are implemented natively, so nodes carrying them convert normally (unimplemented plugins and options are refused by name); a plugin shapes TCP only, so its node runs with UDP disabled |
| ShadowsocksR | corduit | Stream ciphers plus the protocol/obfs plugin layers; `auth_chain_*`, `random_head`, AEAD methods and the exotic block ciphers are refused by name with the reason |
| VMess / VLESS / Trojan | corduit | WebSocket, gRPC and TLS transports |
| Hysteria 1 / Hysteria 2 / TUIC | corduit (`hysteria`, `hysteria2`, `tuic` features) | QUIC paths, all enabled in this build |
| Snell | corduit | v4/v5 record protocol; both `obfs: http` and `obfs: tls` are implemented from the reference (the TLS obfuscation's ClientHello and record framing are byte-aligned with sing-snell / Surge 6.4.4); v6 and pre-v4 are refused by name |
| WireGuard | corduit (`wireguard` feature) | Tunnel path, enabled in this build |
| ShadowTLS | corduit (`shadowtls` feature) | The v3 tunnel: a hand-written engine config can use `type: shadowtls`, and the subscription-side `plugin: shadow-tls` works too — the plugin path reuses the same handshake and framing |
| shadowquic / `ssh`-style types | Unsupported | The bridge drops such nodes during conversion, rewrites references, and raises a warning |

A protocol can move to “supported” only after interoperability tests against mainstream servers, TCP and UDP coverage, authentication failure tests, reconnect tests, and target-platform integration tests.

## Routing Modes

Global mode uses the `GLOBAL` selector on the proxy page, with selections saved per profile. If absent, the app builds it from available nodes instead of selecting the first domestic/direct group. With no usable nodes, traffic is rejected. An explicitly configured `GLOBAL` preserves its members and choice, including user-configured `DIRECT`.

RecurseX 0.2.6 / courierust 1.1.2 currently require the DoH/DoH3 connection IP and certificate IP identity to match; independent hostname identity overrides are unsupported. Defaults use Alibaba DoH endpoints with IP certificates. Known public hostname endpoints are converted to compatible verified endpoints of the same operator with a warning. Unknown private DoH configurations fail explicitly: use a supported IP endpoint or DoT/DoQ, never disabled certificate verification.

`rule` / `global` / `direct` are decided inside the engine: the inbounds, the TUN data path, and the Android VPN all hand their connections to one router, so switching modes never requires rebuilding the tunnel.

| Platform | What a mode switch does | Notes |
| --- | --- | --- |
| Android | `set_android_proxy_mode` (engine runtime mode) plus the notification text | The VPN route is always `0.0.0.0/0` and the engine decides per dial; every port-53 query that enters the tunnel is answered by the netstack's fake-IP resolver |
| Windows | `set_windows_proxy_mode` | Switching to `global` while the route table is not in global mode is retried through `enable_tun_mode_with_mode("global")`, which rebuilds the routes |
| Linux / macOS | `set_proxy_mode` (engine runtime mode) | Linux TUN permits global mode only; macOS has no TUN implementation, while its system proxy still supports engine routing |
| System proxy | Independent of the mode | Points at the local mixed port; Linux checks every `gsettings` exit code, and Windows snapshots the previous proxy settings before enabling and restores them on disable |

Rule sets are checked when the engine is prepared and after a profile update. While the service is running, checks also run on foreground entry and every 15 minutes. Opening a stopped dashboard does not build the engine or download rule sets. Only providers whose declared interval (one day by default) has elapsed actually make a network request, and those requests carry `If-None-Match` / `If-Modified-Since`; a 304 means the cached copy is current. A refreshed rule set lands on a content-addressed file name, which changes the config, so the running engine loads the new content on the next `reload_corduit`.

### Proxy group semantics

`proxy-groups` in a profile is a nested structure: the members of a `select` group may themselves be nodes or other groups, and the engine walks that chain one level at a time when it dials (depth is capped at 10). Two consequences matter in practice:

- **Only a group that a rule refers to decides the exit.** Changing the selection of a group that no rule points at, and that no other group references, changes nothing about the traffic. A typical airport profile defines a dozen groups (streaming, Steam, Cloudflare, and so on), and most of them only serve specific rules.
- **A group's default member is the first entry of its list.** Until a selection is made, the engine uses the first member the way Clash does, so “the first connection used the first node in the list” is the documented default rather than a lost selection. The app persists the selection per group and re-sends every group once the engine reports ready, and again after a profile switch.

When an exit does not match expectations, check in this order: which rule matched the traffic → the group that rule names → that group's selected member → whether the member is a node or another group. After every selection the app reads the effective member back from the engine, logs `Selection mismatch`, and retries when the two disagree.
