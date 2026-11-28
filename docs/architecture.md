# Lab Architecture

## Chosen deployment

Use **standalone 5G (3GPP architecture option 2)** for the first working version: the simulated gNB connects to a 5G Core rather than using LTE/EPC as an anchor. This directly supports the assignment's Free5GC, UERANSIM, registration, PDU-session, and end-to-end traffic objectives.

```mermaid
flowchart LR
    UE["UE simulator"] -->|"NAS / N1"| GNB["gNB simulator"]
    GNB -->|"N2: NG-C, SCTP"| AMF["AMF"]
    GNB -->|"N3: NG-U, GTP-U"| UPF["UPF"]
    AMF --> SMF["SMF"]
    SMF -->|"N4"| UPF
    AMF --> AUSF["AUSF"]
    AMF --> UDM["UDM / UDR"]
    AMF --> NRF["NRF and other control-plane NFs"]
    SMF --> NRF
    UDM --> DB["MongoDB"]
    UPF --> DN["Lab data network"]
    PROM["Metrics collector (if required)"] --> GRAF["Grafana"]
```

## Functional responsibilities

| Component | Role in this project |
|---|---|
| UERANSIM UE | Simulates a subscriber device and initiates registration and PDU-session procedures. |
| UERANSIM gNB | Provides the simulated radio node and connects to the core over N2 and N3. |
| AMF | Terminates access/NAS signaling and handles registration and mobility management. |
| SMF | Establishes and manages PDU sessions, selects/controls the UPF, and allocates UE addresses. |
| UPF | Forwards user-plane traffic between the UE tunnel and the data network. |
| NRF, AUSF, UDM/UDR, PCF, NSSF and other Free5GC functions | Provide discovery, authentication, subscriber data, policy, and slice-related control-plane services as enabled by the selected release/configuration. |
| MongoDB | Stores subscriber/core data where required by the selected Free5GC deployment. |
| Grafana | Presents dashboards; it requires a compatible metrics source and does not collect metrics by itself. |
| Prometheus or another collector | Optional supporting component, to be selected after confirming which metrics the chosen core components expose. |

The initial configuration should use one PLMN, one tracking area, one slice, one DNN, one simulated gNB, and one UE. Add complexity only after the basic registration and data path are verified.

## Interfaces to validate

| Interface | Endpoints | Purpose | Validation evidence |
|---|---|---|---|
| N1 | UE ↔ AMF via gNB | NAS registration and session signaling | UE and AMF logs; decoded NAS signaling where available |
| N2 / NG-C | gNB ↔ AMF | RAN control plane; commonly SCTP-based | gNB association and AMF logs |
| N3 / NG-U | gNB ↔ UPF | User-plane tunnel; GTP-U over UDP | Tunnel state and lab-only packet capture |
| N4 | SMF ↔ UPF | Session and forwarding-rule control | SMF/UPF logs and session state |
| N6 | UPF ↔ data network | UE traffic to the data network | UE address, routing, and successful traffic test |

Use the addresses and ports from the selected Free5GC/UERANSIM release examples as the starting point. Do not assume container loopback addresses are reachable between services; all advertised N2/N3 and service addresses must be reachable on the intended Compose network.

## Parameters to decide before implementation

Record these in a local, untracked configuration before starting the deployment:

- Free5GC and UERANSIM release/tag (and image or source revisions).
- PLMN MCC/MNC and tracking-area code (TAC).
- gNB identifier and gNB N2/N3 addresses.
- AMF and UPF addresses reachable from the gNB.
- S-NSSAI (SST and, if used, SD), DNN, and UE address pool.
- Subscriber SUPI and authentication values; never commit real or reused credentials.
- Data-network subnet, gateway, and permitted test destinations.
- Host OS/kernel capabilities needed by the selected deployment (notably TUN, SCTP, routing, and container networking).

Use matching PLMN, slice, DNN, and subscriber settings on the core, gNB, and UE. Keep a sanitized `.env.example` or sample config in Git only if it contains no usable credentials.

## Monitoring design

Grafana is the visualization layer, not a metrics collector. First identify an available metrics endpoint/exporter in the selected Free5GC setup. Then configure a collector such as Prometheus to scrape those endpoints and connect Grafana to that data source. If no suitable metrics are exposed, document that limitation and monitor container health/resource use separately rather than presenting invented network counters.

## Scope boundaries

- **Initial lab:** Free5GC + UERANSIM + Docker Compose.
- **Later extension:** OAI and SDR only after the simulator workflow succeeds and radio/hardware requirements are understood.
- **Optional orchestration extension:** Kubernetes after the Compose network, configuration, and acceptance tests are stable.
- **Out of scope for the initial lab:** public mobile networks, production subscriber data, and unsupervised RF transmission.
