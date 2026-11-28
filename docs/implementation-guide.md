# Step-by-Step Implementation Guide

Follow the milestones in order. Keep a short record of the exact versions, configuration decisions, commands, and evidence for each step; this makes failures reproducible and gives you material for the final report.

## 0. Prepare the host and lab boundary

1. Use a Linux host or VM supported by the selected Free5GC/UERANSIM release.
2. Install Docker Engine and the Docker Compose plugin.
3. Confirm that the host/kernel and Docker setup support the networking features required by the deployment, including TUN, SCTP, IP forwarding, and the required routes.
4. Keep the environment isolated on a private Docker network. Do not bridge the simulator to a public mobile network.
5. Create a local notes file for versions and parameters. Keep subscriber authentication values out of Git.

**Exit check:** Docker Compose works, required kernel/network capabilities are available, and you know where the lab's private network boundary is.

## 1. Choose and record compatible releases

1. Start from the official Free5GC and UERANSIM documentation/examples.
2. Choose a mutually compatible release or commit for each component; do not mix arbitrary `latest` images and source versions.
3. Record the Free5GC, UERANSIM, Docker, and host-kernel versions.
4. Identify which Free5GC functions, database, web console, and metrics endpoints are included in that release.
5. Keep the deployment reproducible by pinning image tags or source commits once selected.

**Exit check:** The chosen upstream examples describe a supported Free5GC/UERANSIM combination, and all required component versions are recorded.

## 2. Define the addressing and subscriber plan

Before editing deployment configs, fill in a table for:

| Setting | Your lab value |
|---|---|
| PLMN MCC / MNC | TBD |
| TAC | TBD |
| S-NSSAI SST / SD | TBD |
| DNN | TBD |
| gNB ID | TBD |
| AMF address reachable from gNB | TBD |
| UPF N3 address reachable from gNB | TBD |
| UE address pool | TBD |
| Lab data-network subnet and gateway | TBD |
| Test UE SUPI | TBD |

Use one consistent set of PLMN, TAC, slice, DNN, and subscriber settings across the core, gNB, and UE. Use only lab-generated credentials.

**Exit check:** No required address or subscriber parameter is contradictory or left ambiguous.

## 3. Deploy the 5G Core

1. Follow the selected Free5GC release's Compose/deployment instructions; keep upstream deployment files or a clearly documented, minimal adaptation rather than inventing service names and health checks.
2. Configure the required core network functions, subscriber database, and data network.
3. Start the core services and check container health and logs.
4. Confirm the network functions register/discover as expected (for example through the NRF and the release's documented status tools).
5. Add the test subscriber using the release's supported method and verify that its SUPI and authentication values match the UE configuration.

Useful generic checks (run from the directory containing the Compose file):

```sh
docker compose ps
docker compose logs --follow
```

**Exit check:** Core services are healthy, the subscriber exists, and the core-side configuration is recorded without committing secrets.

## 4. Connect UERANSIM

1. Put the gNB and core on networks where the configured N2 and N3 addresses are mutually reachable.
2. Configure the gNB with the matching PLMN, TAC, gNB ID, slice, and AMF endpoint.
3. Configure the UE with the matching PLMN, slice, DNN, SUPI, and authentication values.
4. Start the gNB first and verify its N2 association with the AMF.
5. Start the UE and inspect both UERANSIM and AMF logs for registration progress and the final registered state.
6. If registration fails, compare one field at a time: PLMN/TAC, slice, subscriber credentials, advertised addresses, and N2 reachability.

**Exit check:** The UE is registered and the logs show no unresolved authentication, PLMN, slice, or connectivity failure.

## 5. Establish and test a PDU session

1. Request a PDU session for the configured DNN and slice.
2. Confirm that the UE receives an address from the configured pool.
3. Verify that the UPF has the expected session/tunnel state.
4. Test traffic from the UE to a controlled destination on the lab data network. Start with the local lab gateway or a test container.
5. If traffic fails, check the UE route, UPF N6 connection, IP forwarding, firewall rules, and return route. Do not use a public destination as the first connectivity test.
6. Record the exact command, result, and relevant sanitized logs.

**Exit check:** A UE-originated test packet reaches the lab destination and receives a reply.

## 6. Inspect signaling and user-plane traffic

1. Capture only interfaces belonging to this isolated lab.
2. Use Wireshark to inspect the registration/session control path and the N3 GTP-U user-plane tunnel.
3. Correlate timestamps with UE, gNB, AMF, SMF, and UPF logs.
4. Save sanitized screenshots or short capture excerpts as evidence; redact subscriber identifiers and never publish authentication keys.
5. Document which protocol/interface each observation demonstrates.

**Exit check:** The report can distinguish control-plane registration/session signaling from tunneled user-plane traffic.

## 7. Add monitoring

1. Determine which metrics the chosen Free5GC release exposes and how they are scraped.
2. Deploy/configure a compatible metrics collector if needed; Grafana alone cannot scrape or generate metrics.
3. Add Grafana as a dashboard layer and configure its data source.
4. Build a small dashboard for metrics that actually exist, such as container resource use, component health, and exposed core counters.
5. Test the dashboard during UE registration and traffic generation; note any metrics that are unavailable.

**Exit check:** Grafana displays live data from a documented source, and the dashboard does not imply metrics that the stack does not expose.

## 8. Validate, document, and extend

Use this acceptance checklist:

- [ ] Core network functions start and remain healthy.
- [ ] The test UE registers successfully.
- [ ] A PDU session is established for the configured DNN/slice.
- [ ] UE traffic reaches a controlled lab data-network destination.
- [ ] N2/N3 observations are explained and tied to the correct interface.
- [ ] Grafana displays data from a working, documented metrics source.
- [ ] Versions, topology, sanitized configs, test commands, results, and known limitations are recorded.

Only after these checks pass, consider one extension at a time:

- **OAI/SDR:** document hardware, RF, and regulatory requirements first; do not transmit until authorized and configured for a controlled environment.
- **Kubernetes:** migrate the validated Compose services and networking design; do not start here because it adds orchestration complexity before the 5G path is proven.
- **Network slicing:** add a second slice/service requirement and verify its configuration and behavior end to end.

## Suggested final report structure

1. Objective and scope.
2. Option 2 architecture and component roles.
3. Host environment and pinned software versions.
4. Addressing, PLMN, slice, DNN, and sanitized subscriber configuration.
5. Core deployment and UERANSIM integration.
6. Registration, PDU-session, and traffic test results.
7. Wireshark observations for N2/N3.
8. Grafana data source, dashboard, and observed metrics.
9. Issues, fixes, limitations, and possible OAI/Kubernetes extensions.
