# 1.0.20 household overlay validation

Validated on 2026-11-16/17 against the four official 1.0.20 APKs listed in
`.release-manifests/v1.0.20.sha256`. The overlay is separate from the stock APKs;
all four input/output file hashes must match before deployment.

- Merged the previously deployed overlay with the official 1.0.20 files.
- Linux source suite initially passed 469 tests, with 16 environment-dependent
  skips. Supplying the target ucode runtime exercised seven additional checks;
  its module search path needed adjustment. The final focused plugin run passed
  all 24 tests, including compilation and the real ucode cases, with no skips.
- Linux ACL/template/DOM checks passed. The real LuCI core template checks expose
  two existing upstream TODOs, documented in `docs/luci-contract.md`; this theme
  update does not patch LuCI core.
- Private-address scan passed for the new overlay, including the private mirror
  identifier check. The whole upstream tree's mirror check additionally matches
  eight existing generic `iPhone` examples; these are not device identifiers added
  by this change. No recording or screenshot is included in the repository.
- Offline Vantage and Bootstrap replay showed switch ports, AP associations,
  separate Wi-Fi topology, OpenVPN, access categories and SI byte rates.
- On the router, authenticated HTTP returned the dashboard view and all five
  household RPC responses. The served overlay files matched the staged hashes.
  The existing native Overview and shared classification provider were retained.
- After the user signed in again following the rpcd reload, the live browser
  showed the new version, all household modules and the native Overview. The
  Wi-Fi category filter returned only Wi-Fi clients and was restored to All.
  Dockerman retained compact rows and displayed the new verified image tags.

Deployment retained the previous 1.0.19 APKs and captured installed files, not
only upstream defaults. A timed rollback guarded installation until the HTTP,
RPC and served-file checks passed. No network/firewall restart was needed.

The nine remaining full-suite skips require additional recorded rootfs/mirror
fixtures or a newly built package artifact. Official APKs, rather than a newly
built custom APK, were used for this deployment.
