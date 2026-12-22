# Household dashboard overlay

The overlay adds switch ports, Internet throughput per client, UniFi client names and AP associations, four access categories and a separate Wi-Fi branch connected to the switch. Manual aliases take precedence. It also provides a VPN branch, filters Docker bridge interfaces and supports opening the dashboard under Bootstrap. Physical link capacity is displayed in bits per second. Measured traffic uses the configured speed units.

## Prepare the release

Use the four APKs from the [official 1.4.1 release](https://github.com/anothaDev/luci-theme-vantage/releases/tag/v1.4.1) for the theme, dashboard and their two Simplified Chinese translations. Verify the downloads against `.release-manifests/v1.4.1.sha256` and extract them into a fresh directory. Preserve any previous packages, installed custom files and UCI configuration before changing an existing installation.

```sh
python3 addons/home-dashboard/apply.py --version 1.4.1 --stock /tmp/vantage-stock --output /tmp/vantage-patched
```

The command verifies both the original and generated hashes for the dashboard view, model, stylesheet, shared helpers, network diagram, client list and details drawer. The upstream formatter handles rate conversion. For the previous seven-file overlay use `--version 1.3.7`. Use `--version 1.2.2` for the archived three-file overlay. The optional `--version 1.0.19` and `--version 1.0.20` modes use the archived four-file overlays for those releases.

## Install and verify

The dashboard requires the existing household providers and their read-only LuCI ACLs.

| Provider | Data |
| --- | --- |
| `luci.vantage_switch.snapshot` | Switch port counters and MAC-to-port mapping |
| `luci.vantage_internet.counters` | Per-client Internet counters |
| `luci.unifi_aps.list` | APs, client names and AP associations |
| `luci.home_access.vpn` and `home-network/access.js` | VPN peers and the shared wired, Wi-Fi, VPN and unconfirmed categories |

The reference adapter uses `lan`, switch uplink `eth0` and OpenVPN interface `tunhome`. Adapt the provider mappings to the installation. Configure the native Overview component separately using its shared providers. The older UniFi installer for 1.0.16 is version-specific.

1. Check that `ucode-mod-nl80211` is installed from the matching OpenWrt feed. Simulate the package change and review the target packages. Vantage 1.4.1 gives the existing dashboard read group access to luci.vantage crash. Review this permission before upgrading. It reports a summary of the previous kernel crash when the platform supports pstore.
2. Install the four verified APKs. Compare the seven installed files to the manifest input hashes and replace them with the staged outputs. Retain existing provider ACLs.
3. Set `vantage_theme.appearance.units=bytes` in UCI and commit `vantage_theme` for the household byte-rate preference. Confirm the chosen theme, reload rpcd, then open a fresh authenticated page.
4. Check switch RX/TX, four access categories, Wi-Fi/AP associations and the VPN path. Verify byte rates on a traffic graph and confirm the native Overview loads. A Bootstrap replay should also open the dashboard directly.

For rollback, reinstall the saved previous APKs and restore their matching installed files and configuration, including the previous household overlay. Reload rpcd, verify the package versions and repeat the checks. See [1.4.1 validation](VALIDATION-1.4.1.md).
