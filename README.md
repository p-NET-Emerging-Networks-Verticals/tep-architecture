# TEP architecture

**TEP (Telco Exposure & Programmability)** exposes a 5G core to applications through
standard [CAMARA](https://camaraproject.org/) APIs, without tying those APIs to any one core.

It does this with one contract in the middle, the **TEP API**:

- **Above it**, the CAMARA services translate CAMARA requests into TEP calls. They know nothing
  about the core.
- **Below it**, each 5G core has an **element manager** that serves the TEP API from that
  core's own data and network functions.

Swapping the core means deploying another element manager behind the same contract. The
CAMARA services don't change.

## The picture

```mermaid
flowchart LR
    consumer["API consumers"]
    sink["Consumer's sink"]
    keycloak["Authorization server<br/>(Keycloak)"]

    subgraph camara["camara-tep: CAMARA services"]
        direction TB
        reads["reachability · roaming<br/>location verification<br/>SIM swap · device swap<br/>QoS profiles"]
        qod["quality-on-demand"]
    end
    redis[("Redis")]

    em["Element manager<br/>serves TEP"]

    subgraph core["5G core"]
        direction TB
        data[("Subscriber data")]
        nfs["Network functions<br/>UE state, PDU sessions"]
        pcf["Policy control"]
    end

    consumer -- "CAMARA APIs<br/>OAuth2 token" --> camara
    keycloak -.->|issues tokens| consumer
    reads -- "TEP API 1.0.0" --> em
    qod --> em
    qod --- redis
    qod -- "CloudEvents" --> sink
    em --> data
    em --> nfs
    em --> pcf

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class qod,reads camaraApi
    class em tepApi
```

The [TEP contract](https://github.com/p-NET-Emerging-Networks-Verticals/tep-openapi) is an OpenAPI spec. Every
element manager's server and the CAMARA services' TEP client are generated from it, so the
two sides can't drift apart.

## Repositories

| Repository | Layer | What it holds |
|---|---|---|
| [tep-openapi](https://github.com/p-NET-Emerging-Networks-Verticals/tep-openapi) | Contract | The TEP API spec and the 3GPP AsSessionWithQoS bundle it references |
| [tep-architecture](https://github.com/p-NET-Emerging-Networks-Verticals/tep-architecture) | | These docs |
| [camara-tep](https://github.com/p-NET-Emerging-Networks-Verticals/camara-tep) | Northbound | The CAMARA services, their shared libraries, a chart per service and an umbrella chart |

Each implemented core adds its own southbound repositories (element manager, helpers and
deployment chart). They're listed on the core's page.

## CAMARA APIs

| CAMARA API | Version | Service | What it asks TEP |
|---|---|---|---|
| Device Reachability Status | v1.1.0 | `reachability` | `POST /subscriber/status` |
| Device Roaming Status | v1.1.0 | `roaming` | `POST /subscriber/status` (its `roaming`) |
| Device Location Verification | v3.0.0 | `locationverification` | `POST /subscriber/location`, then `/subscriber/status` to tell unknown from unlocatable |
| SIM Swap | v2.1.0 | `simswap` | `POST /subscriber/swaps` (its `latestSimChange`) |
| Device Swap | v1.1.0 | `deviceswap` | `POST /subscriber/swaps` (its `latestDeviceChange`) |
| QoS Profiles | v1.1.0 | `qosprofiles` | `GET /quality-profile`, `GET /quality-profile/{name}` |
| Quality-On-Demand | v1.1.0 | `qualityondemand` | Quality profiles, subscriber status, and 3GPP AS sessions with QoS |

## Implemented cores

| Core | Element manager | CAMARA APIs | Details |
|---|---|---|---|
| Open5GS | [open5gs-em](https://github.com/p-NET-Emerging-Networks-Verticals/open5gs-em) | All seven | [Open5GS implementation](docs/open5gs.md) |
| OpenAirInterface (OAI) | [oai-em](https://github.com/p-NET-Emerging-Networks-Verticals/oai-em) | All but SIM swap and device swap | [OpenAirInterface implementation](docs/oai.md) |
| free5GC | [free5gc-em](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-em) | Reachability, roaming, location verification | [free5GC implementation](docs/free5gc.md) |

Tested end to end on Open5GS 2.8 with an Amarisoft Callbox and commercial 5G SA phones: see
[Tested with](docs/open5gs.md#tested-with). On free5GC v4.3.0, the three supported APIs run with a real gNB and
commercial phones.

free5GC can't support the other four today. Its PCF and SMF can't give a UE requested QoS, and it exposes no
record of device changes. [Which CAMARA APIs free5GC can support](docs/free5gc.md#which-camara-apis-free5gc-can-support)
checks each API against free5GC's code, and says what each missing one would take.

OAI can't support SIM swap and device swap, because it exposes no record of device changes: see
[Which CAMARA APIs OAI can support](docs/oai.md#which-camara-apis-oai-can-support).

To add a core, see [Adding another core](docs/element-managers.md#adding-another-core).

## Read more

| Document | About |
|---|---|
| [TEP contract](docs/tep-contract.md) | What the TEP API offers, its conventions, and how the spec is kept and versioned |
| [CAMARA services](docs/camara-services.md) | How a CAMARA request becomes TEP calls: security, Quality-On-Demand, correlation and logging |
| [Element managers](docs/element-managers.md) | What a core must provide to serve TEP, and adding another core |
| [Open5GS implementation](docs/open5gs.md) | How open5gs-em answers TEP from Open5GS, and QoS on Open5GS |
| [OpenAirInterface implementation](docs/oai.md) | How oai-em answers TEP from OAI, QoS on OAI, and which CAMARA APIs OAI can support |
| [free5GC implementation](docs/free5gc.md) | How free5gc-em answers TEP from free5GC, and which CAMARA APIs free5GC can support |
| [Deployment](docs/deployment.md) | Charts, images, releases, and the trust boundaries in a cluster |
| [Design decisions](docs/decisions.md) | The choices behind this architecture |

## Deploying

| Core | Guide | For |
|---|---|---|
| Open5GS | [Deploying the Open5GS demo](docs/deploy-demo-open5gs.md) | Trying TEP end to end on an empty cluster: Open5GS, its UPF, TEP and all seven CAMARA APIs as one Helm release |
| | [Adding to an existing Open5GS](docs/deploy-existing-open5gs.md) | An Open5GS (2.8.0 or later) you already run: TEP, the swap recorder and the CAMARA APIs next to it |
| OpenAirInterface | [Deploying the OAI demo](docs/deploy-demo-oai.md) | Trying TEP end to end on one VM with a real gNB: OAI, TEP and the five CAMARA APIs OAI supports, with Docker Compose |
| | [Adding to an existing OAI core](docs/deploy-existing-oai.md) | An OAI core you already run, on Kubernetes or with Docker Compose: TEP and up to five CAMARA APIs next to it |
| free5GC | [Deploying the free5GC demo](docs/deploy-demo-free5gc.md) | Trying TEP end to end on one VM with a real gNB: free5GC, TEP and the three CAMARA APIs free5GC supports, with Docker Compose |
| | [Adding to an existing free5GC](docs/deploy-existing-free5gc.md) | A free5GC (v4.3.0) you already run, on Kubernetes or with Docker Compose: TEP and the three CAMARA APIs next to it |

These docs are also published as a site: <https://p-net-emerging-networks-verticals.github.io/tep-architecture/>.

## License

Copyright 2026 P-NET New Generation Emerging Networks & Verticals Private Company.

Licensed under the [Apache License, Version 2.0](LICENSE). You may use, modify and redistribute this work, provided you keep the copyright and license notices and include the [NOTICE](NOTICE) file in what you distribute.
