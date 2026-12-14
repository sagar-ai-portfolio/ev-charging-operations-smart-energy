# Smart Charging Operations – Practical Experience

## 1. Objective

Practised OCPP 2.0.1 smart charging operations using the Learn EV Charging simulator to understand charging profile configuration, time-based power limits and energy management.

## 2. Activities Performed

- Explored charging profile settings and identified the active profile.
- Examined `TxDefaultProfile` and `Absolute` profile configuration.
- Analysed time-based charging schedules and power limits.
- Reviewed the OCPP `SetChargingProfile` request and CSMS response.
- Examined a charging profile containing 22 kW, 11 kW and 50 kW limits.
- Compared configured limits with charging-session power observations.
- Investigated the difference between profile acceptance and actual power-limit enforcement.

## 3. OCPP 2.0.1 – SetChargingProfile JSON

The following JSON represents the complete OCPP-J CALL message structure for the recorded charging profile request.

```json
[
  2,
  "smart-charge-001",
  "SetChargingProfile",
  {
    "evseId": 0,
    "chargingProfile": {
      "id": 100,
      "stackLevel": 0,
      "chargingProfilePurpose": "TxDefaultProfile",
      "chargingProfileKind": "Absolute",
      "chargingSchedule": {
        "id": 1,
        "startSchedule": "2026-12-14T12:35:01.030Z",
        "duration": 900,
        "chargingRateUnit": "W",
        "chargingSchedulePeriod": [
          {
            "startPeriod": 0,
            "limit": 22000
          },
          {
            "startPeriod": 120,
            "limit": 11000
          },
          {
            "startPeriod": 300,
            "limit": 50000
          }
        ]
      }
    }
  }
]
```

## 4. CSMS Response

The simulator returned an `Accepted` response and a charging schedule.

```json
{
  "status": "Accepted",
  "schedule": {
    "evseId": 0,
    "duration": 900,
    "scheduleStart": "2026-12-14T12:29:06.558Z",
    "chargingRateUnit": "W",
    "chargingSchedulePeriod": [
      {
        "startPeriod": 0,
        "limit": 22000
      },
      {
        "startPeriod": 120,
        "limit": 11000
      },
      {
        "startPeriod": 300,
        "limit": 50000
      },
      {
        "startPeriod": 900,
        "limit": 150000
      }
    ]
  }
}
```

## 5. Practical OCPP Knowledge

| OCPP field | Learning |
|---|---|
| `SetChargingProfile` | Sends a charging profile |
| `TxDefaultProfile` | Defines a default transaction profile |
| `Absolute` | Identifies the profile scheduling approach |
| `chargingSchedulePeriod` | Defines power limits at different intervals |
| `chargingRateUnit` | Specifies W or A |
| `stackLevel` | Defines profile priority |
| `Accepted` | Confirms CSMS acceptance of the request |

## 6. Operational Findings

- Identified how time-based power limits can support demand management.
- Learned that CSMS acceptance does not independently prove power-limit enforcement.
- Identified OCPP MeterValues as evidence for comparing configured limits with actual charging power.
- Observed a difference between the requested and returned schedule start timestamps, highlighting the need to check schedule timing.
- Recognised the importance of monitoring active profiles during charging sessions.

## 7. Business Application

Applied the concepts to a simulated CPO operating 50 charge points across Lisbon and Setúbal.

The exercise demonstrated how smart charging can support:

- Peak-demand management.
- Available electrical capacity management.
- Controlled charging power.
- Energy-performance monitoring.
- Operational reporting and exception investigation.

## 8. Tools and Technologies

- Learn EV Charging simulator
- OCPP 2.0.1
- JSON payload analysis
- SetChargingProfile
- Charging schedules and power limits

## 9. Practical Learning Outcome

Developed practical understanding of charging profile configuration, OCPP request and response structures, time-based power limits and the operational checks required to validate smart charging behaviour.

**Evidence:** Simulator observations, OCPP request JSON and CSMS response.

**Environment:** Training simulator; not a live production deployment.
