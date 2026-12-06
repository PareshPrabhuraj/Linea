# Linea

Linea is a cross-border freight dispatcher and physical desk beacon built at the c0mpiled-16 hackathon at UC San Diego to monitor Tijuana-San Diego truck queues and alert dispatchers in real time.

## Overview

Linea is an autonomous cross-border freight dispatcher built at the c0mpiled-16 hackathon at UC San Diego to monitor Tijuana-San Diego truck queues, coordinate rerouting via AI agent tool calls and bilingual driver voice calls, and drive a live web console plus an ESP32-S3 physical desk beacon.

- **World State Engine (`server/src/world`):** Border state simulation fusing CBP wait data with queued-truck probe telemetry and deterministic scenario replay.
- **Dispatcher Agent & Watchdog (`server/src/agent`, `server/src/voice`):** Claude routing tool calls, bilingual Twilio driver calls, and a Watchdog safety gate enforcing budget caps, anti-oscillation checks, source citations, and idempotency.
- **Web Console (`web/`):** Vite, React, and Tailwind console displaying live truck positions, agent decisions, and call transcripts.
- **Physical Desk Beacon (`hardware/`, `docs/LINEA_ESP32S3_HARDWARE_GUIDE.md`):** ESP32-S3 C++ firmware (`hardware/linea_beacon/linea_beacon.ino`), Node.js/TypeScript USB CDC serial bridge (`hardware/bridge.ts`), bootloader auto-flasher (`hardware/auto_flash.sh`), and standalone demo script (`hardware/run_demo.sh`).

Built with the c0mpiled-16 team (upstream archive at [shanayg15/Linea](https://github.com/shanayg15/Linea)).

## Architecture

```
                 +-----------------------------+
                 |   CBP Wait Time Telemetry   |
                 +--------------+--------------+
                                |
                                v
+--------------------+   +-----------------------------+
| Driver Phone Calls |<->| Track A: World State Engine |
| (Twilio + Claude)  |   | (Simulation, CBP, Queues)   |
+--------------------+   +--------------+--------------+
                                        |
                                        v
+--------------------+   +-----------------------------+
| Track B: Watchdog  |<->| Track B: Claude Dispatcher  |
| (Safety Gate)      |   | (Tool Calls + Routing)      |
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

Built on an ESP32-S3 (`hardware/linea_beacon/linea_beacon.ino`) with a Node.js/TypeScript USB serial bridge (`hardware/bridge.ts`) that subscribes to server events at `http://localhost:8787` (configurable via `LINEA_API`) and updates a WS2812B LED ring:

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

See [docs/LINEA_ESP32S3_HARDWARE_GUIDE.md](docs/LINEA_ESP32S3_HARDWARE_GUIDE.md) for wiring, flashing, and serial protocol notes.

## Setup and Running Locally

Requires Node.js 20+ and npm 10+.

```bash
npm install
cp .env.example .env
```

### Running Without External API Keys (Mock / Replay / Tests)

You can verify the Watchdog tests, TypeScript build, web console, and replay mode locally without Anthropic or Twilio credentials:

```bash
# Run Watchdog unit tests (11 tests)
npm test

# Typecheck server, web, and hardware workspaces
npm run typecheck

# Build web console for production
npm run build:web

# Start server in replay mode (defaults to fixtures/mock-events.jsonl, port 8787)
npm run replay

# Start web console (http://localhost:5173; Space: pause/resume, 1/2/3: speed, Shift+R: reset; set VITE_MOCK=1 for offline mock UI)
npm run web
```

### Running Live Mode (Optional API Keys)

To run live Claude routing and Twilio voice calls, fill in `ANTHROPIC_API_KEY`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`, and `PORT` (default `8787`) in `.env`, then run:

```bash
# Start live server and simulation (default port 8787)
npm run dev

# Run Track D hardware USB serial bridge (requires ESP32-S3 connected over USB-C)
npm run hardware

# Run standalone hardware state demo over serial
npm run hardware:demo
```

## Project Structure

```
Linea/
├── README.md
├── SPEC.md
├── .env.example
├── package.json
├── tsconfig.base.json
├── docs/              # Track D ESP32-S3 wiring and flashing guide
├── fixtures/          # Sample event logs for replay and mock UI
├── server/src/
│   ├── world/         # Track A: simulation, CBP data, queue model
│   ├── agent/         # Track B: dispatcher agent and Watchdog (+ watchdog.test.ts)
│   └── voice/         # Track B: Twilio + Claude voice calls
├── web/               # Track C: React + Vite + Tailwind UI
├── hardware/
│   ├── bridge.ts      # Node.js/TypeScript USB serial bridge
│   ├── auto_flash.sh  # Port detection and flashing script
│   ├── run_demo.sh    # Standalone state demo script
│   └── linea_beacon/  # ESP32-S3 C++ firmware
└── shared/            # Shared TypeScript types, routes, and geo helpers
```
