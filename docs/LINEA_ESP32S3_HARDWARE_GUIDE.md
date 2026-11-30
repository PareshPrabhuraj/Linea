# Track D Hardware Guide (ESP32-S3 Desk Beacon)

Hardware wiring, firmware flashing, and serial bridge setup for the Track D dispatcher desk beacon (`hardware/`).

## Parts (UCSD ECE 5 Lab Kit)

- 1x ESP32-S3 dev board (USB-C data cable)
- 1x 5mm 4-pin RGB LED (common cathode)
- 3x 220 ohm (or 330 ohm) resistors
- Half-size breadboard and 4x male-to-male jumper wires
- Optional diffuser (frosted cup, ping-pong ball, or paper cylinder)

## 4-Pin RGB LED Wiring

Hold the LED with the flat edge on the collar facing left:

```
          +-----------+
         /             \
        |   (LENS)      |
        |               |
         \             /  <- Flat edge on left
          +-----+-----+
           |  |  |  |
           1  2  3  4
```

| LED Pin | Channel | Connection | ESP32-S3 Pin |
| --- | --- | --- | --- |
| Pin 1 | Red | 220 ohm resistor in series | GPIO 4 |
| Pin 2 (longest) | Common Cathode | Direct jumper | GND |
| Pin 3 | Green | 220 ohm resistor in series | GPIO 5 |
| Pin 4 | Blue | 220 ohm resistor in series | GPIO 6 |

If you have a common-anode LED instead, connect Pin 2 to `3.3V` and set `#define COMMON_ANODE 1` in `hardware/linea_beacon/linea_beacon.ino`.

## Flashing Firmware

Put the ESP32-S3 into bootloader mode if needed (hold `BOOT`, tap `RST`, release `BOOT`), then run:

```bash
./hardware/auto_flash.sh
```

Or flash directly with `arduino-cli` (or Arduino IDE 2 targeting **ESP32S3 Dev Module**):

```bash
arduino-cli compile --upload -p $(ls /dev/cu.usb* | head -n 1) -b esp32:esp32:esp32s3 hardware/linea_beacon
```

## Running the Serial Bridge & Demo

```bash
cd hardware
npm install

# Run standalone state demo (no server required)
npm run demo

# Send individual test commands
npm run send -- GREEN
npm run send -- WHITE
npm run send -- RING
npm run send -- OK

# Connect live to the Linea server SSE stream (localhost:8787/events)
npm start
```

## Signal States

- `IDLE` / `GREEN`: Solid green (normal border flow).
- `WHITE` / `THINK`: Solid white (port wait >= 60 min or route re-planning).
- `RING` / `ALERT`: Flashing red at 2 Hz (watchdog trip or dispatcher call).
- `OK`: 3 green flashes, then back to solid green (resolved).

## Troubleshooting

- **No beacon found**: Close Arduino IDE Serial Monitor so it does not hold the serial port, then verify the board shows up under `ls /dev/cu.usb*`.
- **Colors swapped**: Check GPIO 4 (Red), GPIO 5 (Green), and GPIO 6 (Blue) jumper wires.
- **No light**: Verify whether your LED is common-cathode (`GND`) or common-anode (`3.3V` + `COMMON_ANODE 1`).
