# Danfoss Room Coordinator (Zigbee2MQTT)

Standalone room coordinator daemon for heads paired to a **Zigbee2MQTT** coordinator with no Danfoss gateway and no cloud.

Sibling of `danfoss2mqtt`, using the same dialect over Mosquitto.

## How it works

The coordinator subscribes to Zigbee2MQTT topics (`<source_prefix>/#`), manages room & holiday definitions, and publishes aggregated states and heat demand under its own base topic (`<base_topic>/#`):

- `<base_topic>/bridge/state` (`online` / `offline` with last-will)
- `<base_topic>/bridge/rooms` (retained room aggregates: temperature, setpoint, mode, heating, members, desired, drift, reconcile_blocked, `armed`, `armed_source`, `settings_pending`, `home_id`, `home_name`, `window_blind_heads`: the heads in covered-radiator mode, which may not react to an open window, and `transition` while heads still owe a holiday change)
- `<base_topic>/bridge/holidays` (retained coordinator-managed holiday entries, with `applied_rooms`: the rooms the holiday was actually applied to)
- `<base_topic>/bridge/holds` (retained, only once `enable_holds` is on or a hold is stored: each hold, its state and its heads)
- `<base_topic>/bridge/heat_demand` (retained list of rooms actively calling for heat; `rooms_discounted` lists the rooms where only a valve adaptation run was opening the valves)
- `<base_topic>/bridge/request/<action>` / `bridge/response/<action>`:
  - Store-only (Stage 1): `refresh`, `room/create`, `room/delete`, `room/rename`, `room/set-members`, `room/set-sensor`, `room/set-home`, `room/get-schedule` (`get_schedule`), `holiday/list`
  - Arming (only with `allow_runtime_arming: true`): `room/arm`, `room/disarm`
  - Write actions (governed by the armed rooms): `room/set-setpoint`, `room/set-schedule` (`set_schedule`), `room/set-comfort-setback`, `room/set-mode`, `room/restore-schedule` (`restore_schedule`), `room/set-settings`, `holiday/set`, `holiday/cancel`, `room/hold` (only with `enable_holds: true`), `room/release-hold`

## Stages & Write Safety

Per `docs/z2m-cloud-parity.md` §7, **all write stages ship closed by default**:

- **Stage 1 (Read Only)**: Room definitions, state aggregation, drift reporting, heat demand. Zero write to heads.
- **Stage 2 (Setpoint Fan-Out)**: Fan-out of setpoints across all heads of a room with individual verification and retry (`armed_rooms`).
- **Stage 3 (Room Sensor Feed)**: Event-driven `external_measured_room_sensor` feed supporting both `radiator_covered` modes + 30-min silence `-8000` (`feed_external_sensor: false` by default).
- **Stage 4 (Weekly Schedule & Modes)**: 7-day ZCL schedule fan-out with R1 validation, R3 comfort/setback rewrite, and `schedule`/`manual`/`pause` modes (`mode_change_keeps_schedule: false` by default).
- **Stage 5 (Settings & Reconciliation)**: Room-wide settings fan-out (`room/set-settings`) and hourly drift reconciliation capped at 3 attempts (`reconcile_drift: false` by default).
- **Stage 6 (Load Balancing)**: Multi-head `load_room_mean` coalesced into one `/set` with the sensor feed, `-8000` on clean stop (`feed_load_mean: false` by default).
- **Stage 7 (Holidays & Open Window)**: Holiday edge calendar (`enable_holidays: false` by default) and cross-room `window_open_external` propagation (`propagate_window_open: false` by default). A head in covered-radiator mode may ignore it and keep heating: the order is still sent, and the log warns. Every head told that a window is open is followed until it is read back clear, restarts included. Not tried on a real head.

To arm a room for testing, add its `room_id` to `armed_rooms: ["<room_id>"]` and enable only the stage option(s) under test.

### Arming rooms without a restart (`allow_runtime_arming`)

The armed rooms are `armed_rooms` (the option) **plus** the rooms armed at run time by a request. Closed by default:

- With `allow_runtime_arming: false` (default), `room/arm` and `room/disarm` answer `status: "closed"`, and rooms armed earlier at run time stay closed (the log lists them at start).
- With `allow_runtime_arming: true`, `<base_topic>/bridge/request/room/arm` and `room/disarm` accept `{"room_id": "<room_id>"}` or a batch `{"room_ids": ["<room_id>", ...]}`. A batch is all or nothing. Use a unique `transaction` for each request.
- `armed_rooms` is the **initial set**: no request can disarm a room listed there. Change the option to disarm it.
- Rooms armed by request are saved in the room store (`rooms.json`, key `armed_rooms`) and stay armed after a restart. Deleting a room drops its arming. An unknown room is refused.
- Disarming writes nothing to the heads: a holiday setpoint, `window_open_external` or `load_room_mean` already sent stays as it is. A room on a running holiday cannot be disarmed: cancel the holiday or wait for its end.
- A room armed while one of its holidays is running joins that holiday at the next tick: the `room/arm` reply lists it in `joins_active_holidays`, and the holiday setpoint is sent to its heads.
- `bridge/rooms` shows each room's `armed` (true/false) and `armed_source` (`option`, `runtime` or `null`). `bridge/holidays` shows `applied_rooms`, to compare with each holiday's rooms.

> **Before installing 0.2.7 (with `enable_holidays: true`): read `rooms.json` first, without changing it.** At the first pass after the start, every **armed** room that belongs to a **running** holiday it was never applied to (its `room_id` absent from that holiday's `saved_modes`) receives the holiday setpoint. This holds for rooms in `armed_rooms` too, even with `allow_runtime_arming: false`. In `/data/rooms.json` (or `bridge/holidays`, comparing `applied_rooms` with the holiday's rooms), list those rooms and decide before the update. The start log names the rooms that join a running holiday.

### Holiday edges

The start and the end of a holiday are repeated until every head is read back. Until then the room carries `transition` in `bridge/rooms`: `heads_owed` lists the heads, `overdue` turns true after 15 minutes, `blocked` says why nothing is written. A `room/set-setpoint` during a holiday, and a mode or schedule request on a room already taken out of it, are not followed that way: they are sent as on any other day. When the holiday ends for a room already back on its schedule, its heads are checked, and only those not on their schedule, or silent for 15 minutes, are written. Keep the `availability` function of Zigbee2MQTT on: without it, a head that is gone still looks online. Not tried on a real head yet. Details and limits: [`docs/holiday-transitions.md` in pydanfoss-cloud](https://github.com/aghulas/pydanfoss-cloud/blob/main/docs/holiday-transitions.md).

### Room holds (`enable_holds`)

A hold keeps one armed room at one setpoint until a given time, then gives the room back to its schedule (or to a holiday that started meanwhile). The return is stored before the first write and repeated until every head is read back. **Closed by default, and not tried on a real head yet.** Requests, states and limits: [`docs/room-hold.md` in pydanfoss-cloud](https://github.com/aghulas/pydanfoss-cloud/blob/main/docs/room-hold.md).

To go back to an older version of the add-on, first wait until no room carries `transition` and every hold is `closed`.

### Settings of a new room (`default_room_settings`)

Settings given **once** to each room created after the option is set. Empty by default: nothing changes.

```yaml
default_room_settings:
  child_lock: true
  window_detection: true
  max_setpoint: 22
  exercise_day: saturday
  exercise_time: "11:00"
```

- Keys, all optional: `child_lock`, `window_detection`, `min_setpoint` and `max_setpoint` (5 to 35 °C, 0.5 steps), `preheat`, `exercise_day` (English weekday), `exercise_time` (`"HH:MM"`, **in quotes**). Edit them in YAML mode, and list only the settings you want: a value of `false` is sent to the heads too.
- A value the coordinator refuses stops the add-on at start, with the reason in its log.
- Creating a room writes nothing to its heads. The settings are sent once, when the room is armed and all its heads are online. Until then `bridge/rooms` shows `settings_pending: true`. The result comes on `bridge/response/room/apply-defaults`.
- For one room, `room/create` accepts `settings` (replaces some values) and `apply_defaults: false` (ignores the option).
- **Existing rooms are never changed.** Use `room/set-settings` for them.
- `preheat` waits for the room's first `room/set-schedule`: sent earlier, it would start the head's factory schedule.
- `exercise_day` and `exercise_time` are also accepted by `room/set-settings`. During daylight saving time the exercise can be an hour off.

## Options

| Option | Default | Description |
|---|---|---|
| `source_prefix` | `zigbee2mqtt` | Base topic of the Zigbee2MQTT bridge |
| `base_topic` | `danfoss_rooms` | Base topic published by this coordinator |
| `store_path` | `/data/rooms.json` | Path where room and holiday definitions are persisted |
| `armed_rooms` | `[]` | Initial set of room IDs allowed for head writes (empty = read-only). No request can disarm them |
| `allow_runtime_arming` | `false` | Accept `room/arm` / `room/disarm` requests (one room or an all-or-nothing batch); rooms armed by request are saved in `rooms.json` |
| `default_room_settings` | `{}` | Settings given once to each **new** room (see above). Existing rooms are not changed |
| `setpoint_timeout_s` | `30.0` | Timeout in seconds waiting for each head's report |
| `setpoint_retries` | `2` | Number of retries before marking a head mismatch/failed |
| `feed_external_sensor` | `false` | Stage 3: event-driven `014G2480` -> `external_measured_room_sensor` feed |
| `mode_change_keeps_schedule` | `false` | Stage 4: skip rewriting 7-day schedule when returning from `setpoint` to `schedule` |
| `reconcile_drift` | `false` | Stage 5: hourly drift reconciliation (max 3 consecutive attempts) |
| `feed_load_mean` | `false` | Stage 6: multi-head `load_room_mean` balancing (`load_balancing_enable` required) |
| `enable_holidays` | `false` | Stage 7: apply/exit holiday setpoints at calendar edges and on startup, repeated until every head is read back |
| `enable_holds` | `false` | Accept `room/hold` on armed rooms (see above). Needs `tick_interval_s` above 0 |
| `hold_max_duration_s` | `43200.0` | Longest hold accepted (s), 12 h by default |
| `propagate_window_open` | `false` | Stage 7: propagate internal open window via `window_open_external`, until each head is read back clear. Not in a room where an automation sends it too |
| `window_open_max_duration_s` | `1800.0` | Stage 7: max duration (s) before clearing `window_open_external` |
| `detect_schedule_loss` | `false` | Reads a head that may have restarted, and publishes on `<base_topic>/bridge/schedule_watch` whether it lost its weekly schedule. Reads only, repairs nothing. Not tried on a real loss |
| `verify_schedule_writes` | `false` | After a schedule write, reads the seven days back from each head and publishes `verified`, `different` or `unknown` on the same topic. Reads only. Not tried after a real write |
| `schedule_day_writes` | `false` | **Changes how schedules are written**: one `schedule_<day>` text per day instead of `weekly_schedule`, on the heads that expose it (Zigbee2MQTT 2.14.4 or later). Not tried on a real head; use it with `verify_schedule_writes` |
| `tick_interval_s` | `15.0` | Periodic evaluation interval (s) |
| `max_writes_per_tick` | `0` | Optional per-tick write cap (`0` = unlimited) |
| `relay_shadow` | `true` | Boiler relay **shadow mode**, read only: from the linked rooms' heat demand (read from `danfoss2mqtt`), work out the ON/OFF decision for each boiler relay, compare it with the relay state the cloud reports, and publish the result on `<base_topic>/bridge/relay_shadow`. **It never writes to a relay.** Statistics are kept in memory and restart with the add-on. |
| `relays_z2m` | `[]` | Boiler relays paired to Zigbee2MQTT (see below). Empty = no relay, nothing changes. Needs `relay_shadow` on. |
| `relay_z2m_input_stale_s` | *(unset: 7200)* | A head's `heat_required` older than this (s) no longer votes for a Zigbee2MQTT relay |
| `relay_drive` | `false` | **Global switch of the boiler relay drive.** Off: every relay of `relays_z2m` is read only. |
| `relay_drive_rule` | `{}` | Drive rule; `{}` = code defaults: `min_rooms_calling` 1, `on_delay_s` 120, `off_delay_s` 900, `min_on_s` 600, `min_off_s` 300 |
| `relay_drive_fail_state` | *(unset: `ON`)* | State applied when the demand stays unknown for `relay_drive_fail_delay_s` (`ON` or `OFF`) |
| `relay_drive_fail_delay_s` | *(unset: 1800)* | Unknown demand (s) before the fail state; until then the last commanded state is held |
| `relay_drive_min_switch_interval_s` | *(unset: 300)* | Minimal delay (s) between two switches away from the fail state |
| `relay_drive_max_switches_per_hour` | *(unset: 4)* | Cap on switches away from the fail state per hour (alarm `rate_limited`) |
| `relay_drive_confirm_timeout_s` | *(unset: 60)* | Time (s) for the relay to report a commanded state before a retry |
| `relay_drive_retries` | *(unset: 1)* | Re-sends before the alarm `not_following` |
| `relay_drive_keepalive_s` | *(unset: 900)* | The commanded state is re-sent at this interval (s) |

Before turning on one of the three schedule options, read their limits and the supervised trial: [`docs/schedule-watch.md` in pydanfoss-cloud](https://github.com/aghulas/pydanfoss-cloud/blob/main/docs/schedule-watch.md).

Options marked *unset* are left out of the default configuration on purpose: while absent, the value in parentheses (the pydanfoss-cloud default) applies. Add one only to change it.

## Boiler relays on Zigbee2MQTT (`relays_z2m`, `relay_drive`)

For a boiler relay (Danfoss `014G2479`) moved from its Danfoss gateway to Zigbee2MQTT. The coordinator reads the relay and the heads of its linked rooms, works out the ON/OFF decision, and publishes it on `<base_topic>/bridge/relays` (retained). Full contract, guards, alarms and procedure: [`docs/relay-zigbee2mqtt.md` in pydanfoss-cloud](https://github.com/aghulas/pydanfoss-cloud/blob/main/docs/relay-zigbee2mqtt.md).

**Closed by default.** A relay is commanded only when **both** `relay_drive: true` **and** its own `drive: true` are set. With either missing, no `/set` is sent to any relay. `relay_drive: true` with no relay marked `drive: true` stops the add-on at start. `relays_z2m` with `relay_shadow: false` also stops it at start.

Set these options in the **YAML editor** of the Configuration tab (⋮ → Edit in YAML): the form does not edit a list inside a list item well.

```yaml
relays_z2m:
  - device: "<Zigbee2MQTT friendly name or IEEE address>"
    rooms:
      - "<room_id>"
      - "<room_id>"
    # state_key: state_l1   # only if the relay reports its state on another key
    # drive: false          # true only when arming, together with relay_drive
relay_drive: false
```

Each item:

| Key | Required | Description |
|---|---|---|
| `device` | yes | The relay's Zigbee2MQTT friendly name (no `/`) or IEEE address |
| `rooms` | yes | Coordinator room ids (`room_id` in `bridge/rooms`) whose heads call for heat |
| `state_key` | no | Key of the relay's state in its Zigbee2MQTT messages: `state` (default), `state_<endpoint>` or `relay_on` |
| `drive` | no | `false` by default. Commands the relay only if `relay_drive` is on too |

**The `014G2479` does not report its state by itself** (seen on 2026-12-23: it refuses report configuration). `reported` is therefore the last known state and may be out of date, for example after a mains cut. It also refuses `power_on_behavior`, although Zigbee2MQTT shows the setting. Set the Zigbee2MQTT device option `retain: true` on the relay, so that its last state survives a restart of the add-on, and read the relay (`/get`) after any mains cut.

To override the drive rule, give only the keys to change, for example `relay_drive_rule: {off_delay_s: 600}`. Back to the defaults: `relay_drive_rule: {}`.
