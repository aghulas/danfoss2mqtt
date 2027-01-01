# Changelog

## 0.2.18

Ships pydanfoss-cloud 0.26.0 (was 0.24.2). No option changes. **Nothing changes in what is written to the heads or to the boiler relay while `propagate_window_open` is off**, the default.

With `propagate_window_open` on:

- **A head told that a window is open is followed until it is read back clear.** The order to clear was sent once: a head that was offline or missed it stayed told "open". It is now sent again after 5 minutes, 15 minutes, then every hour, and when the head comes back online.
- The heads told "open" are kept in the room store and taken over after a restart. `window_open_max_duration_s` counts from the opening, restarts included.
- A head already told "open" by something else, such as your own automation, is left alone.
- `max_writes_per_tick` delays these orders and no longer loses any.

What to watch for:

- **Spreading an open window has never been tried on a real head.** Tested on simulated heads only: leave the option off until a supervised trial.
- Only one sender per head: do not turn the option on in a room where an automation also sends `window_open_external`.
- Turning the option off, or disarming a room, sends nothing to the heads and forgets them. Wait until the windows are closed and the heads read clear.
- **Before going back to 0.2.17** with the option on, do the same: an older version drops the record of the heads told "open".
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.17

Ships pydanfoss-cloud 0.24.2 (was 0.21.0). Two new options, closed by default.

- **Holidays (`enable_holidays`): the start and the end are repeated until every head is read back**, even after a restart, a broker outage or a head that was offline. They were sent once: a head that missed the end could stay at the holiday setpoint. Cancelling or editing a holiday, and the first mode or schedule request that takes a room out of one, are followed the same way.
- `bridge/rooms`: a room shows `transition` while some of its heads have not been read back yet. `overdue` turns true after 15 minutes: something to alert on.
- At the end of a holiday, a room goes back to its schedule even if it was set to `manual` or `pause` meanwhile, as before. To keep it there, ask again after the end.
- New options `enable_holds` (`false`) and `hold_max_duration_s` (12 h): `room/hold` keeps one armed room at one setpoint until a given time, then gives it back to its schedule. While `enable_holds` is off, a hold is refused.

What to watch for:

- **Neither the new holiday edges nor the holds have been tried on a real head yet.** Tested on simulated heads only.
- At most four heads are written per pass (`tick_interval_s`, 15 s) at each holiday edge: a large site takes a few minutes to switch.
- **Some requests made during a holiday are not followed until read back**: `room/set-setpoint`, and a mode or schedule request on a room already out of the holiday. They are sent as on any other day (a few tries, then `reconcile_drift` if it is on). A missed mode is made up for when the room leaves its last holiday.
- When a holiday ends for a room already back on its schedule, its heads are checked, with a read (`/get`). A head on its schedule is not written, so a dial turned since is kept. A head shown in another mode, or offline or without a known mode for 15 minutes, gets the schedule. Before, all its online heads were written.
- **Better update when no holiday is running.** A head that missed the start under 0.2.16 is not caught up during the holiday. The end is followed for every head.
- With `enable_holidays` turned off during a holiday, cancelling that holiday, or taking a room off it, now sends the armed rooms back to their schedule. Before, nothing was sent.
- A dial turned before the head is read back (about half a minute after a write when all goes well, longer otherwise) can be overwritten.
- With a full disk, a holiday start waits and a holiday, mode or schedule request is refused; an end is still applied.
- **Before going back to 0.2.16**, wait until no room carries `transition` and every hold is `closed`: an older version drops what is still owed.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.16

Ships pydanfoss-cloud 0.21.0 (was 0.19.1). No option changes, and nothing changes in what is written to Ally heads or to the boiler relay.

- `bridge/rooms`: each room gains `window_blind_heads`, its heads in covered-radiator mode (an empty list otherwise). Danfoss disables a head's own window detection in that mode.
- With `propagate_window_open` on, an open window is still sent to such a head, and the log now warns that it may ignore it and keep heating.
- A Danfoss device that is not a known head, room sensor or boiler relay is ignored. Before, an Icon floor heating controller or the Danfoss Zigbee repeater was taken for a head, and Icon2 for a room sensor.

What to watch for:

- If a room was given an Icon or Icon2 as a member or as its sensor, that device no longer counts. Take it out of the room.
- That a covered head ignores an open window sent to it comes from another project's trial, not from ours.
- The three weekly schedule options of 0.2.14 still have not been through their supervised trial. Leave them off until then.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.15

Ships pydanfoss-cloud 0.19.1 (was 0.19.0). Four fixes of the weekly schedule watch added in 0.2.14. No option changes, and nothing changes while its three options stay off, the default.

- A head reported as at fault is cleared only once its seven days have been read back and are right.
- A room is not read while a schedule is being written to it. Before, a head could be shown as `different` by mistake.
- Heads that left the network while the add-on was stopped are dropped from `bridge/schedule_watch`.
- A broker that comes up late no longer has the saved view replaced by an empty one.

What to watch for:

- The three options still have not been through their supervised trial. Leave them off until then.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.14

Ships pydanfoss-cloud 0.19.0 (was 0.18.1). Three new options, all **off by default**: without them nothing changes for the heads.

- `detect_schedule_loss`: tells when a head has lost its weekly schedule (battery change, firmware update). It only reads the head.
- `verify_schedule_writes`: after a schedule write, reads the seven days back from each head. It only reads.
- `schedule_day_writes`: writes the schedule day by day, on the heads that allow it.

What to watch for:

- None of the three has been through its supervised trial yet. Leave them off until then; the known limits are in `docs/schedule-watch.md` of pydanfoss-cloud.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.13

Ships pydanfoss-cloud 0.18.1 (was 0.17.1). Fixes the load mean sent to the heads of a room (`feed_load_mean`). No option changes.

The mean now follows Danfoss's rules for estimates that cannot be used:

- An estimate below -500 is left out. Before, only -8000 was, so one unusable value pulled down the mean of the whole room.
- The estimate of a head silent for more than 90 minutes is left out.
- An offline head is left out. Before, it stopped the balancing of its whole room.
- At least two usable estimates are still needed. A head with load balancing off still keeps its room unbalanced.

Also:

- Ally heads sold under another brand (Popp, Hive) are recognised, and stay out of the rooms: no write is verified on them.

What to watch for:

- With `feed_load_mean` on, an armed room with one offline head and at least two others can now receive a mean. It received none before.
- The new mean has not been tried on real heads yet.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.12

Ships pydanfoss-cloud 0.17.1 (was 0.17.0). Fixes the editing of a running holiday, and holidays that overlap. No option changes.

A running holiday can now be edited (`holiday/set` with its `holiday_id`):

- A new temperature is sent once to the heads of the rooms it holds. Before, the holiday was changed but the heads kept the old temperature.
- A room taken off the list goes back to its schedule at once. Before, it stayed at the holiday temperature, even after the end of the holiday.
- A start moved to the future sends the rooms back to their schedule until then.
- A room set by hand during the holiday is left as it is.
- An edit that must write to a room none of whose heads is reported yet is refused, and nothing is changed. Try again a little later.

Holidays that overlap on a room:

- When one ends, is cancelled or is edited, the room goes to the temperature of the other running holiday instead of its schedule. One holiday can so replace several without heating the rooms. This fixes a known issue listed in 0.2.5.

What to watch for:

- Taking a room off a running holiday, or postponing its start, can start heating: the room follows its schedule again.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.11

Ships pydanfoss-cloud 0.17.0 (was 0.16.1). No option changes, and no new command is sent to a head or a relay.

- New request `room/set-home`: records the home (building) of existing rooms, with `room_ids` (or `room_id`), `home_id` and an optional `home_name`. `home_id: null` clears it. It is a label only.
- `room/create` accepts `home_name` too. `bridge/rooms` gains `home_name`, for a home the Danfoss account no longer names.

What to watch for:

- Nothing changes until a request sets a home: existing rooms keep the home they had, or none.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.10

Ships pydanfoss-cloud 0.16.1 (was 0.16.0). One fix. No option changes, and no new command is sent to a head or a relay.

- The demand a head leaves for one or two minutes after its valve adaptation run no longer counts as a heat demand, as long as the room is clearly above its setpoint. In 0.2.9, each end of run could make the room call again and the relay be wanted ON for nothing.

What to watch for:

- If the add-on starts or reconnects just after the end of a run, that demand can still count for up to two minutes.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.9

Ships pydanfoss-cloud 0.16.0 (was 0.15.2). One new option, empty by default. Existing rooms keep their settings.

- New option `default_room_settings` (default `{}`): settings given once to each **new** room, when it is armed and all its heads are online (see DOCS, "Settings of a new room").
- `room/create` accepts `settings` and `apply_defaults`. `bridge/rooms` gains `settings_pending`.
- The weekly valve exercise (`exercise_day`, `exercise_time`) becomes a room setting: `room/set-settings` accepts it, and drift is checked once a room has it.
- A head that is only running its valve adaptation no longer counts as a heat demand, when its own state proves it. `bridge/heat_demand` lists those rooms in `rooms_discounted`.
- Drift reconciliation no longer writes `preheat` to a room without a schedule: it could start the head's factory schedule.

What to watch for:

- A head with preheat enabled still counts as a demand during its adaptation run. Settle this before setting `relay_drive: true`.
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.8

Ships pydanfoss-cloud 0.15.2 (was 0.15.0). Fixes for a boiler relay on Zigbee2MQTT. No option changes, and no new command is sent to a relay.

- The relay's retained state is kept at startup. Before, a broker connection accepted just after the start was taken for a reconnection, and `reported` stayed unknown until the relay was read again.
- A relay state or availability received before Zigbee2MQTT's device list is applied when the list arrives, instead of being dropped.
- The `014G2479` reports the Zigbee model `BRL01`: it is now classified as a boiler relay, no longer as a radiator head.
- After a real broker reconnection, every state that is not redelivered is still forgotten.

What to watch for:

- `reported` is the last known state, not proof of the present one: this relay refuses state reporting and `power_on_behavior` (see DOCS).
- Updating restarts the add-on: the holiday warning of 0.2.7 still applies to an armed room of a running holiday that was never applied to it.

## 0.2.7

Ships pydanfoss-cloud 0.15.0 (was 0.12.1; includes 0.13.0 and 0.14.0). 0.2.6 was never published: its relay options are in this version. Arms rooms without restarting the add-on, and declares the options of the boiler relay on Zigbee2MQTT so that Home Assistant accepts them. **Before installing, read the holiday warning below.**

Rooms armed without a restart (pydanfoss-cloud 0.15.0):

- New option `allow_runtime_arming` (default `false`). When on, `bridge/request/room/arm` and `room/disarm` arm or disarm one room, or a batch (all or nothing). Off, both answer `status: "closed"`.
- `armed_rooms` becomes the initial set: no request can disarm a room listed there.
- Rooms armed by request are saved in `rooms.json` (key `armed_rooms`) and survive a restart.
- `bridge/rooms` gains `armed` and `armed_source` (`option`, `runtime` or `null`). `bridge/holidays` gains `applied_rooms`.
- Holidays: a room armed while its holiday is running joins it at the next tick. Exit writes go only to the rooms that entered the holiday.

Boiler relay on Zigbee2MQTT (pydanfoss-cloud 0.14.0). With no relay configured nothing changes: the default `relays_z2m: []` and `relay_drive: false` add no topic, no subscription and no write.

- New options: `relays_z2m`, `relay_z2m_input_stale_s`, `relay_drive`, `relay_drive_rule`, `relay_drive_fail_state`, `relay_drive_fail_delay_s`, `relay_drive_min_switch_interval_s`, `relay_drive_max_switches_per_hour`, `relay_drive_confirm_timeout_s`, `relay_drive_retries`, `relay_drive_keepalive_s` (see DOCS, "Boiler relays on Zigbee2MQTT").
- A relay listed in `relays_z2m` is read only and its decision is published on `bridge/relays`. It is commanded only with `relay_drive: true` **and** its own `drive: true`.
- `relays_z2m` and `relay_drive_rule` appear in the default configuration as `[]` and `{}` (the Supervisor needs them present); both mean the code defaults. The numeric `relay_drive_*` guards are left out: the pydanfoss-cloud defaults apply.
- From 0.13.0: the coordinator reads Zigbee2MQTT's `software_build_id` from device descriptors (read only).

What to watch for:

- **Holidays at the first start (with `enable_holidays: true`).** Every armed room (`armed_rooms` included, even with `allow_runtime_arming: false`) that belongs to a running holiday it was never applied to (absent from that holiday's `saved_modes` in `rooms.json`) receives the holiday setpoint at the first pass. Read `/data/rooms.json` before the update, without changing it. The start log names those rooms.
- Disarming a room writes nothing to its heads: what was sent stays. A room on a running holiday cannot be disarmed.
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
