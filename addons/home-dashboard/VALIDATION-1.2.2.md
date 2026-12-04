# Vantage 1.2.2 household validation

The deployed build used the official 1.2.2-r1 dashboard, theme and two Simplified Chinese language packages. All four APK digests matched the upstream release manifest. The generated overlay changed three resources. The previous 1.0.20 package set and the hashes and contents of the previously installed files were retained and read back before deployment.

## Test environment

- In an isolated Linux container the Node suite reported 951 passing, zero failures and 19 skips. The ucode tests used the target distribution's runtime. The separate household overlay tests checked reconstruction and rejection of modified inputs.
- A local LuCI replay used recorded provider data with synthetic traffic disabled. In the Vantage and Bootstrap themes the dashboard opened directly and showed 28 switch ports, four AP cards, Wi-Fi and OpenVPN paths and client Internet rates in bytes per second.
- Browser captures, device identities, controller credentials and network samples stay outside this repository.

## Router verification

An authenticated browser with read-only access opened the Vantage dashboard over HTTPS. It rendered all switch ports and AP cards, the VPN path and byte-rate client readings without a page exception. Both the traffic chart's scale and the interactive sample tooltip displayed kB/s. Physical AP uplinks retained their negotiated link speeds. A separate visit to the native Status Overview showed the switch, clients and UniFi sections. WAN, DNS and OpenClash responded after the package change. The production theme stayed on Vantage. Bootstrap was tested in replay. Rollback archives were verified by readback; production rollback was not exercised.
