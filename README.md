# reTerminal E1002 ESPHome Dashboard

Battery-powered ESPHome dashboard for the Seeed reTerminal E1002 color e-paper model. The first version is a single-page dashboard based on the supplied mockup: weather, shop orders, home metrics, and a footer quote.

## Current Status

This repository contains a starter ESPHome implementation in `dashboard.yaml` for the Seeed Studio reTerminal E1002.

The display uses Seeed's documented ESPHome component for the E1002 color panel: `epaper_spi` with `model: Seeed-reTerminal-E1002`.

## Dashboard Layout

- Header: day/date and time-of-day label.
- Weather: MDI weather icon, current temperature, condition, high, and low.
- Orders: MDI cart icon, Etsy, eBay, Shopify, and total/order context.
- Home metrics: MDI home, humidity, energy, and temperature icons with current values.
- Footer: MDI quote icon and short reminder.

Icons use `fonts/materialdesignicons-webfont.ttf` with only the required glyphs included in the ESPHome font definitions.

## Battery Strategy

The device is configured to:

- Wake from deep sleep.
- Connect to Wi-Fi and Home Assistant.
- Wait for Home Assistant time to become valid.
- Render the dashboard once.
- Stay awake briefly so logs/API remain available.
- Return to deep sleep.
- Wake manually with the right white button on `GPIO4`.

Defaults:

- Awake time: `2min`
- Sleep time: `30min`

Adjust these substitutions in `dashboard.yaml`:

```yaml
run_duration: 2min
sleep_duration: 30min
```

Because this is battery-powered, Home Assistant will usually show the device as unavailable while it sleeps. That is expected. Wake it with the right white button or wait for the next sleep interval when you want it to fetch new values and redraw.

## Home Assistant Entities

The ESPHome file currently expects these placeholder entities:

```yaml
weather.home
sensor.dashboard_home_status
sensor.dashboard_quote
sensor.dashboard_weather_high_temperature
sensor.dashboard_weather_low_temperature
sensor.orders_today_total
sensor.etsy_orders_today
sensor.ebay_orders_today
sensor.shopify_orders_today
sensor.dashboard_indoor_humidity
sensor.dashboard_energy_usage_kw
sensor.dashboard_indoor_temperature
```

You can either rename the entities in `dashboard.yaml` or create Home Assistant template sensors with these names.

Weather is read directly from `weather.home`:

- Condition: `weather.home` state.
- Current temperature: `weather.home` attribute `temperature`.

Daily high/low remain separate sensors because Home Assistant forecast data usually needs to be exposed via template sensors or a weather forecast automation.

## Setup

1. Copy `secrets.yaml.example` to `secrets.yaml` in your ESPHome config directory.
2. Fill in Wi-Fi, API, and OTA secrets.
3. Confirm the board is powered on and connected over USB for the first flash.
4. Flash over USB first.
5. Watch logs to confirm Wi-Fi, API connection, display refresh, and deep sleep.

## Validate And Build

This config has been validated and compiled with ESPHome `2026.4.5` using `uvx`:

```bash
uvx esphome config dashboard.yaml
uvx esphome compile dashboard.yaml
```

Flash over USB with:

```bash
uvx esphome run dashboard.yaml
```

## Important Hardware Notes

The config follows Seeed's E1002 ESPHome documentation:

```yaml
esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: arduino

spi:
  clk_pin: GPIO7
  mosi_pin: GPIO9

display:
  platform: epaper_spi
  model: Seeed-reTerminal-E1002
```

Hardware pins from Seeed's advanced cookbook are included:

- `GPIO3`: green button / manual dashboard refresh.
- `GPIO4`: right white button / deep sleep wake.
- `GPIO5`: spare button.
- `GPIO6`: onboard green LED.
- `GPIO1`: battery voltage ADC.
- `GPIO21`: battery monitor enable.
- `GPIO16`: SD card enable.
- `GPIO20` / `GPIO19`: I2C SCL/SDA.

The E1002 full-color panel does not support partial refresh. Expect each refresh to take around 15-20 seconds.

## Recommended Next Steps

1. Replace placeholder Home Assistant entity IDs with your real entities.
2. Tune `sleep_duration` once you know how often the order data needs updating.
3. Add a second page using the spare buttons if you want order detail or system diagnostics.
