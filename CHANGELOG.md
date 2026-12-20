# Changelog – firmware previews

All entries below are source previews, not hardware-validated releases. The existing `esphome/marstek-venus-ttgo.yaml` remains the reference configuration.

## V2.2 – 2026-12-20

- Optional local preferred 2.4 GHz BSSID with generic SSID fallback; disable post-connect roaming.
- BSSID/SSID, Wi-Fi disconnect and verification-failure diagnostics.
- Separate 15 s control polling, real readback validation for master and zero output; 55 s timeouts per arming phase, one 60 s cooldown retry per explicit authorization session and revoke authorization after second failure.
- Preserve register addresses/types, hardware configuration, limits, display and existing entity names.
- Test checklist, caveats, migration and upstream references: [V2.2](docs/V2.2.md).

## V2.1e5 – 2026-12-20

- ESPHome compiler compatibility fixes, extended Wi-Fi/API reboot timeouts.
- Saved authorization separate from effective master; recovery gated by network/telemetry, zero output and no local replay.
- OTA Quiet pauses control; flash persistence and NOT-AUS handling changes.
- Test checklist and limitations: [V2.1e5](docs/V2.1e5.md).
