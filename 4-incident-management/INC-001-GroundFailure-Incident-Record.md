# INC-001 — GroundFailure Incident Record

## Incident details

| Field | Result |
|---|---|
| Incident ID | INC-001 |
| Charger ID | REY-SIM-0001 |
| Location | Lisbon |
| Fault injected | GroundFailure |
| Fault status | Faulted |
| Final charger display | READY |
| Final connector status | Available |
| Simulator error counter | 0 |
| Incident result | PASS — recovery verified |

## Incident test steps

1. Opened the Learn EV Charging virtual charge point simulator.
2. Injected the `GroundFailure` fault.
3. Observed the simulator message counter increase; error counter remained at `0`.
4. Sent a `StatusNotification` and observed the connector report `Faulted`.
5. Confirmed the charger returned to `READY`.
6. Sent another `StatusNotification`.
7. Confirmed the final connector status was `Available`.

## JSON payload — Faulted status

```json
{
  "timestamp": "2026-12-14T11:00:00Z",
  "connectorStatus": "Faulted",
  "evseId": 1,
  "connectorId": 1
}
```

## JSON payload — Recovery status

```json
{
  "timestamp": "2026-12-14T11:05:00Z",
  "connectorStatus": "Available",
  "evseId": 1,
  "connectorId": 1
}
```

## OCPP message example

```json
[
  2,
  "unique-message-id-001",
  "StatusNotification",
  {
    "timestamp": "2026-12-14T11:00:00Z",
    "connectorStatus": "Faulted",
    "evseId": 1,
    "connectorId": 1
  }
]
```

## Resolution

The simulated GroundFailure condition cleared. The charger returned to `READY`, and the final OCPP status notification reported `Available`.

**Incident status:** Resolved  
**Test result:** PASS

## Evidence

- GroundFailure fault injection screenshot
- Faulted status notification screenshot
- Charger READY screenshot
- Final Available status notification screenshot
