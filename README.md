# SC01PLUS-dashboard

An [ESPHome](https://esphome.io) + [LVGL](https://esphome.io/components/lvgl/) touch dashboard for the
**Wireless-Tag WT32-SC01 Plus** (ESP32-S3, 3.5" 480x320 ST7796 display, FT6336 capacitive touch).
It is currently set up as a **boat battery monitor with a lights page**, fed by [Home Assistant](https://www.home-assistant.io/).

| File | What it is |
|------|------------|
| `battery_display.yaml` | **Current config.** Battery dashboard + lights page (this README describes it). |
| `boatdisplay.yaml` | Earlier version based on public examples (Arduino framework, multi-page room/slider layout). Kept for reference. |

## What it does

The device has two touch pages (landscape, 480x320, dark theme):

**Battery page**
- Large arc + percentage showing **state of charge**, colour-coded: green >= 50 %, amber 20-50 %, red < 20 %.
- Lightning-bolt icon while charging.
- Cards for **Power** (signed watts, green = charging, amber = discharging), **Solar** (W, yellow while producing),
  **Runtime** (`12h 30m`, `>99 h`, or `Unknown`) and **Status** (Charging / Discharging).

**Lights page**
- Two light cards, each with an on/off switch, a brightness slider and a live % readout.
- Switch and slider send `light.turn_on` / `light.turn_off` to Home Assistant; the UI follows the real state
  of the lights if they are changed elsewhere.

**Screen behaviour**
- Dims to 40 % after 5 minutes idle, turns the backlight off and pauses LVGL after 4 hours.
- Any touch wakes the display and restores full brightness.
- The backlight is also exposed to Home Assistant as a light entity.

## Hardware

- **WT32-SC01 Plus** (ESP32-S3, 16 MB flash, quad PSRAM). Display is driven over its 8-bit parallel bus
  (configured as an octal SPI bus), touch over I2C (`GPIO5/GPIO6`, address `0x38`).
- A USB-C cable for the first flash. Later updates go over WiFi (OTA).

The pin mapping and display model are specific to this board. For a different display you would need to change
the `spi`, `display`, `i2c` and `touchscreen` sections.

## Requirements

- **ESPHome 2025.5 or newer** (uses the built-in `WT32-SC01-PLUS` preset of the `mipi_spi` display platform;
  no external components needed).
- A **Home Assistant** instance with the ESPHome integration and the entities you want to show.

## Setup

1. **Create a `secrets.yaml`** next to the config (never commit it):

   ```yaml
   wifi_ssid: "YourWiFi"
   wifi_password: "YourWiFiPassword"
   battery_display__boat_display_api_key: "<32-byte base64 key>"
   ```

   Generate an API key with `openssl rand -base64 32`, or let the ESPHome dashboard create one.
   If you prefer a different secret name, change the `!secret` line under `api:`.

2. **Edit the `substitutions:` block** at the top of `battery_display.yaml` (see below).

3. **Flash** (first time over USB, afterwards OTA):

   ```powershell
   esphome run battery_display.yaml
   ```

4. **Allow actions in Home Assistant** - otherwise the light switches will not work:
   *Settings -> Devices & Services -> ESPHome -> your device -> Configure ->
   enable "Allow the device to perform Home Assistant actions".*

5. In the boot log you should see `Found i2c device at address 0x38` (the touch chip).

## Adapting it to your environment

Nearly everything you need to change is in the `substitutions:` block:

```yaml
substitutions:
  name: battery-display            # hostname / device name
  friendly_name: Battery Display

  # Battery entities (Home Assistant entity IDs)
  ent_soc: sensor.your_battery_soc            # state of charge, %
  ent_power: sensor.your_battery_power        # W, positive = charging
  ent_charging: binary_sensor.your_battery_charging
  ent_runtime: sensor.your_battery_runtime    # hours
  ent_solar: sensor.your_solar_power          # W

  # Lights
  light_1: light.your_first_light
  light_1_name: "LED Strip 1"
  light_2: light.your_second_light
  light_2_name: "LED Strip 2"
```

Find your entity IDs in Home Assistant under *Settings -> Devices & Services -> Entities*.

Tips:

- **Sign convention:** `ent_power` is expected to be positive while charging and negative while discharging.
  If your sensor is inverted, flip the sign in the `batt_power` sensor lambda.
- **Different battery monitor / unit:** the examples in this repo use a Victron-style setup (BMS + SmartSolar).
  Any HA sensors with the right units work; if your runtime is in minutes, adjust the `batt_runtime` lambda.
- **No solar?** Remove the `solar_power` sensor and the SOLAR card (or point it at any other watt sensor).
- **More or fewer lights:** copy/remove a light card in the `lights_page` together with its matching
  `light_N_brightness` / `light_N_state` entries and `light_N` substitutions. Keep the card widths in line
  (two cards of 215 px fit the 480 px screen).
- **Rotation:** `rotation: 90` is landscape with USB on the left; use `270` to flip. Do not add a touch
  `transform` - LVGL rotates touch coordinates itself.
- **Colours and thresholds:** colours are plain hex values (`0x2BD9A8` etc.) and the 50 % / 20 % thresholds are in the
  `batt_soc` sensor.
- **Idle timings:** change the `on_idle` timeouts under `lvgl:`.
- **Page name / labels:** edit the `text:` of the labels in the page definitions.

## Troubleshooting

- **Touch does nothing:** check the `0x38` i2c scan line. If it is missing, remove `interrupt_pin` from the
  touchscreen so the driver polls instead. Every touch is logged as `Touch detected: ...`.
- **Taps land in the wrong place:** make sure there is no `transform` on the touchscreen (see above).
- **Light switches do nothing:** enable "Allow the device to perform Home Assistant actions" (step 4).
- **Values show `--` / `n/a`:** the entity ID is wrong or unavailable in Home Assistant; check the device log.
- **Display stays black after a long idle:** touch the screen (LVGL is paused after 4 h and resumes on touch).

## Credits

Started from public ESPHome/WT32-SC01 Plus examples (see `boatdisplay.yaml`), then reworked into an
LVGL battery and lights dashboard.
