# Linea

Cross-border freight dispatcher and physical desk beacon built at the c0mpiled-16 hackathon at UC San Diego.

## What It Does

Commercial trucks crossing between Tijuana and San Diego (Otay Mesa and Tecate) deal with long Mexican-side queues that official CBP port wait times do not capture. Linea combines simulated/live queue telemetry, automated routing, bilingual driver phone calls, a web console, and a physical ESP32-S3 desk beacon so a dispatcher can see corridor status at a glance.

The repo is split into four tracks:
- **Track A (`server/src/world`):** Border state simulation fusing CBP wait data with queued-truck probe telemetry and deterministic scenario replay.
- **Track B (`server/src/agent`, `server/src/voice`):** Claude Sonnet 3.5 routing tool-calls, Claude Haiku 3.5 bilingual Twilio driver calls, and a Watchdog safety gate (budget cap, anti-oscillation check, citation check, idempotency).
- **Track C (`web/`):** Vite + React + Tailwind dashboard showing live truck positions, agent decisions, and call transcripts.
- **Track D (`hardware/` - Paresh Prabhu Raj):** Physical ESP32-S3 desk beacon driving a WS2812B LED ring over a Node.js/TypeScript USB CDC serial bridge.

## Architecture

```
                 +-----------------------------+
                 |   CBP Wait Time Telemetry   |
                 +--------------+--------------+
                                |
                                v
+--------------------+   +-----------------------------+
| Driver Phone Calls |<->| Track A: World State Engine |
| (Twilio + Haiku)   |   | (Simulation, CBP, Queues)   |
+--------------------+   +--------------+--------------+
                                        |
                                        v
+--------------------+   +-----------------------------+
| Track B: Watchdog  |<->| Track B: Claude Dispatcher  |
| (Safety Gate)      |   | (Sonnet 3.5 Tool Calls)     |
+--------------------+   +--------------+--------------+
                                        |
                   +--------------------+--------------------+
                   |                                         |
                   v                                         v
     +---------------------------+             +---------------------------+
     | Track C: Web Console      |             | Track D: Desk Beacon      |
     | (Vite / React / Tailwind) |             | (ESP32-S3 / WS2812B)      |
     +---------------------------+             +---------------------------+
```

## Track D: Physical Desk Beacon (`hardware/`)

Built on an ESP32-S3 (`hardware/linea_beacon/linea_beacon.ino`) with a Node.js/TypeScript USB serial bridge (`hardware/bridge.ts`) that subscribes to server events and updates the WS2812B ring:
- **Green breathing (`IDLE`):** Normal corridor flow.
- **Solid white (`PLANNING`):** Wait spike detected, routing recalculating.
- **Flashing red (`ALERT`):** Watchdog trip or issue needing dispatcher attention.
- **Solid green (`RESOLVED`):** Driver confirmed new routing.

### Pinout

```
ESP32-S3 Dev Module
  GPIO 48   ---> WS2812B Data In
  5V / VBUS ---> WS2812B VCC
  GND       ---> WS2812B GND
  USB-C     ---> Host serial bridge (/dev/cu.usbmodem*)
```

Helper scripts in `hardware/`:
- `hardware/auto_flash.sh`: Detects the ESP32-S3 serial port and flashes the firmware.
- `hardware/run_demo.sh`: Runs a standalone demo cycling through all beacon states over serial.

## Setup & Running Locally

Requires Node.js 20+ and npm 10+.

```bash
npm install
cp .env.example .env
```

Fill in `ANTHROPIC_API_KEY`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`, and `PORT` (default `3000`) in `.env`.

```bash
# Start server and simulation
npm run dev

# Run deterministic replay
npm run replay

# Start web dashboard (localhost:5173)
npm run web

# Run Track D hardware serial bridge
npm run hardware

# Run standalone hardware demo
npm run hardware:demo
```

## Repo Layout

```
Linea/
├── README.md
├── SPEC.md
├── package.json
├── tsconfig.base.json
├── docs/              # Track D wiring and flashing notes
├── server/src/
│   ├── world/         # Track A: simulation, CBP data, queue model
│   ├── agent/         # Track B: dispatcher agent and Watchdog
│   └── voice/         # Track B: Twilio + Haiku voice calls
├── web/               # Track C: React + Vite + Tailwind UI
├── hardware/
│   ├── bridge.ts      # Node.js/TypeScript USB serial bridge
│   ├── auto_flash.sh  # Port detection and flashing script
│   ├── run_demo.sh    # Standalone state demo script
│   └── linea_beacon/  # ESP32-S3 C++ firmware
└── shared/            # Shared TypeScript types, routes, and geo helpers
```
