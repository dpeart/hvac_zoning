# HVAC Zoning System — Home Assistant Package

*Last reviewed: 2026-12-07 (against commit `590eec1`).*

## Project Overview

This is a **zoned HVAC control system** for a two-story home, implemented as a set of Home Assistant *(HA)* configuration packages. Each floor has its own thermostat (`climate.upstairs_nativezone` / `climate.downstairs_nativezone`) and its own 16-channel ESPHome relay board driving motorized register dampers. For each room/zone the system compares the zone's temperature with the floor thermostat's setpoint and opens only as many of that zone's dampers as its demand calls for, while guaranteeing a minimum number of open registers to protect the blower.

Upstairs keeps zoning through an internet outage; see [Offline fallback](#offline-fallback-upstairs-only). Downstairs opens every damper when its thermostat's cloud link is down.

The two floors are fully independent: separate helpers, sensors, automations and dashboard views, with no shared entities.

Each floor runs in one of two modes:

1. **Production mode** — reads the real zone temperature sensors and the real thermostat target/`hvac_action`, and drives the dampers.
2. **Test mode** — on entry, copies each zone's live sensor reading into a per-zone test slider; from then on the sliders, a test target, and a test action replace the real inputs. The control loop runs every 10 s so the whole demand → register → relay pipeline can be exercised from the dashboard. **The relays are really switched in test mode.**

---

## Repository Layout

```
packages/hvac_zoning/                       (git: github.com/dpeart/hvac_zoning)
├── PROJECT.md                              # This file
├── upstairs/
│   ├── hvac_upstairs_globals.yaml          # Tuning knobs, master enable, min-air allocation text helper
│   ├── hvac_upstairs_inputs.yaml           # Register counts, zone names, temp/occupancy entity wiring
│   ├── hvac_upstairs_sensors.yaml          # Template sensors: temp, error, demand, registers, diagnostics
│   ├── hvac_upstairs_automations.yaml      # 6 automations (control loop + safety/test/offline helpers)
│   └── hvac_upstairs_test.yaml             # Test-mode toggle, action, target, zone temp sliders
├── downstairs/
│   ├── hvac_downstairs_globals.yaml        # Same as upstairs, all prefixed hvac_downstairs_
│   ├── hvac_downstairs_inputs.yaml         # Zone names, temp/occupancy entity wiring
│   ├── hvac_downstairs_sensors.yaml
│   ├── hvac_downstairs_automations.yaml
│   └── hvac_downstairs_test.yaml           # Test-mode helpers AND the per-zone register counts
└── dashboards/
    └── hvac_zoning_dashboard.yaml          # The YAML-mode dashboard (Upstairs + Downstairs views)
```

> Note the file asymmetry: upstairs register counts live in `hvac_upstairs_inputs.yaml`, downstairs register counts live in `hvac_downstairs_test.yaml`.

### Loading mechanism

`configuration.yaml` loads each package file **explicitly**, one `!include` per file:

```yaml
homeassistant:
  packages:
    pkg_upstairs_globals: !include packages/hvac_zoning/upstairs/hvac_upstairs_globals.yaml
    pkg_upstairs_automations: !include packages/hvac_zoning/upstairs/hvac_upstairs_automations.yaml
    pkg_upstairs_inputs: !include packages/hvac_zoning/upstairs/hvac_upstairs_inputs.yaml
    pkg_upstairs_sensors: !include packages/hvac_zoning/upstairs/hvac_upstairs_sensors.yaml
    pkg_upstairs_test: !include packages/hvac_zoning/upstairs/hvac_upstairs_test.yaml
    pkg_downstairs_automations: !include packages/hvac_zoning/downstairs/hvac_downstairs_automations.yaml
    pkg_downstairs_globals: !include packages/hvac_zoning/downstairs/hvac_downstairs_globals.yaml
    pkg_downstairs_inputs: !include packages/hvac_zoning/downstairs/hvac_downstairs_inputs.yaml
    pkg_downstairs_sensors: !include packages/hvac_zoning/downstairs/hvac_downstairs_sensors.yaml
    pkg_downstairs_test: !include packages/hvac_zoning/downstairs/hvac_downstairs_test.yaml
```

This is deliberate: `!include_dir_named packages` would glob **every** `.yaml` under `packages/`, which breaks on the dashboard files (top-level `title:`/`views:` are not valid package keys) and collides on duplicate basenames across subfolders. A new package file must be added to this list by hand. Package names (`pkg_*`) are arbitrary but must be unique. (`packages/washing_machine.yaml` is a separate, unrelated package.)

### Dashboard registration

```yaml
lovelace:
  dashboards:
    hvac-zoning:            # the key is the URL path and MUST contain a hyphen
      mode: yaml
      title: HVAC Zoning
      icon: mdi:air-filter
      filename: packages/hvac_zoning/dashboards/hvac_zoning_dashboard.yaml
```

Do **not** add a top-level `lovelace: mode: yaml` — that switches the default Overview dashboard to YAML mode and hides it unless a `ui-lovelace.yaml` exists.

### Entity naming

Both floors live in one HA instance, so entity IDs must never collide. The naming is historical and not symmetric:

| Kind | Upstairs | Downstairs |
|------|----------|------------|
| Tuning / enable | `hvac_zone_*`, `hvac_min_airflow`, `hvac_zoning_enabled` | `hvac_downstairs_zone_*`, `hvac_downstairs_min_airflow`, `hvac_downstairs_zoning_enabled` |
| Zone wiring / counts | `upstairs_hvac_zone_N_*` | `hvac_downstairs_zone_N_*` |
| Test helpers | `hvac_test_*` | `hvac_downstairs_test_*` |
| Template sensors | `sensor.upstairs_*` | `sensor.downstairs_*` |
| Automations | `automation.hvac_upstairs_*` | `automation.hvac_downstairs_*` |

---

## Zone & Relay Topology

Relay **OFF (de-energized) = damper open**; relay **ON (energized) = damper closed**. Every safety path therefore works by turning relays off.

### Upstairs — thermostat `climate.upstairs_nativezone`, relays `switch.iotmug_16_relay_board_relay_N`

| Zone | Name | Registers | Relays | Default temp sensor |
|------|------|-----------|--------|---------------------|
| Z1 | Stairs | 1 | 5 | `sensor.upstairs_climate_temperature` |
| Z2 | Bed 1 | 2 | 12, 13 | `sensor.bed_1_climate_temperature` |
| Z3 | Bed 2 | 2 | 10, 11 | `sensor.bed_2_climate_temperature` |
| Z4 | Bed 3 | 1 | 9 | `sensor.bed_3_climate_temperature` |
| **Z5** | **Master Bed (thermostat zone)** | 2 | 3, 4 | `sensor.upstairs_nativezone_temperature` |
| Z6 | Master Bath | 2 | 1, 2 | `sensor.master_bath_climate_temperature` |
| | **Total** | **10** | relays 6–8 and 14–16 unused, never commanded | |

### Downstairs — thermostat `climate.downstairs_nativezone`, relays `switch.basement_downstairs_iotmug_16_relay_relay_N`

| Zone | Name | Registers | Relays | Default temp sensor |
|------|------|-----------|--------|---------------------|
| Z1 | Kitchen | 2 | 1, 2 | `sensor.kitchen_kitchen_climate_temperature` |
| Z2 | Dining | 2 | 3, 4 | `sensor.dining_climate_temperature` |
| Z3 | Living | 3 | 5, 6, 7 | `sensor.living_climate_temperature` |
| Z4 | Office | 2 | 8, 9 | `sensor.office_climate_temperature` |
| **Z5** | **Stairs (thermostat zone)** | 1 | 10 | `sensor.downstairs_nativezone_temperature` |
| | **Total** | **10** | relays 11–16 unused, never commanded | |

The relay-to-zone mapping and each zone's physical capacity are **hard-coded** in the automations (control loop, allocator, sensor-failure map) and in the sensors. The `*_registers` input_numbers feed only the demand → register calculation and are clamped to the zone's relay count, so they can lower a zone's resolution but never exceed its relays.

Occupancy entities are placeholders (`binary_sensor.placeholder_*`) for every zone except upstairs Z2 (`binary_sensor.trisensor_8_occupancy`).

---

## Offline Fallback (upstairs only)

The XL824 thermostats have no local API: `climate.*_nativezone` and `sensor.*_nativezone_temperature` (including Trane's remote Master Bed sensor) reach HA only through Trane's cloud. The room sensors (Zigbee), relays (ESPHome) and power monitor (IoTaWatt) are local. The thermostat keeps running the equipment by itself during an outage.

All upstairs logic reads two sensors instead of the climate entity:

| Sensor | Cloud link up | Cloud link down |
|--------|---------------|-----------------|
| `sensor.upstairs_hvac_action` | thermostat `hvac_action` | `input_select.hvac_upstairs_last_mode` while the blower draws more than `input_number.hvac_upstairs_blower_on_watts` (20 W), otherwise `idle` |
| `sensor.upstairs_hvac_target` | thermostat setpoint | `input_number.hvac_upstairs_last_setpoint` |
| `sensor.upstairs_zone_5_temp` | thermostat reading | `sensor.master_bed_climate_temperature` (entity set in `input_text.upstairs_hvac_zone_5_fallback_temp_entity`) |

`automation.hvac_upstairs_remember_thermostat_settings` saves mode and setpoint while the link is up. `binary_sensor.upstairs_thermostat_online` shows the link state.

- **Master Bed sensor not installed yet (2026-12-29).** Add a Zigbee sensor beside Trane's remote sensor and name its entity `sensor.master_bed_climate_temperature`. Until then Master Bed's two registers stay open during an outage and the other zones keep zoning.
- **Still fails open:** if the blower power is missing or over 5 minutes old, or the remembered mode is `off` or unknown, every damper opens.
- **Limits:** a setpoint or mode changed at the wall during an outage is not seen (change the remembered values on the dashboard). Fan-only running looks like heating or cooling. The blower takes up to about 90 s to pass 20 W after a call starts.

---

## Control Math

### 1. Zone temperature — `sensor.<floor>_zone_N_temp`

Test mode: the zone's test slider. Production: the state of the entity named in the zone's `*_temp_entity` input_text, **only if** it is numeric **and** that entity has reported within the floor's *sensor max age* (default 30 min, judged by the source's `last_reported`, which updates on every report even when the value is unchanged). Otherwise the template renders `none`, which HA turns into state `unknown` (no silent 70 °F fallback), and the zone fails open.

This catches a dead or unplugged battery sensor long before ZHA marks it unavailable (6 h by default). Each zone temp sensor exposes `source_entity` and `source_minutes_since_report` attributes; the dashboard shows the latter. Caveat: an HA restart re-writes every restored entity's state, which resets `last_reported`, so a sensor that died before the restart is only flagged one max-age period after the restart. Don't render the literal string `'unknown'`: on a sensor with a unit that raises a "non-numeric value" error instead of changing state.

### 2. Signed error — `sensor.<floor>_zone_N_error`

```
cooling:     error = current − target
heating:     error = target − current
otherwise:   error = 0
```

Positive error means "this zone needs air in the active mode". In production `current` is the zone temp sensor above (so it inherits the staleness check). Test mode uses `*_test_target_temp` and `*_test_action`. Production uses the thermostat's `hvac_action` and its target:

- the `temperature` attribute in single-setpoint modes (heat, cool);
- in heat_cool (auto) mode, where `temperature` is empty, `target_temp_low` while heating and `target_temp_high` while cooling.

Result: `unknown` if the zone temperature isn't numeric; `0` if the action isn't heating/cooling; `unknown` if heating/cooling but no target can be found (no 72 °F fallback).

### 3. Demand — `sensor.<floor>_zone_N_demand`

```
demand = 0                                     if error ≤ deadband
raw    = min((error − deadband) / sensitivity, 1.0)
demand = raw × (weight_occupied if occupancy entity is 'on' else weight_unoccupied)
```

Because the cap is applied *before* weighting, a weight below 1.0 also caps the zone's maximum demand (weight 0.2 → a 2-register zone can never open more than 1). Since almost all occupancy entities are placeholders, **`weight_unoccupied` is effectively the weight for every zone** — keep it at 1.0 unless real occupancy sensors are added.

### 4. Demand registers — `sensor.<floor>_zone_N_raw_registers`

```
registers = ceil(demand × zone_register_count)
```

`zone_register_count` is the `*_registers` input_number clamped to the zone's relay count (upstairs 1/2/2/1/2/2, downstairs 2/2/3/2/1).

### 5. Total demand — `sensor.<floor>_total_demand`

Sum of the zone demand registers (0–10).

### 6. Minimum-airflow allocation (control-loop variables)

`min_airflow` (register equivalents, capped at 10) protects the blower. In the loop:

```
rN         = zone's raw_registers, or the zone's full capacity if its error is unknown (failed temp sensor or no thermostat target)
total      = Σ rN
deficit    = max(min_airflow − total, 0)
extraN     = registers handed out by the allocator
rN_eff     = rN + extraN                       # drives the relays
```

**Upstairs high-blower floor:** `min_airflow` is raised to at least `input_number.hvac_upstairs_high_blower_min_airflow` (8) while the blower draws more than `input_number.hvac_upstairs_high_blower_watts` (120 W), or if its power reading is missing or over 5 minutes old. Normal boiler and heat pump heating draws about 75–105 W, so `hvac_min_airflow` applies then. Counts are dampered registers only; Bed 1 and Master Bath each also have one undampered register.

The allocator hands out the deficit one register at a time, never beyond a zone's physical capacity, choosing the eligible zone with the **highest signed error** (the zone furthest behind setpoint, or least over-shot):

- **Total demand > 0:** at most one extra register per zone per pass (upstairs 2 passes, downstairs 3), spreading the minimum air across the neediest zones.
- **Total demand = 0:** fills the highest-error zone to capacity before moving to the next, concentrating the minimum air.

Tie-break order — upstairs: Z5 → Z6 → Z2 → Z1 → Z3 → Z4; downstairs: Z5 → Z1 → Z2 → Z3 → Z4. The thermostat zone always wins ties. Zones already at full capacity (including any with a failed sensor) are never chosen. If the thermostat is heating/cooling but reports no target, every zone's error is unknown, so the whole floor opens.

The allocation is written to `input_text.hvac_<floor>_min_airflow_allocation` as `e1|e2|…` for the dashboard diagnostics, and reset to all zeros whenever the loop is not actively heating/cooling.

> **Implementation constraint:** the allocator uses only core Jinja2 (`namespace` scalar mutation, `min`/`max`). Do **not** use the `combine` filter — it is not available in HA's Jinja2 and makes the whole automation fail to load (which previously froze the loop, the dashboard button and the relays).

### 7. Relay control

For each relay *i* (1-based within its zone): **open (turn_off) if `rN_eff ≥ i`, else close (turn_on)**. A service call is issued only when the relay's current state differs from the target, so dampers already in position are not re-commanded.

---

## Automations (per floor)

| Automation | Trigger | What it does |
|------------|---------|--------------|
| **Zone Control Loop** (`automation.hvac_<floor>_zone_control_loop`) | `time_pattern` every 10 s; conditions: zoning enabled AND (test mode OR `epoch_seconds % loop_interval == 0`) | Computes rN / allocation / rN_eff. If action is heating/cooling: logs, writes the allocation, sets each relay. Otherwise (idle/off/fan/unavailable): clears the allocation and opens every damper. |
| **Open Dampers When Thermostat Idle** | Thermostat `hvac_action` changes to `idle` | Production + zoning enabled only. Opens all closed dampers immediately instead of waiting up to one loop interval. |
| **Open Affected Dampers on Temperature Sensor Failure** | A zone `*_temp` sensor becomes `unknown`/`unavailable` | Production + zoning enabled only. Opens just that zone's dampers and logs a warning. The loop then keeps treating the zone as fully open and keeps running the other zones normally. |
| **De-energize Relays When Zoning Disabled** | Enable switch → off, HA start, and every 30 s | Only while zoning is disabled: turns off any active relay not already off, resets the allocation text, logs. Guarantees a disabled floor can't leave dampers closed. |
| **Initialize Test Zone Temperatures** | Test mode → on | Copies each zone's live sensor (if numeric and 50–90 °F) into its test slider; otherwise sets the slider to the test target and logs a warning. |

Notes:
- The `loop_interval` modulo relies on the 10-second trigger, so the interval should be a multiple of 10 (the slider step enforces this).
- The loop does nothing while zoning is disabled (enable condition); the disable fail-safe automation owns that state.
- Log messages go to `system_log` (`Active Loop` info, `Minimum Airflow Enforced` warning, failsafe/disable/sensor-failure warnings).

---

## Template Sensors (per floor)

| Sensor | Meaning |
|--------|---------|
| `sensor.<floor>_zone_N_temp` | Zone temperature in use (test slider or real sensor) |
| `sensor.<floor>_zone_N_error` | Signed error, °F |
| `sensor.<floor>_zone_N_demand` | Weighted demand, 0–1 (or more if weight > 1) |
| `sensor.<floor>_zone_N_raw_registers` | Demand-derived registers for the zone (before min-air) |
| `sensor.<floor>_zone_N_min_air_registers` | Extra registers the last active loop gave this zone |
| `sensor.<floor>_zone_N_actual_open_registers` | Count of the zone's relays currently OFF (`unknown` if any relay is unavailable) |
| `sensor.<floor>_zone_N_register_M_source` | Per-relay label: `Demand-driven`, `Minimum airflow`, `Sensor failure (fail-open)`, `Closed`, `Open (not demand/min-air allocation)`, `Unknown` |
| `sensor.<floor>_total_demand` | Σ zone demand registers |
| `sensor.<floor>_min_air_registers_added` | Σ zone min-air registers |
| `sensor.<floor>_registers_requested` | total demand + min-air added |
| `sensor.<floor>_actual_open_registers` | Σ actual open registers |

"Actual open" reflects live relay states at all times (including idle, failsafe and manual changes). Min-air and source labels reflect the **last active control-loop allocation**, so after an out-of-band relay change (idle, manual) the source labels can show `Open (not demand/min-air allocation)`. Open relays in a zone whose temperature sensor has failed show `Sensor failure (fail-open)`.

---

## Helpers

### Tuning (per floor; downstairs names prefixed `hvac_downstairs_`)

| Helper | Range | Purpose | Live value (2026-12-07) up / down |
|--------|-------|---------|------------------|
| `input_number.hvac_zone_deadband` | 0.1–2.0 °F | Error below this → no demand | 0.2 / 0.5 |
| `input_number.hvac_zone_sensitivity` | 0.5–3.0 | °F of error above deadband for full demand | 2.8 / 1.0 |
| `input_number.hvac_zone_weight_occupied` | 1.0–2.0 | Occupied multiplier | 1.0 / 1.0 |
| `input_number.hvac_zone_weight_unoccupied` | 0.2–1.0 | Unoccupied multiplier (effectively all zones) | 1.0 / 1.0 |
| `input_number.hvac_zone_loop_interval` | 10–300 s | Production loop period | 180 / 180 |
| `input_number.hvac_min_airflow` | 1–10 | Minimum open registers while heating/cooling | 6 / 6 |
| `input_number.hvac_zone_sensor_max_age` | 30–360 min | A zone sensor silent for longer than this is treated as failed | new (30) |
| `input_boolean.hvac_zoning_enabled` | | Master enable | on / on |

These have **no `initial:`**, so HA restores the last value across restarts. On a fresh install they start at their **minimum** (e.g. unoccupied weight 0.2, loop interval 10 s) — set them from the dashboard before enabling zoning.

### Zone wiring and register counts

| Helper | Purpose |
|--------|---------|
| `input_text.upstairs_hvac_zone_N_name` / `hvac_downstairs_zone_N_name` | Display name (not used by the dashboard, which hard-codes titles) |
| `input_text.upstairs_hvac_zone_N_temp_entity` / `hvac_downstairs_zone_N_temp_entity` | Entity ID of the zone's temperature sensor |
| `input_text.upstairs_hvac_zone_N_occ_entity` / `hvac_downstairs_zone_N_occ_entity` | Occupancy binary_sensor entity ID |
| `input_number.upstairs_hvac_zone_N_registers` / `hvac_downstairs_zone_N_registers` | Register count used in the demand → register calculation (clamped to the relay count) |

All of these **do** have `initial:` values. For YAML-defined helpers, `initial:` wins over the restored value on every restart, so **the YAML file is the source of truth**: a change made on the dashboard or in Developer Tools lasts only until the next restart. To change a zone's sensor permanently, edit `initial:` in the inputs file and restart.

### Test bench (per floor)

| Helper | Purpose |
|--------|---------|
| `input_boolean.hvac_test_mode` / `hvac_downstairs_test_mode` | Test mode (`initial: off`, so a restart always returns to production) |
| `input_select.hvac_test_action` / `hvac_downstairs_test_action` | heating / cooling / idle / off |
| `input_number.hvac_test_target_temp` / `hvac_downstairs_test_target_temp` | Test setpoint, 50–90 °F |
| `input_number.hvac_test_zone_N_temp` / `hvac_downstairs_test_zone_N_temp` | Per-zone test temperature, 0.1 °F steps |

---

## Dashboard (`/hvac-zoning`)

One view per floor, same layout:

| Card | Visible | Contents |
|------|---------|----------|
| Thermostat + Zoning + Test Mode | Always | Master controls |
| Zone grid | Always | Per zone: temp, error, demand, demand registers, min-air registers, actual open |
| History graph (1 h) | Production | Total demand, min-air added, requested, actual open, per-zone demand registers |
| Zone Temperature Sensors | Production | `*_temp_entity` input_texts (temporary edits — see Helpers) and each zone sensor's minutes since last report |
| Test bench | Test | Action, target, zone temp sliders, **Run Zone Loop Now** |
| Offline Fallback (upstairs) | Always | Cloud link, action/target/Master Bed source in use, blower power, remembered mode and setpoint |
| Tuning | Always | Min airflow, sensitivity, deadband, weights, loop interval, sensor max age |
| Dampers glance | Always | The floor's 10 active relays (ON = closed, OFF = open) |
| Total Demand gauge | Always | 0–10 |
| Register Counts | Always | Actual open, min-air added |
| Register Source | Always | Per-relay source labels |
| Last Automation Run + logbook | Always | Control-loop automation |

**Run Zone Loop Now** calls `automation.trigger` with `skip_condition: true`; without it the interval condition silently aborts manual runs. Conditional cards show unconditionally while the dashboard is in edit mode. Dashboard edits take effect after a restart or a Lovelace reload.

---

## Deployment Checklist

1. Make sure every package file has its `!include` line in `configuration.yaml` and that the `hvac-zoning` dashboard is registered.
2. Restart HA (template sensors, helpers and automations all need a full restart or the matching YAML reload).
3. On a fresh install, set the tuning sliders (they start at minimum).
4. Check each zone's `*_temp_entity` points at a live sensor (the zone temp sensor should be numeric, not `unknown`). Change sensors in the inputs YAML, not only in the UI.
5. Confirm the climate entities expose `hvac_action` and `temperature`, then test a heating → idle transition on each floor and check the automation traces show the dampers opening.

## Test Workflow

1. Turn **Test Mode** on for the floor; the zone sliders are seeded from live sensors.
2. Set **Test Action** (heating/cooling) and **Test Target**.
3. Move zone sliders (0.1 °F steps). The loop runs every 10 s; watch the zone grid, register sources and dampers glance.
4. **Run Zone Loop Now** forces an immediate pass.
5. Watch `system_log` for `Active Loop` and `Minimum Airflow Enforced`.
6. Turn test mode off when done — the next production loop takes the dampers back.

Quick reference, 2-register zone, weight 1.0, deadband 0.5, sensitivity 1.0: error ≤ 0.5 → 0 registers; 0.6–1.0 → 1 register; > 1.0 → 2 registers. Increasing sensitivity spreads this out (sensitivity 2.8 needs 2.8 °F above the deadband for full demand).

---

## Troubleshooting & Gotchas

- **Zone stuck at 1 register:** check `weight_unoccupied` (a weight < 1 caps demand) and the zone's register-count helper.
- **Sensor change "reverted" after restart:** YAML `initial:` won; edit the inputs file.
- **Tuning value reset to minimum:** the helper was recreated (renamed/removed then re-added); re-set it.
- **`input_number` "expected a mapping/float":** an entity got indented under another one.
- **History card "expected str at entity_ids[N]":** a card got nested inside a history-graph `entities:` list.
- **Automation entity IDs come from the alias:** `alias: "HVAC Upstairs: Zone Control Loop"` → `automation.hvac_upstairs_zone_control_loop`. Renaming an alias breaks the dashboard button and logbook.
- **Whole control loop missing / not running:** usually a template error (e.g. `combine`) preventing load; check Settings → System → Logs.
- **Encoding:** several YAML files start with a UTF-8 BOM. HA tolerates it, but Windows PowerShell `Set-Content -Encoding utf8` adds one and round-trips can turn `°F` into `Â°F`. Prefer an editor that saves UTF-8 without BOM.

---

## Review Findings / Open Items

Fixed on 2026-12-07 (from the review that day):

- [x] Error sensors fell back to 72 °F in heat_cool mode — now use `target_temp_low`/`target_temp_high`.
- [x] Temp/error sensors rendered the string `'unknown'` (a "non-numeric value" error on sensors with a unit, which could stop the fail-open automation from ever firing) — now render `none`.
- [x] Register-count inputs could exceed the zone's relay count and inflate total demand — now clamped in every zone.
- [x] Downstairs min-airflow slider max 13 → 10.
- [x] Register Source labels now show `Sensor failure (fail-open)`.
- [x] Removed: the loops' unreachable "zoning disabled" branch, upstairs legacy helpers (`hvac_test_zone_N_registers`, `hvac_zone_5_test_temp`), the stale per-floor dashboard files, and the stale "Thermostat/Return" label on upstairs Z1.

- [x] Dead battery sensors kept their last value for up to 6 h (ZHA default) — zone temp now goes `unknown` when the source hasn't reported within the sensor max age (30 min).

Still open:

- [ ] **Tune sensor max age:** only Upstairs Stairs (`sensor.upstairs_climate_temperature`) was measured (median 7.5 min, worst 22 min between reports over 3 days). Watch the "last report" rows on the dashboard for a few days; if any healthy sensor gets near 30 min, raise the max age.
- [ ] **Verify after restart:** pull a zone sensor's entity ID to something bogus (or unplug it) in production and confirm the zone temp goes `unknown`, the fail-open automation opens that zone, and the log has no "non-numeric value" errors.
- [ ] **Orphaned entities:** the removed helpers may linger in Settings → Entities as "unavailable/restored"; delete them there.
- [ ] **Occupancy:** with placeholders, occupancy is a no-op as long as both weights stay 1.0. If real sensors are added, consider making min-airflow allocation occupancy-aware.
- [ ] **Duplication:** each floor's YAML is hand-copied per zone and per relay; any logic change must be made in many places per floor. Consider a generator script if the logic keeps changing.

### History

**2026-12-29 — upstairs zoning live.** Final relay wiring confirmed by switching each of the 10 relays by hand; mapping updated to match (commit `8915c3f`). Baseline at 16:38, thermostat idle, heat setpoint 67 °F: Master Bath 64.7, Master Bed 67.0, Bed 1 67.9, Bed 3 68.5, Stairs 68.6, Bed 2 69.0 °F. Master Bath is the zone to watch.

The original upstream automation opened all of a zone's relays on any demand (all-or-nothing), and its min-airflow safeguard opened only Zone 1 and was then overridden by Zone 1's own block. Both were replaced by proportional per-relay control and deficit allocation through `rN_eff`; allocation later moved from fixed rotation to error-priority. Subsequent commits added idle/disable/sensor-failure fail-open paths, restore of tuning values across restarts, and the airflow diagnostic sensors.
