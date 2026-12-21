# Changelog

## 0.1.15

Ships pydanfoss-cloud 0.13.0 (was 0.12.0). On 16-17/12/2026 the Danfoss gateways took a firmware update (Main Module 5.28.7 -> 5.28.10) that nothing noticed: the bridge now tracks firmware versions, read only.

- New option `firmware_interval` (seconds, default `43200` = 12 h, `0` = off). A value from 1 to 3599 is raised to 3600 by the bridge.
- Each pass makes three cloud reads per gateway, never one per head. While tracking is on, the app's message center is also read every 30 minutes (firmware messages only).
- New retained topic `danfoss2mqtt/bridge/gateways`: Main and ZigBee versions, pending update, last change, per gateway.
- New `danfoss2mqtt/bridge/event` (not retained) of type `firmware_changed` when a version moves.
- `bridge/devices`: heads, sensors and relays carry `software_build_id` and `date_code`.
- The versions seen are kept in `/data/firmware.json`. The first pass after install only records them: no event.
- pydanfoss-cloud 0.12.1, included, only changes the room coordinator (publish on change): nothing changes for the bridge.

What to watch for:

- **Tracking never triggers an update.** It never starts, schedules or accepts one, never changes an update policy and never marks a message read.
- `bridge/gateways` and `bridge/event` follow the Companion contract of ha-danfoss-ally; a Companion version that does not read them simply ignores them.
