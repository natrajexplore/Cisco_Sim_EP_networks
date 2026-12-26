# netsim visual lab

![Python](https://img.shields.io/badge/python-3.10%2B-blue?logo=python&logoColor=white)
![tests](https://img.shields.io/badge/tests-38-brightgreen)
![scenarios](https://img.shields.io/badge/scenarios-6-2a9d8f)
![mode](https://img.shields.io/badge/offline-replay%20%7C%20record%20%7C%20live-informational)
![dashboard](https://img.shields.io/badge/dashboard-2D%20%7C%203D%20topology-6f42c1)
![Cisco DevNet](https://img.shields.io/badge/Cisco%20DevNet-always--on%20sandboxes-1BA0D7?logo=cisco&logoColor=white)

A **lightweight** framework for exploring enterprise network architecture — in
an interactive **2D / 3D topology view** — and simulating real-world **Cisco
ISE / NAC, wireless and Catalyst Center** scenarios. No Cisco Modeling Labs, no
controller VMs; it runs on a laptop with **8 GB RAM**.

It drives the **free Cisco DevNet always-on sandboxes** (real Catalyst Center, real
ISE — no VPN, no reservation) over the internet, **records every response**, and
**replays them offline** so the same scenarios run deterministically with no
connectivity and near-zero resource use.

```
CLI ~120 MB RAM   ·   dashboard ~200 MB   ·   no Docker   ·   no GPU
```

![netsim visual lab dashboard](docs/images/dashboard-overview.png)

## Contents

- [Highlights](#highlights)
- [Scenarios](#scenarios)
- [Quick start](#quick-start)
- [CLI reference](#cli-reference)
- [Dashboard](#dashboard)
  - [Quality overview](#quality-overview)
  - [3D topology](#3d-topology)
  - [Device access](#device-access)
  - [How health is scored](#how-health-is-scored)
  - [JSON API](#json-api)
- [Topology model](#topology-model)
- [Optional: Catalyst 9800 WLC source](#optional-catalyst-9800-wlc-source)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)

## Highlights

- **Real controllers, zero VMs.** Calls the real Catalyst Center and ISE that
  Cisco DevNet hosts for free, instead of emulating 16–64 GB appliances.
- **Record once, replay forever.** Every HTTP exchange is saved as a vcrpy
  cassette, so runs work offline, in CI and on a plane.
- **Intent vs reality.** A YAML topology describes what the network *should*
  be; scenarios check the sandbox against it and against golden snapshots.
- **Switchport NAC auditing.** Host-mode, 802.1X/MAB order, closed/open mode,
  CoA, dACL and re-auth on NAC ports; PoE, trunk pruning and QoS trust on AP ports.
- **Visual dashboard.** Health KPIs, a tiered **3D topology** with animated
  traffic flows, and a device access drawer with SSH and troubleshooting
  commands for every device.

## Scenarios

| Scenario | Real-world mapping | Talks to |
|---|---|---|
| `wired_dot1x_mab` | Employee 802.1X + printer MAB: policy sets, authz profiles, dACLs, VLAN, SGT | ISE |
| `access_port_nac_validation` | Switchport config for NAC: host-mode, 802.1X/MAB, closed/open, CoA, dACL, periodic re-auth; AP ports: PoE, trunk, QoS trust | topology intent (+ Catalyst Center config cross-check) |
| `guest_wireless_onboarding` | Self-registered guest portal → CoA → internet-only access | ISE + Catalyst Center |
| `endpoint_profiling_posture` | Device profiling (device sensor) + posture compliance / quarantine | ISE |
| `catalyst_provisioning_assurance` | Site hierarchy, inventory, SWIM, network/client health, issues | Catalyst Center |
| `wireless_rf_exploration` | AP RF telemetry vs thresholds: interference, noise, air quality, coverage holes | Catalyst Center *(or Catalyst 9800 WLC)* |

Each run is compared to a **golden "expected output" snapshot** captured from the
real sandbox, so you see exactly where live behaviour drifts from the baseline.
Step-by-step stories and expected results for each scenario are in
[`docs/scenarios/README.md`](docs/scenarios/README.md).

## Quick start

**Linux / macOS**

```bash
python3 -m venv venv
venv/bin/pip install -r requirements.txt
venv/bin/pip install -e .
cp .env.example .env              # optional: adjust sandbox creds
venv/bin/netsim serve             # open http://127.0.0.1:8080
```

**Windows (PowerShell)**

```powershell
python -m venv venv
venv\Scripts\pip install -r requirements.txt
venv\Scripts\pip install -e .
copy .env.example .env            # optional: adjust sandbox creds
venv\Scripts\netsim serve         # open http://127.0.0.1:8080
```

Everything defaults to **replay** mode, so the first run needs no sandbox
account and no network (the browser still needs internet access to load the
graph libraries; see [Troubleshooting](#troubleshooting)).

## CLI reference

```bash
netsim topology validate                          # check the topology model
netsim topology show                              # tabular view of devices / endpoints
netsim topology diagram -f mermaid                # render the topology (mermaid | json, -o FILE)
netsim sandbox                                    # check DevNet sandbox reachability

netsim scenario list
netsim scenario run wired_dot1x_mab               # replay (offline, default)
netsim scenario run catalyst_provisioning_assurance --mode record   # hit the live sandbox + save cassette
netsim scenario run access_port_nac_validation -t topologies/my-site.yaml   # another topology
netsim snapshot save wired_dot1x_mab --mode replay                  # (re)bless the golden snapshot
netsim snapshot show wired_dot1x_mab

netsim runs                                       # run history (-n LIMIT)
netsim report <run-id>                            # regenerate the HTML report

netsim serve                                      # dashboard (--host, --port, --reload)
```

`netsim scenario run` exits non-zero when a step fails, so it can gate CI.

### Modes

| mode | network | use |
|---|---|---|
| `replay` *(default)* | none | offline, deterministic, CI |
| `record` | live | capture fresh cassettes + snapshots from the sandbox |
| `live` | live | no recording, always current |

## Dashboard

`netsim serve` starts a FastAPI single-page dashboard on
<http://127.0.0.1:8080>. It follows your OS light/dark theme and works down
to phone width.

### Quality overview

The KPI row at the top summarises the whole topology at a glance:

| Tile | What it shows |
|---|---|
| **Network health** | 0–100 ring (average of per-device scores) with its grade and validation errors / warnings |
| **Devices** | Device count, broken down by role |
| **Endpoints** | Endpoint count, plus SSIDs and links |
| **Compliant ports** | Switchports with no findings, as `passing / total` with a bar |
| **Findings** | Open switchport findings by severity: critical · warning · info |
| **Scenario pass rate** | Passing steps across the **latest** run of each scenario, and how many drift from their snapshot |

A **Needs attention** list under the device table ranks the least healthy
devices; click one to open it.

### 3D topology

Switch the topology panel between **2D** (vis-network) and **3D**
(3d-force-graph / three.js). The choice is remembered per browser.

![3D topology](docs/images/topology-3d.png)

In 3D, devices are stacked on horizontal tiers so the network hierarchy reads
top to bottom:

| Tier | Devices |
|---|---|
| Controllers | Catalyst Center, ISE |
| Core | core, border, firewall |
| Distribution / WLC | distribution switches, wireless LAN controllers |
| Access | access switches |
| Wireless edge | access points, SSIDs |
| Endpoints | laptops, printers, phones, IoT, guests |

Visual cues:

- **Shape:** switches are cylinders, controllers / WLCs / APs spheres, SSIDs
  octahedrons and endpoints cubes.
- **Links:** colored by kind (fiber, trunk, CAPWAP, endpoint auth, SSID
  broadcast, management). Thick lines are fiber/trunk uplinks.
- **Flows:** animated particles show CAPWAP tunnels, endpoint authentication
  and management traffic.
- **Halos:** an amber (warnings) or red (critical) ring marks devices with open
  findings.

| Control | Action |
|---|---|
| `color: role / health` | Color nodes by device role, or by health grade (good / fair / poor) |
| `find device…` | Jump the camera to a device or endpoint |
| `⟲ reset` | Fit the whole topology in view |
| `↻ rotate` | Slowly orbit the camera |
| `endpoints` | Show / hide endpoints and SSIDs to declutter |
| `flows` | Toggle the animated traffic particles |
| drag · scroll · right-drag | Orbit · zoom · pan |
| hover / click | Port and neighbor detail below the graph; click a device to fly to it and open it |

Colored by health, the problem devices stand out immediately:

![3D topology colored by health](docs/images/topology-3d-health.png)

### Device access

The **Device access** panel is a sortable, filterable inventory (by name, IP,
platform, site or role) showing each device's management IP, port and host
counts, and a health bar. Clicking a row, a graph node or a neighbor link opens
the device drawer:

<img src="docs/images/device-access-drawer.png" alt="Device access drawer" width="560">

The drawer contains:

- **Facts:** role, platform, management IP, site and WLC, with health and a
  finding count per severity.
- **Access:** a copy-ready `ssh admin@<mgmt-ip>` command (or a note that the
  device is reached through its controller), plus role-specific
  troubleshooting commands:

  | Role | Commands |
  |---|---|
  | access / distribution | `show access-session`, `show authentication sessions`, `show device-tracking database`, `show power inline`, `show cdp neighbors detail`, and `show access-session interface <port> details` for every NAC port |
  | WLC | `show ap summary`, `show wlan summary`, `show wireless client summary`, `show ap dot11 5ghz summary` |
  | core | `show ip route summary`, `show interfaces status`, `show cdp neighbors` |
  | AP | `show capwap client rcb`, `show dot11 wlan` |

- **Switchports:** interface, purpose (NAC / AP / uplink), auth mode and
  host-mode, methods and order, VLANs, CoA / re-auth / dACL, PoE / QoS trust,
  a verdict badge and every finding with its code and explanation.
- **Attached endpoints:** MAC, kind, port, auth method / identity, expected
  VLAN and SGT.
- **Neighbors:** local port, neighbor (clickable), remote port and link kind / VLAN.

### How health is scored

Every device starts at **100** and loses points for each finding the
switchport checker (`netsimlab/port_eval.py`) reports on its ports:

| Severity | Penalty | Example |
|---|---|---|
| critical | −25 | CoA disabled, NAC on a trunk, single-host with a voice VLAN |
| warning | −8 | open mode, multi-host, no re-auth, no dACL, PoE off on an AP port |
| info | 0 | MAB-only port, MAB-first order, no explicit trunk allowed-VLAN list |

| Grade | Score |
|---|---|
| good | ≥ 90 |
| fair | 70 – 89 |
| poor | < 70 |

The network health score is the average across devices. With the bundled
`campus-small` topology, `access-1` scores **68** (its printer port is
deliberately relaxed) and `access-2` **84** (its AP port has PoE off and no QoS
trust), for a network score of **95**.

### JSON API

The dashboard is a thin client over these endpoints, which you can also script
against (all `GET`; `?file=` picks another topology YAML where it applies):

| Endpoint | Returns |
|---|---|
| `/api/quality` | KPI summary: counts, port compliance, findings, health, scenario pass rate / drift, worst devices |
| `/api/devices` | Inventory: every device with ports, findings, endpoints, neighbors, health and tier |
| `/api/devices/{name}` | One device (404 if unknown) |
| `/api/topology` | Graph nodes / edges, Mermaid source and validation report |
| `/api/scenarios` | Scenario catalogue and whether each has a golden snapshot |
| `/api/scenario/{name}/stream?mode=` | Server-sent events: `step`, `result`, `comparison`, `done` |
| `/api/runs`, `/api/runs/{run_id}` | Run history and a stored run with its comparison |
| `/api/settings` | Effective mode, topology and controller URLs |

```bash
curl -s http://127.0.0.1:8080/api/quality | jq '{health, grade, findings}'
```

## Topology model

Topologies are plain YAML (`topologies/campus-small.yaml`): sites, devices,
SSIDs, endpoints, the **intended** NAC / RF policy, and `access_ports:` (the
intended switchport config). `netsim topology validate` checks structural
integrity; scenarios compare the sandbox against this intent.

```yaml
devices:
  - { name: access-1, role: access, platform: C9300-48P, mgmt_ip: 10.10.11.11,
      site: { area: Global, building: HQ, floor: Floor-1 } }
links:
  - { a: dist-1, b: access-1, kind: fiber,
      a_port: TenGigabitEthernet1/1/2, b_port: TenGigabitEthernet1/1/1 }
endpoints:
  - { name: floor1-printer, mac: 00:11:22:33:44:55, kind: printer,
      connects_to: access-1, port: GigabitEthernet1/0/20, auth_method: mab,
      expected_vlan: 30, expected_sgt: Printers }
access_ports:                      # optional: override the derived defaults
  - { switch: access-1, interface: GigabitEthernet1/0/20, purpose: nac,
      mode: open, host_mode: multi-host, methods: [mab], reauth: false }
```

NAC ports are auto-derived from endpoints that have a `port`, and AP / uplink
ports from links with `a_port` / `b_port` names. An explicit `access_ports:`
entry wins over the derived one for the same switch and interface. Device roles
are `core`, `distribution`, `access`, `border`, `wlc`, `ap`, `ise`,
`catalyst_center` and `firewall`.

## Optional: Catalyst 9800 WLC source

The wireless scenarios can pull real per-radio RF and WLAN state straight off a
**Catalyst 9800** over RESTCONF. It is off by default (no always-on 9800 sandbox
exists). Reserve the *Catalyst 9800 Wireless* DevNet sandbox, connect the VPN,
then:

```bash
export NETSIM_WLC_ENABLED=true
export NETSIM_WLC_BASE_URL=https://<wlc-mgmt-ip>
export NETSIM_WLC_USERNAME=... NETSIM_WLC_PASSWORD=...
netsim sandbox                                     # WLC row appears
netsim scenario run wireless_rf_exploration --mode record   # captures fixtures/wlc/
```

With it enabled, `wireless_rf_exploration` uses the 9800's `rrm-oper` /
`radio-oper` data (channel utilisation, noise, interference, air quality) instead
of the synthetic model, and `guest_wireless_onboarding` gains a guest-WLAN
existence/enable check. Disabled, both scenarios are unchanged.

## Configuration

Settings come from environment variables (or a `.env` file; start from
[`.env.example`](.env.example)). The defaults point at the public DevNet
always-on sandboxes.

| Variable | Default | Purpose |
|---|---|---|
| `NETSIM_MODE` | `replay` | `replay`, `record` or `live` |
| `NETSIM_TOPOLOGY` | `topologies/campus-small.yaml` | Topology the CLI and dashboard load |
| `NETSIM_DNAC_BASE_URL` / `_USERNAME` / `_PASSWORD` / `_VERSION` / `_VERIFY` | always-on sandbox | Catalyst Center connection |
| `NETSIM_ISE_BASE_URL` / `_USERNAME` / `_PASSWORD` / `_VERIFY` | always-on sandbox | ISE connection |
| `NETSIM_ISE_ERS_USERNAME` / `_ERS_PASSWORD` | always-on sandbox | ISE ERS API credentials |
| `NETSIM_WLC_ENABLED` | `false` | Turn on the Catalyst 9800 RESTCONF source |
| `NETSIM_WLC_BASE_URL` / `_USERNAME` / `_PASSWORD` / `_VERIFY` / `_TIMEOUT` | reservation values | Catalyst 9800 connection |

Never commit a `.env` with real credentials; it is git-ignored.

## Architecture

```mermaid
flowchart TD
    Y["topologies/*.yaml<br/>(intent)"] --> M["topology model<br/>pydantic + networkx + validation"]
    M --> I["inventory + health scoring<br/>port_eval findings per device"]
    M --> E["scenario engine<br/>steps() → StepResult stream"]
    E --> C1["Catalyst Center connector<br/>dnacentersdk"]
    E --> C2["ISE connector<br/>ciscoisesdk"]
    E --> C3["WLC connector (opt-in)<br/>RESTCONF"]
    C1 & C2 & C3 <--> V[("vcrpy cassettes<br/>record / replay")]
    V <-. live .-> S["DevNet sandboxes"]
    E --> R["ScenarioResult → deepdiff vs expected/*.json<br/>runs/&lt;id&gt;/ + HTML report"]
    R --> CLI["CLI (typer + rich)"]
    R --> W["Web dashboard<br/>FastAPI + SSE"]
    I --> W
    W --> U["SPA: KPIs · 2D vis-network · 3D 3d-force-graph · device drawer"]
```

More detail, including why it uses `custom_caller` and how cassettes stay
deterministic, is in [`docs/architecture.md`](docs/architecture.md);
[`docs/references.md`](docs/references.md) lists the DevNet sandboxes, SDKs and
repos used.

### Layout

```
netsimlab/
  topology/      models + loader + graph validation + mermaid/json export
                 + device inventory / health scoring (inventory.py)
  connectors/    dnacentersdk / ciscoisesdk / Catalyst 9800 RESTCONF wrappers
                 with record/replay (vcrpy)
  scenarios/     the 6 scenarios + registry
  nac_eval.py    local policy evaluator (no RADIUS server needed)
  port_eval.py   local switchport (NAC / AP / uplink) config checker
  expect/        deepdiff comparison to golden snapshots
  runner.py      execute + persist + compare
  report/        HTML report
  web/           FastAPI dashboard + SPA (quality KPIs, 2D/3D topology,
                 device access drawer, SSE runner, history)
fixtures/        vcrpy cassettes (committed, secrets scrubbed)
expected/        golden snapshots (committed)
topologies/      topology intent YAML
docs/            architecture, scenario guide, references, screenshots
tests/           pytest suite
```

## Testing

```bash
venv/bin/pip install pytest httpx      # httpx is needed for the API tests
venv/bin/python -m pytest              # whole suite
venv/bin/python -m pytest tests/test_inventory.py tests/test_topology.py   # fast, no fixtures
```

| Test module | Covers |
|---|---|
| `test_topology.py` | YAML loading, validation, MAC normalisation, diagram export, NAC policy evaluation |
| `test_port_eval.py` | Switchport NAC / AP / uplink rules |
| `test_inventory.py` | Device inventory, health scoring, quality summary, dashboard API |
| `test_wlc_connector.py` | Catalyst 9800 RESTCONF parsing |
| `test_scenarios_replay.py` | Every scenario replayed from cassettes and diffed against its golden snapshot |

If `test_scenarios_replay.py` reports `data-drift`, your installed SDK versions
differ from the ones the snapshots were recorded with. Re-bless them with
`netsim snapshot save <scenario> --mode replay` after checking the diff is
expected.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Topology panel is empty, or 3D says it needs three.js | The graph libraries load from cdnjs.cloudflare.com and cdn.jsdelivr.net. Allow those hosts, or open the dashboard from a machine with internet access. |
| 3D view is blank but 2D works | The browser has WebGL disabled. Enable hardware acceleration, or use the 2D view. |
| `netsim sandbox` shows a sandbox unreachable | The DevNet always-on hosts are occasionally down for maintenance; stay in `replay` mode meanwhile. |
| ISE calls return 401 in `record` / `live` | DevNet rotates the ISE credentials; copy the current ones from the sandbox page into `.env`. |
| Port 8080 is in use | `netsim serve --port 8090` |

## Roadmap

Not in v1: packet-level emulation (no containerlab / CML). The connector and
scenario layers leave hooks for a future opt-in `--mode emulate` that adds an
FRR / Cisco IOL access layer doing real 802.1X.
