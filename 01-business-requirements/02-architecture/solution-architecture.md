# Solution Architecture
## EV Charging Network Operations & Smart Energy Management

### 1. Architecture Overview

The solution follows a centralised charging network management model. Virtual EV chargers communicate with a Charging Station Management System (CSMS) using OCPP 2.0.1.

Operational information is used to investigate charger issues, monitor energy consumption and support smart charging decisions.

### 2. High-Level Architecture
I have uploaded in seperate folder.


### 3. Main Components

| Component | Purpose |
|---|---|
| Virtual chargers | Simulate charging station behaviour |
| OCPP 2.0.1 | Exchange messages between chargers and CSMS |
| CitrineOS | Manage charging station communication and operations |
| PostgreSQL | Store operational information |
| Smart charging | Apply charging schedules and power constraints |
| Power BI | Analyse network and energy performance |
| GitHub | Maintain project documentation and evidence |

### 4. Operational Data Flow

1. A virtual charger establishes communication with the CSMS.
2. The charger reports its identity and connection status.
3. Operational messages provide information about charger availability and charging activity.
4. The CSMS processes the incoming information.
5. Charging sessions and energy measurements are analysed.
6. Operations teams investigate incidents and monitor network performance.
7. Energy and operational KPIs are presented through management reporting.

### 5. Smart Charging Workflow

The energy management process will demonstrate:

- Monitoring charging demand across multiple stations.
- Defining a maximum available power limit for a simulated site.
- Configuring charging profiles where supported.
- Comparing charging demand before and after applying a power limit.
- Reviewing energy delivery and peak demand.

All charging limits and results will be illustrative until tested in the simulation environment.

### 6. Deployment Approach

The project uses a free-first, browser-based approach wherever possible.

The initial exercises will use browser-based simulators and accessible cloud tools. CitrineOS will be the target open-source CSMS for the integrated demonstration.

A hosted deployment will only be included after verifying that the chosen environment supports the required services, networking and OCPP WebSocket connections within its free allowance.

### 7. Security and Operational Considerations

- Use test data and simulated charger identities.
- Do not expose database credentials or private keys.
- Restrict access to management interfaces.
- Document communication and integration limitations.
- Keep operational incidents and test evidence traceable.

### 8. Architecture Acceptance Criteria

- The architecture identifies the charger, OCPP and CSMS layers.
- Operational data flows are documented.
- Smart charging and reporting components are identified.
- Deployment assumptions and limitations are recorded.
- The architecture can be updated to reflect the tested implementation.
