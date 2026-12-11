# Test Record: OCPP-01 — BootNotification, Registration & Initial Session Handshake

## 1. Metadata
- **Test ID:** `OCPP-01`
- **Test Name:** Charger BootNotification, StatusNotification & Active DC Charging Verification
- **Module / Folder:** `03-ocpp-operations`
- **Date Executed:** `2026-12-11`
- **Status:** `PASS`
- **Linked KPIs:**
  - **Charger availability:** `Available time / Monitored time` (Target: `>= 98.5%`)
  - **Session success rate:** `Successful sessions / Total sessions` (Target: `>= 97.0%`)
  - **Energy delivered:** `Total kWh`

## 2. Environment & Scope
- **Network Context:** Simulated European EV charging operator (50 charging points across Lisbon & Setúbal, Portugal)
- **Virtual EV:** `Compact EV` (`60 kWh` battery, `130 kW DC` max intake, target SoC `80%`, contract/auth: card `045A2B3C4D5E80`)
- **Charger / EVSE ID:** `Rey-DEMO-5` (`REY DC 150 kW`, `EVSE 1`, `1 · CCS2`)
- **Protocols:** `ISO 15118-2` (`plain TCP` between EV and EVSE) + `OCPP 2.0.1` (`ws://localhost`, subprotocol `ocpp2.0.1`)
- **CSMS:** Demo CSMS (`Connected · OCPP 2.0.1`)

## 3. Preconditions
1. Local WebSocket CSMS endpoint is active at `ws://127.0.0.1:9000`.
2. Charger `Rey-DEMO-5` (`REY DC 150 kW`) is configured with `OCPP 2.0.1` subprotocol.
3. Message trace capture (`Story` / `Raw` / `Sequence`) is enabled prior to boot and plug-in.

## 4. Test Steps & Expected vs. Actual Results

| Step | Action | Expected Result | Actual Result | Pass / Fail |

| 1 | Establish WebSocket connection from `Rey-DEMO-5` to `ws://localhost | Session connects using subprotocol `ocpp2.0.1` with `0` errors | Connected to `ws://127.0.0.1:9000` as `Rey-DEMO-5` (`subprotocol ocpp2.0.1`) | `PASS` |
| 2 | Transmit `BootNotification` (`CHARGER -> CSMS`) | Charger introduces itself and CSMS replies `Accepted` | `BootNotification` sent; `BootNotification reply · Accepted` received | `PASS` |
| 3 | Report initial connector readiness (`StatusNotification`) | Charger reports `Available` and CSMS acknowledges | `StatusNotification · Available · connector status` acknowledged by CSMS | `PASS` |
| 4 | Plug in `CCS2` cable (`Compact EV`) and present RFID card `045A2B3C4D5E80` | Connector transitions to `Occupied`; `ISO 15118-2` TCP session and DC power delivery start | `StatusNotification · Occupied` acknowledged; active DC charging reached `117.7 kW` (`55%` SoC, `5.27 kWh` delivered toward `80%` target) | `PASS` |

## 5. Observed Telemetry & CSMS Performance
- **Total CSMS Messages Exchanged:** `110`
- **Average CSMS Reply Latency:** `11 ms`
- **Protocol / CSMS Errors:** `0`
- **Peak Measured Power (Session):** `117.7 kW` (limited by vehicle intake curve against `150 kW` EVSE capacity)
- **Energy Delivered at Checkpoint:** `5.27 kWh` (`55%` → `80%` target SoC)
- **Evidence Artifacts:**
  - Screenshot: `assets/ocpp-01-rey-demo-5-charging.png`
  - Exported Capture: `captures/ocpp-01-rey-demo-5-capture.json` *(export via simulator **Export** button)*

## 6. Operational & PM Assessment
- **Availability & SLA Readiness:** Clean `BootNotification` (`Accepted`) and sub-second (`11 ms`) CSMS acknowledgments confirm reliable registration and state tracking required to measure **Charger availability** across the 50-charger Lisbon & Setúbal fleet.
- **Defects / Follow-Ups:** None (`0` errors observed). Ready to proceed to `OCPP-02` (fault injection and incident RCA).
