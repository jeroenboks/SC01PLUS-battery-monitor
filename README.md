# SC01PLUS battery monitor

A glanceable **battery and solar status display for a boat**, built with ESPHome on a small touchscreen and fed by Home Assistant.

## The use case

On my boat I run a lithium battery with a built-in BMS (battery management system). The BMS is designed to be
monitored through a phone app over Bluetooth. That works, but it means grabbing the phone and opening the app
every time I just want to know how the battery is doing.

I wanted a **quick reference that is always on**: state of charge, whether the battery is charging or
discharging, the current power flow and the remaining runtime, next to other data such as the **yield of the solar
panel**. As a bonus, the same screen has a second page to control a couple of lights.

## How it fits together

```
 Lithium battery + BMS --(Bluetooth)--> Home Assistant --(WiFi, ESPHome API)--> ESP32 touch display
                                         ^
 Solar charge controller ----------------+
```

1. **Home Assistant** with the [BLE Battery Management integration](https://github.com/patman15/BMS_BLE-HA)
   (`BMS_BLE-HA`). It connects to the battery's BMS over Bluetooth and exposes all available data (state of charge,
   power, charging state, runtime, ...) as entities. Check that integration's page for supported BMS models.
2. **This ESP board with display**: a Wireless-Tag **WT32-SC01 Plus** (ESP32-S3, 3.5" 480x320 touchscreen).
3. **The ESPHome config in this repo** (`battery_display.yaml`), which reads those Home Assistant entities and
   renders them with LVGL.

Because everything goes through Home Assistant, the display is not tied to one BMS brand: any entities with the
right units will do. Solar data in my setup comes from a Victron SmartSolar controller, but any watt sensor works.

## What the display shows

![Mockup of the battery page and the lights page](docs/display.svg)

*Illustrative mockup with sample values, drawn from the layout in the config.*

Two touch pages (landscape, dark theme):

**Battery page**
- Large arc and percentage for **state of charge**, colour-coded: green >= 50 %, amber 20-50 %, red < 20 %.
- Lightning-bolt icon while charging.
- Cards for **Power** (signed watts, green = charging, amber = discharging), **Solar** (W, yellow while producing),
  **Runtime** (`12h 30m`, `>99 h` or `Unknown`) and **Status** (Charging / Discharging).

**Lights page**
- Two light cards, each with an on/off switch, brightness slider and live % readout.
- Controls call Home Assistant, and the UI follows the real state if the lights are changed elsewhere.

**Screen behaviour**
- Dims to 40 % after 5 minutes idle, backlight off and UI paused after 4 hours (saves power on board).
  Any touch wakes it up.
- The backlight is also exposed to Home Assistant as a light entity.

## Requirements

- Home Assistant with the **BMS_BLE-HA** integration set up and your battery visible as entities
  (plus a solar sensor if you want the solar card).
- A **WT32-SC01 Plus** and a USB-C cable for the first flash (later updates go over WiFi).
- **ESPHome 2025.5 or newer** (uses the built-in `WT32-SC01-PLUS` display preset; no external components).
- A WiFi connection to Home Assistant where the display is mounted.

The pin mapping and display model are specific to the SC01 Plus. A different display needs changes to the
`spi`, `display`, `i2c` and `touchscreen` sections.

## Setup

1. **Set up the BMS in Home Assistant** via the BMS_BLE-HA integration and note the entity IDs it creates.

2. **Create a `secrets.yaml`** next to the config (never commit it):

   ```yaml
   wifi_ssid: "YourWiFi"
   wifi_password: "YourWiFiPassword"
   battery_display__boat_display_api_key: "<32-byte base64 key>"
   ```

   Generate a key with `openssl rand -base64 32`, or let the ESPHome dashboard create one. To use a different
   secret name, change the `!secret` line under `api:`.

3. **Edit the `substitutions:` block** at the top of `battery_display.yaml` (see next section).

4. **Flash** (USB the first time, OTA afterwards):

   ```
   esphome run battery_display.yaml
   ```

5. **Allow actions in Home Assistant**, otherwise the light switches do nothing:
   *Settings -> Devices & Services -> ESPHome -> your device -> Configure ->
   enable "Allow the device to perform Home Assistant actions".*

6. The boot log should show `Found i2c device at address 0x38` (the touch chip).

## Adapting it to your environment

Almost everything you need to change is in `substitutions:`:

```yaml
substitutions:
  name: battery-display
  friendly_name: Battery Display

  # Battery entities (Home Assistant entity IDs)
  ent_soc: sensor.your_battery_soc            # state of charge, %
  ent_power: sensor.your_battery_power        # W, positive = charging
  ent_charging: binary_sensor.your_battery_charging
  ent_runtime: sensor.battery_runtime_stable  # hours, use the "stable runtime" sensor (see Workaround below)
  ent_solar: sensor.your_solar_power          # W

  # Lights
  light_1: light.your_first_light
  light_1_name: "LED Strip 1"
  light_2: light.your_second_light
  light_2_name: "LED Strip 2"
```

Find your entity IDs in Home Assistant under *Settings -> Devices & Services -> Entities*. The BMS_BLE-HA entity
names depend on your battery's name, so expect something like `sensor.<your_battery>_battery`.

Tips:

- **Sign convention:** `ent_power` is expected to be positive while charging and negative while discharging.
  If yours is inverted, flip the sign in the `batt_power` lambda.
- **Runtime unit:** the config expects hours. If your runtime sensor reports minutes or seconds, adjust the
  `batt_runtime` lambda.
- **No solar?** Remove the `solar_power` sensor and the SOLAR card, or point it at another watt sensor.
- **Different lights, or none:** each light card in `lights_page` pairs with its `light_N_brightness` and
  `light_N_state` entries and `light_N` substitutions. Remove or copy them together. If you drop the lights
  page, also remove the "Lights" button on the battery page.
- **Rotation:** `rotation: 90` is landscape with USB on the left; use `270` to flip. Do not add a touch
  `transform`, LVGL rotates touch coordinates itself.
- **Colours and thresholds:** hex colours and the 50 % / 20 % thresholds live in the `batt_soc` sensor.
- **Idle timings:** the `on_idle` timeouts under `lvgl:`.

## Workaround: a "stable runtime" sensor

**Problem:** the runtime reported by the BMS is not always available while discharging. In my case the BMS is not
sensitive enough to measure very low power usage, so the runtime entity is `unknown` most of the time and only shows
a correct value for a few minutes now and then. Pointing the display straight at it means it shows "Unknown" far too
often.

**Remedy:** create a template sensor in Home Assistant that keeps the **last known valid runtime**. It only updates
when the BMS reports a real value and otherwise holds the previous one. That the value is refreshed only once every
few minutes hardly matters: the remaining runtime does not change much in that time, so the held value is still
a good indication.

Add this to your Home Assistant `configuration.yaml` (or a template package) and replace the source entity with your
own BMS runtime entity:

```yaml
template:
  - triggers:
      - trigger: state
        entity_id: sensor.your_battery_runtime      # the raw runtime entity from BMS_BLE-HA
        not_to:                                     # ignore the moments the BMS has no value
          - unknown
          - unavailable
    sensor:
      - name: "Battery runtime (stable)"            # becomes sensor.battery_runtime_stable
        unique_id: battery_runtime_stable
        unit_of_measurement: "h"
        device_class: duration
        state_class: measurement
        icon: mdi:battery-clock
        state: "{{ trigger.to_state.state | float | round(2) }}"
```

Notes:

- The state trigger skips `unknown` and `unavailable` (`not_to`), so the sensor only changes when the source reports a
  real number and otherwise keeps its previous value, without template errors in the log. Until the first valid value arrives (for example right after the very first setup) the sensor itself
  is `unknown`, so the display shows "Unknown" for a short while.
- Keep the unit in hours (convert in the template if your source uses minutes), because the display config expects hours.
- The sensor holds its last value also while charging, when the BMS has no runtime to report. The display's STATUS card
  tells you whether the battery is charging, so read the runtime together with it.
- Reload template entities (*Developer tools -> YAML -> Template entities*) or restart Home Assistant after adding it.

**Use it on the display:** set `ent_runtime` in the `substitutions:` block to this stable sensor, not the raw BMS
entity:

```yaml
  ent_runtime: sensor.battery_runtime_stable
```

## Troubleshooting

- **Values show `--`, `n/a` or `Unknown`:** the entity ID is wrong or unavailable in Home Assistant. Check the
  device log. If only the runtime keeps showing "Unknown", use the stable runtime sensor described above.
- **BMS data missing in Home Assistant:** that is the BMS_BLE-HA side; check Bluetooth range from the Home
  Assistant host (or Bluetooth proxy) to the battery, and that the phone app is not holding the connection.
- **Touch does nothing:** check the `0x38` i2c scan line. If it is missing, remove `interrupt_pin` from the
  touchscreen so it polls instead. Every touch is logged as `Touch detected: ...`.
- **Taps land in the wrong place:** make sure there is no `transform` on the touchscreen.
- **Light switches do nothing:** enable "Allow the device to perform Home Assistant actions" (step 5).
- **Display black after long idle:** touch the screen; the UI is paused after 4 hours and resumes on touch.

## Files

| File | What it is |
|------|------------|
| `battery_display.yaml` | The ESPHome config: battery dashboard and lights page. |
| `docs/display.svg` | Mockup of the two pages shown above. |

Started from public ESPHome / WT32-SC01 Plus examples, then reworked into the LVGL dashboard above.
