# INC-004 – DC Charging Session Record

**Protocol:** OCPP 2.0.1  
**Charger:** REY-SIM-0001  
**Charging type:** DC  
**Rated power:** 150 kW  
**Result:** PASS

## Transaction Details

- Transaction ID: T-1797249662996-1
- Start: 2026-12-14 12:01:03 UTC
- End: 2026-12-14 12:11:16 UTC
- Duration: 10 minutes 13 seconds
- Start energy: 0 Wh
- Final energy: 25,549 Wh
- Energy delivered: 25.549 kWh
- Final recorded power: 150 kW
- Start event sequence: 0
- End event sequence: 63

## OCPP Evidence

### Started event
- eventType: Started
- triggerReason: Authorized
- chargingState: EVConnected
- Meter context: Transaction.Begin
- Energy: 0 Wh

### Ended event
- eventType: Ended
- triggerReason: StopAuthorized
- chargingState: Idle
- stoppedReason: Local
- Meter context: Transaction.End
- Energy: 25,549 Wh

## Operational Validation

1. Charging authorization recorded.
2. Transaction started successfully.
3. Charging power and energy monitored.
4. Transaction ended successfully.
5. Final meter reading received by CSMS.
6. Start and end events matched using transaction ID.

**Outcome:** DC charging transaction lifecycle successfully verified using simulator OCPP evidence.
