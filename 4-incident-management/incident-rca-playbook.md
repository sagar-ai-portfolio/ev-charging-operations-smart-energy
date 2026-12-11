# Incident Triage & Root-Cause Playbook

## Why We Use This
When one of our 50 chargers across Lisbon or Setúbal goes offline or throws an error, we need a consistent way to figure out what broke, get it back online fast, and log what happened. Tracking these incidents cleanly is how we keep our **Charger fault rate** low and measure our real **Incident resolution time (MTTR)**.

## How We Prioritize Issues

| Priority | What We See | Why It Matters | Target Fix Time |
| :--- | :--- | :--- | :--- |
| **P1 — Urgent** | Charger stops sending Heartbeat, reports `StatusNotification: Faulted`, or fails `BootNotification` | Drivers cannot charge at all; directly hurts site availability | Under 4 hours |
| **P2 — High** | Sessions fail to authorize, cut off mid-charge, or deliver way below normal power | Drivers get stuck or frustrated; hurts session success rate | Under 24 hours |
| **P3 — Low** | Non-blocking protocol quirk (for example, `NotifyEVChargingNeeds` rejected by a demo CSMS while charging still finishes) | Session still works fine; log it for firmware or backend cleanup | Next update |

## Step-by-Step Triage Routine
1. **Check if the charger is still talking:** Look at the CSMS connection status and last `Heartbeat` timestamp to rule out a simple cellular or router drop.
2. **Read the OCPP trace:** Check `StatusNotification`, `TransactionEvent`, and recent error payloads (`Story` and `Raw` logs) to see whether the issue is hardware-related or just a backend/protocol mismatch.
3. **Try safe remote recovery first:** If the connector latch is stuck or the session hung, run a remote `UnlockConnector` or soft `Reset`. If a hardware fault stays active, open a field maintenance ticket.
4. **Verify and log the closure:** Make sure the connector returns to `Available`, note the exact resolution time in `incident-log.csv` (and PostgreSQL), and jot down what caused it so we spot repeat offenders.

## Recent Incident & Investigation Log

| ID | Location & Charger | What Happened | Priority | Time to Resolve | Root Cause & Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `INC-001` | Lisbon (`Rey-DEMO-5`) | `NotifyEVChargingNeeds` rejected by CSMS (`101 ms`) during DC test | `P3` | `15 min` (checked) | Payload was valid OCPP 2.0.1, but the built-in Demo CSMS doesn't calculate ISO 15118 schedules. Charging finished fine anyway—logged for CitrineOS SmartCharging testing. |
| `INC-002` | Setúbal (`SET-DC-04`) | Connector went `Faulted` after a lock timeout | `P1` | `2h 10m` | CCS2 handle latch jammed. Triggered remote `UnlockConnector` first, then sent a tech to clean and realign the latch. |
| `INC-003` | Lisbon (`LIS-AC-12`) | Charger went silent (missed `Heartbeat` for >15 min) | `P1` | `1h 05m` | Site router stalled during cellular failover. Rebooted the modem remotely and confirmed the charger came back `Available`. |
| `INC-004` | Setúbal (`SET-DC-09`) | Session dropped mid-charge (`EVCommunicationError`) | `P2` | `4h 30m` | PLC signal noise during ISO 15118 handshake. Adjusted firmware timing threshold and ran 5 clean test charges to confirm stability. |
