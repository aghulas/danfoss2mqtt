# Home Assistant Add-on: danfoss2mqtt

Standalone **Danfoss Ally Cloud → Mosquitto** bridge speaking the **Zigbee2MQTT** dialect (specified in [`ha-danfoss-ally/docs/companion-contract.md`](https://github.com/aghulas/ha-danfoss-ally/blob/main/docs/companion-contract.md)).

It runs alongside **Mosquitto** and **Zigbee2MQTT** (similar to `ebusd` for a boiler) and exposes radiator heads still connected to a Danfoss Ally gateway under `danfoss2mqtt/<friendly_name>`, in the same dialect as Zigbee2MQTT.

The **[Danfoss Ally Companion (v2)](https://github.com/aghulas/ha-danfoss-ally)** integration connects solely to Mosquitto and controls both `zigbee2mqtt` and `danfoss2mqtt` heads interchangeably.

## Configuration

| Option | Description |
| --- | --- |
| `base_topic` | MQTT topic prefix for the bridge (default: `danfoss2mqtt`). |
| `mqtt_host` / `mqtt_port` / `mqtt_username` / `mqtt_password` | Leave `mqtt_host` empty to auto-discover Home Assistant's **Mosquitto broker** add-on. |
| `mqtt_tls` | Enable TLS to the MQTT broker (default: `false`). |
| `username`, `password`, `country_code`, `region` | Danfoss Ally / Smart Life account credentials. |
| `sign_key`, `ch_key` | Danfoss Ally mobile app signature keys. |
| `device_id` | Optional — if left empty, a unique 44-character device ID is automatically generated and persisted in `/data/device_id`. |
| `poll_interval` | Cloud polling interval in seconds (15 to 600, default: 60). |
| `cloud_mqtt_listen` | Open a listen-only Tuya cloud-MQTT link so DP 199 pushes feed the read-state overlay in real time (default: `false`). |
| `head_settings_writes` | Write head settings (child lock, open-window detection, setpoint bounds) on channels proven on real hardware: the room's group publish for a head in a room (**every head of the room** takes it), a Tuya cloud-MQTT DP publish for an isolated head, confirmed by the gateway's echo or a cloud read. Turns the cloud-MQTT link into a publishing one. Default: `false`. |
| `head_settings_trial_head` | With `head_settings_writes`, confine the writes to this one head (Danfoss device id): the supervised first write. Empty = every head. Leave it set until a supervised write on that head has been read back. |
| `relay_links_writes` | Link or unlink a room to a boiler relay (`014G2400`) from Home Assistant (`room_link` on the relay's `/set`). ⚠ **This changes the boiler's heat demand**: a linked room asking for heat closes the relay. Each request is checked against a fresh read of the relay's rooms (the room must be one the relay lists; the relay's last linked room is never unlinked), sent as one cloud edit, then read back; `bridge/relays` is republished at once with what the cloud read back, never with the asked state. Default: `false`. |
| `relay_links_trial_relay` | With `relay_links_writes`, confine the writes to this one relay (Danfoss device id): the supervised first write. Empty = every relay. Leave it set until a supervised link and unlink on that relay have been read back. |
| `sensor_rooms_writes` | Put a room sensor (`014G2480`) in a room, or take it out of its room, from Home Assistant (`sensor_room` on the sensor's `/set`), as the Danfoss Ally app does. ⚠ **This changes what the room's heads regulate on**: in Danfoss Ally a sensor in a room is meant to become its heads' reference measurement. Each request is checked against fresh reads of the sensor's home (the room must be one of its rooms; a room that already holds another sensor is refused), sent as one cloud edit, then read back from the device -> room map. A sensor already in another room is **moved**: it is taken out, read out, put in the asked room and read in again (the asked room is checked before the first write; if the put-in fails the sensor is left in no room, without automatic rollback, and the add-on log says so); `bridge/sensor_rooms` is republished at once with what the cloud read back, never with the asked state. Requires pydanfoss-cloud with `sensor_rooms` (older versions ignore it). Default: `false`. |
| `sensor_rooms_trial_sensor` | With `sensor_rooms_writes`, confine the writes to this one sensor (Danfoss device id): the supervised first write. Empty = every sensor. Leave it set until a supervised write on that sensor has been read back. |
| `head_schedule_audit` | Read-only audit of the heads' weekly schedules: every `head_schedule_interval` seconds, read **one** head's schedule through the gateway's local tunnel (the gateway link is opened for that head and closed right after), plus the cloud's schedule for the same room, and publish both on the retained `bridge/head_schedules` topic. Nothing is written. The Danfoss Ally Cloud integration (Companion) turns a mismatch into a Repairs issue: schedule differs from the cloud, holiday not applied, preheat differs. The add-on must reach the gateways on the local network. Default: `false`. |
| `head_schedule_interval` | With `head_schedule_audit`, seconds between two head reads (60 to 86400, default 900). One head per period, in turn: with many heads a full round takes hours. |
| `firmware_interval` | Read-only firmware tracking of the gateways and their sub-devices, in seconds between two passes (default `43200`, 12 h). `0` turns it off. A value from 1 to 3599 is raised to 3600 by the bridge (one pass an hour at most). Each pass makes **three cloud reads per gateway** (gateway modules, pending update, sub-devices' ZigBee versions), never one per head; while tracking is on, the app's message center is also read every 30 minutes, limited to firmware messages, so a gateway update wakes the poll of that gateway at once. **It never starts, schedules or accepts an update**, never changes an update policy and never marks a message read. The last versions seen are kept in `/data/firmware.json`; the first pass after install only records them (no event). |

**Cloud session and login notices.** The add-on keeps its Danfoss cloud session in `/data/session.json` (private, readable by the add-on only) and reuses it after a restart, so a restart no longer logs in to the Danfoss account again. Each full login makes the Danfoss app notify the account owner's phone ("a new device has logged in"). A login still happens when the cloud refuses the stored session, after a password change, or on the first start after this feature appeared. At login the add-on identifies itself as `danfoss2mqtt` instead of an unknown device.

## MQTT Contract

- `danfoss2mqtt/bridge/state`: `"online"` / `"offline"` (configured via Last Will & Testament).
- `danfoss2mqtt/bridge/devices`: device inventory in Zigbee2MQTT format. Heads, sensors and relays carry `software_build_id` (ZigBee firmware) and `date_code` once firmware tracking has read them.
- `danfoss2mqtt/bridge/gateways` (retained, with `firmware_interval` > 0): per gateway, `name`, `online`, `main_version`, `zigbee_version`, `update_pending` (`true`/`false`/`null`), `last_change` and `read_at`.
- `danfoss2mqtt/bridge/event` (not retained): `{"type": "firmware_changed", "device", "name", "module", "from", "to", "at", "source"}` each time a version seen before moves.
- `danfoss2mqtt/bridge/sensor_rooms` (retained): for each room sensor, its home, the Tuya room it is in (`null` = none, from the device -> room map) and the rooms of its home it can be put in: `{"<sensor id>": {"home_id": "…", "room_id": "…", "rooms": [{"room_id": "…", "name": "…"}]}}`.
- `danfoss2mqtt/<friendly_name>`: normalized JSON state (`local_temperature`, `occupied_heating_setpoint`, `pi_heating_demand`, `battery`, …).
- `danfoss2mqtt/<friendly_name>/availability`: `"online"` / `"offline"`.
- `danfoss2mqtt/<friendly_name>/set`: inbound commands (`occupied_heating_setpoint` routed to the proven cloud path `async_set_room_setpoint`; with `head_settings_writes`, `keypad_lockout`, `window_open_feature`, `max_heat_setpoint_limit` and, for an isolated head, `min_heat_setpoint_limit`; fields without a cloud-only path are logged as unsupported without being silently dropped). With `relay_links_writes`, a boiler relay takes `{"room_link": {"room_id": "<id from bridge/relays>", "linked": true}}`. With `sensor_rooms_writes`, a room sensor takes `{"sensor_room": {"room_id": "<id from bridge/sensor_rooms>"}}` (or `null` to take it out of its room). Each head's, relay's and sensor's `danfoss.set_keys` in `bridge/devices` lists the keys it accepts right now.
- `danfoss2mqtt/bridge/request/refresh`: forces an immediate refresh.
