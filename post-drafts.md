# Post drafts

## GitHub repo
Name: `esphome-sector-alarm-doors`
Description: Listen-only ESPHome receiver for Sector Alarm 868 MHz door sensors (Heltec V3 / SX1262) → Home Assistant door sensors.
Topics: esphome, home-assistant, sx1262, 868mhz, rtl-sdr, sector-alarm

## Home Assistant community forum (Share your Projects)
Title: Sector Alarm door sensors in Home Assistant with a €30 ESPHome board (listen-only, 868 MHz)

I have Sector Alarm door sensors on the main doors and IKEA Matter-over-Thread sensors on the windows. Sector's app only says "something is open", not which door, and nothing reached Home Assistant.

So I listened. An RTL-SDR on a Raspberry Pi showed the sensors broadcast on 868.85 MHz (2-FSK, ±25 kHz, 5 kbit/s). One door at a time, I worked out the packet: sync 0x6181, a 3-byte sensor ID, then the open/closed code. A Heltec V3 (ESP32-S3 + SX1262) running ESPHome now hears all 12 door sensors from one central spot and shows each one by name in HA. It also remembers states across restarts and flags a sensor that goes quiet (flat battery).

It is receive-only: no pairing, no replay, and the alarm works exactly as before.

Config, protocol notes and the SX1262 quirks that took eight versions to get past: <repo link>

Happy to hear whether your Sector sensors use the same format.
