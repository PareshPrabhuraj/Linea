# Linea Track D: Master Handoff & Onboarding Guide
**Hardware Dispatcher Desk Beacon for Ana**  
**c0mpiled-16 @ UC San Diego Hackathon**  
**Author**: Paresh Prabhu Raj (Lead Hardware Engineer, Track D)  
**Deliverable Location**: `/Users/pareshprabhuraj/Downloads/LINEA_TRACK_D_HANDOFF_AND_ONBOARDING.md`  
**Git Branch**: `track-d` on `https://github.com/shanayg15/Linea.git`  
**Latest Verified Commit**: `85b5e42`  

---

## 1. Executive Summary & Context

Linea is an autonomous freight dispatch operating system designed for cross-border logistics between Tijuana and San Diego (Otay Mesa and Tecate border ports). 

The hackathon team structure is divided into four tracks:
* **Track A**: World Simulator, Server & State Engine (`/server/src/world`, `/shared`)
* **Track B**: AI Voice Agent & Claude Watchdog (`/server/src/agent`, `/server/src/voice`)
* **Track C**: High-fidelity Web Dashboard (`/web`)
* **Track D (Our Track)**: Physical Hardware Dispatcher Desk Beacon (`/hardware`)

### What Track D Solves
In high-stress dispatch offices, human dispatchers like Ana oversee dozens of autonomous trucks. Staring constantly at a dashboard induces cognitive fatigue. Track D brings Linea out of the screen and into the real physical world:
* When Linea runs smoothly, Ana's desk beacon glows a calm, ambient **Green**.
* When border wait times surge or routes re-plan, the beacon transitions to **Solid White** (signaling active autonomous calculation).
* When the watchdog detects an issue requiring human authority (e.g. oscillating border routes) and initiates a phone call, the beacon pulses an urgent **Flashing Red (2 Hz)** to grab Ana's attention before the phone rings.
* When Ana answers and confirms the route, the beacon pulses **3 crisp Green confirmation flashes** and returns immediately to **Solid Green**.

---

## 2. Git Status & Code Location

Everything built for Track D is self-contained inside the `/hardware` directory of the `Linea` repository:

* **Remote Repository**: `https://github.com/shanayg15/Linea.git`
* **Active Working Branch**: `track-d`
* **Merge Status**: Upstream `origin/main` (containing Shanay's latest voice gather and dispatcher commits) is fully merged with zero conflicts.
* **Working Tree**: Clean. Every single file is committed and pushed to `origin/track-d`.

### Repository Structure for Track D (`/hardware`)
```
Linea/
├── hardware/
│   ├── linea_beacon/
│   │   └── linea_beacon.ino   # ESP32-S3 C++ firmware (direct GPIO pin driving)
│   ├── auto_flash.sh          # Automated bootloader catch & flash utility
│   ├── bridge.ts              # Event-stream bridge (Node.js/TypeScript -> Serial)
│   ├── run_demo.sh            # Automated 4-step live demo runner
│   ├── package.json           # Hardware dependencies (serialport, tsx)
│   ├── package-lock.json      # Locked dependencies
│   ├── tsconfig.json          # TypeScript compilation config
│   └── README.md              # Quick start hardware reference
```

---

## 3. Hardware Bill of Materials & Breadboard Wiring

All hardware components are standard parts from the UCSD ECE 5 lab kit.

### Bill of Materials (BOM)
1. **Microcontroller**: ESP32-S3 Dev Board with native USB-C port.
2. **LED**: 1x 5mm 4-Pin RGB LED (Common Cathode).
3. **Resistors**: 3x 220 ohm current-limiting resistors (Red-Red-Brown bands).
4. **Breadboard**: 1x standard solderless half-size breadboard.
5. **Jumper Wires**: 4x Male-to-Male jumper wires.
6. **Data Cable**: 1x USB-C data cable (must support data, not charge-only).

### 4-Pin RGB LED Pinout

Hold the LED up to the light. Notice the flat notch on the plastic collar and the 4 metal leg lengths:

```
          +-----------+
         /             \
        |   (LENS)      |
        |               |
         \             /  <- Flat collar notch on left
          +-----+-----+
           |  |  |  |
           |  |  |  |
           |  |  |  |
           1  2  3  4
```

* **Pin 1 (Red Anode)**: Closest to the flat edge.
* **Pin 2 (Common Cathode / GND)**: The LONGEST metal leg.
* **Pin 3 (Green Anode)**: Adjacent to the longest leg.
* **Pin 4 (Blue Anode)**: Outer leg on the right side.

### Breadboard Wiring Matrix

| LED Pin | Channel | Circuit Component | ESP32-S3 Target Pin |
|---|---|---|---|
| **Pin 1** | Red | 220 ohm Resistor in series | **GPIO 4** |
| **Pin 2** | Common Cathode | Direct Jumper | **GND** |
| **Pin 3** | Green | 220 ohm Resistor in series | **GPIO 5** |
| **Pin 4** | Blue | 220 ohm Resistor in series | **GPIO 6** |

> **5-Second Verification Test**:
> Plug the ESP32-S3 into your laptop. Connect Pin 2 to ESP32-S3 `GND`. Touch Pin 1 through a 220 ohm resistor to `3.3V`. Red will illuminate.

---

## 4. Firmware & Signal Semantics

The firmware lives in [`hardware/linea_beacon/linea_beacon.ino`](file:///Users/pareshprabhuraj/Downloads/Linea/hardware/linea_beacon/linea_beacon.ino).

### Operational State Machine

| Command | Beacon Color & Pattern | Meaning in Linea Logistics |
|---|---|---|
| `BOOT` | Red (300ms) -> Green (300ms) -> Blue (300ms) | Visual startup proof confirming all 3 channels are working |
| `IDLE` / `GREEN` | **Solid Vibrant Green** | Autonomous control active: all trucks moving smoothly |
| `WHITE` / `THINK`| **Solid Crisp White** (R+G+B) | Port delay spike (wait >= 60 min) or agent route re-planning |
| `RING` / `ALERT` | **Flashing Urgent Red** (2 Hz: 250ms ON / 250ms OFF) | Watchdog trip, route oscillation, or incoming dispatcher call |
| `OK` | **3 Crisp Green Flashes** (150ms cadence) | Human dispatcher confirmed decision; returns to Solid Green |
| `OFF` | Dark | System standby |

### Why Did the Light Stay White in Earlier Tests?
During our end-to-end tests, the light correctly transitioned:
1. `IDLE` -> **Green**
2. `inject_spike` -> **White**
3. `chaos_flip` -> **Flashing Red**
4. Call ended -> **3 Green flashes** -> **Green**
5. Simulator ticks continued with the Otay Mesa border spike still active (wait time >= 60 min) -> **White**.

Because the traffic spike was not reset, the system correctly remained in its alert re-planning state (**White**). Sending a simulation reset command (`{"cmd": "reset"}`) immediately returns the beacon to **Green**.

---

## 5. Software Bridge Architecture

The bridge script is located at [`hardware/bridge.ts`](file:///Users/pareshprabhuraj/Downloads/Linea/hardware/bridge.ts).

### How it Operates
1. **Auto-Discovery**: Scans USB serial ports for ESP32-S3 (`/dev/cu.usbmodem*` on macOS, `COM*` on Windows, `/dev/ttyACM*` on Linux).
2. **Server SSE Connection**: Opens a real-time Server-Sent Events (SSE) connection to `http://localhost:8787/events`.
3. **Smart Event Filtering**: 
   * Strips out high-frequency position ticks (`world.tick` at 4 Hz) to prevent serial bus choking.
   * On `sim.control` with `reset` -> sends `IDLE` (**Green**).
   * On `port.update` with `waitMin >= 60` or `agent.thinking` -> sends `WHITE` (**White**).
   * On `watchdog.trip`, `call.started` (dispatcher), or `call.status === 'ringing'` -> sends `RING` (**Flashing Red**).
   * On `call.ended` or `watchdog.resolved` -> sends `OK` (**3 Green flashes -> Green**).
4. **Self-Healing Safety Watchdog**: If an alert remains active for more than 90 seconds without human resolution during rehearsals, the bridge automatically recovers the beacon to idle.

---

## 6. Complete Operator Runbook (Step-by-Step)

Follow these exact steps on your laptop to run and record the demo:

### Step 1: Clone & Checkout Branch
```bash
git clone https://github.com/shanayg15/Linea.git
cd Linea
git checkout track-d
git pull origin track-d
```

### Step 2: Install Node Dependencies
```bash
# In the root Linea directory:
npm install

# In the hardware directory:
cd hardware
npm install
cd ..
```

### Step 3: Flash the ESP32-S3 Firmware
> **IMPORTANT (ESP32-S3 Native USB Bootloader)**:  
> Because the ESP32-S3 uses native USB Serial/JTAG, flashing requires putting the chip into ROM bootloader mode:
> 1. Press and **HOLD the `BOOT` button** (labelled `BOOT` or `IO0`).
> 2. Press and release the **`RST` button ONCE** (labelled `RST`, `RESET`, or `EN`).
> 3. **Release the `BOOT` button.**

Now run the automated flasher:
```bash
./hardware/auto_flash.sh
```
The flasher will detect the board, compile, and upload the sketch. Upon successful upload, you will see the LED perform its startup self-test (Red -> Green -> Blue -> Green).

### Step 4: Start the Linea Backend Server
In Terminal Window 1:
```bash
cd Linea
AGENT_MODE=mock npm run start -w server
```
Server will boot and listen on `http://localhost:8787`.

### Step 5: Start the Web Dashboard
In Terminal Window 2:
```bash
cd Linea
npm run dev -w web
```
Open your browser to `http://localhost:5173`. You will see the Apple-grade Linea dispatch map, Dynamic Island status header, activity feed, and metrics strip.

### Step 6: Start the Hardware Bridge
In Terminal Window 3:
```bash
cd Linea/hardware
npm start
```
You will see:
```
Connected to http://localhost:8787/events
5:15:23 PM -> IDLE
```
The breadboard LED is now connected live to the simulation!

---

## 7. How to Execute & Record the Demo

Set up your workspace so that your phone camera or screen recording captures:
1. The **Linea Dashboard** on your laptop screen (`http://localhost:5173`).
2. The **Physical Breadboard & LED** sitting on your desk next to the laptop.

You have two ways to drive the demonstration during your recording:

### Option A: Fully Automated Script (Recommended)
In a spare terminal window, run:
```bash
./hardware/run_demo.sh
```
This script handles the exact 4-step cadence:
* **[1/4] Shift Start**: Resets the simulation -> **Solid Green**
* **[2/4] Port Surge**: Injects Otay Mesa border delay (wait >= 60 min) -> **Solid White**
* **[3/4] Watchdog Alert & Phone Call**: Detects route flapping, freezes truck, and rings Ana -> **Flashing Red (2 Hz)**
* **[4/4] Resolution**: Ana answers, approves the route -> **3 Green flashes -> Solid Green**

### Option B: Interactive Keyboard Shortcuts in the Web UI
Click on the Linea browser window and use the built-in hotkeys:
* `Shift + R` : Reset shift to start (**Solid Green**)
* `S` : Inject Otay Mesa port spike (**Solid White**)
* `Shift + O` : Trigger oscillation watchdog trip & phone call to Ana (**Flashing Red at 2 Hz**)
* Watch Ana confirm the route on the Live Call Card (**3 Green Flashes -> Solid Green**)

---

## 8. Video Pitch Script (60-Second Walkthrough)

Here is a concise narration script tailored for your hackathon submission video:

> *"This is Linea, an autonomous cross-border freight dispatcher. Human dispatchers like Ana cannot stare at a dashboard 24/7, so Track D introduces the physical Dispatcher Desk Beacon.*
>
> *(Camera shows green LED and map)*  
> *Under normal operations, Linea handles all border routing autonomously, and Ana's beacon glows a calm, ambient green.*
>
> *(Press S - LED turns white)*  
> *When border delays spike at Otay Mesa to over 60 minutes, the agent begins dynamic re-planning. The beacon shifts to solid white, letting Ana know autonomous optimization is active.*
>
> *(Press Shift+O - LED flashes red at 2 Hz)*  
> *When a data anomaly causes route oscillation, the Linea watchdog trips. The system freezes the truck and dials Ana's phone. Before the phone even rings, the beacon flashes urgent red to draw her focus.*
>
> *(Watch call card resolve - LED flashes green 3 times and stays green)*  
> *Ana picks up, instructs Linea to keep Pedro on Otay Mesa, and hangs up. The beacon flashes green three times to confirm resolution and returns to solid green. That is Track D: bringing autonomous dispatch to the physical desk."*

---

## 9. Verification & Health Check Commands

If you ever need to inspect or verify components:

* **Check server health**:
  ```bash
  curl -s http://localhost:8787/health
  # Expected: {"ok":true,"mode":"live","agentMode":"mock",...}
  ```
* **Manually send LED commands (Hardware Bridge Test)**:
  ```bash
  cd hardware
  npm run send -- GREEN
  npm run send -- WHITE
  npm run send -- RING
  npm run send -- OK
  ```
* **Check USB device in macOS**:
  ```bash
  ioreg -p IOUSB -c IOUSBHostDevice -l | grep -E "USB Product Name|idVendor|idProduct"
  # Expected: "USB Product Name" = "USB JTAG_serial debug unit" (Vendor 12346 / Product 4097)
  ```

---

## 10. Summary Checklist Before Final Submission

- [x] All Track D code merged with `main` and pushed to `track-d` branch.
- [x] Circuit tested with 220 ohm current-limiting resistors and Common Cathode LED.
- [x] Firmware compiled and verified with zero errors on ESP32-S3 toolchain.
- [x] Hardware bridge validated live against Server-Sent Events stream.
- [x] Automated demo runner (`hardware/run_demo.sh`) tested and functional.
- [x] Web dashboard hotkeys verified (`Shift+R`, `S`, `Shift+O`).
- [x] Master onboarding documentation delivered to `/Users/pareshprabhuraj/Downloads`.
