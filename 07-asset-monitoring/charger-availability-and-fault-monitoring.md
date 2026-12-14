# Charger Availability and Fault Monitoring

## 1. Objective

Monitor charger availability, identify fault conditions and assess the operational impact of a charger becoming unavailable.

## 2. Test Environment

| Item | Value |

| Environment | EV charging web simulator |
| Protocol | OCPP 2.0.1 |
| Chargers monitored | 1 |
| Charger | REY-SIM-0001 |
| Test fault | GroundFailure |
| Evidence type | Simulated |

## 3. Test Results

| Test stage | Charger status | Available chargers |
|---|---|---:|
| Initial monitoring | Available | 1 |
| Fault injected | Faulted | 0 |

## 4. Availability Calculation

**Initial availability**

1 / 1 × 100 = 100%

**Availability during the fault**

0 / 1 × 100 = 0%

The fault caused the only monitored charger to become unavailable.

These figures represent status snapshots, not a time-based uptime percentage.

## 5. Operational Impact

- Identified a charger fault through its reported status.
- Confirmed that the available charger count dropped from one to zero.
- Identified the impact on charging service availability.
- Established the need for fault recovery and status verification.

## 6. OCPP Monitoring Evidence

The charger status was monitored using the OCPP `StatusNotification` message.

Fault status observed:

```json
{
  "timestamp": "2026-12-14T11:00:00Z",
  "connectorStatus": "Faulted",
  "evseId": 1,
  "connectorId": 1
}
```

## 7. Business Relevance

Charger availability monitoring helps charging operators:

- Identify service interruptions.
- Prioritise faulty charging assets.
- Monitor network availability.
- Support incident management and recovery.
- Report operational performance to management.

## 8. Skills Demonstrated

- OCPP 2.0.1 status monitoring
- Charger fault identification
- Availability KPI calculation
- Operational impact assessment
- EV charging incident monitoring

**Evidence classification:** Simulated practical test. 
