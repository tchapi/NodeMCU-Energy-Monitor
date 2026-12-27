# NodeMCU-Energy-Monitor
A current and temperature monitor for Home Assistant, running on a NodeMCU (ESP8266) with [ESPHome](https://esphome.io).

> This is the follow-up of https://github.com/tchapi/Arduino-Energy-Monitor. The original NodeMCU Lua firmware, Node.js logger and Android app are in the git history (up to commit `28830fd`).

## Hardware

A NodeMCU Amica R2 (ESP-12E, 4 MB) on the "Current & Temp Logger v2" sub board (`PCB/`).

| Part | Pin |
|---|---|
| SCT-013-000 current clamp (Seeed 101990029, 100 A : 50 mA, 2000 turns) across a burden resistor, biased to mid-rail | A0 |
| HT16K33 4-digit 7-segment display (I2C, 0x70) | SDA = D1 / GPIO5, SCL = D2 / GPIO4 |
| WS2812 strip, 8 pixels | D3 / GPIO0 |
| DS18B20 temperature sensor | D4 / GPIO2 |

## Firmware

Everything is in `esphome/energy-monitor.yaml`. It is built with ESPHome 2026.12.2; older releases may lack the `ht16k33_char` display driver.

### Configure

    cd esphome
    cp secrets.yaml.dist secrets.yaml

Then fill in `secrets.yaml`: two Wi-Fi networks, the passwords, and an API key from `openssl rand -base64 32`.

The board joins whichever of the two networks it finds. If it can join neither within a minute, it opens its own access point, "Energy Monitor Fallback", where new Wi-Fi details can be entered.

### Build and update over the air

    docker run --rm -v "$PWD":/config ghcr.io/esphome/esphome:2026.12.2 run /config/energy-monitor.yaml --device energy-monitor.local

Use the board's IP address instead of `energy-monitor.local` if the name does not resolve from inside Docker (it does not on macOS).

### First flash (USB)

Only needed for a board that is not running this firmware yet. Build with `compile` instead of `run`, then, with a USB **data** cable:

    esptool.py --port /dev/cu.usbserial-XXXX erase_flash
    esptool.py --port /dev/cu.usbserial-XXXX write_flash 0x0 .esphome/build/energy-monitor/.pioenvs/energy-monitor/firmware.factory.bin

Recent macOS versions include the driver for the board's USB chip. If the board does not show up as a serial port at all, the cable is charge-only.

## Home Assistant

The device is discovered by the ESPHome integration (or added by IP address, port 6053); enter the API key from `secrets.yaml` when asked.

**Sensors**
- Current (A), Power (W) and Energy (kWh, usable in the Energy dashboard)
- Temperature

**Controls**
- LED bar: on/off and brightness. Six pixels show the power from blue to red; the first two blink on each reading.
- Display: on/off, and Display brightness (0–15)
- Display mode: Temperature, Power, Clock (time from Home Assistant) or Custom value
- Display value: the number shown in Custom value mode; set it from an automation to put anything on the display

**Configuration**
- Calibration trim, Noise floor and Mains voltage (see below)

**Diagnostics**
- Clamp fault, Clamp input bias, Clamp raw current
- IP address, Wi-Fi network and signal, firmware version, free memory, uptime, last restart reason

Switch states and settings are kept on the board across power cuts.

## Current measurement and calibration

Every 10 s the board takes 1600 samples over 400 ms (20 mains cycles at 50 Hz), removes the DC level and computes the RMS current:

    amps = rms(ADC counts) × turns / burden × ADC full-scale volts / 1024 × Calibration trim

The constants are at the top of the YAML: 2000 turns, a 65 Ω burden resistor and 3.24 V full scale. The burden value comes from the calibration constant of the original firmware (2000 / 65) and has not been read off the board, and the full-scale voltage is derived from the idle level of the input. Until checked against a real load, expect the readings to be within a few percent, not exact.

**To calibrate**, run a known resistive load (a kettle or heater) with the clamp around one of its wires, and set **Calibration trim** to `real current / reported current × present trim`. No reflashing is needed.

**Noise floor** is what the input reads with no load. It is removed from every reading and anything below it is reported as 0. The default (0.06 A) was measured with the clamp unplugged; with the clamp in place and no load, check **Clamp raw current** and raise the setting if it reads higher.

**Clamp fault** turns on when the idle level of the input is far from mid-scale, which is what happens when the sub board or its bias circuit is disconnected. Current and Power then report no value and Energy stops counting. It cannot tell that the clamp itself is unplugged from its jack: that reads as 0 A.

## Limitations

- Power is current × the Mains voltage setting. There is no voltage measurement, so it is apparent power and ignores power factor.
- One ADC step is about 0.1 A, so loads under roughly 20 W are not resolved.
- One clamp measures one conductor. On a three-phase supply it sees a single phase.
- Energy restarts from 0 when the device reboots. Home Assistant handles this.
