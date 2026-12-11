# ecam-esphome

ESPHome firmware for DeLonghi ECAM coffee machines (tested on Eletta Explore ECAM450.65.G and
ECAM450.76.T) that replaces the stock Wi-Fi module with an M5Stack Atom Lite on the mainboard UART.

## Wiring (mainboard J8, 2.0 mm header)

Pin numbers as on the stock module's J1A connector; details and photos in
[docs/hardware.md](docs/hardware.md).

| J8 | Atom Lite |
|----|-----------|
| 4 (3V3) | 3V3 |
| 8 (GND) | GND |
| 5 (machine TX) | G19 (RX) |
| 6 (machine RX) | G22 (TX) |

Other ESP32 boards work too: override `esp32:` and the `uart:` pins in the device file and use any free
GPIO pair (no strapping, USB or console pins). Tested with an ESP32-C6
(`board: esp32-c6-devkitc-1`, `variant: esp32c6`). A board powered over its own USB supply needs only
GND, TX and RX; leave J8-4 unconnected then.

## Use

Copy `example.yaml` into the ESPHome dashboard as your device file and add the keys from
`secrets.example.yaml` to the dashboard's `secrets.yaml`. The device file pulls
`ecam/coffee-machine.yaml` and the `ecam` component from this repo, so updates need no file copying.

## What it exposes

- State, progress, alarms, door/container switches, water total and milk cleans.
- Statistics: a counter per drink category and per drink (`A2` counters; unused drinks read 0).
- Power/standby/stop buttons, a `Restart` button for the ESP, a `Drink` select with a `Brew drink` button, a `brew` API action and
  the machine's answer to the last brew (`Last brew`: accepted, or rejected with the answer's bytes).
- Settings, including the ones the app hides for some models: coffee temperature, auto-off, water
  hardness, autostart (on/off, hour, minute), 12-hour clock, key beep, cup light, energy saving, water filter.
- Profiles: active profile, editable profile names; favourites and custom drink names of the
  active profile; the Bean Adapt slots set up on the machine (`Bean slots`) and an editor for them (`Bean slot`,
  name, grind, temperature, aroma, `Save bean`, `Delete bean`).
- API actions for stored recipes (`read_recipe`, `save_recipe`, answer in the `Recipe` sensor),
  `set_favorites`, `delete_custom_drink`, `select_bean_adapt` and `raw`.
- Diagnostics: serial number, production date, EEPROM version, PIN (disabled by default).
- The machine's Wi-Fi icon shows the Atom's real Wi-Fi signal and API link.

- A recipe editor: choosing a drink in `Drink` loads its stored recipe (active profile) into
  `Recipe coffee / water / milk / strength / water temperature`; `Save recipe` writes it back.

A setting the machine does not have is ignored or reads back unchanged. `select_bean_adapt` follows the
app's frame but is not confirmed on a machine yet.

## Web UI (optional)

`ecam/web-ui.yaml` adds a web UI on the device itself at `http://<device>/`: brew, recipes, Bean Adapt slots,
settings, profiles, statistics and maintenance, live, in German or English after the browser language. It
works without Home Assistant. Add it to the package files (see `example.yaml`):

```yaml
    files: [ecam/coffee-machine.yaml, ecam/web-ui.yaml]
```

It has no login by default, so anyone on the network can use the machine. To require one, also add
`ecam/web-ui-auth.yaml` and put `web_user` / `web_password` into `secrets.yaml`:

```yaml
    files: [ecam/coffee-machine.yaml, ecam/web-ui.yaml, ecam/web-ui-auth.yaml]
```

The login covers the page, the UI script, the API and the event stream. It is HTTP Digest, so the password
itself does not cross the network, but the traffic is plain HTTP (the ESP has no TLS): for anything beyond a
trusted LAN put the device behind a reverse proxy with TLS. The web UI turns off web_server's firmware
upload (`/update`), so on Wi-Fi firmware updates only go through the encrypted ESPHome OTA, with or without
the login. The exception is the captive portal: while the device runs its fallback AP (`${name}-fallback`,
protected by `ap_password`), ESPHome still accepts an upload on `/update`, so a device without Wi-Fi can be
recovered.

The UI is a React app in `webapp/`. `npm run build` there writes `components/ecam_web/ecam.js`, which the
`ecam_web` component serves gzipped from flash; CI rebuilds it and fails if the committed file differs.
ESPHome's `web_server` page loads it (`js_url: /ecam.js`), and the UI uses web_server's `/events` stream
and REST API. `ESP=http://<device> npm run dev` runs it locally against a device.

## Reverse-engineering notes

- [docs/hardware.md](docs/hardware.md): boards, pinout, why the stock module is not reflashable, photos
- [docs/protocol.md](docs/protocol.md): framing, commands, monitor, brew frame, parameters, Wi-Fi icon
- [tools/](tools/): `ecam.py` (CLI + daemon over a USB-UART adapter), `ecam_dump.sh` (dump every
  known read for diffing), `ecam_esp.py` (read the firmware's state over the ESPHome API)
