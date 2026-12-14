# Sector Alarm door sensors in Home Assistant (ESPHome, 868 MHz, listen-only)

Read the open/closed state of your **Sector Alarm** wireless door sensors in Home Assistant, by **listening** to the radio messages they already send to the alarm panel. Nothing is paired, copied or transmitted: the alarm and the Sector service carry on exactly as before.

Why: Sector's app tells you *that* something is open, but not *which* door. With this, every door shows by name next to your other sensors (Matter/Thread, Zigbee…), on dashboards and in automations.

![Board in its box](img/box.png)

## What you get

- One `binary_sensor` (device class `door`) per sensor
- **Door states saved on the board**, so they survive restarts and power cuts
- **Door sensor gone quiet** (`problem`) + **Quiet door sensors** text: any door not heard for 6 h (flat battery / out of range). Sensors send regular check-ins
- **Last sensor heard**, **Last door signal** (dBm), Wi-Fi signal, uptime, restart button

## Hardware (~€30)

| Part | Note |
|---|---|
| Heltec WiFi LoRa 32 **V3** (or V3-style clone): ESP32-S3 + **SX1262**, 863–928 MHz | Radio is on the board: no wiring, no soldering |
| 868 MHz SMA antenna + IPEX (U.FL) to SMA pigtail | A 5 dBi whip covered three floors from a central spot |
| Project box, USB-C power | Keep the antenna upright and out of metal cabinets |

A CC1101 *433 MHz* module will **not** work: the sensors are on 868 MHz.

## The radio protocol (as found in my sensors)

- **868.85 MHz**, 2-FSK, ±25 kHz deviation, **5 kbit/s**, NRZ
- Each event = a ~179 ms burst with 4 copies of the packet
- Packet: preamble `0101…`, 16 × `1`, sync **`0x6181`**, **3-byte sensor ID**, 1 flag byte, 2 state bytes
- State: `785c` / `f823` = **open**, `787c` / `f803` = **closed** (two layouts seen; both are handled)
- **No checksum**: the decoder only accepts known IDs (≤ 1 flipped bit) and known state codes
- Double doors have one sensor per leaf

![One burst](img/burst.png)
![Start of a packet](img/bits.png)

Other Sector generations or countries may differ. Please open an issue with what you find.

## Setup

1. ESPHome Device Builder → new device → paste [`sector-doors.yaml`](sector-doors.yaml) (add your `wifi_ssid`/`wifi_password` secrets).
2. First flash over USB, then updates over Wi-Fi.
3. **Find your sensor IDs.** Open the device log and open/close one door at a time. Unknown sensors show as
   `[sector] 1a2b3c state 785c OPEN -> -1`. Write down the ID and which door it is.
4. Put the IDs in `substitutions` (`door01_id: "0x1a2b3c"`), rename the binary sensors and the `names` list, then install again.
5. Check range with **Last door signal**: −60 to −85 dBm is fine; around −90 you'll miss some events.

### SX1262 quirks (why the config looks odd)

- `preamble_detect: 0` and `sync_value: [0xFF, 0xFF]`: with preamble detection on or the real sync word, the radio received nothing.
- The radio swallows the first `0` bit of `0x6181`, so the lambda puts it back before searching.
- `payload_length: 20`: the sync can match early in the run of ones, and a 12-byte payload then cuts off the state bytes.

## Finding the signal yourself (RTL-SDR)

An RTL-SDR dongle on a Raspberry Pi was enough:

```sh
rtl_sdr -f 868850000 -s 250000 -n 15000000 door.cu8   # 60 s raw capture, open/close a door meanwhile
rtl_433 -f 868.85M -s 1024k -Y minmax -A              # quick look (FSK needs -Y minmax)
```

![Waterfall](img/waterfall.png)

rtl_433 slipped bits on the long runs of ones; a small NumPy FSK demodulator was clean.

## Please

- Only use this on **your own** alarm. It is receive-only by design; don't add transmit, replay or jamming.
- Don't press the smoke detector's test button to "test the decoder": it may alert the monitoring centre.
- Motion sensors seem to stay silent while the alarm is disarmed.

## License

MIT
