# WiFi Fan Knob

ESP32-S3 fan controller for a solder fume extractor, on the Elecrow CrowPanel 1.28" round rotary display: knob and touch LCD with an animated eye screensaver, fan speed through an EMC2101 (fan profiles, Auto Configure), air sensors (SHT41 + SGP41), light sensor (APDS-9999), thermal camera (AMG8833), RGB LED ring, a web page (login, OTA) and Home Assistant over MQTT (discovery).

**Read `docs/PROJECT_HISTORY.md` first:** current status, what each part does and why, pins, gotchas, decisions and plans. Open items and the user's notes: `docs/TODO.md`. Changing the LCD: `docs/DISPLAY_GUIDE.md` (written for the user; keep it current with LCD changes). Photo eyes: `docs/PHOTO_EYES.md`.
The house rules are the global file. Before firmware or display work read claude-shared `ESP32_NOTES.md`; before web page work `WEB_STYLE.md`.

## Board

- Elecrow CrowPanel 1.28" rotary display (ESP32-S3, 16 MB flash, 8 MB PSRAM, GC9A01 240x240, CST816D touch, knob, 5 WS2812 LEDs), native USB. Web page: `http://<board address>:8080` (port 80 redirects).
- On MAIN the board is COM13, and only COM13 (backup, upload, monitor): confirm the port before any esptool, upload or serial open, and never use another port, even one with the same USB ID (VID 303A:1001 is every native-USB ESP32-S3). COM13 missing: stop and ask the user. (2026-10-12: another project's board on COM15 was nearly flashed in its place; a board answering on WiFi proves nothing about which board is on the USB port.)
- Main I2C (GPIO 38/39): SHT41 0x44, EMC2101 0x4C, APDS-9999 0x52, SGP41 0x59, AMG8833 0x69, all on always-on 3.3 V. GPIO 4 switches only the 12 V rail (the fan): on while awake, off in standby. The boot log lists the bus (`[I2C] Found:`).
- Fan: Noctua NF-P12 through the EMC2101 (12 kHz PWM, 30 steps); its TACH needs the 10 kOhm pull-up to 3.3 V.
- Pins: `docs/PROJECT_HISTORY.md` (Pins) and the top of `src/main.cpp`.

## Build

- On MAIN, in PowerShell: `~/.platformio/penv/Scripts/pio.exe run -t upload --upload-port COM13`. "Port busy / access denied" is the UPS software grabbing the port: retry.
- Close your own serial reader first; opening COM13 resets the board unless DTR and RTS are set low before opening.
- Platform pinned to pioarduino 51.03.04 = Arduino core 3.0.4 (`platformio.ini`).
- `platformio.ini` sets `core_dir` to a folder of its own on MAIN (`.platformio-core304` in the user's home folder), so this project's core and the other projects' 3.3.x cores stop replacing each other. On LAB a build with that line makes a 3.6 GB folder named `C:` inside the repo (found 2026-12-08): set the path for LAB before building there.
- Settings are JSON in SPIFFS (`/config.json`, `/fans.json`, `/notes.json`); new fields load with defaults, so older files keep working. Never run `uploadfs` (it wipes them).
- Flash: 86.8 % of the app slot on 2026-10-12; warn the user past ~90 %. Ways to free space: `docs/PROJECT_HISTORY.md`, "Possible future mods".
- Full flash backups contain the passwords: keep them outside the repo (MAIN: `D:\GitHub\VSCodeProjects\Wifi_Bench_Fan\Wifi_Fan_Knob_backups\`).

## Web page

- `web/index.html` (HTML + CSS + JS in one file) is compiled into the firmware; `src/webserver.cpp` serves it and the JSON API.
- Navy & gold only, no theme picker. Tabs: Dashboard, Fan Control, Home Assistant, Network, System.
- After editing the script: extract the `<script>` block and run `node --check`. Keep CRLF.
- `/api/status`, `/api/config`, `/api/fans` read without a login.

## Success criteria

1. Builds with no new warnings; flash below ~90 % of the app slot.
2. On the board, after a change that touches it: fan (presets, slider, knob, measured RPM), LCD pages, knob and touch, eye in screensaver and standby, web page (every tab, login, OTA), Home Assistant entities both ways, sensors, LEDs.
3. Settings survive a firmware update (older settings files load with defaults for new fields).
