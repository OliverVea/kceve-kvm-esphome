# KCEVE HDMI KVM (KC-KVM842): Wi-Fi switching and real input state with an ESP32 inside

This is how to put a Seeed **XIAO ESP32C3** running **ESPHome** inside a KCEVE 4-port HDMI 2.1 KVM switch,
powered by the KVM itself. You can then:

- switch inputs over Wi-Fi: web page, REST, or Home Assistant;
- see which input is **really** active, including after someone presses the front panel or the wired remote;
- read the KVM controller's own debug log, streamed line by line.

Nothing is installed on any of the computers: no driver, no hotkey tool, no software of any kind. The computers
can't tell anything changed. The front-panel buttons keep working, and the wired-remote port is left free.

Everything here was measured on one unit on 2026-12-07 and 2026-12-08. If your unit differs (other board markings,
another firmware banner), check every voltage before you connect anything. See [Proven vs open](#proven-vs-open).

**Contents:** [Which switch](#which-switch) · [What you get](#what-you-get) · [How it works](#how-it-works) ·
[Header map](#header-map) · [JP1: the input state](#jp1-the-input-state) · [Switching: the button tap](#switching-the-button-tap) ·
[The serial log](#the-serial-log) · [Wiring](#wiring) · [Power](#power) · [ESPHome setup](#esphome-setup) ·
[Safety](#safety) · [Proven vs open](#proven-vs-open) · [Sources](#sources) · [License](#license)

## Which switch

| | |
|---|---|
| Product | KCEVE HDMI 2.1 KVM switch, 4 computers to 1 monitor, model **KC-KVM842** |
| Top board (HDMI + controller) silk | `KC-KVM8401B-东-V1.2 2024-12-9` |
| Bottom board (USB) silk | `KC-KVM8401B-一层-V1.2 2024-12-9` |
| Controller | **U18, Geehy APM32** (Arm Cortex-M0+, LQFP48, `DEV_ID 0x442`, APM32F030xC class). Flash is read-protected |
| Video chip | GScoolink **GSV6705** (named in the boot log; no public datasheet) |
| USB hub | Genesys Logic GL3510 on the bottom board |
| Firmware banner | `KC_KVM8401BA_GSV6705_APMCC_4X1_1L`, build time `Mar 20 2026` (see [the serial log](#the-serial-log)) |

The banner is printed on the serial header's TX at every power-on. It is the quickest way to tell whether your
unit runs the same firmware as the one tested here.

## What you get

ESPHome entities (names as they appear on the web page and in Home Assistant):

| Entity | Type | What it does |
|---|---|---|
| **Input 1** … **Input 4** | button | "Presses" that input's front-panel button for 150 ms |
| **Active input** | text | `1`–`4`, `starting` (just booted, waiting for a trustworthy reading) or `off`. Read from the KVM, never guessed |
| **Switching** | binary | On during the KVM's 1 s switch strobe |
| **KVM log** | text | The controller's debug log, one line per state update, prefixed `[<device> <boot>.<seq>]` so gaps and restarts show |
| Replay KVM log | button | Sends the last 50 log lines again |
| Debug log | switch | Shows the chattier ESPHome log categories again (off by default) |
| JP1 GPIO1, JP1 GPIO2, JP1 raw, KVM off | diagnostic | The raw header lines and the decoded value |
| Reset reason, Uptime, WiFi signal, Chip temperature, IP address, ESPHome version, Restart | diagnostic | Health of the XIAO |

The ESPHome web page lists all of them. From a script:

```sh
curl -X POST -d '' http://kceve-kvm.local/button/Input%202/press   # switch to input 2 (POST needs a body)
curl -N http://kceve-kvm.local/events                              # live stream of every state change (SSE)
```

A press logs `Pressing button 2 (web page/API)`, then the change is logged with its source:
`Input 4 -> 2 (web page/API)`, or `Input 1 -> 2 (front panel or remote)` for anything the XIAO didn't do.

## How it works

Three taps inside the KVM, all at 3.3 V logic, plus power:

1. **State: the 5-pin header `JP1` on the bottom (USB) board** (`GPIO1 / GPIO2 / SW / GND / VBUS`). `GPIO1` and
   `GPIO2` carry the active input as two bits, and `SW` strobes low for 1 s on every change. They are static
   levels, so the XIAO can read the real input at any time, including right after it restarts.
2. **Switching: the front-panel input buttons.** Each button's signal leg idles at 3.3 V through the KVM's pull-up.
   The XIAO pulls it to ground for 150 ms with an open-drain pin, exactly like a finger would.
3. **Log: the serial header's TX** on the top board, the controller's debug output at 115200 baud. It confirms
   every change (`Routing Change Port2=>TxA`) and shows the firmware banner. The state shown on the web page
   comes from JP1, not from the log.
4. **Power: `VBUS` on JP1** feeds the XIAO's 5V pin. See [Power](#power) before you copy this part.

What doesn't work, so you don't have to try it:
- **The serial header's RX ignores every command tried.** It is wired straight to the controller, and the bytes
  arrive, but nothing answered and nothing switched (details [below](#the-serial-log)).
- **The SWD port can't help.** The controller's flash is read-protected (RDP Level 1), so the firmware can't be
  read to look for a hidden command. Unlocking it erases the KVM's firmware. See [Safety](#safety).

## Header map

| Where | Silk | What it is | Used here |
|---|---|---|---|
| Bottom (USB) board edge, **JP1**, 5 holes | `GPIO1 / GPIO2 / SW / GND / VBUS` | Status output: active input as 2 bits + switch strobe, all 3.3 V push-pull; ground; 5 V | **Yes**: state, ground, power |
| Top board, serial header, 4 holes | `3.3V / RX / TX / GND` | Controller debug UART, 115200 8N1, 3.3 V, idle high | **TX only** |
| Front panel, one button per input | — | Tact switches; one leg to ground, the other (signal) leg pulled up to 3.3 V | **Yes**: switching |
| **J3**, micro-USB | — | Wired-remote port for the KC-SHM4 remote: ground + four key lines K1–K4; a key pulls its line to ground | No (alternative switching tap, not tested with the XIAO) |
| Top board, **W6**, 2 × 4 holes | `GND CLK DIO 3.3V` / `GND CLK DIO 5V` | The controller's SWD port (read-protected) | **No. Leave alone** |
| Top board, 4 holes beside JP2 | `GND SDA SCL NC` | Probably the controller ↔ video chip I²C bus | No (not probed) |
| Top board, between HDMI OUT and HDMI IN 1 | `TX_OUT`, holes `TX`, `X1` | Unknown, maybe a video-chip debug output | No (not probed) |
| Top board, 3 holes | `IR_IN` | IR receiver input | No |
| Near J3, 4 holes (photo 4) | `GND / JTAG_1 / JTAG_2 / NC` | Not probed | No |
| Bottom board, footprint **J2** next to JP1 | — | Empty micro-USB footprint (the standalone USB switch's remote port) | No |

| | |
|---|---|
| [![JP1 header with the XIAO pin for each hole](photos/01-jp1-header.jpg)](photos/01-jp1-header.jpg) | [![Bottom board with JP1 marked](photos/02-bottom-board.jpg)](photos/02-bottom-board.jpg) |
| **1.** JP1 close-up. The square pad is VBUS. | **2.** Bottom (USB) board: JP1 at the top right edge. |
| [![Serial header, controller and SWD header](photos/03-serial-header-mcu-swd.jpg)](photos/03-serial-header-mcu-swd.jpg) | [![Wired-remote port J3](photos/04-remote-port-j3.jpg)](photos/04-remote-port-j3.jpg) |
| **3.** Top board: serial header (probe wires plugged in), U18 controller, W6 SWD header. | **4.** J3, the micro-USB wired-remote port. |
| [![TX_OUT test holes](photos/05-tx-out-test-holes.jpg)](photos/05-tx-out-test-holes.jpg) | |
| **5.** `TX_OUT` test holes between two HDMI connectors (not probed). | |

## JP1: the input state

Measured with an Arduino Mega 2560 as a 5 V-safe logic probe: analog inputs, no pull-ups, 100 ms samples. KVM on its
own 12 V, no computers attached. 22 input changes (front panel and wired remote) plus power-on: every one of the 23
codes was a valid input. The front-panel round read exactly 1, 2, 3, 4. The remote round read 1, 2, 3, then two
extra changes nobody explained (to 2 and back to 3), then 4.

| Active input | GPIO1 | GPIO2 | SW at rest |
|---|---|---|---|
| 1 | 0 V | 0 V | 3.34 V |
| 2 | 0 V | 3.40 V | 3.34 V |
| 3 | 3.40 V | 0 V | 3.34 V |
| 4 | 3.40 V | 3.40 V | 3.34 V |
| KVM off | 0 V | 0 V | 0 V |

**input = 2 × GPIO1 + GPIO2 + 1** (the bits are input − 1, `GPIO1` the high bit).

- **`SW` is a switch strobe.** It falls to 0 V for **1.0 s** on every input change, whatever caused it (front panel,
  remote, or the XIAO), and once at power-on. `GPIO1`/`GPIO2` change in the same 100 ms sample as `SW` falls, and
  never while `SW` is high.
- **At power-on** `SW` rises with the bits at `00` first, then strobes once to the real input. So "00" right after
  power-on doesn't mean input 1 yet.
- **`SW` low for more than 2.5 s means the KVM is off** (all three lines read 0 V). When the XIAO runs from VBUS it
  powers down with the KVM anyway, so you'll mostly see `off` on the bench, with the XIAO on USB power.
- **All three are push-pull outputs**, clean 0 / 3.3 V. A 20–50 kΩ pull-up moved the highs by only 0.01–0.04 V,
  which means a source impedance of roughly 0.2–1 kΩ. Unpowered, `GPIO1`/`GPIO2` show about 30 kΩ to ground.
- **There is no control input on this header.** Never pull these lines low or drive them: they are the KVM's outputs.

![JP1 timing](wiring/jp1-timing.svg)

The firmware (`esphome/common/kvm-jp1-state.yaml`) shows `starting` after the XIAO boots or the KVM comes on, until
it has seen a full strobe or 3 s of `SW` high with no edge. After that it shows the input whenever `SW` is high and
all three lines have been stable for 100 ms, so a switch appears when its strobe ends (about 1 s after the press).

The silk names `GPIO1`, `GPIO2`, `SW`, `VBUS` are also pin names on the GL3510 hub chip, but `SW` here is not the
hub's regulator switch node: it sits at a steady 3.34 V and shows exactly one falling and one rising edge per change.

## Switching: the button tap

Each front-panel input button has a **signal leg**: about 3.3 V at idle (the KVM's pull-up), 0 V while pressed. The
other leg is ground. Wire the signal leg of button N to XIAO D*N* (D1–D4), with no resistor.

- The XIAO pins are **open-drain**: a press pulls the line to ground for 150 ms, then lets go. The pin is never
  driven high, so it can't fight the button, and the front buttons keep working normally.
- **Find the signal leg with the KVM on:** it is the leg that reads 3.3 V and drops to 0 V while you hold the
  button. The leg that is always 0 V is ground. Don't wire anything that reads above 3.3 V: the XIAO is not 5 V
  tolerant.
- **Check the order once it's built:** press Input 1 … 4 on the web page and watch Active input. If two are swapped,
  remap them in the device file (`!extend k1_line` / `pin:`, there's an example in
  [`esphome/kceve-kvm.yaml`](esphome/kceve-kvm.yaml)) instead of re-soldering.
- Pressing the already-active input changes nothing, same as on the front panel, and the KVM's serial log prints
  nothing for it (the XIAO still logs its own `Pressing button N`).

**Alternative tap, not tested here:** the wired-remote port **J3** (micro-USB, photo 4). The KC-SHM4 remote plugs in
there; it carries ground plus four key lines K1–K4, and a key pulls its line to ground. The same open-drain approach
should work on those lines. Their leg order on J3 isn't documented here, so map it yourself, and check that the key
lines idle at 3.3 V or less before connecting the XIAO. The shared package `common/kc-shm-switch.yaml` is named
after that remote because it was written for it first.

## The serial log

The top board's 4-hole serial header (`3.3V / RX / TX / GND`, photo 3) is the controller's debug UART:
**115200 8N1, 3.3 V logic, idle high.** Only TX is useful.

At power-on it prints a banner and a long initialisation log (port resets, four generated EDIDs named
`GSV HDMI2.1`):

```text
-------------------------------------------------------------------
    |> Audio/Video Software 20241123
-------------------------------------------------------------------
-------------------------------------------------------------------
 |> <<< KC_KVM8401BA_GSV6705_APMCC_4X1_1L >>> BUILD TIME:Mar 20 2026
-------------------------------------------------------------------
Hpd Mode =1
Gsv6k7 - setting i2c addresses.
--------------Port0 Reset Port------------
--------------Port0 Power Down-----------
Port0:PlugRxReset
Port0:Set BCaps/Status REC mode
Port0:HDCP Reset to REC Mode
Port0:RxReset
...
Rx 1 Generated Edid Start:
0x00,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0x00,0x1E,0x76,0x00,0x01,0x01,0x00,0x00,0x00,
...
Port3 Writes EDID RAM1, [255]=0xe4 .
Port3:RxFreerun
```

Every input change, from any source, prints three lines:

```text
Port4:Set Tx HDCP Cipher Disable
Port4:Set TMDS to 0...
Routing Change Port2=>TxA
```

- **Port numbers are reversed: `Routing Change PortN=>TxA` means input 4 − N.** Port0 = input 4 … Port3 = input 1.
  Port4 is the output. The firmware appends the input number to the human-readable log:
  `Routing Change Port2=>TxA (input 2)`.
- **At boot there is no `Routing Change` line**, but only the active port gets `PortN:Set BCaps/Status REC mode`
  (`Port0` above: the KVM came up on input 4).
- The KVM keeps its input through a power cycle.
- In every test, JP1's settled value agreed with the last `Routing Change` line.

**RX is a dead end.** It is wired straight to a controller pin (the bytes arrive), but nothing got a reply or a
switch: at 115200, TESmart-style frames (`AA BB 03 01 01 EE`), Enter, `help`, `?`, `AT`, `route a txa` … `route d txa`,
`sw 2`, `SW2` and `2`, also typed one character at a time; at 9600, the TESmart frames. Leave RX unconnected.

The XIAO reads TX on **D8 (GPIO8)**, receive only. GPIO8 is an ESP32-C3 strapping pin, but it is safe here: normal
SPI boot ignores GPIO8 as long as GPIO9 is high (the XIAO holds it high), and the KVM's TX idles high anyway.
`esphome/common/kvm-serial-log.yaml` cuts the stream into lines, numbers them, and paces them out so bursts aren't
lost. A few characters can still drop during the long boot burst; that's harmless, since the state comes from JP1.

## Wiring

![Wiring: XIAO ESP32C3 inside the KVM](wiring/xiao-in-kvm.svg)

| KVM point | XIAO pin | ESP32-C3 | Direction | Notes |
|---|---|---|---|---|
| JP1 `GPIO1` | D5 | GPIO7 | KVM → XIAO | Input, no pull-up |
| JP1 `GPIO2` | D10 | GPIO10 | KVM → XIAO | Input, no pull-up |
| JP1 `SW` | D7 | GPIO20 | KVM → XIAO | Input, inverted in firmware (low = switching) |
| JP1 `GND` | GND | — | — | The only ground between the KVM and the XIAO |
| JP1 `VBUS` | 5V | — | KVM → XIAO | Power. Read [Power](#power) first |
| Button 1 signal leg | D1 | GPIO3 | XIAO → KVM | Open-drain, pulls low 150 ms |
| Button 2 signal leg | D2 | GPIO4 | XIAO → KVM | Open-drain |
| Button 3 signal leg | D3 | GPIO5 | XIAO → KVM | Open-drain |
| Button 4 signal leg | D4 | GPIO6 | XIAO → KVM | Open-drain |
| Serial header `TX` | D8 | GPIO8 | KVM → XIAO | 115200 UART RX, never driven |

Leave unconnected: XIAO **D0** (GPIO2, strapping pin), **D6** (GPIO21, the ROM's UART TX), **D9** (GPIO9, BOOT),
**3V3**; serial header **RX**, **3.3V** and **GND** (ground already comes through JP1).

The proof of concept uses direct wires, no resistors. Wire it with the KVM's 12 V supply **and** the computers' USB
cables unplugged (where JP1 `VBUS` comes from isn't traced; see [Power](#power)).

## Power

The XIAO's **5V pin is fed from JP1 `VBUS`**, and JP1 `GND` is its ground. The XIAO's own regulator makes its
3.3 V.

What's known:
- It runs: Wi-Fi, web page, presses and the serial stream, through several XIAO restarts, **three 12 V power cycles of
  the KVM** and a 10-minute soak with a press every 90 s. No brownout reset was seen; every restart's reset reason
  was the expected one.
- The XIAO powers down and up with the KVM. After each power-up it reads the real input from JP1 within a few
  seconds.

What's **not** known:
- **VBUS was never measured**, at idle or under the XIAO's Wi-Fi current bursts (a few hundred mA for about a
  millisecond). Its silk says VBUS; treat it as 5 V.
- Where VBUS comes from (the KVM's 12 V → 5 V regulator, the computers' USB ports, or both) isn't traced.

**The XIAO's 5V pin is its USB-C VBUS, with no diode in between.** While the VBUS wire is connected, plugging a
USB-C cable into the XIAO ties the KVM's 5 V rail straight to the computer's. So: flash it over USB once, on your
desk, **before** wiring it in; after that, update over Wi-Fi (OTA) only. If you ever need USB again, disconnect the
VBUS wire first. There's no fuse in this build either; a carrier board with a polyfuse and a Schottky diode is
planned (see [Proven vs open](#proven-vs-open)).

## ESPHome setup

Files in [`esphome/`](esphome/):

| File | What it is |
|---|---|
| `kceve-kvm.yaml` | Example device file: name, logging, the three packages |
| `common/kc-shm-switch.yaml` | Board, Wi-Fi, API, OTA, web server; the four open-drain button lines and the Input 1–4 buttons |
| `common/kvm-jp1-state.yaml` | Reads JP1, decides the Active input, logs every change with its source |
| `common/kvm-serial-log.yaml` | Streams the serial header's TX into the KVM log text sensor |
| `secrets.yaml.example` | The secret names the packages expect. Copy it to `secrets.yaml` and fill it in |

1. Copy `esphome/` into your ESPHome config folder. Copy `secrets.yaml.example` to `secrets.yaml` and fill it in
   (never commit `secrets.yaml`; `.gitignore` already excludes it).
2. Change `name` / `friendly_name` in `kceve-kvm.yaml` if you like. For several units, copy the device file once per
   unit.
3. With the XIAO on your desk (not yet wired to the KVM), flash it over USB: `esphome run kceve-kvm.yaml`. Check that it
   joins your Wi-Fi and that an OTA update works.
4. Unplug the XIAO's USB, wire it into the KVM (12 V and the computers' USB cables unplugged), leave the lid off for
   now, then reconnect and power the KVM. Within a few seconds Active input should match the front LED.
5. Press Input 1 … 4 on the web page and check each. Remap if needed (see [the button tap](#switching-the-button-tap)).

Tested with ESPHome 2026.11.2, ESP-IDF framework. Without Home Assistant the device file sets
`api: reboot_timeout: 0s`, so the XIAO doesn't reboot every 15 minutes looking for an API client.

Known quirks of the web page (ESPHome's built-in web server, not specific to this project):
- After the XIAO restarts, an already-open browser tab can keep showing the old state for up to about a minute and a
  half before it notices and reconnects. Reload the page.
- The web server allows only a few simultaneous connections. Several REST clients polling at once can close an open
  page's event stream; it reconnects by itself about 30 s later.
- The package's Input dropdown is hidden (`internal`): after you use it once, browsers can keep showing a stale
  selection. Use the Input 1–4 buttons.

## Safety

- **Nothing above 3.6 V on any XIAO pin.** The ESP32-C3 is not 5 V tolerant. Everything wired here is 3.3 V logic,
  but check your own unit before connecting anything. Never connect JP1 `VBUS` (5 V) to a GPIO.
- **Never plug USB-C into the XIAO while its 5V pin is wired to JP1 `VBUS`, whether the KVM is on or off.** The
  XIAO's 5V pin is its USB VBUS with no diode: the KVM's 5 V rail and the computer's would be tied together. Update
  over the air, or disconnect the VBUS wire first.
- **KVM off while wiring.** Unplug the 12 V supply **and** the computers' USB cables before you solder, clip or move
  any wire. Where JP1 `VBUS` comes from isn't traced, so it may stay live from a computer's USB port.
- **JP1's `GPIO1`, `GPIO2` and `SW` are KVM outputs.** Read them only. Never pull them low or drive them.
- **Don't touch the SWD header (W6).** The controller's flash is read-protected (RDP Level 1). The only way past that
  is the unlock command, which **mass-erases the flash: the KVM's firmware is gone**, and there's no public image to
  restore it. A read of the ID registers is harmless, but don't send unlock, option-byte writes or erase commands.
- Keep the XIAO and its wires from shorting anything inside the metal case: insulate the XIAO (tape or heat-shrink)
  and fix the wires so they can't touch the boards.

## Proven vs open

**Proven on one unit (2026-12-07/08):**
- JP1 truth table and the `SW` strobe: 22 input changes plus a power-on, every code valid.
- Switching from the web page and REST to every input 1–4 via the button tap; the front-panel buttons still work.
- Active input stays correct: after XIAO restarts (including a front-panel press made while the XIAO was restarting),
  after three 12 V power cycles of the KVM, and through a 10-minute soak.
- JP1's settled value agrees with the serial log's last `Routing Change` line after every change.
- The controller is a read-protected Geehy APM32 (read over SWD, read-only: DPIDR `0x0BC11477`, CPUID `0x410CC601`
  = Cortex-M0+, `DEV_ID 0x442`, `FLASH_OBR = 0xFFFFFF02` = RDP Level 1). Nothing was written or erased.
- The serial header's RX ignores every command tried.

**Still open:**
- **VBUS never measured**, neither at idle nor under Wi-Fi load, and its source isn't traced (see [Power](#power)).
- **The `TX_OUT` test holes** (photo 5): unknown. They might carry the video chip's own debug log, which could
  reveal a lost-picture condition the controller doesn't report.
- **The wired-remote port J3** as a switching tap: not tested with the XIAO, leg order not published.
- **Wi-Fi with the lid closed:** untested. The case is metal; the XIAO ESP32C3's external antenna may need to come
  out through a vent.
- **The standalone KCEVE USB 3.0 switch** (board `KC-KM434-V3.0`, GL3510 hub) is not done. The KVM's bottom board is
  a derivative of its layout, but on the USB switch the input state would have to come from elsewhere (its USB 2.0
  mux's select lines or its input LEDs), and its 5 V and logic levels are unmeasured.
- **A small carrier PCB** (XIAO socket, polyfuse + Schottky on the 5 V input, FET button drivers, labelled
  connectors) is designed but **not built or tested**. Everything above uses plain wires.

## Sources

Datasheets are linked, not copied:
- Seeed XIAO ESP32C3: [wiki](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/),
  [schematic v1.3](https://files.seeedstudio.com/wiki/XIAO_WiFi/Resources/XIAO_ESP32C3_v1.3_SCH_260116.pdf)
- Espressif ESP32-C3: [datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-c3_datasheet_en.pdf),
  [boot mode selection / strapping pins](https://docs.espressif.com/projects/esptool/en/latest/esp32c3/advanced-topics/boot-mode-selection.html)
- Geehy APM32F030 (the KVM's controller class): [product page](https://global.geehy.com/product/fifth/APM32F030)
- [ESPHome](https://esphome.io/): web server, UART, packages and `!extend`
- GScoolink GSV6705: no public datasheet found.

## License

| What | License | File |
|---|---|---|
| ESPHome configuration (`esphome/`) | MIT | [LICENSE](LICENSE) |
| This README, the photos (`photos/`) and the diagrams (`wiring/`) | Creative Commons Attribution 4.0 International (CC BY 4.0) | [LICENSE-docs](LICENSE-docs) |

To credit reuse of the write-up, "kceve-kvm-esphome contributors" with a link to this repository is enough.

KCEVE, Seeed, XIAO, Espressif, Geehy, GScoolink and Genesys Logic are trademarks of their owners. This project is not
affiliated with any of them. Opening the KVM may void its warranty; you do this at your own risk.
