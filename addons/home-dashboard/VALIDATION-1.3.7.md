# Household dashboard validation for Vantage 1.3.7

The fork integrates upstream commit `007392c1c06b6b935a06b29d387b0cbb92119609`. Use the official 1.3.7-r1 APKs with the matching overlay. The household view now spans the dashboard, hero, clients, drawer, shared helpers, model and stylesheet. It uses upstream row reuse, updates the values in existing client cells and keeps the enterprise switch and controller lookups read-only.

## Reproduce the checks

1. Extract the four matching APKs into an empty stock tree. Verify their checksums with `.release-manifests/v1.3.7.sha256`.
2. Run `HOME_DASHBOARD_STOCK=/tmp/vantage-stock HOME_DASHBOARD_VERSION=1.3.7 python3 addons/home-dashboard/test_apply.py`. Generate a separate staging tree using [the installation instructions](README.md).
3. Serve the combined tree and the shared access module with the upstream local replay server. Use private test fixtures with the four household RPCs. Open the dashboard under both Vantage and Bootstrap, check all access filters, switch counters, Wi-Fi branch, VPN path, chart scale and interactive tooltip. Do not publish the capture.
4. Before a live installation, save the prior APKs and installed files including the overlay and UCI settings. Verify the archive by reading it back. Check the APK simulation touches exactly four packages.

## Results

- Three overlay tests passed, including rejection of altered inputs and overlapping edits. All seven generated resources matched the output manifest. The selected 16 upstream Node suites reported 507 passes, 88 skips, no failures. This was a partial run without the ucode toolchain.
- Local Chromium replay under both themes showed switch ports, UniFi APs, correct counts for all access-filter buttons, the OpenVPN branch, and byte rates on the graph and samples. The physical radio uplinks kept their negotiated bit rates. No page exceptions occurred.

## Radio-free routers

When the wireless RPC succeeds without a payload, LuCI can unwrap the reply to numeric status `0`. The dashboard now treats that specific success as an empty radio table. A missing reply, a nonzero status, and the string `"0"` still fail the completeness check. This applies to both the source and the overlay. The view test covers all four cases.

## Deployment verification

The four packages passed simulation and the previous release archive passed readback. The updated dashboard uses `luci.vantage.stations` for radio station reads and `luci.vantage.set_port` for changes to a port label or icon by users with naming privileges. Review the two grants before deployment.

Fresh authenticated sessions opened the live dashboard and native Status Overview after the radio fix. The dashboard showed the switch, separate Wi-Fi and VPN branches, all client categories, and rates in bytes per second. Each filter matched its displayed count. The graph and its tooltip used byte units. The native Overview showed the switch, clients and APs. The configured names stayed unchanged. The read method and the registration and scope of the write method were checked without editing a port.

Both local theme replays passed again. The targeted model, polling and view regression run passed 340 tests with two skips. The policy suite passed all 50 tests on a copy with LF line endings and POSIX-style relative paths. The production theme stayed on Vantage.
