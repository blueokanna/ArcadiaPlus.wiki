# Network and background troubleshooting

[中文](Troubleshooting-zh) · [Home](Home)

Separate configuration loading, VPN establishment, DNS resolution and upstream connections. Use dashboard state, logs and real requests together. A VPN icon alone does not establish a working data path.

## Startup and recovery

The dashboard retains startup failure details. Native readiness means FFI is callable; the configuration must still validate and load. Missing required rule sets, undefined outbounds and unsupported rule types prevent startup. Preserve the first error rather than only subsequent cleanup messages.

An Android foreground service owns the VPN and holds a partial wake lock while the tunnel is active. Private `noBackupFilesDir` recovery state includes configuration, node selection, routing mode and local recursive DNS state. Explicit disconnect or permission revocation disables recovery. Force-stop and vendor power policies remain under system control. See [Android Doze guidance](https://developer.android.com/training/monitoring-device-state/doze-standby).

## DNS and TLS

The default follows subscription DNS. Prefer-encrypted DNS upgrades known resolvers while preserving other addresses; strict no-plaintext mode separately constrains upstreams, bootstrap resolvers and domain policies. Keep TLS certificate validation enabled. `NXDOMAIN` means the domain does not exist; do not turn it into success or silently fall back to system DNS.

| Symptom | What to check |
| --- | --- |
| `Interrupted system call` | Forwarding should retry while checking cancellation; inspect later events for recovery |
| `no salt received` | No Shadowsocks response arrived; compare cipher, plugin, upstream and the same node in another client |
| DNS timeout | Check bootstrap addresses, routing, upstreams and query budgets separately; a per-exchange deadline is not the entire resolver-group budget |
| VPN icon without HTTPS | Test under a normal application UID; root ADB requests can bypass the VPN |
| No output during screen-off testing | Inspect the diagnostic process and VPN service separately; a frozen probe does not prove a disconnected tunnel |

## Device diagnostics

Start the VPN on the phone, then run:

```sh
python scripts/verify_android_device.py --rounds 3
```

The script installs a separate diagnostic APK and checks VPN ownership, DNS and HTTPS under a normal application UID. Results default to `.build/android-validation/report.json`. A newly installed probe is removed afterward; a pre-existing probe is retained. The script does not read subscriptions or change nodes, and keeps TLS validation enabled. Use `--serial` for multiple devices and `--delay 300` for a screen-off observation window.

## Historical findings

An Android 17 cellular-network record from 2026-11-12 reported 13 NXDOMAIN and seven SERVFAIL responses in 20 local-recursive queries for `jpushsc.m.jd.com`; the same device completed 20 AliDNS DoH control queries. Local recursion was then disabled on that device in favor of AliDNS DoH. This was a network-specific configuration change, not a universal default or proof that the recursive failure was resolved.

Related investigations covered TLS 1.2 advertisement, downgrade markers and X25519, plus TUN unacknowledged-data retention, receive windows, retransmission, zero-window probes and FIN ordering. Those implementations belong to Courierust and Corduit. Check actual locked dependency versions when investigating regressions; the application version alone cannot establish which engine fixes are present. Old local paths and temporary source overrides in the README are not production build requirements.
