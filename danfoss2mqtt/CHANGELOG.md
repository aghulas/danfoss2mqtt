# Changelog

## 0.1.20

Ships pydanfoss-cloud 0.26.0 (was 0.25.0). Nothing to do when updating: the keys already typed are kept and still used. What is written to the heads does not change.

- **No more keys to type**: `sign_key` and `ch_key` are now optional. They are the Danfoss Ally app's own, the same for everyone, and the bridge knows them. A new install only needs the account.
- **Preheating**: a head that heats ahead of its next setpoint says so (`preheat_status`), and so does its room (`preheating`).
- **Outages explained**: `bridge/cloud` gives the `reason` while the reads fail: the Danfoss cloud, the network, or a refused login. A server error or too many requests is no longer taken for a wrong password.
- **Failed logins are spaced**: after 60 seconds, then twice as long each time, 15 minutes at most. The log says an outage once, and once when it ends.

What to watch for:

- After a long outage **at login**, the bridge may need up to 15 minutes, plus one polling interval, to come back. Restart the add-on to try at once.
- The integration 2027.1.0 or later shows preheating and the cause of an outage. Earlier versions ignore both.

**Not tried on real hardware yet**: a head that preheats, a real outage, and a full login without typed keys.

## 0.1.19

Ships pydanfoss-cloud 0.25.0 (was 0.24.0). No option is added or changed. Without a Danfoss Icon on the account, nothing changes.

**Danfoss Icon floor heating behind a Danfoss gateway, read only:**

- An Icon room thermostat could be taken for a radiator head, with settings read wrong. It is now known by its product id and published as model `Icon`: room and floor temperature, setpoint, output and battery.
- Nothing is written to it: its `/set` is ignored, and its weekly schedule is refused. Holidays started from the Danfoss app still apply to it.
- Icon rooms are left out of `bridge/rooms`. The Icon controller is not published.
- The integration 2.20.0 or later shows the thermostat.

**Not tried on real hardware.** The product ids and the meaning of the values come from the published notes of one owner, [Virki](https://github.com/Virki-Workspace/danfoss-ally-is-tuya). If you have an Icon on an Ally gateway, please open an issue to say what you see. The newer Icon2 thermostat may have another product id, and is not covered.

## 0.1.18

Ships pydanfoss-cloud 0.24.0 (was 0.23.0). No option is added or changed, the account is not polled more often, and what is written to the heads does not change.

- **Live readings**, with `cloud_mqtt_listen` on: the temperature of a head, and the temperature, humidity and battery of a room sensor, are published as soon as the device pushes them. A different value in the device list replaces them after 15 minutes, as for the other pushed values. The temperature of a room follows at the next read.
- **No false heating**: a head in covered-radiator mode with no external temperature could be shown as heating with its valve closed. It is now shown idle when the valve is at 0 %, the head asks for no heat, it is not preheating and the room is at least 3 °C above the setpoint. In every other case the cloud's answer stands.
- `radiator_covered` is published for each head that reports it.

What to watch for:

- The temperature of a head can change more often in Home Assistant than before.
- With the integration 2.22.0 or later, a head in covered-radiator mode is now marked as not detecting an open window: Danfoss disables that detection in this mode.

## 0.1.17

Ships pydanfoss-cloud 0.23.0 (was 0.22.1). The bridge stays truthful when its cloud reads fail, are partial or come late. No option is added or changed, and the account is not polled more often.

- **Cloud outage**: a device neither read nor heard for 30 minutes is published `offline`, instead of keeping its last values as if they were current. This includes a boiler relay. A head that still reports over the cloud-MQTT link stays `online`.
- `bridge/state` says `online` only after a first successful read, and is sent again after a broker reconnection.
- New retained topic `bridge/cloud`: how the reads and the cloud-MQTT link are going, without identifier.
- **Incomplete device list**: the devices of a home that gave no list are kept as last read, with their rooms, instead of being removed. A home that lists nothing loses its devices after three reads.
- **Setpoint command**: the heads of the room are read again one by one, 10 seconds to 3 minutes later, until they show it. Only a value read back is published.

With `cloud_mqtt_listen` on:

- The link is tried again, further and further apart, when it could not be opened, was refused, or does not know a gateway. It used to be given up until a restart.
- The mode and the active setpoint a head pushes are published at once, with the 15-minute limit of the other pushed values.
- `bridge/rooms` follows what the heads push, and no longer the device list alone.

What to watch for:

- After an outage of more than 30 minutes, entities become unavailable in Home Assistant: automations and alerts on unavailable devices can fire.
- The reading after a setpoint command is expected to be fresher than the device list. If it is not, the former delay remains.
- What is written to the heads does not change.

Not run on a live installation before this release.

## 0.1.16

Ships pydanfoss-cloud 0.22.1 (was 0.13.0). For the bridge, only the values received over the cloud-MQTT link change; the other releases in between concern the room coordinator and the integration. No option is added or changed.

With `cloud_mqtt_listen` on:

- `running_state`, `heat_required` and `pi_heating_demand` are published as soon as the head pushes them. The cloud device list returns them minutes late. No request is added to the account.
- A pushed value wins over the device list for 15 minutes; then, at the next poll, the list wins again. This also applies to the temperature, the setpoint and its bounds, the battery and the window detection, which used to stay until the next push: with the link down, a head could show an old value without end.

What to watch for:

- `bridge/rooms` still follows the device list, so its `heating` can lag behind the heads. The Companion integration computes it from the heads.
- The operation mode, the faults and the attributes the list does not return do not expire.
- If the list were more than 15 minutes late after a setpoint change, the previous setpoint could show again for a while.
- What is written to the heads does not change.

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
