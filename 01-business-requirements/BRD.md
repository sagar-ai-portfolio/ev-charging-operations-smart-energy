# Business Requirements Document
## EV Charging Network Operations & Smart Energy Management

### 1. Business Background

A European EV charging operator manages 50 charging points across Lisbon and Setúbal. The operations team needs better visibility of charger availability, charging failures, energy consumption and network performance.

The proposed solution provides a centralised approach to monitoring charging operations and supporting smarter energy management.

### 2. Business Objectives

- Improve visibility of charger availability and network health.
- Identify and investigate failed charging sessions.
- Reduce operational downtime through structured incident management.
- Monitor energy consumption and peak demand.
- Demonstrate smart charging and load management.
- Provide management with clear operational performance reports.

### 3. Functional Requirements

ID |            Requirement |         Expected outcome |

 BR-01 | Charger monitoring | View charger connectivity and status 
 BR-02 | OCPP monitoring | Inspect charger communication messages 
 BR-03 | Incident management | Record, investigate and track faults 
 BR-04 | Session monitoring | Review successful and failed sessions 
 BR-05 | Energy monitoring | Analyse energy delivered in kWh 
 BR-06 | Smart charging | Apply charging profiles and power limits 
 BR-07 | Performance reporting | Monitor network and energy KPIs 
 BR-08 | Operational handover | Document procedures and responsibilities 

### 4. Non-Functional Requirements

- Use open-source or free-first technologies.
- Keep the solution modular and scalable.
- Protect operational data and access credentials.
- Maintain clear incident and testing records.
- Support OCPP 2.0.1 workflows.
- Document technical limitations and assumptions.

### 5. Performance Indicators

1EV CHARGING NETWORK OPERATIONS — KEY PERFORMANCE INDICATORS (KPIs)
2	Operational Excellence & Performance Benchmarks | EV Charging Infrastructure
3				
4	KPI	Measurement / Formula	Target / Benchmark	Operational Category
5	Charger availability	Available time / monitored time	≥ 98.5% Uptime	Reliability & Uptime
6	Session success rate	Successful sessions / total sessions	≥ 97.0% Completion	Service Quality
7	Energy delivered	Total kWh	Month-over-Month Growth	Utilization & Output
8	Incident resolution time	Time between reporting and resolution	< 2 Hours (Critical) / < 24 Hours (Standard)	Maintenance & SLA
9	Peak demand	Maximum measured kW	Monitored vs. Grid Capacity	Grid & Load Management
10	Charger fault rate	Fault events / monitored chargers	< 1.5% Monthly	Hardware Health





### 6. Project Scope

**Included:** Virtual chargers, OCPP monitoring, simulated incidents, energy analysis, smart charging exercises and management reporting.

**Excluded:** Commercial production deployment, live customer billing, physical charger installation and connection to an actual electricity distribution network.

### 7. Acceptance Criteria

The project will be considered demonstrated when:

- A virtual charger successfully communicates with the CSMS.
- Charger status and communication events can be inspected.
- At least three incident scenarios are tested and documented.
- Charging session and energy data can be analysed.
- A smart charging profile is configured and tested.
- Operational KPIs are presented in a management dashboard.
- Test evidence and operational documentation are available.

### 8. Stakeholders

| Stakeholder | Responsibility |

| CPO Operations Manager | Network performance and service availability |
| Technical Support Engineer | Charger troubleshooting |
| Energy Manager | Energy optimisation and demand |
| Project Manager | Delivery, risks and coordination |
| CPMS Provider | Charging platform and integrations |

### 9. Assumptions

The initial network is simulated. All charger counts, operational events and business scenarios are illustrative and will be clearly identified as such.
