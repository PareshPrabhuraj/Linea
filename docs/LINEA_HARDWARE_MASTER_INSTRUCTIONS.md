# Linea Track D: Hardware Master Reference & Execution Manual

**Target**: ESP32-S3 + 4-Pin RGB LED Dispatcher Beacon (Ana's Desk Beacon)  
**Location**: `/Users/pareshprabhuraj/Downloads/Linea/hardware`  
**Author**: Paresh Prabhu Raj | UC San Diego  

---

## 1. Physical Bill of Materials (ECE 5 Kit)

Before starting, lay out the following items on your desk:
1. **ESP32-S3 Board**: Any ESP32-S3 development board with a USB-C data cable.
2. **4-Pin 5mm RGB LED**: 1 unit from your ECE 5 lab kit.
3. **Three Resistors**: 220 ohm (Red-Red-Brown) or 330 ohm (Orange-Orange-Brown).
4. **Solderless Breadboard**: 1 half-size breadboard.
5. **Jumper Wires**: 4 Male-to-Male (M-to-M) jumpers.
6. **Diffuser**: Frosted plastic cup, white ping-pong ball, or white paper cylinder.

---

## 2. LED Pinout & Polarity Determination

Hold the 4-pin RGB LED up to the room light. Rotate it until the **flat notch on the circular plastic rim is on your left**:

```
          +---------------+
         /                 \
        |      LENS         |
        |                   |
         \                 /  <- FLAT NOTCH ON LEFT
          +---+---+---+---+
          |   |   |   |
          |   |   |   |
          |   |   |   |
         [1] [2] [3] [4]

Leg 1 (Short):  RED Anode (or Cathode) - directly beside flat notch
Leg 2 (LONGEST): COMMON Pin (GND for Common Cathode, 3.3V for Common Anode)
Leg 3 (Medium): GREEN Anode (or Cathode)
Leg 4 (Medium): BLUE Anode (or Cathode)
```

### 10-Second Polarity Sanity Test
1. Plug your ESP32-S3 into your MacBook Air via USB-C.
2. Insert the LED into 4 separate rows on your breadboard.
3. Connect Leg 2 (the longest leg) directly to ESP32-S3 **GND**.
4. Take a 220 ohm resistor: connect one end to ESP32-S3 **3.3V**, and touch the other end to Leg 1 (Red).
   * **If the LED glows RED**: It is **Common Cathode** (standard). Leg 2 stays connected to **GND**. Firmware setting remains `#define COMMON_ANODE 0`.
   * **If the LED does NOT light up**: Move Leg 2 to **3.3V**, connect the 220 ohm resistor to **GND**, and touch Leg 1. If it glows, it is **Common Anode**. In `linea_beacon.ino`, set `#define COMMON_ANODE 1`. Leg 2 connects to **3.3V**.

---

## 3. Step-by-Step Breadboard Layout & Wiring

Place the components onto the breadboard as follows:

```
[Breadboard Row 20] -> Leg 1 (Red)   -> [220 ohm Resistor] -> Jumper -> ESP32-S3 GPIO 4
[Breadboard Row 21] -> Leg 2 (Common)-> Jumper Wire -------------------> ESP32-S3 GND (or 3.3V)
[Breadboard Row 22] -> Leg 3 (Green) -> [220 ohm Resistor] -> Jumper -> ESP32-S3 GPIO 5
[Breadboard Row 23] -> Leg 4 (Blue)  -> [220 ohm Resistor] -> Jumper -> ESP32-S3 GPIO 6
```

### Pin Assignment Summary

| LED Leg | Function | Connection | ESP32-S3 Pin |
| :--- | :--- | :--- | :--- |
| **Leg 1** (Short, by flat notch) | Red Channel | Series 220 ohm resistor | **GPIO 4** |
| **Leg 2** (Longest lead) | Common | Direct Jumper wire | **GND** (Common Cathode) or **3.3V** (Common Anode) |
| **Leg 3** (Medium) | Green Channel | Series 220 ohm resistor | **GPIO 5** |
| **Leg 4** (Medium) | Blue Channel | Series 220 ohm resistor | **GPIO 6** |

---

## 4. Flashing the Firmware

The firmware is located at:  
`/Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon/linea_beacon.ino`

### Method A: Direct Command-Line Flash (Fastest)
Open Terminal on your Mac and run:

```bash
# 1. Identify your USB port:
ls /dev/cu.usb*

# 2. Compile and upload in one line:
arduino-cli compile --upload -p $(ls /dev/cu.usb* | head -n 1) -b esp32:esp32:esp32s3 /Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon
```

### Method B: Arduino IDE 2
1. Open `/Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon/linea_beacon.ino`.
2. In the Board selector at the top, choose **ESP32S3 Dev Module**.
3. Select Port: `/dev/cu.usbmodem...`.
4. Click the **Upload** arrow button (Cmd+U).
5. Once uploaded, the LED will immediately start breathing a calm green.

---

## 5. Verification & Testing

### Step 1: Self-Test Demo Loop (No Server Needed)
Verify all lighting states, breathing mathematics, and color channels:

```bash
cd /Users/pareshprabhuraj/Downloads/Linea/hardware
npm run demo
```
* **Observed Sequence**:
  1. `IDLE`: Gentle green breathing (3.5s period).
  2. `THINK`: Crisp cool-white/cyan swell (600 ms).
  3. `ALERT`: Deep red warning breathing (1.5s period).
  4. `RING`: Fast 2 Hz double-flash red pulse (phone ringing).
  5. `OK`: 3 snappy emerald green flashes, then returns to breathing green.

### Step 2: Manual Single-Command Test
Send explicit commands over USB:

```bash
cd /Users/pareshprabhuraj/Downloads/Linea/hardware

npm run send -- ALERT   # Turns Red
npm run send -- RING    # Rapid Red phone ringing cadence
npm run send -- OK      # Flashes Green 3 times, returns to breathing Green
npm run send -- IDLE    # Returns to breathing Green
```

---

## 6. Live Rehearsal with Linea Simulation Server

1. **Terminal 1 (Start Server & UI)**:
   ```bash
   cd /Users/pareshprabhuraj/Downloads/Linea
   AGENT_MODE=mock npm run dev -w server
   ```
2. **Terminal 2 (Start Hardware Bridge)**:
   ```bash
   cd /Users/pareshprabhuraj/Downloads/Linea/hardware
   npm start
   ```
3. **Terminal 3 (Start Web Dashboard)**:
   ```bash
   cd /Users/pareshprabhuraj/Downloads/Linea
   npm run dev -w web
   ```
4. **Trigger Demo Scenarios in Dashboard (`http://localhost:5173`)**:
   * Press **`S`** (Spike): Otay Mesa queue spikes to 118 min. The beacon sweeps cyan (`THINK`) as Linea recalculates options.
   * Press **`O`** or **`Shift+O`** (Oscillation Trip): The watchdog trips. The beacon turns solid **Red** (`ALERT`), then rapidly **pulses Red** (`RING`) as Claude calls Ana on the phone. Once Ana resolves the loop, the beacon **flashes Green 3 times** (`OK`) and returns to peaceful **breathing Green** (`IDLE`).

---

## 7. Presentation & Camera Tuning

1. **Enclosure / Diffusion**: Place a frosted cup, ping-pong ball, or small paper cylinder over the LED. This blends the red, green, and blue dies into one cohesive ambient color.
2. **Desk Card**: Place a small tent card next to the beacon labeled **"Ana's Desk"**.
3. **Brightness Tuning**: If the red light appears blown-out on smartphone cameras, open `linea_beacon.ino`, reduce `#define MAX_BRIGHT 255` to `150`, and re-flash.

---

## 8. Troubleshooting Checklist

| Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| LED stays completely dark | Incorrect common pin connection | Move Leg 2 from GND to 3.3V and set `#define COMMON_ANODE 1` in `linea_beacon.ino`. |
| Colors are swapped (e.g. Red is Green) | Wires on GPIO 4 and GPIO 5 reversed | Swap the jumpers on GPIO 4 and GPIO 5. |
| `npm start` says "No beacon found" | USB port busy or wrong permissions | Close Arduino IDE Serial Monitor (two apps cannot open the serial port simultaneously). Run `ls /dev/cu.usb*` to verify detection. |
| Light does not respond to events | Linea server not running | Ensure `curl http://localhost:8787/health` returns `{ "ok": true }`. |
