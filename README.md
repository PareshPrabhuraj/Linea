# Linea: Autonomous Cross-Border Logistics Dispatcher & Physical Hardware Desk Beacon

**c0mpiled-16 @ UC San Diego Hackathon**  
**Track:** Autonomous Dispatch & Unsupervised AI Systems  
**Lead Hardware Engineer (Track D):** Paresh Prabhu Raj (`github.com/PareshPrabhuraj`)  
**Architecture:** Monorepo across Server (Node.js/TypeScript), Web Dashboard (Vite/React/Tailwind), and Physical Hardware (ESP32-S3 / C++ / Serial Bridge)  
**Governing Standard:** Strict Zero Em/En Dash Invariant Enforced (standard hyphens only).

---

## 1. Executive Summary & Problem Space

Cross-border freight transport between Tijuana, Mexico and San Diego, USA (primarily through the Otay Mesa and Tecate commercial border crossings) represents one of the highest-friction logistics corridors in North America. Commercial carriers face severe inefficiencies:
- **Asymmetric Wait Telemetry:** US Customs and Border Protection (CBP) publishes official port wait times, but the Mexican-side queue (often stretching miles back into Tijuana) remains unmeasured by official sensors.
- **Cognitive Overload on Dispatchers:** Human fleet dispatchers (such as Ana) must constantly monitor volatile wait spikes, manage dozens of drivers over phone calls, re-route trucks between Standard and FAST (Free and Secure Trade) lanes, and balance demurrage costs.
- **Hallucination & Reliability Risks:** Unchecked LLM agents risk executing erratic dispatches, oscillating drivers between lanes, or exceeding operational budgets.

**Linea** solves this end-to-end through four synchronized tracks:
1. **Track A (World Engine & Telemetry):** Real-time border state modeling fusing official CBP APIs with crowdsourced telemetry from drivers already waiting in line.
2. **Track B (Frontier AI Dispatcher & Safety Watchdog):** Claude Sonnet 3.5 tool-calling agent deciding optimal routing, paired with Claude Haiku 3.5 conducting live bilingual (Spanish/English) driver phone calls over Twilio, all governed by a deterministic multi-tier Watchdog safety gate.
3. **Track C (Glass-Box Web Telemetry Console):** High-frequency situational awareness dashboard allowing observers and operators to inspect real-time agent reasoning, truck positions, and queue metrics.
4. **Track D (Physical Hardware Dispatcher Desk Beacon):** An ambient ESP32-S3 physical desk beacon providing glanceable, peripheral state awareness for the human dispatcher, keeping them informed without forcing them to stare at a screen.

---

## 2. End-to-End System Architecture

```
                                      +---------------------------------------------+
                                      |            CBP Official API Telemetry        |
                                      +----------------------+----------------------+
                                                             |
                                                             v
+-----------------------------+               +-------------------------------+
|   Driver Phone Calls        | <===========> | Track A: World & State Engine |
|  (Twilio <Gather> / Haiku)  |               |  (Simulation, CBP, Queues)   |
+-----------------------------+               +---------------+---------------+
                                                              |
                                                              v
+-----------------------------+               +-------------------------------+
|  Track B: Watchdog Gate     | <-----------> |  Track B: Claude Dispatcher   |
| (Budget, Loops, Citations)  |               |   (Sonnet 3.5 Tool Decisions) |
+-----------------------------+               +---------------+---------------+
                                                              |
                               +------------------------------+-------------------------------+
                               |                                                              |
                               v                                                              v
                +------------------------------+                               +------------------------------+
                | Track C: Glass-Box Dashboard |                               | Track D: Physical Desk Beacon|
                |  (Vite / React / Tailwind)   |                               | (ESP32-S3 / WS2812B / Node)  |
                +------------------------------+                               +------------------------------+
```

---

## 3. Subsystem Breakdown

### Track A: World Engine & Real-Time Simulation (`/server/src/world`)
- **Port State Models:** Continuous tracking of Otay Mesa and Tecate port states across Standard, FAST, and Ready lanes.
- **Driver Sensor Fusion:** Treats trucks queued on the Mexican side as distributed probe sensors to reconstruct actual physical queue depths before vehicles reach CBP booths.
- **Scenario Replay:** Deterministic replay engine for rapid stress-testing under simulated border surges, customs inspections, and lane closures.

### Track B: Autonomous Dispatch Agent & Watchdog Safety Gate (`/server/src/agent`, `/server/src/voice`)
- **Reasoning Engine:** Claude Sonnet 3.5 evaluates trade-offs between diversion mileage, fuel costs, driver hours-of-service, and port wait trends.
- **Bilingual Voice Interface:** Low-latency conversational agent powered by Claude Haiku 3.5 executing phone calls to drivers via Twilio `<Gather>`.
- **Deterministic Watchdog:** Multi-layer safety gate intercepting all agent actions before execution:
  - *Budget Ceiling:* Prevents cost runaway by capping token and telephony expenditures.
  - *Anti-Oscillation / Loop Detection:* Rejects commands that flap trucks repeatedly between lanes.
  - *Citation Guard:* Requires the agent to cite authoritative telemetry sources for every routing decision.
  - *Idempotency:* Guarantees duplicate dispatch calls produce no unintended side-effects.

### Track C: Glass-Box Web Console (`/web`)
- Built with Vite, React, and Tailwind CSS.
- Real-time event stream visualizing agent internal reasoning, tool calls, and safety watchdog approvals.
- Interactive map detailing truck coordinates, port wait deltas, and live driver phone transcript logs.

### Track D: Physical Dispatcher Desk Beacon (`/hardware`)
*Engineered by Paresh Prabhu Raj (Lead Hardware Engineer)*
- **Microcontroller:** ESP32-S3 Dual-Core Xtensa LX7 running custom C++ firmware (`linea_beacon.ino`).
- **Visual Display:** WS2812B NeoPixel addressable RGB LED ring running non-blocking state animations.
- **Serial Bridge:** Node.js / TypeScript serial bridge (`bridge.ts`) consuming server event streams over native USB CDC (`/dev/cu.usbmodem*`).
- **Dynamic Lighting State Protocol:**
  - `IDLE / NOMINAL (Green Breathing)`: All active loads moving smoothly; border wait times stable.
  - `PLANNING / SURGE (Solid White)`: Wait time spike detected; autonomous optimizer actively recalculating fleet assignments.
  - `WATCHDOG ALERT (Flashing Red Ring)`: Watchdog trip or high-severity condition requiring human intervention.
  - `RESOLVED (Transition to Solid Green)`: Dispatch instruction confirmed by driver; system returns to nominal monitoring.
- **Developer Tooling:**
  - `hardware/auto_flash.sh`: Automated bootloader and serial port detection with direct flashing tool.
  - `hardware/run_demo.sh`: Standalone hardware demonstration harness simulating full operational cycle.

---

## 4. Hardware Architecture & Pinout (Track D)

```
       ESP32-S3 Dev Module
   +-------------------------+
   |                         |
   |   GPIO 48 (or Din) ------> Data In (WS2812B NeoPixel Ring)
   |   5V / VBUS -------------> VCC (5V Power)
   |   GND -------------------> GND (Common Ground)
   |   Native USB CDC --------> Host Workstation Bridge (/dev/cu.usbmodem101)
   |                         |
   +-------------------------+
```

Detailed hardware documentation, electrical constraints, and assembly guides:
- [LINEA_HARDWARE_MASTER_INSTRUCTIONS.md](docs/LINEA_HARDWARE_MASTER_INSTRUCTIONS.md)
- [LINEA_TRACK_D_HANDOFF_AND_ONBOARDING.md](docs/LINEA_TRACK_D_HANDOFF_AND_ONBOARDING.md)
- [LINEA_ESP32S3_HARDWARE_GUIDE.md](docs/LINEA_ESP32S3_HARDWARE_GUIDE.md)

---

## 5. Getting Started & Local Execution

### Prerequisites
- Node.js 20.x or higher
- npm 10.x or higher
- (Optional) ESP32-S3 development board with WS2812B RGB ring for physical Track D demo.

### Installation
Clone the repository and install all workspace dependencies:
```sh
git clone https://github.com/PareshPrabhuraj/Linea.git
cd Linea
npm install
```

### Environment Configuration
Copy `.env.example` and supply your API credentials:
```sh
cp .env.example .env
```
Key environment variables:
- `ANTHROPIC_API_KEY`: Anthropic API key for Claude Sonnet and Haiku.
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`: Twilio credentials for driver voice dispatch.
- `PORT`: Server port (default: `3000`).

### Running the System

1. **Start the World Simulation and Server:**
   ```sh
   npm run dev
   ```

2. **Run a Deterministic Simulation Replay:**
   ```sh
   npm run replay
   ```

3. **Launch the Glass-Box Web Dashboard:**
   ```sh
   npm run web
   ```
   Open `http://localhost:5173/` in your browser.

4. **Launch the Track D Hardware Beacon Bridge:**
   ```sh
   # If physical ESP32-S3 is connected:
   npm run hardware

   # Run automated hardware demo:
   npm run hardware:demo
   ```

---

## 6. Monorepo Structure

```
Linea/
├── README.md                                 # Master architecture & project documentation
├── SPEC.md                                   # Hackathon master specification contract
├── package.json                              # Root monorepo configuration with npm workspaces
├── tsconfig.base.json                        # Shared TypeScript compiler options
├── docs/                                     # Comprehensive hardware & onboarding guides
│   ├── LINEA_HARDWARE_MASTER_INSTRUCTIONS.md # Complete hardware wiring & architecture
│   ├── LINEA_TRACK_D_HANDOFF_AND_ONBOARDING.md# Track D team handoff & verification notes
│   └── LINEA_ESP32S3_HARDWARE_GUIDE.md       # ESP32-S3 pin mapping & flashing instructions
├── server/                                   # Track A & Track B: Node.js / TypeScript
│   ├── package.json                          # Server workspace dependencies
│   └── src/
│       ├── world/                            # Track A: Simulation, CBP scraper, queue model
│       ├── agent/                            # Track B: Claude Sonnet dispatcher & Watchdog
│       ├── voice/                            # Track B: Twilio Gather & Claude Haiku voice loop
│       └── index.ts                          # Main server entry point
├── web/                                      # Track C: React + Vite + Tailwind Console
│   ├── package.json                          # Web workspace dependencies
│   ├── src/                                  # Real-time telemetry dashboard UI components
│   └── vite.config.ts                        # Vite bundler configuration
├── hardware/                                 # Track D: Physical Desk Beacon
│   ├── package.json                          # Hardware workspace dependencies (serialport, tsx)
│   ├── bridge.ts                             # Serial bridge connecting server events to ESP32
│   ├── auto_flash.sh                         # Automated bootloader detection & flashing tool
│   ├── run_demo.sh                           # Standalone serial demo orchestration harness
│   └── linea_beacon/
│       └── linea_beacon.ino                  # Native ESP32-S3 C++ NeoPixel firmware
└── shared/                                   # Shared TypeScript types, routes, and utilities
    ├── types.ts                              # Core domain data types
    ├── routes.json                           # Otay Mesa & Tecate route graph definitions
    └── geo.ts                                # Geographic calculation utilities
```

---

## 7. Hackathon Results & Engineering Contributions

- **Event:** c0mpiled-16 @ University of California, San Diego
- **Track:** Dispatch & Unsupervised Autonomous AI
- **Track D Lead & Hardware Architect:** Paresh Prabhu Raj
- **Hardware Innovations Delivered:**
  - Zero-latency native USB CDC serial bridge parsing high-speed JSON event telemetry.
  - Perceptual gamma-corrected breathing animations preventing visual harshness in office environments.
  - Fail-safe state synchronization guaranteeing ambient beacon status accurately reflects live server state.
