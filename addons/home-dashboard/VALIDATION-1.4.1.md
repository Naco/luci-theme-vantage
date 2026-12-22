# Vantage 1.4.1 household overlay checks

Upstream commit 94995f0 and the four 1.4.1-r1 packages were matched against the release manifest. The overlay preserves the household client categories and uses the upstream empty radio reply handler during a slow refresh. The new crash summary RPC needs review before deployment. No write permission was added by these four package ACLs compared with 1.3.7.

## Offline verification

1. Run the overlay test suite with HOME_DASHBOARD_STOCK pointing to a clean extraction of the four APKs and HOME_DASHBOARD_VERSION set to 1.4.1. All three tests passed. The staged overlay contains seven files.
2. Run node --test on tests/model.test.js, tests/view.test.js, tests/poll.test.js and tests/plugin.test.js in an LF checkout. There were 393 passes, 25 skips and zero failures. A CRLF working tree caused false failures in source matching assertions on Windows.
3. Start the loopback LuCI replay server with the combined resources and a local household fixture. Keep all device recordings private. Headless browser replay under Vantage and Bootstrap rendered four AP cards, 28 switch ports, the VPN path, access labels and byte rates without page exceptions.

This verifies the package overlay and offline rendering. Check live measurements, the native Overview, all access filters and the recovery procedure on the destination after installation.
