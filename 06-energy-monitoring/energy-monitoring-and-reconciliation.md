# Energy Meter Reconciliation – Charging Session

## 1. Purpose

Energy meter reconciliation validates the electricity delivered during an EV charging session by comparing the initial and final cumulative energy readings reported by the charge point.

This analysis supports charging-session validation, energy monitoring, operational reporting and potential billing-data checks.

## 2. Test Environment

| Field | Value |
|---|---|
| Environment | Chargeflux simulator |
| Protocol | OCPP 2.0.1 |
| Transaction ID | T-1797270573188-1 |
| EVSE ID | 1 |
| Connector ID | 1 |
| Charging Type | DC |
| Reported Power | 150 kW |
| Evidence Type | Simulator-generated |

## 3. Meter Reading Evidence

| Event | Energy Register | Energy |
|---|---:|---:|
| Started – Initial | 3,000 Wh | 3.000 kWh |
| Updated – Periodic 1 | 5,000 Wh | 5.000 kWh |
| Updated – Periodic 2 | 10,833 Wh | 10.833 kWh |
| Ended – Final | 13,115 Wh | 13.115 kWh |

Measurand: `Energy.Active.Import.Register`

Unit: Wh

## 4. Energy Reconciliation Calculation

Formula:

Energy Delivered = Final Meter Reading − Initial Meter Reading

Calculation:

13,115 Wh − 3,000 Wh = 10,115 Wh

Convert to kWh:

10,115 ÷ 1,000 = **10.115 kWh**

### Reconciliation Result

| Description | Value |
|---|---:|
| Initial meter reading | 3.000 kWh |
| Final meter reading | 13.115 kWh |
| Energy delivered | 10.115 kWh |
| Meter reading difference | 10,115 Wh |
| Reconciliation status | PASS, subject to initial reading evidence |

## 5. Periodic Meter Reading Analysis

| Interval | Calculation | Energy Increase |
|---|---|---:|
| Initial to Periodic 1 | 5.000 − 3.000 | 2.000 kWh |
| Periodic 1 to Periodic 2 | 10.833 − 5.000 | 5.833 kWh |
| Periodic 2 to Final | 13.115 − 10.833 | 2.282 kWh |
| **Total** | **13.115 − 3.000** | **10.115 kWh** |

The periodic readings show a progressive increase in the cumulative energy register.

## 6. Charging Power Analysis

Reported power readings:

- First periodic reading: 150 kW.
- Second periodic reading: 150 kW.
- Final reading: 150 kW.

These values represent the reported power at the captured measurement timestamps.

The final reading is recorded in the transaction-end event. It does not indicate that charging continued after the session ended.

## 7. Operational Findings

1. The initial and final meter readings produce an energy difference of 10.115 kWh.
2. Periodic meter readings show increasing cumulative energy consumption.
3. The captured power readings consistently report 150 kW.
4. The energy register provides the basis for calculating session energy.
5. The transaction ID links the charging events to the same charging session.

## 8. Business Value

Energy reconciliation helps the CPO:

- Validate energy delivered per charging session.
- Identify missing or inconsistent meter readings.
- Support energy consumption reporting.
- Validate charging transaction records.
- Investigate differences between operational and billing records.
- Monitor energy consumption across sites and charging types.

## 9. Test Result

| Validation | Result |
|---|---|
| Initial meter reading | 3,000 Wh – provided |
| Periodic readings | Captured |
| Final meter reading | 13,115 Wh – captured |
| Energy calculation | 10.115 kWh |
| Cumulative reading progression | PASS |
| Complete reconciliation | PASS, subject to verifying initial reading against the Started event |

## 10. Evidence and Data Integrity

The initial reading of 3,000 Wh must be supported by the actual `TransactionEvent` Started message for transaction `T-1797270573188-1`.

The periodic and final readings are taken from the simulator messages provided for this transaction.

This exercise uses OCPP 2.0.1 `TransactionEvent` messages containing meter values. It is simulator-based evidence, not live production data.

---

**End of Document**
