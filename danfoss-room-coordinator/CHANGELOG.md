# Changelog

## 0.2.6

Ships pydanfoss-cloud 0.14.0 (was 0.12.1; includes 0.13.0). Declares the options of the boiler relay on Zigbee2MQTT, so that Home Assistant accepts them. **With no relay configured nothing changes:** the default `relays_z2m: []` and `relay_drive: false` add no topic, no subscription and no write.

- New options: `relays_z2m`, `relay_z2m_input_stale_s`, `relay_drive`, `relay_drive_rule`, `relay_drive_fail_state`, `relay_drive_fail_delay_s`, `relay_drive_min_switch_interval_s`, `relay_drive_max_switches_per_hour`, `relay_drive_confirm_timeout_s`, `relay_drive_retries`, `relay_drive_keepalive_s` (see DOCS, "Boiler relays on Zigbee2MQTT").
- A relay listed in `relays_z2m` is read only and its decision is published on `bridge/relays`. It is commanded only with `relay_drive: true` **and** its own `drive: true`.
- `relays_z2m` and `relay_drive_rule` appear in the default configuration as `[]` and `{}` (the Supervisor needs them present); both mean the code defaults. The numeric `relay_drive_*` guards are left out: the pydanfoss-cloud defaults apply.
- From 0.13.0: the coordinator reads Zigbee2MQTT's `software_build_id` from device descriptors (read only).

What to watch for:

- Edit `relays_z2m` in YAML mode: the form does not handle the `rooms` list inside a relay item well.
- `relay_drive: true` without a relay marked `drive: true`, or `relays_z2m` with `relay_shadow: false`, stops the add-on at start (see its log).

## 0.2.5

Ships pydanfoss-cloud 0.12.1 (was 0.12.0). Fixes the coordinator flooding the MQTT broker: 0.2.4 republished its retained topics about 95 times a minute, which could make Home Assistant lose its Mosquitto connection every few minutes.

- The retained views (`bridge/rooms`, `bridge/holidays`, `bridge/heat_demand`, …) are published only when they change, at most once per tick (`tick_interval_s`, 15 s by default). `bridge/heat_demand` is still refreshed every 300 s even when nothing changes, so its `ts` moves about every 5 minutes.
- After a reconnection to the broker, the coordinator sends `bridge/state online` and all its views again at the next tick.
- Requests on `bridge/request/*` are idempotent: a request sent again with the same `transaction` and the same payload gets the response already sent, without being run twice (last 256 requests, 10 minutes).
- A `holiday/set` identical to an existing holiday (no `holiday_id`) is no longer duplicated: the response carries the existing id with `duplicate: true`.

What to watch for:

- **The room view can lag up to 15 s** (one tick) behind the heads' state: a setpoint or temperature change on a head shows in `bridge/rooms` at the next tick, not right away.
- **Use a unique `transaction` for each request.** Reusing a `transaction` with the same payload within 10 minutes returns the earlier response and does nothing.

Known issues, not fixed in this version:

- A room added to a holiday that is already active is not put on holiday.
- Cancelling a holiday puts the room back on its schedule even if another active holiday still covers it.
