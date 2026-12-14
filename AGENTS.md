# Agent Guidelines for Home Assistant Config

## Repository Overview
Home Assistant YAML configuration for a smart home running on Kubernetes. No build/test system - validate locally with yamllint, then check config on the running HA after deploying (see "Deploying changes").

Claude edits files in this local clone and uses the Home Assistant MCP (`mcp__homeassistant__*`) for live state, dashboards, UI automations/helpers, reloads and logs. Nothing in the pod runs Claude. `/config` in the pod is a git clone of this repo with a read-only deploy key: the pod can fetch/pull but not push.

## Validation & Linting
- **Recommended**: Install and run `yamllint .` for YAML syntax checking
- **Home Assistant CLI**: `ha core check` (if HA CLI installed locally)
- **Docker validation**: `docker run --rm -v $(pwd):/config homeassistant/home-assistant:latest python -m homeassistant --script check_config --config /config`
- **Live check**: after the change is pulled into the pod, `ha_get_system_health(include="config_check")` via the MCP validates the config before any reload or restart

## Deploying changes
1. Edit and validate locally (`yamllint .`, `perl tools/automation_map.pl` if automations changed).
2. Commit and push to GitHub. Ask the user before pushing to master.
3. Pull in the pod: `kubectl -n default exec deploy/home-assistant -c code-server -- git -C /config pull --ff-only` (deployment `home-assistant`, containers `app` and `code-server`). If it fails because of local changes (HA rewrites the tracked `.storage/lovelace*` files on dashboard saves), the `deploy-config` skill discards a dashboard file only when it is identical to the incoming commit and you confirm; anything else is reported and left alone. After saving dashboards via the MCP, run `tools/sync-dashboards.sh` to copy the live files into the clone before committing.
4. Check config (`ha_get_system_health` with `include="config_check"`), then reload what changed with `ha_reload_core` (`automations`, `scripts`, `templates`, `input_*`, `groups`, `zones`, `themes`, `core`, or `all`). If `configuration.yaml` or a non-reloadable key changed, say a restart is needed and ask before calling `ha_restart`.
5. Confirm with `ha_get_logs` (`source="system"`) and system health that nothing errored.

Steps 3 to 5 are packaged as the project skill `deploy-config` (`.claude/skills/deploy-config/SKILL.md`).

## Where config lives
| Path | Managed by | Edit via |
|---|---|---|
| `configuration.yaml`, `automation/`, `scripts/`, `config/`, `automations.yaml`, `blueprints/automation/custom/`, `themes/` | git (YAML) | file edits in this clone, then the deploy flow |
| `docs/`, `tools/`, `www/clip.html`, `README.md`, `AGENTS.md` | git (not loaded by HA) | file edits |
| `.storage/lovelace.lovelace`, `.storage/lovelace.home_original`, `.storage/lovelace_dashboards`, `.storage/lovelace_resources` | tracked snapshots, rewritten by HA on dashboard saves | dashboards via `ha_config_set_dashboard` / `ha_config_set_dashboard_resource`; never hand-edit these files |
| rest of `.storage/`, the database, backups, `custom_components/`, `custom_templates/`, `www/` (except `clip.html`), `secrets.yaml` | runtime state, not in git (see `.gitignore` allowlist) | MCP / HA UI only |

- Prefer the MCP for entities, devices, UI-created helpers, dashboards and one-off state or log inspection. Use file edits for YAML-defined config (the paths above).
- Do not edit `.storage` files directly; HA overwrites them.

## Code Style
- **Format**: YAML with 2-space indentation
- **Entity IDs**: snake_case (e.g., `sensor.garage_status`, `cover.jeff_garage_door`)
- **Automation Structure**: Must include `id`, `alias`, `trigger`, `action`; optional `initial_state`, `condition`
- **Comments**: Use `##` for section headers, `#` for inline comments
- **Templates**: Jinja2 syntax in `{% %}` blocks for state/template sensors
- **Secrets**: Use `!env_var VARIABLE_NAME` for sensitive data (`secrets.yaml` is gitignored and `!secret` is not used here). Never put tokens or secrets in the repo, in `AGENTS.md`/docs, or in git remote URLs (the remote is the plain SSH URL, auth is the deploy key)
- **File Organization**: Split by domain - automations in `automation/`, sensors in `config/`, scripts in `scripts/`
- **configuration.yaml layout**: it only holds core settings and `!include`s. Helpers and templates live in `config/input_boolean.yaml`, `config/input_datetime.yaml`, `config/timer.yaml`, `config/template.yaml`; groups in `config/groups.yaml`; zones in `config/zones.yaml`. `tools/` holds helper scripts (not HA scripts)

## Key Conventions
- Automation files in `automation/` are merged via `!include_dir_merge_list` in configuration.yaml
- Scripts in `scripts/` are merged via `!include_dir_merge_named` (one file may define several named scripts)
- UI-created automations automatically go to `automations.yaml`
- Always quote state values like 'on'/'off' and strings with special characters
- Entity naming pattern: `{domain}.{location}_{device}_{attribute}`
- Alarm code: `code: !env_var ALARMCD` (the HA automation trace stores the resolved code in plain text)
- Reload after pulling (step 4 above): `automation.reload` for automations, `script.reload` for scripts, `input_datetime.reload` etc. for helpers; `ha_reload_core` covers these. A new helper *domain* key in configuration.yaml needs a restart (`default_config` already loads the common ones).

## Automations (formerly Node-RED)
All automation logic is native Home Assistant YAML. It used to run in Node-RED (configuration kept in https://github.com/billimek/node-red-config); the Node-RED flows were migrated and disabled in October 2026, so Node-RED consumes nothing from this repo any more. Where things live:

| File | What it does |
|---|---|
| `automation/alarm_logic.yaml` | midnight lights-off + arm, 05:00 disarm, disarm on arrival, arm when everyone leaves (gated by `input_boolean.auto_arm_disarm_alarm_night` for midnight/05:00 and `input_boolean.auto_alarm_presence` for arrive/leave; guest mode skips the leave arm and sends a passive push) |
| `automation/alarm_notifications.yaml` | armed / disarmed / triggered / suspicious-disarm pushes + Discord for a triggered alarm (gated by `input_boolean.notify_alarm_*`) |
| `automation/alarm.yaml` | sensor alerts (blueprints), iOS DISARM_ALARM action, AlarmDecoder watchdog |
| `automation/guest_mode.yaml` | `input_boolean.guest_mode` auto-off (72 h `timer.guest_mode`). While on: no automatic alarm arming (`alarm_logic.yaml`), `sensor.anyone_home` reads `home` (silences the away sensor alerts), porch and pool camera pushes muted (`custom_filter` in `automations.yaml`) |
| `automation/doorbell.yaml` | doorbell ring push (Dahua AD410) + `dahua_self_heal` (reloads the Dahua "Front Door" entry on timeout log lines or 10 min unavailable, 45 min cooldown via `input_datetime.dahua_last_reload`, pushes Jeff if it repeats within 6 h) + watchdog that reloads and alerts if the Dahua listener goes quiet for 6 h (`input_datetime.dahua_last_event`) |
| `automation/garage.yaml` | iOS open/close garage actions |
| `automation/garage_notifications.yaml` | door-opened push, still-open-when-leaving, 2 h weekday nag (+ optional auto-close), 10 pm close (`input_boolean.auto_garage_doors_night`) |
| `automation/garage_tesla.yaml` | KARR/Orion geofence: close on leaving, open on arriving (gated by `input_boolean.auto_garage_doors`) |
| `config/mqtt.yaml`, `automation/garage_health.yaml` | the OpenGarage openers (og-jeff, og-jen) are MQTT cover, vehicle and online entities (topics `<name>/OUT/STATE`, `OUT/STATUS`, `OUT/DIST` or `OUT/JSON`, command `<name>/IN/STATE`); the health automation pushes Jeff when an opener has not reported for 5 minutes |
| `automation/garage_led.yaml` | garage-door state on Inovelli LED bars via `zwave_js` config parameters (porch/garage switch param 8 as partial values, stairs dimmers params 13/14). |
| `automation/lights.yaml`, `automation/lights_motion.yaml` | dusk/schedule lights (porch, sunroom/foyer/trees, cabinet, plant lights) and motion/event lights (garage, deck, desk via Wyze MQTT, stairs) |
| `automation/presence.yaml` | arrival push, Jen came home, Ecobee away/resume and Nest eco (skipped in guest mode) |
| `automation/water.yaml` | basement and sump pump leak alerts |
| `automation/home_health.yaml` | leak sensor battery, printer toner, fridge door, freeze warning (`sensor.forecast_low_2_nights`, a trigger-based template sensor in `config/template.yaml` built from the Ecobee daily forecast; the same block also feeds `sensor.next_rain`) |
| `automation/car_alerts.yaml` | 21:00 plug-in reminder (any car home, unplugged, under 50 %), tire pressure push |
| `automation/network.yaml` | new WiFi device alert |
| `scripts/lights_off.yaml` | `script.lights_off`, used at midnight (leaves the basement lights on while guest mode is on) |
| `scripts/notify.yaml` | `script.notify_phones` (central iOS push: audience, level, tag, group, url, action buttons) and `script.notify_clear`. New pushes should use it, not `notify.mobile_app_*` directly. While `input_boolean.notify_test_mode` is on, everything goes to Jeff's phone only |
| `docs/notifications.md` | catalog of every push (trigger, who, level, buttons), the avatar table, the action-id convention, and how to add or test a notification |
| `scripts/alarm.yaml` | `script.alarm_arm_home`, `_arm_away`, `_arm_night`, `_disarm`: dashboard buttons that send `!env_var ALARMCD` so the tile's keypad popup is not needed |
| `scripts/camera_notifications.yaml` | `script.mute_camera_notifications` (dashboard "Mute 1 hour"): turns off each camera toggle that is on and starts its `timer.camera_<name>_mute`; `script.camera_notifications_toggle` and `script.camera_notifications_mute` back the per-camera tiles on the Cameras tab (tap toggles or ends a mute, hold mutes 1 h) |
| `automation/notification_actions.yaml` | single handler for iOS action buttons; action ids are `KIND\|arg\|arg` (disarm, garage open/close/snooze, sensor snooze, camera mute, water silence). Snoozes and mutes use the restoring `timer.*` helpers |
| `config/template.yaml` (`sensor.<cam>_last_alert_person`) | per-camera last person that Frigate review-alerted (MQTT `frigate/reviews`, severity alert); state = time, `review_id` = Frigate event id. Drives the Cameras tab "Last person seen" tiles (tap = full snapshot, hold = HLS clip). Empty until the first alert after creation |
| `automations.yaml` | the 5 Frigate camera pushes (SgtBatten blueprint, Clip button uses the HLS `master.m3u8` URL because iOS cannot play the proxy's range-less `clip.mp4`; one per camera: person/dog/cat only, `custom_filter` carries the weekday/overnight/nobody-home rules, "Mute 1 h" button). They bypass `notify_phones` (so `notify_test_mode` does not apply); `notify_group` is `ALL_DEVICES`, set it to `mobile_app_jeffsphone` to test |

Notes: Jen's phone (`notify.mobile_app_jensphone`) is included in the shared household pushes; the siren, Slack and the cleaning-calendar disarm were dropped on purpose. Automation timers (garage lights, deck lights, etc.) live in memory like Node-RED's did, so an HA restart while one is running leaves that light on.

## Custom integrations and cards (Marketplace)
Since HA 2026.11 the built-in Marketplace (Settings > Marketplace) replaces HACS; installed items were migrated on first start. Update custom integrations and cards there, not through the HACS UI. Installed: Dahua, Frigate, GE Home, Tesla (`tesla_custom`), Home Connect Alt, Mail and Packages, ha-mcp; cards Bubble Card, Mushroom, button-card, mini-graph-card, Advanced Camera Card.
- The migration rewrote the card URLs in `.storage/lovelace_resources` from `/hacsfiles/...?hacstag=` to `/local/community/...?v=`. Do not re-add a card resource that the Marketplace already registered (it creates a duplicate).
- Custom integrations can break on a core upgrade (Home Connect Alt failed to load on 2026.11 until 1.5.0). After an upgrade, check `ha_get_integration` for `setup_error` and the system log.
- Cards and tiles without an explicit `name:` show device name + entity name since 2026.11. Set `name:` on dashboard cards where the label reads badly.
- MQTT entities in `config/mqtt.yaml` must keep a `unique_id`; since 2026.11 an entity without one no longer creates its `device`.
- Templates should not use `friendly_name`; it is planned for deprecation. Use `entity_name()`, `device_name()`, `area_name()`.

## Google Assistant
`google_assistant:` in `configuration.yaml` uses the personal cloud-to-cloud project in the Google Home Developer Console (`[test] Home Assistant` in the Google Home app). Google reaches `https://hass.eviljungle.com` through Cloudflare.
- Keep Cloudflare **Bot Fight Mode** off (Security > Settings) for `eviljungle.com`. It challenges Google's servers, so SYNC, QUERY and EXECUTE never reach HA. Custom WAF rules with a Skip action do not bypass it on the free plan.
- To diagnose: look in Cloudflare under Analytics > Events, filtered by host, then set `google_assistant` logging to debug, call `google_assistant.request_sync` and check the pod log for `action.devices.SYNC`.

## Dashboard helpers
`sensor.attention_items` (state = count, attribute `items`) is built by the macro in `custom_templates/attention.jinja` (low phone/leak/weather-station batteries, toner, fridge door, unplugged cars, tire alerts, stale backup). The Home dashboard's "Needs attention" section is only visible while the count is above 0. Reload macro edits with `homeassistant.reload_custom_templates`.

## Automation map
`perl tools/automation_map.pl` regenerates `docs/automation_map.html`, a clickable flow map (triggers, automations, scripts, destinations such as Jen's phone) built by reading `automation/`, `scripts/` and the custom blueprints. There is no YAML parser on the box, so it reads by indentation and expects literal service names (`script.notify_phones` with `audience:`, `notify.*`). Re-run it after changing automations.

## Custom Blueprints
This repository includes custom blueprints for common automation patterns. Blueprints are located in `blueprints/automation/custom/`:

### sensor_alert_when_away.yaml
Sends notification when a sensor (door/window/motion) triggers while nobody is home.
- **Inputs**: sensor_entity, sensor_name, presence_sensor (default: sensor.anyone_home), audience (default: jeff). Pushes via `script.notify_phones`; the "Snooze 1 h" button starts `timer.snooze_<sensor key>` (key = sensor id after `ser2sock_10000_`); the push clears when the sensor closes
- **Usage**: Used by 15 alarm automations in `automation/alarm.yaml`
- **Example**:
  ```yaml
  - id: away_front_door
    alias: 'Alert when front door is open and nobody home'
    use_blueprint:
      path: custom/sensor_alert_when_away.yaml
      input:
        sensor_entity: binary_sensor.ser2sock_10000_front_door
        sensor_name: "Front door"
        presence_sensor: sensor.anyone_home
  ```

### sensor_alert_timeout.yaml
Sends notification when a sensor (door/window) stays open for too long.
- **Inputs**: sensor_entity, sensor_name, timeout_seconds (default: 300), notify_jeff (bool), notify_jen (bool), optional climate_entity + weather_entity + margin_degrees (default 3; when set, the alert only fires while the thermostat is cooling/heating or the outdoor temperature is near or past the setpoint; used by the sliding door with a 900 s timeout)
- **Usage**: Used by 5 timeout automations in `automation/alarm.yaml`
- **Example**:
  ```yaml
  - id: timeout_front_door
    alias: 'Alert when front door is opened for too long'
    use_blueprint:
      path: custom/sensor_alert_timeout.yaml
      input:
        sensor_entity: binary_sensor.ser2sock_10000_front_door
        sensor_name: "Front door"
        timeout_seconds: 300
        notify_jeff: true
        notify_jen: true
  ```

## Important Entity IDs (Do Not Rename)
These entity IDs are referenced by Lovelace dashboards and automations. Renaming them will break integrations:
- `sensor.anyone_home` - Home/away status (used by 15+ automations)
- `zone.home` - its state is the number of people home; the presence, alarm and light automations trigger on it
- `sensor.garage_status`, `sensor.garage2_status` - Garage door status sensors
- `sensor.garage_car_present`, `sensor.garage2_car_present` - Car presence sensors
- `cover.jeff_garage_door`, `cover.jen_garage_door` and `binary_sensor.og_jeff_vehicle`, `binary_sensor.og_jen_vehicle` - used by the garage automations (the vehicle sensors are "car in the garage" for the arrival auto-open)
- `input_boolean.auto_garage_doors_night` - 10 pm garage auto-close toggle (`automation/garage_notifications.yaml`)
- `input_boolean.auto_garage_doors` - Tesla geofence garage automation kill switch (`automation/garage_tesla.yaml`)
- `device_tracker.elektra`, `device_tracker.karr`, `device_tracker.orion` - TeslaMate-discovered trackers (car 1, 2, 3). The Proximity integration ("Home" entry) tracks them directly to produce the distance sensors below.
- `sensor.home_karr_distance`, `sensor.home_orion_distance` - Proximity distance (ft) for KARR and Orion; `automation/garage_tesla.yaml` triggers on these crossing 200 ft (KARR = Jeff's door, Orion = Jen's door). Keep numeric state and ft units. (`sensor.home_elektra_distance` for Elektra is only shown on the dashboard.)

## Tesla / TeslaMate
- EV charging cost: shown as the trailing 30 days. Monthly `utility_meter` UI helpers (`sensor.<car>_charging_energy_month`) on TeslaMate's `sensor.<car>_energy_added` feed `statistics` sensors in `config/sensor.yaml` (`sensor.<car>_charging_energy_30d`, `sum_differences_nonnegative`, 30 d), priced in `config/template.yaml` (`sensor.<car>_charging_cost_30d`, `sensor.ev_charging_cost_30d`) from `input_number.ev_electricity_rate` (an effective $/kWh that already includes the ~10 % charging loss; `config/input_number.yaml`). Shown on the Cars tab.
- Tesla telemetry comes from TeslaMate's MQTT discovery (`MQTT_DISCOVERY=true` in the k8s config): devices Elektra (car 1), KARR (car 2), Orion (car 3), entity ids like `sensor.elektra_battery`. There are no hand-written Tesla MQTT sensors any more.
- `tesla_custom` provides the car controls (buttons, locks, charge limit, seat heaters, climate). Its 11 telemetry entities per car that collide with TeslaMate names were renamed `*_tc_*` and disabled so the discovered entities own the clean ids.
- The only automations that consume Tesla data are the two geofence automations in `automation/garage_tesla.yaml`, via the two distance sensors above (Elektra is not used). Node-RED no longer reads anything.
- The old raw `sensor.tesla*_latitude/longitude` MQTT sensors (a temporary fallback for the location trackers) were removed (the old `config/mqtt.yaml` was deleted, along with the unused legacy MQTT garage covers) after a real drive on 2026-10-05 showed the discovered trackers update about once a second and drive the Orion geofence correctly.
