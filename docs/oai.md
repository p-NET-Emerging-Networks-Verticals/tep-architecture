# OpenAirInterface implementation

[OpenAirInterface](https://openairinterface.org/) CN5G (OAI) is the third core with a Telco Exposure & Programmability (TEP) element manager. Five of the
seven CAMARA APIs run on it, Quality-On-Demand included. This page covers what's specific to that core, and
[which CAMARA APIs OAI can support](#which-camara-apis-oai-can-support). What any core must provide is in
[Element managers](element-managers.md).

## The picture

```mermaid
flowchart LR
    camara["camara-tep<br/>CAMARA services"]

    em["oai-em<br/>serves TEP"]

    subgraph core["OAI 5G core"]
        direction TB
        mysql[("MySQL<br/>subscribers (oai_db),<br/>TEP's own tables (tep)")]
        amf["AMF<br/>Namf_EventExposure"]
        smf["SMF<br/>Nsmf_EventExposure"]
        pcf["PCF<br/>Npcf_PolicyAuthorization"]
    end

    camara -- "TEP API 1.0.0<br/>/tep-api/v1" --> em
    em -- "subscribers, cells,<br/>UE state, QoS sessions" --> mysql
    em <-- "registration, connection<br/>and location events" --> amf
    em <-- "PDU session events" --> smf
    em -- "app sessions" --> pcf

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class em tepApi
```

OAI can't be asked for a UE's current state. Instead, oai-em subscribes to the AMF's and SMF's events for every UE when
it starts, and keeps what they report. So **oai-em must be running before UEs attach**: it doesn't know a UE that
attached earlier until that UE registers again.

## Repositories

| Repository | What it holds |
|---|---|
| [oai-em](https://github.com/p-NET-Emerging-Networks-Verticals/oai-em) | The TEP API on OAI: one Spring Boot app, and a Helm chart for it |
| [oai-core-camara](https://github.com/p-NET-Emerging-Networks-Verticals/oai-core-camara) | The demo: the OAI core, oai-em and the five CAMARA APIs OAI supports, on one VM with Docker Compose |

- **oai-em** generates its server interfaces from the TEP spec, whose copy it keeps in
  `src/main/resources/static/openapi/`. Its only northbound entrypoint is `/tep-api/v1`. The AMF and SMF post their
  events to `/oai-notify`, which the chart's Ingress never exposes.
- **oai-core-camara** takes its network functions' configuration from OAI's own
  [oai-cn5g-fed](https://github.com/openairinterface/oai-cn5g-fed), reduced to what a real gNB uses. See
  [Deploying the OAI demo](deploy-demo-oai.md).

## Where each answer comes from

| TEP operation | OAI source |
|---|---|
| Subscribers | The UDR's tables in MySQL (`oai_db`). The subscriber id is oai-em's own, and stays the same through SIM swaps. |
| Status | The AMF's registration and connection events, and the SMF's PDU session events. `roaming` compares the serving PLMN with the configured home PLMNs. |
| Location | The NR cell in the AMF's last location event, plus the coverage area from TEP's own cells |
| Cells | TEP's own `cell` table |
| Quality profiles | The EM's configuration |
| AS sessions with QoS | PCF app sessions (Npcf_PolicyAuthorization), tracked in `qos_session` |
| Swaps | **501** |

### OAI-specific details

- **One slice per subscriber.** OAI keeps one slice for each subscriber and PLMN. TEP answers 400 when a subscriber's
  `dataNetworks` are in different slices.
- **Serving PLMN.** OAI stores most of a subscriber's data under the serving PLMN. oai-em writes it under every PLMN in
  `SERVING_PLMN_IDS`.
- **No QoS flows in the status.** The SMF's events don't report them, so TEP's PDU sessions have none on OAI.
- **Restarts.** The AMF and SMF keep event subscriptions in memory. oai-em checks both regularly and subscribes again
  when one comes back, but it can miss a quick restart. Restart oai-em after restarting either of them.
- **One replica.** Each replica would subscribe on its own, and events would reach several pods in any order. The chart
  runs one.

## Which CAMARA APIs OAI can support

| CAMARA API | TEP on OAI | Verdict | Limit, or what it would take |
|---|---|---|---|
| Device Reachability Status | Served | **Supported** | An idle UE still shows as connected |
| Device Roaming Status | Served | **Supported** | |
| Device Location Verification | Served | **Supported** | The cell is the one the UE last registered in or was handed over to |
| QoS Profiles | Served | **Supported** | |
| Quality-On-Demand | Served | **Supported** | The core can refuse a QoS flow without reporting it |
| SIM Swap | 501 | **Not served** | TEP reports both kinds of swap in one operation: see [below](#sim-swap-and-device-swap-not-served) |
| Device Swap | 501 | **Not feasible on stock OAI** | A change to OAI's AMF, so that it exposes the UE's IMEISV |

These verdicts come from reading OAI's code (`develop`, around v2.2). oai-em's
[OAI findings](https://github.com/p-NET-Emerging-Networks-Verticals/oai-em/blob/main/docs/oai-findings.md) has the source
references, and the OAI changes that would lift each limit.

### Reachability and location: what OAI reports, and when

- **Idle UEs.** When the gNB releases an inactive UE, OAI's AMF reports nothing. TEP keeps the UE as `CONNECTED` until
  it deregisters, or until the AMF finds it unreachable after about an hour. Device Reachability Status counts connected
  and idle UEs alike as reachable, so its answer is the same either way.
- **Phones that disappear.** A phone that loses coverage or power without deregistering shows as reachable until the AMF
  deregisters it, which takes over an hour.
- **Location.** The AMF reports a UE's cell at registration and at handover. A UE that moves while idle is still placed
  in its previous cell. Unlike on free5GC, an idle UE does have a location.

### SIM Swap and Device Swap: not served

OAI's AMF never exposes a UE's IMEISV, in its events or to the UDM, so a device change can't be detected. TEP reports SIM
and device swaps in one operation, `POST /subscriber/swaps`. An answer with the SIM half alone would read as "this device
never changed", which can be false. So oai-em answers 501 for both.

The CAMARA services turn that 501 into `503 UNAVAILABLE`. Don't deploy SIM Swap or Device Swap in front of oai-em.

## QoS on OAI

oai-em acts as a 3GPP NEF for the AsSessionWithQoS API, as [open5gs-em does](open5gs.md#qos-on-open5gs):

1. **qosReference to QoS.** The session's `qosReference`, a quality profile name, is passed to the PCF. The PCF takes the
   5QI, ARP and bit rates from the entry of that name in its `qos_references` files. TEP's quality profile only describes
   that QoS to clients, so **the two must agree**: same name, 5QI and rates.
2. **Standardized 5QIs only.** For any other 5QI, the PCF sends QoS characteristics that the SMF doesn't apply.
3. **Finding the UE.** The PCF finds the PDU session by the UE's IPv4 address. TEP first checks that the SMF reported a
   session with that address, and answers 400 otherwise.
4. **Enforcement.** The UPF enforces a flow's maximum bit rate. The guaranteed rate reaches the gNB, which decides
   whether it can honour it.
5. **Termination.** OAI's PCF notifies nobody when a session ends. oai-em ends the QoS session itself when the SMF reports
   the UE's PDU session released, and notifies the application server at `{notificationDestination}/notifications`.

**A session can be accepted but not applied.** The PCF can accept a session whose QoS flow the SMF then refuses, and
nothing reports that back. The CAMARA session shows `AVAILABLE` while the traffic is unchanged. The SMF's log shows the
refusal.

The core needs a few settings for any of this to take effect: see
[QoS settings](deploy-existing-oai.md#qos-settings). The demo has them all.

## Versions

| | |
|---|---|
| **OAI network functions** | The demo runs `develop` builds from late November 2026, pinned by digest. Release v2.2.2 lacks PCF and SMF fixes that Quality-On-Demand needs. |
| **`qos_references`** | In the sample policies of oai-cn5g-fed's `develop` branch, not its `master` |

## Deployment

There are two ways to run TEP on OAI:

- **The demo**, [oai-core-camara](deploy-demo-oai.md): the OAI core (AMF, SMF, UPF, NRF, AUSF, UDM, UDR, PCF, MySQL),
  oai-em, and the five supported CAMARA APIs behind one Swagger UI, with Docker Compose on one Ubuntu VM.
- **An existing OAI core**, on Kubernetes or with Docker Compose: oai-em and the CAMARA APIs are installed next to it. See
  [Adding to an existing OAI core](deploy-existing-oai.md).

```mermaid
flowchart TB
    subgraph vm["VM: oai-core-camara (Docker Compose)"]
        camara["CAMARA APIs<br/>+ Swagger UI"]
        em["oai-em (TEP)"]
        core["OAI NFs + MySQL"]
        upf["UPF (simple switch,<br/>host network)"]
    end

    gnb(["gNB"]) -- "N2: SCTP 38412" --> core
    gnb -- "N3: GTP-U 2152" --> upf
    camara -- "TEP, Docker network" --> em
    em <--> core
    upf -- PFCP --> core

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class em tepApi
```

In the demo, TEP (8080) and the CAMARA APIs (9090 to 9095) are published on `API_BIND_IP`. Neither asks for credentials,
and TEP returns K and OPc: keep `API_BIND_IP` on a management network.

### Releases

| Repository | Tag | Publishes |
|---|---|---|
| oai-em | `vX.Y.Z` | Image `pnetrepo/oai-em` and chart `pnetrepo/oai-em-chart` |
| oai-core-camara | | Nothing: it's cloned onto the VM. It pins the images in `docker-compose.yaml`, overridable in `.env`. |

Charts, releases and trust boundaries for the whole system are in [Deployment](deployment.md).
