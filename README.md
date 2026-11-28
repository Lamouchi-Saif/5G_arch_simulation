# 5G Standalone Lab

A reproducible lab project for connecting a simulated 5G radio access network to a 5G Core, validating UE registration and data sessions, inspecting signaling, and monitoring the deployment.

## Project scope

The first implementation targets **3GPP standalone architecture option 2**:

- **Core:** Free5GC
- **RAN and UEs:** UERANSIM
- **Deployment:** Docker Compose
- **Subscriber data:** MongoDB, as used by the selected Free5GC deployment
- **Monitoring:** Grafana, with a metrics data source such as Prometheus if the chosen components expose suitable metrics

OpenAirInterface (OAI), SDR hardware, and Kubernetes are optional extensions. They are deliberately deferred until the Compose-based Free5GC/UERANSIM lab works end to end.

## Architecture at a glance

```mermaid
flowchart LR
    UE["UERANSIM UE"] -->|"NAS / N1 via gNB"| GNB["UERANSIM gNB"]
    GNB -->|"N2 / NG-C (SCTP)"| AMF["AMF"]
    GNB -->|"N3 / NG-U (GTP-U)"| UPF["UPF"]
    AMF --> SMF["SMF"]
    SMF -->|"N4"| UPF
    AMF --> NRF["Other Free5GC control-plane functions"]
    SMF --> NRF
    UPF --> DN["Data Network (DN)"]
    AMF -.-> DB["MongoDB / subscriber data"]
    MON["Metrics source"] --> GRAF["Grafana"]
```

See [the architecture notes](docs/architecture.md) and [the implementation guide](docs/implementation-guide.md) for the interface roles, configuration checklist, milestones, and validation steps.

## Milestones

1. Select compatible Free5GC and UERANSIM versions and record the lab's addressing and subscriber parameters.
2. Deploy and verify the Free5GC core and its data store.
3. Connect the UERANSIM gNB and UE; verify UE registration.
4. Establish a PDU session and verify traffic to a lab data network.
5. Capture and analyze only the lab's N2/N3 signaling and user-plane traffic.
6. Add a metrics source and Grafana dashboards; document test results.
7. Consider OAI/SDR or Kubernetes only as an extension.

## Safety and configuration

Keep the lab on a private, isolated network. Do not connect it to a public mobile network or transmit with SDR equipment as part of the simulator-only milestones. Treat subscriber identifiers and authentication keys as secrets: use local, untracked configuration and sanitized examples in this repository.

## Repository layout

```text
.
├── README.md
└── docs/
    ├── architecture.md
    └── implementation-guide.md
```

The repository currently contains the project plan and architecture guide. Add deployment files only after the selected upstream versions and lab parameters are known, so committed configuration matches the tested environment.
