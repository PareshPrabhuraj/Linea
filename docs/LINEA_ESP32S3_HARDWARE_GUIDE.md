# Linea Hardware Guide: ESP32-S3 and 4-Pin RGB LED Dispatcher Beacon

**Author**: Paresh Prabhu Raj  
**Target Hardware**: ESP32-S3 Dev Module + 4-pin Discrete RGB LED (from ECE 5 Kit)  
**Location**: `/Users/pareshprabhuraj/Downloads/Linea/hardware`  

---

## 1. Bill of Materials (BOM)
All components are from your standard UCSD ECE 5 lab kit:
* **Microcontroller**: 1x ESP32-S3 development board (USB-C data connection).
* **LED**: 1x 5mm 4-Pin RGB LED.
* **Resistors**: 3x 220 ohm to 330 ohm current-limiting resistors (Red-Red-Brown or Orange-Orange-Brown).
* **Breadboard**: 1x half-size or mini solderless breadboard.
* **Jumper Wires**: 4x Male-to-Male (M-to-M) jumpers.
* **Diffuser**: Frosted plastic cup, white ping-pong ball, or paper cylinder.

---

## 2. 4-Pin RGB LED Pinout & Identification

Hold the 4-pin RGB LED up to the light. Look at the lens notch (flat edge) and the length of the 4 leads:

```
          +-----------+
         /             \
        |   (LENS)      |
        |               |
         \             /  <- Flat edge on left
          +-----+-----+
           |  |  |  |
           |  |  |  |
           |  |  |  |
           1  2  3  4

Pin 1: RED anode (or cathode) - next to flat edge
Pin 2: COMMON (LONGEST PIN) - Cathode (GND) or Anode (3.3V)
Pin 3: GREEN anode (or cathode)
Pin 4: BLUE anode (or cathode)
```

### 5-Second Polarity Check (Common Cathode vs Common Anode)
1. Plug the ESP32-S3 into your laptop.
2. Insert the LED into the breadboard.
3. Connect Pin 2 (longest pin) to ESP32-S3 `GND`. Connect Pin 1 (Red) through a 220 ohm resistor to `3.3V`.
   * **If Red lights up**: It is **Common Cathode**. Keep `#define COMMON_ANODE 0` (default in code). Pin 2 connects to `GND`.
   * **If Red does not light up**: Connect Pin 2 to `3.3V` and Pin 1 through 220 ohm to `GND`. If it lights up, it is **Common Anode**. Set `#define COMMON_ANODE 1` in `linea_beacon.ino`. Pin 2 connects to `3.3V`.

---

## 3. Circuit Wiring Schematic

```
ESP32-S3 Pin          Breadboard Connection               RGB LED
-------------------------------------------------------------------------
GPIO 4 -------------> [220 ohm Resistor] ---------------> Pin 1 (Red)
GND (or 3.3V) ------> Direct Jumper Wire ---------------> Pin 2 (Longest pin)
GPIO 5 -------------> [220 ohm Resistor] ---------------> Pin 3 (Green)
GPIO 6 -------------> [220 ohm Resistor] ---------------> Pin 4 (Blue)
```

* **Why GPIO 4, 5, 6?**  
  These are low-noise ADC1 channels on the ESP32-S3, safely separated from USB strapping pins (GPIO 0, 45, 46) and internal SPI flash lines. They provide clean hardware PWM modulation via ESP32's built-in LEDC timers.

---

## 4. Flashing Firmware via arduino-cli

The firmware is located at:  
`/Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon/linea_beacon.ino`

Compile and flash directly from terminal:
```bash
# 1. Plug in your ESP32-S3 via USB-C cable
# 2. Compile and upload in one command:
arduino-cli compile --upload -p $(ls /dev/cu.usb* | head -n 1) -b esp32:esp32:esp32s3 /Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon
```

If you prefer Arduino IDE 2:
1. Open `/Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon/linea_beacon.ino`.
2. Select Board: **ESP32S3 Dev Module**.
3. Select your Port: `/dev/cu.usbmodem...`.
4. Click **Upload**.

---

## 5. Running the System: Two Operational Modes

### Option 1: USB Serial Mode (Tethered to Laptop - Fastest for Demo)
In this mode, the ESP32-S3 stays plugged into your Mac. The TypeScript daemon (`hardware/bridge.ts`) connects to the Linea server SSE stream and controls the LED over USB serial.

```bash
cd /Users/pareshprabhuraj/Downloads/Linea/hardware

# Test 1: Cycle through all states (no server needed)
npm run demo

# Test 2: Send a specific test color
npm run send -- ALERT   # Turns pulsing Red
npm run send -- OK      # Flashes Green 3 times, returns to breathing Green
npm run send -- IDLE    # Breathing Green

# Test 3: Live sync with Linea server (:8787)
npm start
```

### Option 2: Standalone Wireless Wi-Fi Mode (Untethered Orb)
In this mode, the ESP32-S3 connects directly to Wi-Fi and streams `/events` on-chip over HTTP SSE without needing any bridge script running on the laptop.

1. Open `hardware/linea_beacon/linea_beacon.ino`.
2. Change:
   ```cpp
   #define ENABLE_WIFI   1
   const char* WIFI_SSID   = "YOUR_PHONE_HOTSPOT_OR_WIFI";
   const char* WIFI_PASS   = "YOUR_PASSWORD";
   const char* SERVER_HOST = "YOUR_LAPTOP_IP"; // e.g. 192.168.1.50
   ```
3. Re-flash the ESP32-S3.
4. The beacon connects to Wi-Fi, requests `GET /events`, and handles events automatically. You can power the ESP32-S3 from a portable power bank or phone charger on Ana's desk!

---

## 6. GitHub Collaboration Workflow

Track D is completely isolated inside `/hardware/**`. To keep everything organized with your teammate:

```bash
cd /Users/pareshprabhuraj/Downloads/Linea

# Create a dedicated branch for hardware
git checkout -b track-d-hardware

# Stage and commit hardware files only
git add hardware/
git commit -m "feat(hardware): Ana desk beacon ESP32-S3 4-pin RGB LED and serial bridge"

# Push to your teammate's repo
git push origin track-d-hardware
```
Your teammate can review and merge `track-d-hardware` with zero merge conflicts because no files outside `/hardware` were touched.
