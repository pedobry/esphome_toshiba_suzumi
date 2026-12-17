# ESPHome component for Toshiba AC

Should be compatible with models Toshiba Suzumi/Shorai/Seiya and other models using the same protocol.

Toshiba air conditioner has an option for connecting remote module purchased separately. This project aims to replace this module with more affordable and universal ESP module and to allow integration to home automation systems like HomeAssistent.

This component use ESPHome UART to connect with Toshiba AC and communicates directly with Home Assistant.

## Contents

- [Supported Toshiba units](#supported-toshiba-units)
- [Hardware](#hardware)
  - [Pinout](#pinout)
  - [ESP32 (WROOM 32D)](#esp32-wroom-32d)
  - [ESP8266 (Lolin D1 mini)](#esp8266-lolin-d1-mini)
  - [Units with a 4-pin CN22](#units-with-a-4-pin-cn22)
- [Installation](#installation)
  - [ESPHome versions](#esphome-versions)
  - [Configuration](#configuration)
  - [Optional settings](#optional-settings)
  - [Home Assistant](#home-assistant)
- [Automatic feature detection](#automatic-feature-detection)
  - [Detecting features again](#detecting-features-again)
  - [Examples](#examples)
- [Climate control](#climate-control)
  - [Temperature range](#temperature-range)
  - [Air direction](#air-direction)
- [Sensors](#sensors)
  - [Unit model information](#unit-model-information)
  - [Indoor and outdoor unit diagnostics](#indoor-and-outdoor-unit-diagnostics)
- [Energy and power](#energy-and-power)
  - [Native energy and power monitoring](#native-energy-and-power-monitoring)
  - [Estimating power from compressor load](#estimating-power-from-compressor-load)
- [Troubleshooting](#troubleshooting)
  - [No communication with the unit](#no-communication-with-the-unit)
- [Reporting an issue](#reporting-an-issue)
- [Protocol analysis](#protocol-analysis)
- [Links](#links)

## Supported Toshiba units

Any unit that Toshiba offered with a Wi-Fi adapter (RB-N10xS-G, e.g. RB-N105S-G/RB-N106S-G) should work.

**CN22** says what the unit has for the Wi-Fi adapter:

* **5-pin, cable in unit** – the CN22 extension cable (usually pink/blue) is ready in the unit from the factory; the official adapter RB-N105S-G is mounted inside the unit. Connect the ESP as described in [Pinout](#pinout).
* **5-pin, no cable** – the unit has a 5-pin CN22 on the main board but no extension cable; the official adapter RB-N106S-G is mounted outside the unit and comes with its own connecting cable. Connect the ESP to CN22 with a JST PA 5-pin cable (see [Pinout](#pinout)).
* **4-pin, cable 43T60480** – older units with only a 4-pin CN22 on the main board. The official adapter needed cable 43T60480 (ordered separately). See [Units with a 4-pin CN22](#units-with-a-4-pin-cn22).

| Series | Models | CN22 |
|---|---|---|
| Seiya | RAS-B07, B10, B13, B16, 18 J2KVG-E | 5-pin, no cable |
| Seiya | RAS-24 J2KVG-E | 5-pin, cable in unit |
| Shorai Edge | RAS-B07, B10, B13, B16, 18, B22, B24 J2KVSG-E | 5-pin, cable in unit |
| Haori | RAS-B10, B13, B16 N4KVRG-E | Built-in module WRE-T00BJ10 |
| Shorai Premium | RAS-B10, B13, B16 J2KVRG-E | 5-pin, no cable |
| Shorai Premium | RAS-18, B22, B24 J2KVRG-E | 5-pin, cable in unit |
| Daiseikai 9 | RAS-10, 13, 16 PKVPG-E | 5-pin, cable in unit |
| Suzumi Plus R32 (2019) | RAS-B10, B13, B16 PKVSG-E | 5-pin, no cable |
| Suzumi Plus R32 (2019) | RAS-18, B22, B24 PKVSG-E | 5-pin, cable in unit |
| Suzumi R32 (split) | RAS-10, 13, 16, 18, 22 PKVSG-E | 4-pin, cable 43T60480 |
| Suzumi R410A | RAS-B10, B13, B16, 18, B22 N3KV2-E1 | 4-pin, cable 43T60480 |
| Mirai R410A | RAS-B10, B13, B16, 18, 24 BKV-E(1) | 4-pin, cable 43T60480 |
| Mirai R32 | RAS-B10, B13, B16, 18, 24 BKVG-E(1) | 4-pin, cable 43T60480 |
| Daiseikai 8 R410A | RAS-10, 13, 16 G2KVP-E | 4-pin, cable 43T60480 |
| Floor console R32 (2020/2021) | RAS-B10, B13, B18 U2FVG-E1; J2FVG | 5-pin, no cable |
| Floor console R410A (2017–2019) | RAS-B10, B13, B18 UFV-E1 | 4-pin, cable 43T60480 |

Of the units that need cable 43T60480, a Mirai RAS-13BKV-E was confirmed working (see [Units with a 4-pin CN22](#units-with-a-4-pin-cn22)).

Not supported (no Toshiba Wi-Fi adapter, only third-party IR control): Daiseikai 6.5 RAS-B10/B13/B16 N3KVP-E, 4-way cassette RAS-M10/M13/M16 SMUV-E, ducted RAS-M10/M13/M16 G3DV-E, slim cassette RAS-B10/M13/M16 U2MUVG-E and ducted RAS-M10–M24 U2DVG-E (Toshiba planned an adapter for the last two).

Newer units: Shorai Curve RAS-B10P2KVSG, RAS-B13P2KVSG (built-in module WRE-T00BJ10, see below).

**Built-in Wi-Fi module WRE-T00BJ10:** some units ship with a built-in Wi-Fi module instead of an optional adapter: Haori RAS-B10/B13/B16 N4KVRG-E (since 2021) and Shorai Curve RAS-B10P2KVSG, RAS-B13P2KVSG. The module is WRE-T00BJ10 (Toshiba spare part 43T66421), based on RTL8710C (ARM Thumb). It uses the same 5V UART (9600 baud, 8E1) and the same protocol as RB-N105S-G/RB-N106S-G, connected with a JST PA cable, so it can be replaced by an ESP.
## Hardware

> 🛑  **Warning: Wrong wiring or a short can damage the board of the AC unit.**
> - **Do not connect pin 5** (the outermost wire: pink on the pink/blue cable, yellow on the black/green/red cable) to anything.
> - Connect and disconnect the ESP only while the AC unit is **disconnected from mains power**.
> - Double-check the wiring before you power the unit again.

* tested with ESP32 (WROOM 32D)
* tested with ESP8266 (Lolin D1 mini)
* connection adapter can be used the same as with this solution (https://github.com/toremick/shorai-esp32).
* Alternatively, you can use only a level shifter between 5V (AC unit) and 3.3V (ESP32) (search Aliexpress for "level shifter"). That's what I use and it works fine.

### Pinout

AC unit has a wifi connector CN22 with an extension cable. The wire colours differ between units, even of the same model and with the same Wi-Fi module (probably by the market the unit was made for): most cables are pink and blue, some are black, green, red, blue and yellow (a Shorai Edge RAS-B13J2KVSG-E, [#78](https://github.com/pedobry/esphome_toshiba_suzumi/issues/78)). **Go by the pin number, not by the colour.** Pin 1 is marked on the board or the connector housing. Looking into the opening of the connector in the unit with the latch on the left, pin 1 is at the top (photo below); with the latch at the bottom, pin 1 is on the left (drawing below). To check, measure with the unit powered: pins 1, 3 and 4 read 5 V against pin 2, pin 5 reads 0 V.

<p align="center"><img src="images/cn22-connector-photo.jpg" width="50%"></p>

<p align="center"><img src="images/cn22-5pin-pinout.svg" width="80%"></p>

<p align="center">

|pin number| function | color (pink/blue cable) | color (other cable) | ESP32 pin  |ESP8266 pin|
|----------|----------|-------------------------|---------------------|------------|-----------|
|    1     | AC RX    |🟦 blue  |⬛️ black  | 33 (TX)    | GPIO13 / D7 (TX) |
|    2     | GND      |🟪 pink  |🟩 green  | GND        | GND       |
|    3     | +5V      |⬛️ black |🟥 red    | \+5V (Vin) | \+5V (5V pin) |
|    4     | AC TX    |⬜️ white |🟦 blue   | 32 (RX)    | GPIO12 / D6 (RX) |
|    5     | –        |🟪 pink  |🟨 yellow | **do NOT use** | **do NOT use** |

</p>

The matching connector is JST PA2.0 ([Aliexpress](https://www.aliexpress.com/item/1005007176563512.html))

### ESP32 (WROOM 32D)

<p align="center"><img src="images/wiring-esp32.svg" width="90%"></p>

   Please pay attention to correctly wire the level shifter - it must have both High Voltage (5V and GND from the AC unit) and Low Voltage (3.3V and GND from ESP) connected.


   Example build:

   ![adapter](/images/adapter.jpg)

### ESP8266 (Lolin D1 mini)

<p align="center"><img src="images/wiring-esp8266.svg" width="90%"></p>

   Example build:

   ![d1_mini](/images/D1_mini.jpg)

**Do not use the boot strapping pins** GPIO15 (D8), GPIO0 (D3) and GPIO2 (D4) for RX or TX. At reset GPIO15 must be low and GPIO0/GPIO2 high. The level shifter holds an idle UART line high, so with RX on GPIO15 the D1 mini fails to boot or flash, and GPIO0/GPIO2 can be pulled low when the unit transmits during a reset. GPIO13 (D7) and GPIO12 (D6) are safe ([#22](https://github.com/pedobry/esphome_toshiba_suzumi/issues/22)).

**Keep the configuration small.** After Wi-Fi, the API with encryption and this component, an ESP8266 has little free memory left. When it runs out, the closed Wi-Fi library crashes, typically while processing a beacon from the access point. The log after the restart then shows `CRASH DETECTED ON PREVIOUS BOOT`, `StoreProhibit`, `EXCVADDR: 0x00000000` and a backtrace through `ieee80211_*` / `sta_input`. To avoid it:

* Do not add `web_server`. It is the biggest memory user on an ESP8266, and Home Assistant does not need it. `captive_portal` is fine, because it runs only while the fallback hotspot is active.
* Leave out other optional components you do not need (`prometheus`, `mqtt` next to `api`, extra sensors).
* Keep `logger` at `INFO` or lower. `DEBUG` formats many more messages for every log client.
* Limit API connections: `api: max_connections: 3`. Home Assistant takes one, and every open ESPHome log window takes another. With 2, Home Assistant can be refused while a log window is open ([#78](https://github.com/pedobry/esphome_toshiba_suzumi/issues/78)).

To check the free memory, add the `debug` component with the `free` and `block` (largest free block) sensors. If the largest block keeps dropping toward 2–4 KB, the device is running out of memory. If you need `web_server` or many extra components, use an ESP32.

A 3D-printable case for a D1 mini with a level shifter, made to fit inside the unit (tested in a Shorai Edge), was shared by jocelyngate38 in [#22](https://github.com/pedobry/esphome_toshiba_suzumi/issues/22) ([Onshape](https://cad.onshape.com/documents/5ec90b698b3d5ae268445e7c/w/77ac5ffb3ec384a32b4f8aa5/e/bcca1c92ac79022cd00207c1)).

### Units with a 4-pin CN22

Some 2017/2018 units have only a 4-pin CN22 on the main board and no extension cable. Toshiba listed them as Wi-Fi ready with adapter RB-N102S-G plus cable 43T60480, which maps CN22 pins 1-4 straight to the adapter's pins 1-4 (pin 5 goes elsewhere). The pinout of pins 1-4 is the same as above: 1 = AC RX, 2 = GND, 3 = +5V, 4 = AC TX.

Confirmed working on a Mirai RAS-13BKV-E with main board WP-026 (sticker B22N3KV2-E1, the same board family as Suzumi RAS-B10/B13/B16/B18/B22 N3KV2-E1):

<p align="center"><img src="images/wp026-overview.jpg" width="45%"> <img src="images/wp026-cn22-pinout.jpg" width="52%"></p>


- GND and +5V are the two middle pins; +5V is the one nearer the board edge. The silkscreen marks pin 1 (next to J37) and pin 4. Pin 4 (AC TX) is the outermost pin at the board edge, pin 1 (AC RX) the innermost. Check with a multimeter (continuity to the board's GND test point, unit unplugged) before connecting.
- Power, mode, fan, swing on/off and setpoint work in both directions; outdoor temperature, power level and self-clean are reported.
- Not available on this unit: room temperature (0xBB reads 127), Hi POWER and ECO (0xF7 neither answered nor acted on), fixed louver positions (acknowledged but ignored), energy and ODU/IDU data.

## Installation

### ESPHome versions

The main branch needs ESPHome **2026.11** or newer. With an older ESPHome the configuration check stops with `This component requires at least ESPHome version 2026.11.0`.

For older ESPHome versions, pin a tag of this repository:

| ESPHome | Tag |
|---|---|
| 2026.4 – 2026.10 | `2026.10` |
| 2025.11 – 2025.12 | `2025.12` |
| 2025.10 or earlier | `2025.10` |

```
external_components:
  - source: 
      type: git
      url: https://github.com/pedobry/esphome_toshiba_suzumi
      ref: "2026.10"
    components: [toshiba_suzumi]
    refresh: 1min
```

The tags are not maintained. Automatic feature detection, the ionizer switch and later fixes are only in the main branch, so upgrading ESPHome is recommended.

### Configuration

1. install Home Assistant and [ESPHome Addon](https://esphome.io/guides/getting_started_hassio.html)

2. add new ESP32 device to ESPHome Dashboard. This will flash the device and create a basic configuration of the node.

   ![ESPHome entity](/images/HA_ESPHome.png)

3. edit code configuration and setup UART and Climate modules. See [example.yaml](https://github.com/pedobry/esphome_toshiba_suzumi/blob/main/example.yaml) for configuration details.

```yaml
substitutions:
  climate_name: Living Room
  climate_id: living_room   # used as id(${climate_id}) in lambdas

...
external_components:
  - source: 
      type: git
      url: https://github.com/pedobry/esphome_toshiba_suzumi
    components: [toshiba_suzumi]

uart:
  id: uart_bus
  tx_pin: 33
  rx_pin: 32
  parity: EVEN
  baud_rate: 9600

# Optional. Needed for the energy / power sensors (the unit clock is set from it).
# time:
#   - platform: homeassistant
#     id: hass_time

climate:
  - platform: toshiba_suzumi
    name: ${climate_name}
    id: ${climate_id}
    uart_id: uart_bus
    #time_id: hass_time  # Optional. Enables energy / power on units that have them.

button:
  # Optional. Forget the detected unit features and detect them again (restarts the ESP).
  - platform: template
    name: "Detect AC features again"
    icon: "mdi:magnify-scan"
    entity_category: config
    on_press:
      then:
        - lambda: id(${climate_id}).reset_capabilities();
...
```

The component is automatically installed directly from Github during compilation.

That is all that is needed: the component finds out what the unit supports and creates the
matching Home Assistant entities and presets (see [Automatic feature detection](#automatic-feature-detection)).

### Optional settings

Every option below is optional and only needed to rename an entity or to override detection:

```yaml
climate:
  - platform: toshiba_suzumi
    ...
    #auto_detect: false      # Turn detection off: only what is listed here is created (old behaviour)
    #time_sync_interval: 24h # Clock sync interval. Default 24h. Set to 0 to sync only at startup.
    #disable_wifi_led: true  # Keep the indoor-unit Wi-Fi LED off (EPC 0xDE/0xDF).
    # Entities. Listing one always shows it, with your name; otherwise it is created
    # with a default name and shown only when the unit supports it.
    #indoor_temp:            # Not created automatically (the climate entity shows the room temperature)
    #  name: Indoor Temp
    #outdoor_temp:
    #  name: Outdoor Temp
    #power_select:
    #  name: "Power level"
    #air_direction:          # Swing off/on, fixed louver positions, HADA Care Flow (EPC 0xA3)
    #  name: "Air direction"
    #ionizer:                # Ionizer / air purifier on/off (EPC 0xC7)
    #  name: "Ionizer"
    #strong_defrost:         # Strong Defrost mode on/off (EPC 0xCB bit 0)
    #  name: "Strong Defrost"
    #defrost:                # Button: run one defrost now, Heat mode only (EPC 0xCB bit 1)
    #  name: "Defrost"
    #self_clean:             # Post-shutdown self-cleaning status
    #  name: "Self Clean"
    #off_timer:              # ON while the OFF timer set on the remote is running
    #  name: "Off timer"
    #off_timer_remaining:    # Minutes until the OFF timer switches the unit off
    #  name: "Off timer remaining"
    #error_code:             # Fault code reported by the unit ("none" when OK)
    #  name: Error Code
    #energy:                 # Daily energy consumption (Wh), needs time_id
    #  name: "Daily Energy"
    #power:                  # Estimated real-time power (W), needs time_id
    #  name: "Realtime Power"
    #fcu_model / fcu_serial / fcu_firmware / cdu_model / cdu_serial / cdu_firmware: unit information
    #cdu_load / cdu_iac / cdu_td_temp / cdu_ts_temp / cdu_te_temp: outdoor unit diagnostics
    #fcu_tc_temp / fcu_tcj_temp / fcu_fan_rpm: indoor unit diagnostics
    # Climate features. Setting one replaces the detected value.
    #horizontal_swing: true  # Offer horizontal swing
    #disable_heat_mode: true # Cooling-only unit
    #min_temp: 5
    #supported_presets:      # Exactly these presets. "Sleep" and "Comfort" are never detected
      #- "Standard"          # (they have no capability bit), list them here if your remote has them.
      #- "Hi POWER"
      #- "ECO"
      #- "Fireplace 1"
      #- "Fireplace 2"
      #- "8 degrees"         # The temp range is then 5-30°C
      #- "Silent#1"
      #- "Silent#2"
      #- "Sleep"
      #- "Floor"
      #- "Comfort"
```

### Home Assistant

When configured correctly, new ESPHome device will appear in Home Assistant integrations and you'll be asked to provide encryption key (it's in the node configuration from step 2.). All entities then populate automatically.

![HomeAssistant ESPHome entity](/images/HA_entity.png)

You can then create a Thermostat card on the dashboard.

![HomeAssistant card](/images/HA_card.png)

## Automatic feature detection

The component finds out what the unit supports from:

- the unit identification bytes in the handshake (logged as the unit profile),
- the unit's feature mask, EPC `0xEE` (special modes, cooling-only / heating-only, horizontal louver, energy, fixed louver positions, HADA Care Flow, Strong Defrost, ionizer),
- which properties the unit answers (outdoor temperature, power level, self-clean, OFF timer, fault code) and which status messages it sends (indoor / outdoor diagnostics, unit information).

Presets: units that report a feature mask get "Standard", "ECO" and "Hi POWER", plus "8 degrees", "Fireplace 1/2", "Silent#1/#2" and "Floor" when the mask has them. Units without the mask get no special modes. "Sleep" and "Comfort" are not in the mask and are offered only when you list them in `supported_presets`.

Home Assistant reads entities and presets only when it connects, and ESPHome can hide entities only at startup. The result is therefore stored in flash and applied at the next start: **the first time (and whenever something new is found) the device restarts once**, about 30 seconds after connecting to the unit. You will see `Unit capabilities changed ... Restarting` in the log. For the same indoor unit features are only added, never removed.

This includes units that send their diagnostics or unit information only later (profile 1 and 2 units push `0xE0`/`0xE4`/`0xE5` on their own, sometimes hours after the start): when such a message brings a new feature, the device restarts once at that moment so the new sensors appear. The air conditioner itself keeps running; only the ESP is unreachable for a few seconds.

On ESP8266 the stored result survives restarts but not a power cut unless `esp8266: restore_from_flash: true` is set; without it the device simply detects again after power is restored.

### Detecting features again

Because detected features are only ever added, a feature that was found by mistake (or that belonged to a different unit) stays until the stored result is cleared. Both example configurations include an optional button that does this:

```yaml
button:
  # Optional. Forget the detected unit features and detect them again (restarts the ESP).
  - platform: template
    name: "Detect AC features again"
    icon: "mdi:magnify-scan"
    entity_category: config
    on_press:
      then:
        - lambda: id(${climate_id}).reset_capabilities();
```

Pressing **Detect AC features again** (in the device's *Configuration* section in Home Assistant) calls `reset_capabilities()`, which erases the stored result and restarts the ESP. After the restart the device starts with nothing detected, finds the features again and restarts once more when detection finishes (about 30 seconds after connecting to the unit), the same as on the first start. Entities and presets that the unit does not support then disappear from Home Assistant.

Use it when:

- the ESP was moved to a different unit (normally detected automatically by model and serial, the button forces it),
- an entity or preset is shown that the unit does not actually support,
- you want to check detection again after updating the component.

The button is not required for normal operation; leave it out if you do not want it in Home Assistant. Anything set manually in the YAML (listed entities, `supported_presets`, `horizontal_swing`, ...) is not affected by the reset. With `auto_detect: false` the button does nothing.

### Examples

The profile comes from the identification bytes. Profile 3 units answer requests for indoor / outdoor diagnostics. Profile 2 units only send them on their own, if at all. The feature mask `0xEE` then decides which special modes are offered.

**Profile 2: RAS-10PKVSG-E**

```
[I][toshiba_suzumi]: Unit profile 2 level 0 (00 01 00 00)
[I][toshiba_suzumi]: Profile 2: diagnostics only when the unit pushes them
[C][toshiba_suzumi]:   Auto-detected capabilities: 0x0E03F (profile 2, 0xEE 0C 00), 8 of 24 optional entities shown
```

| Detected | Entities / presets |
|---|---|
| Heat and cool (`0xEE` byte 1 bits 1..0 = `00`) | all modes |
| ECO / Hi POWER (every unit with a feature mask) | presets "ECO", "Hi POWER" |
| 8 °C mode (`0xEE` byte 1 bit 2) | preset "8 degrees", range 5–30 °C |
| Fireplace (`0xEE` byte 1 bit 3) | presets "Fireplace 1/2" |
| Answered `0xBE`, `0x87`, `0xCB`, `0x94`, `0x88` | Outdoor Temperature, Power Level, Self Clean, Off Timer, Off Timer Remaining, Error Code |
| Identity reply | Indoor Unit Model, Indoor Unit Serial |
| **Not detected** | Ionizer, Silent, Floor, horizontal swing; IDU / ODU diagnostics and unit information unless the unit sends them; energy and fixed louver positions are not read from the mask on profile 2 |

Horizontal swing (`0xEE` byte 1 bit 6) is read on profile 2 as well, e.g. RAS-10PKVPG (`0xEE 7C 00`) has it. The Toshiba app ignores this bit on profile 2; if your unit reports it but has no horizontal louver, set `horizontal_swing: false`.

**Profile 3: RAS-13NKVRG**

```
[C][toshiba_suzumi]:   Unit profile 3 level 1 (00 01 01 01), diagnostics polled
[C][toshiba_suzumi]:   Unit feature mask 0xEE: 2C 03
[C][toshiba_suzumi]:   Auto-detected capabilities: 0x1E7BF (profile 3, 0xEE 2C 03), 3 of 8 optional entities shown
```

| Detected | Entities / presets |
|---|---|
| Heat and cool, ECO / Hi POWER, 8 °C mode, Fireplace | same as above |
| Silent (`0xEE` byte 1 bit 5) | presets "Silent#1/#2" |
| Energy (`0xEE` byte 2 bit 0) | Energy, Power (needs `time:`) |
| Fixed louver positions (`0xEE` byte 2 bit 1) | Air Direction: Top … Bottom |
| Polled `0xE4` / `0xE5` | indoor coil / fan and outdoor compressor diagnostics |
| Answered `0xBE`, `0x87`, `0xCB`, `0x94`, `0x88`; identity reply | as above |
| **Not detected** | Ionizer, Floor, horizontal swing (`0xEE` byte 1 bit 6); unit information until the unit sends `0xE0` |

"X of Y optional entities shown" counts only the entities in your YAML: Y is how many you configured, X is how many the unit supports.

## Climate control

### Temperature range

Homeassistant thermostat component is by default set with a range of 17-30°C.
If your unit has the "8°C operation" (frost protection, FrostGuard), the range is 5-30°C (detected automatically, or add "8 degrees" to `supported_presets`):
- a target temperature below 17°C turns 8 °C mode on (5-16°C, as Haori units do from their own remote; Seiya units accept only 5-13°C in this mode) and switches the unit to Heat (the mode heats only),
- a target temperature of 17°C or more turns it off,
- selecting the "8 degrees" preset sets 8°C, leaving it sets 20°C (unless the current target already fits the new mode).

The setpoint and the special mode are always sent together, so the unit never keeps an 8 °C mode setpoint (temperature + 16 on the wire) after the mode changes. On units that report a feature mask they go out in one `0xF8` frame (mode, setpoint, fan and special mode). If the unit does not answer that frame, the component sends the values as single commands from then on.

### Air direction

ESPHome's climate swing modes are limited to `off`, `vertical`, `horizontal` and `both`. The other louver settings of the unit are in a select entity, as in the Toshiba app:

```yaml
    air_direction:
      name: "Air direction"
```

| Option | EPC `0xA3` | Offered when the unit reports |
|---|---|---|
| `Off`, `Swing` (vertical) | `0x31`, `0x41` | always |
| `Top`, `Middle Top`, `Middle`, `Middle Bottom`, `Bottom` | `0x50`–`0x54` | fixed up/down positions (`0xEE` byte 2 bit 1) |
| `Left`, `Middle Left`, `Center`, `Middle Right`, `Right` | `0x61`–`0x65` | fixed left/right positions (`0xEE` byte 2 bit 5) |
| `HADA Care Flow` | `0x60` | HADA Care Flow (`0xEE` byte 2 bit 2) |

All options are values of one property, so only one is active at a time: choosing a left/right position ends a fixed up/down position and the other way round. `HADA Care Flow` moves both louvers to their middle positions and keeps the air flow away from people. A swing mode set on the climate entity shows as `Swing` (vertical or both) or `Off` (horizontal).

Without auto-detection, or before the first detection, the select offers all options. The select was called `vertical_air_direction` before; that key still works but logs a deprecation warning.

In Toshiba service documentation the up/down flap is called the horizontal louver.

## Sensors

### Unit model information

The indoor and outdoor unit models, serials and firmware come from a model-info message (EPC `0xE0`) that the unit sends on its own. Some units may never send it. When it arrives, everything it carries is also logged and shown in `dump_config`.

The handshake carries only the model and number of the indoor board's EEPROM data (e.g. `RAS-13NKVRG` / `NO.022021` on a RAS-B13P2KVSG-E). Until `0xE0` arrives, `fcu_model` and `fcu_serial` show these instead; the outdoor unit sensors and `fcu_firmware` stay empty.

### Indoor and outdoor unit diagnostics

Some Toshiba AC units send extended status messages from the outdoor unit (ODU, EPC `0xE5`) and indoor unit (IDU, EPC `0xE4`). These messages contain diagnostic data such as compressor load, refrigerant temperatures, and fan speed. The component can parse these and expose them as optional sensors.

| Sensor | Description | Unit |
|--------|-------------|------|
| `cdu_load` | Compressor load, derived from the compressor frequency byte (raw / 1.7) | % |
| `cdu_iac` | Compressor current / EEV actuation | A |
| `cdu_td_temp` | CDU discharge pipe temperature | °C |
| `cdu_ts_temp` | CDU suction pipe temperature | °C |
| `cdu_te_temp` | CDU evaporator temperature | °C |
| `fcu_tc_temp` | FCU heat exchanger temperature | °C |
| `fcu_tcj_temp` | FCU heat exchanger junction temperature | °C |
| `fcu_fan_rpm` | FCU fan speed | RPM |

These sensors are all optional — only add the ones you need to your YAML configuration. On units of profile 3 the component polls `0xE4` / `0xE5` after connect and on each update interval; other units publish the values only when they push a status frame. With automatic detection the sensors appear once the unit has sent them.

## Energy and power

### Native energy and power monitoring

If your AC unit supports it, you can now get native energy consumption data. This requires adding a `time` component to your configuration so the component can sync the current time with the AC unit.

```yaml
time:
  - platform: homeassistant
    id: hass_time

climate:
  - platform: toshiba_suzumi
    # ...
    time_id: hass_time
```

The `power` sensor provides a real-time estimate in Watts, calculated from the rate of change in the AC's internal energy counters.

The daily energy register (`0xD8`) holds 24 hourly values bucketed by the unit's own clock. Until the clock is set, the unit reports zeros, so `energy` and `power` stay at 0. Only units that support energy reporting answer `0xD8` (with automatic detection the sensors appear only on such units).

How the clock is set:

- The component first sends a weekly-schedule frame (EPC `0x99`) with the current date and time and an empty schedule. Most units accept it. Note that it also clears a weekly schedule stored in the unit by the Toshiba app.
- Some units ignore `0x99` completely, for example the Carrier 40WHP (Toshiba Haori). If there is no acknowledgement within 15 seconds, the component sends the plain clock frame (EPC `0x98`) instead and keeps alternating until one of them is acknowledged: four quick attempts, then one every 5 minutes.
- The format that worked is used for the periodic sync (`time_sync_interval`, default 24 h), and the clock is synced again after the UART link is re-established.

Look for `AC unit acknowledged time synchronization (EPC 0x99)` or `(EPC 0x98)` in the log. If neither appears, your unit most likely has no clock / energy support.

### Estimating power from compressor load

For older units that do not support the native energy registers, you can still estimate power using `cdu_load`. `cdu_load` reports the compressor load as a percentage, which correlates with power usage. You can combine it with your unit's rated power input to estimate consumption in Home Assistant using a template sensor:

```yaml
sensor:
  - platform: template
    sensors:
      ac_estimated_power:
        friendly_name: "AC Estimated Power"
        unit_of_measurement: "W"
        value_template: "{{ (states('sensor.compressor_load') | float(0)) / 100 * 880 }}"
```

Replace `880` with your unit's rated power input in watts (check the datasheet). You can then use the [HA Riemann sum integral integration](https://www.home-assistant.io/integrations/integration/) to track energy consumption over time.

## Troubleshooting

### No communication with the unit

Most communication problems come from the wiring, not from the software. Typical signs:

* Nothing works and the entities stay empty. After `Sending handshake...` the log shows `No unit identity; loading basic status without diagnostics`, then the keepalive failures below, and the handshake starts again. At `VERBOSE` (see [Reporting an issue](#reporting-an-issue)) there are `Sending:` lines but no `Received:` lines.
* Commands from Home Assistant work, but changes made with the IR remote never show up, the room temperature stays empty and the log shows `Keepalive Get EPC=0x80 failed (n/5)` and `Keepalive failed 5 times; restarting handshake`. The ESP can send, but nothing comes back from the unit.
* Frequent `Received invalid message checksum` warnings: a bad contact or noise on the line, or wrong UART settings.

What to check, with the AC unit disconnected from mains power:

1. **TX and RX not swapped.** ESP TX goes to CN22 pin 1 (AC RX), ESP RX comes from CN22 pin 4 (AC TX). On the level shifter, the HV and LV pins of one channel must carry the same signal (e.g. HV1 ↔ LV1). If in doubt, swap `tx_pin` and `rx_pin` in the YAML; it does no harm.
2. **The pin numbers, not the wire colours** (see [Pinout](#pinout)). With the unit powered, pins 1, 3 and 4 read 5 V against pin 2.
3. **Loose contacts.** A DuPont pin sitting half loose on the AC TX wire looks exactly like a software problem: commands still work, nothing comes back, and the idle voltage on the RX pin can still be normal ([#78](https://github.com/pedobry/esphome_toshiba_suzumi/issues/78)). Push every pin in firmly or solder the connections.
4. **The level shifter is powered on both sides**: HV and GND from the AC unit, LV from the ESP 3.3 V, and the ground shared.
5. **UART settings**: `baud_rate: 9600`, `parity: EVEN`. On an ESP8266, do not use the boot strapping pins (see [ESP8266](#esp8266-lolin-d1-mini)).

## Reporting an issue

The component logs how it classified the unit after connect:

```
[C][toshiba_suzumi]:   FCU Model: 'RAS-B13P2KVSG-E'
[C][toshiba_suzumi]:   FCU Serial: 'xxxxxxxx'
[C][toshiba_suzumi]:   FCU Firmware: '24081500'
[C][toshiba_suzumi]:   FCU EEPROM data: 'RAS-13NKVRG' 'NO.022021'
[C][toshiba_suzumi]:   Unit profile 3 level 1 (00 01 01 01), diagnostics polled
[C][toshiba_suzumi]:   Unit feature mask 0xEE: 2C 03
[C][toshiba_suzumi]:   Auto-detected capabilities: 0x1E7BF (profile 3, 0xEE 2C 03), 3 of 8 optional entities shown
```

Please include these lines (and your model) when reporting an issue. If the identity reply
never arrives, the component falls back to reading the basic climate status (logged as
`No unit identity; loading basic status without diagnostics`).

Values received from the unit are logged at `DEBUG`, commands sent and the frames on the wire
at `VERBOSE`. To include those, raise the level for this component only:

```yaml
logger:
  level: VERBOSE
  logs:
    toshiba_suzumi: VERBOSE
```

Set the global `level` back afterwards (see the memory notes for ESP8266 above).

## Protocol analysis

What is known about the UART protocol is described in [PROTOCOL.md](PROTOCOL.md): the frame
format, the handshake, the ECHONET Lite properties of the home air conditioner object
(`01 30 01`) and the Toshiba-specific ones, and which of them this component implements.

Short summary:

- 9600 baud, 8E1. Frames are `STX(02) | FT(u16) | CN | FN | DL(u16) | FD | FCC`, where FCC
  is the two's complement of the sum of all bytes except STX.
- After the handshake, all climate traffic uses `FT=0x0003` with the home air-conditioner
  object `01 30 01`:
  - Get: `CN=0x10`, `FD = 01 30 01 00 01 <EPC>`
  - Set: `CN=0x10`, `FD = 01 30 01 00 02 <EPC> <value>`
  - Reply: `CN=0x90`, `FD = 01 30 01 00 00 <len u16> <EPC> <data>`
  - Notify from the unit (IR remote, internal change): `CN=0x11`, `FD = 01 30 01 <len u16> <EPC> <data>`,
    acknowledged with `CN=0x91`.
- The identity reply in the handshake carries the indoor board's EEPROM data model and
  number (not the rating-label model and serial, which come in `0xE0`) and four
  identification bytes.

### References

- [maxmacstn/ToshibaCarrierController](https://github.com/maxmacstn/ToshibaCarrierController) — handshake indexing and model-info offsets
- [ormsport/ToshibaCarrierHvac](https://github.com/ormsport/ToshibaCarrierHvac) — earlier community UART library

## Links

https://www.espressif.com/en/products/devkits/esp32-devkitc/

https://github.com/toremick/shorai-esp32

https://github.com/Vpowgh/TConnect

Discord channel: https://discord.gg/wYYFawvqfr
