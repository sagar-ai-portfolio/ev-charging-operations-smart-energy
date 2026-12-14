# INC-005 – Smart Charging Profile and Power-Limit Test

## 1. Business Scenario

A Charge Point Operator (CPO) manages a 150 kW DC fast charger. To manage grid capacity and charging demand, the CSMS applies dynamic power limits through OCPP 2.0.1.

**Objective:** Configure, modify and verify charging power limits remotely.

## 2. Charger Configuration

| Parameter | Value |

| Charger | REY-SIM-0001 |
| Rated capacity | 150 kW |
| Protocol | OCPP 2.0.1 |
| Charging type | DC |
| Profile purpose | TxDefaultProfile |

## 3. Existing Smart Charging Profile

Profile ID: 100  
Profile type: Absolute  
Stack level: 0

| Elapsed time | Power limit |

| 0 seconds | 22 kW |
| 120 seconds | 11 kW |
| 300 seconds | 50 kW |
| 900 seconds | 150 kW |

The simulator returned `Accepted` for this profile.

## 4. Modify the Smart Charging Limit

The following OCPP 2.0.1 command demonstrates changing the default transaction power limit to 50 kW.

### SetChargingProfile JSON

```json
[
  2,
  "smart-charge-001",
  "SetChargingProfile",
  {
    "evseId": 0,
    "chargingProfile": {
      "id": 101,
      "stackLevel": 1,
      "chargingProfilePurpose": "TxDefaultProfile",
      "chargingProfileKind": "Absolute",
      "chargingSchedule": {
        "id": 1,
        "duration": 900,
        "chargingRateUnit": "W",
        "chargingSchedulePeriod": [
          {
            "startPeriod": 0,
            "limit": 50000
          }
        ]
      }
    }
  }
]
```

**Configuration:**
- Profile ID: 101
- Stack level: 1
- New power limit: 50,000 W (50 kW)
- Duration: 900 seconds (15 minutes)
- Scope: Whole charging station

This is a new test configuration, not yet verified in the simulator.

## 5. Expected CSMS Response

```json
{
  "status": "Accepted"
}
```

An Accepted response confirms profile acceptance. Actual power enforcement must be tested separately.

## 6. Practical Test Procedure

1. Connect the simulated EV.
2. Start a DC charging session.
3. Inspect the active charging profile.
4. Send the SetChargingProfile command.
5. Check the response from the charger.
6. Confirm the active profile and effective power limit.
7. Monitor actual charging power.
8. Compare actual power against the configured limit.
9. Record any deviation.
10. Stop the charging session and retain the OCPP evidence.

## 7. Expected Test Results

| Test | Expected result |
|---|---|
| Submit profile | Command delivered |
| Profile response | Accepted |
| Active power limit | 50 kW |
| Actual charging power | At or below 50 kW |
| Power monitoring | Evidence captured |
| Profile rejection | Investigate response and configuration |

## 8. Operational KPIs

- Configured power limit (kW)
- Actual charging power (kW)
- Power-limit deviation (kW)
- Profile acceptance rate (%)
- Charging energy delivered (kWh)
- Charging session duration
- Smart charging compliance (%)

## 9. Business Value

Smart charging enables a CPO to:

- Control charging demand.
- Reduce peak power consumption.
- Manage available electrical capacity.
- Distribute charging capacity across EVs.
- Monitor charger performance.
- Improve energy and network operations.

## 10. Test Evidence and Result

**Previously verified:** Profile ID 100 was accepted by the simulator. The active limit changed to 11 kW, but OCPP MeterValues were unavailable, so enforcement could not be independently verified.

**Next validation:** Submit profile ID 101 with a 50 kW limit and capture the response and actual charging-power measurements.

**Test status:** Partially verified – further enforcement testing required.

**Role relevance:** EV Charging Operations, OCPP Technical Support, Asset Monitoring and Smart Energy Management.
