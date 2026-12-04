# free5GC implementation

[free5GC](https://free5gc.org/) is the second core with a Telco Exposure & Programmability (TEP) element manager. Three of the seven CAMARA APIs run on
it: Device Reachability Status, Device Roaming Status and Device Location Verification. This page covers what's
specific to that core, and [which CAMARA APIs free5GC can support](#which-camara-apis-free5gc-can-support), checked
against its code. What any core must provide is in [Element managers](element-managers.md).

## The picture

```mermaid
flowchart LR
    camara["camara-tep<br/>CAMARA services"]

    em["free5gc-em<br/>serves TEP"]

    subgraph core["free5GC 5G core"]
        direction TB
        mongo[("MongoDB<br/>subscribers")]
        nrf["NRF<br/>registration, discovery,<br/>OAuth2 tokens"]
        amf["AMF<br/>OAM, Namf_Location"]
        smf["SMF<br/>OAM"]
    end

    camara -- "TEP API 1.0.0<br/>/tep-api/v1" --> em
    em -- "subscriber documents,<br/>cells" --> mongo
    em -- "registers as an AF" --> nrf
    em -- "status, location" --> amf
    em -- "PDU sessions" --> smf

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class em tepApi
```

Unlike open5gs-em, free5gc-em is a network function of the core as far as free5GC is concerned. free5GC's AMF and
SMF check an OAuth2 token on their services by default, and the NRF only issues tokens to a registered network
function. So free5gc-em does what free5GC's WebUI does: it registers with the NRF as an AF, sends heartbeats, finds
the AMF and SMF through the NRF, and gets a token per service.

## Repositories

| Repository | What it holds |
|---|---|
| [free5gc-em](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-em) | The TEP API on free5GC: one Spring Boot app, and a Helm chart for it |
| [free5gc-core-camara](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara) | The demo: free5GC v4.3.0, free5gc-em and the three CAMARA APIs free5GC supports, on one VM with Docker Compose |

- **free5gc-em** is one Spring Boot app. Its server interfaces are generated from the TEP spec, whose copy it keeps
  in `src/main/resources/static/openapi/`. Its only northbound entrypoint is `/tep-api/v1`. It targets free5GC
  v4.3.0, and also works with free5GC's later `main` (see [Versions](#versions)).
- **free5gc-core-camara** is derived from [free5gc-compose](https://github.com/free5gc/free5gc-compose), reduced to
  what a real gNB uses. It runs on a VM rather than Kubernetes, because free5GC's UPF needs the gtp5g kernel module
  built for the host's own kernel. See [Deploying the free5GC demo](deploy-demo-free5gc.md).

There is no free5GC swap recorder and no separate UPF chart: neither is needed for the APIs free5GC supports today.

## Where each answer comes from

| TEP operation | free5GC source |
|---|---|
| Subscribers | The MongoDB documents free5GC's WebUI writes (`subscriptionData.*`, `policyData.ues.*`), written in the same shape. A subscriber made in either shows in the other. The subscriber id is the `_id` of its `amData` document. |
| Status | AMF OAM `registered-ue-context/{supi}` (CM state, tracking area, PDU sessions) and SMF OAM `ue-pdu-session-info/{smContextRef}` (each session's address). `roaming` compares the tracking area's PLMN with the configured home PLMNs. |
| Location | AMF Namf_Location `provide-loc-info`: the NR cell (NCGI) and its timestamp, plus the coverage area from TEP's own `cells` collection |
| Cells | TEP's own `cells` collection |
| Swaps | **501** |
| Quality profiles | **501** |
| AS sessions with QoS | **501** |

An operation free5GC can't support answers `501 Not Implemented`, with an RFC 9457 problem whose `detail` says why.
The reasons are in [Which CAMARA APIs free5GC can support](#which-camara-apis-free5gc-can-support).

**How a 501 reaches an API consumer.** The CAMARA services treat a TEP 5xx, 501 included, as the core being
unavailable: a CAMARA API whose TEP calls answer 501 answers `503 UNAVAILABLE`. That's why the free5GC demo doesn't
deploy SIM Swap, Device Swap, QoS Profiles or Quality-On-Demand. Don't deploy them in front of free5gc-em.

### free5GC-specific details

- **Phone numbers.** free5GC keeps the MSISDN as the GPSI `msisdn-<digits>`, without the `+`. Lookups take the
  number with or without it, and a subscriber's `phoneNumber` is answered without it.
- **Serving PLMN.** free5GC keys most of a subscriber's documents by the PLMN they're stored under. On TEP this is
  `extensions.servingPlmnId`, optional on create (the EM's `SERVING_PLMN_ID` by default) and always answered on read.
- **No QoS flows in the status.** The SMF's OAM API doesn't report a session's QoS flows, so TEP's PDU sessions have
  none on free5GC.
- **No transactions.** free5GC's MongoDB is usually a standalone server. A write that spans collections is ordered
  so that sending the same request again repairs an interrupted one.

## Which CAMARA APIs free5GC can support

For each CAMARA API, this checks what the API needs from the core against what free5GC's code offers. Where free5GC
falls short, it says what it would take.

**How this was checked.** Against the free5GC source at **v4.3.0** (NF tags v1.4.6; UDR v1.4.5, NEF v1.2.6), the
version the demo runs, and at free5GC **`main` as of 2026-11-30** (`v4.3.0-60-g5ab2b60`). The verdicts come from
reading the code, not from tests on a running core, except for the three APIs that are served: those run on the demo
with a real gNB and commercial phones. File paths below are relative to each network function's repository, e.g.
`pcf/` is [free5gc/pcf](https://github.com/free5gc/pcf).

### Summary

| CAMARA API | TEP on free5GC | Verdict | What it would take |
|---|---|---|---|
| Device Reachability Status | Served | **Supported** | |
| Device Roaming Status | Served | **Supported** | |
| Device Location Verification | Served | **Supported, for connected UEs** | For idle UEs: the last known cell from an AMF event subscription. Not built. |
| SIM Swap | 501 | **Feasible, not built** | A swap recorder over free5GC's subscriber identity data, as for Open5GS |
| Device Swap | 501 | **Not feasible on stock free5GC** | A change to free5GC's AMF so the UE's IMEISV reaches the database |
| QoS Profiles | 501 | **Blocked by Quality-On-Demand** | Follows Quality-On-Demand |
| Quality-On-Demand | 501 | **Not feasible on stock free5GC** | Network-initiated PDU session modification in free5GC's SMF, and `qosReference` in its PCF |

### Device Reachability Status: supported

| Needs | free5GC has |
|---|---|
| Whether the UE is registered, and connected or idle | AMF OAM `GET /namf-oam/v1/registered-ue-context/{supi}`: no context (404) means deregistered, otherwise `CmState` (`amf/internal/sbi/processor/oam.go`, `UEContext`) |
| Its PDU sessions and their DNNs | The same answer's `PduSessions`, and the SMF's OAM `ue-pdu-session-info/{smContextRef}` for each (`smf/internal/sbi/processor/oam.go`, `PDUSessionInfo`) |

Both are in v4.3.0 and `main`. The OAM service has no NF-type restriction on `main` either (`NAMF_OAM: nil` in
`amf/internal/context/service_policy.go`), so it keeps working with the NRF's OAuth2 on.

**Limit.** The reachability service reports `SMS` for a PDU session to the `ims` DNN. The demo configures only one
DNN (`internet` by default), so a reachable UE shows `DATA`.

### Device Roaming Status: supported

| Needs | free5GC has |
|---|---|
| The serving PLMN | The tracking area's MCC and MNC in the AMF's OAM `UEContext` |
| The home PLMNs | The EM's configuration, `tep.home-plmns` (`TEP_HOMEPLMNS`; the demo sets it to its own PLMN) |

**Limit.** As on any core, `roaming` is only `true` when a UE is served through a PLMN other than the home ones. On a
single-PLMN lab it's always `false`.

### Device Location Verification: supported, for connected UEs

| Needs | free5GC has |
|---|---|
| The UE's current cell and when it was reported | AMF Namf_Location `POST /namf-loc/v1/{ueContextId}/provide-loc-info` with `req5gsLoc`: the NCGI and `ueLocationTimestamp` (`amf/internal/sbi/processor/location_info.go`) |
| Where each cell is | TEP's `cells`, registered by the operator |

**Limit 1: idle UEs have no location.** `ProvideLocationInfoProcedure` answers 404 when `ue.GetAnType()` is empty, and
`GetAnType()` (`amf/internal/context/amf_ue.go`) is only set while the UE is CM-CONNECTED. The AMF still holds the
last known location (`ue.Location`); it just doesn't hand it out here. So a phone that has gone idle gets
`422 UNABLE_TO_LOCATE` until it sends data again. It's the same in v4.3.0 and `main`.

*What would lift it (not built, not tested):* the AMF's event exposure. An immediate `LOCATION_REPORT` on a
Namf_EventExposure subscription is filled from `ue.Location` with no CM-state check
(`amf/internal/sbi/processor/event_exposure.go`, `newAmfEventReport`), so it would give the last known cell and its
timestamp. That's what CAMARA's `lastLocationTime` describes. On v4.3.0, any NF type may subscribe. On `main`,
`namf-evts` is limited to the NEF, SMF, UDM, NWDAF, DCCF, LMF and GMLC, so an AF would go through the NEF's new
Monitoring Event API (`LOCATION_REPORTING`) instead.

**Limit 2: on `main`, location needs the NRF's OAuth2 off.** After v4.3.0, free5GC added
`amf/internal/context/service_policy.go`, which allows Namf_Location (`namf-loc`) only to a GMLC or UDM. With OAuth2
on (the NRF's default), the NRF refuses free5gc-em, an AF, a `namf-loc` token, and TEP's location answers 501 saying
so. It works with `oauth: false` in the NRF's configuration. The demo runs v4.3.0 with OAuth2 on, and isn't affected.

### SIM Swap: feasible, not built

| Needs | free5GC has |
|---|---|
| When the phone number last moved to another IMSI | No history. But `subscriptionData.identityData` maps each GPSI (`msisdn-<digits>`) to its `ueId` (`imsi-<IMSI>`), and both free5gc-em and the WebUI keep it current. |

Open5GS keeps no history either, and its answer is a swap recorder,
[open5gs-swap-events](open5gs.md#repositories). The same design fits free5GC: poll `subscriptionData.identityData`,
record when an MSISDN's `ueId` changes, and have free5gc-em answer `POST /subscriber/swaps` from that record. free5GC's
MongoDB is a standalone server (and the demo's is MongoDB 4.4), so polling is the right fit there too, with the same
trade-off: a change is recorded at most one poll interval late.

TEP's swaps response has `latestSimChange` and `latestDeviceChange` as separate fields, so free5gc-em can answer the
first and leave out the second.

**Effort:** small. A port of open5gs-swap-events to free5GC's collections, and the EM's swaps operation.

### Device Swap: not feasible on stock free5GC

| Needs | free5GC has |
|---|---|
| The UE's IMEISV (PEI) for each phone number, and when it changed | The AMF learns the PEI at registration, and passes it to the SMF and PCF. Nothing that free5gc-em can read reports it. |

Where the PEI could come from, and why it doesn't:

- **AMF OAM:** `UEContext` has no PEI (`amf/internal/sbi/processor/oam.go`).
- **The UDM, and so the database:** the AMF's UECM registration (`Amf3GppAccessRegistration`, in
  `amf/internal/sbi/consumer/udm_service.go`) doesn't set `pei`, so `subscriptionData.contextData.amf3gppAccess` never
  has one.
- **AMF event exposure:** no event report carries a PEI. `SUBSCRIPTION_ID_CHANGE`, the event closest to it, is in the
  report code but nothing triggers it.
- **SMF OAM:** `PDUSessionInfo` has no PEI.
- **NEF Monitoring Event** (on `main` only): `LOCATION_REPORTING`, `LOSS_OF_CONNECTIVITY` and `UE_REACHABILITY`. There's
  no `CHANGE_OF_IMSI_IMEI_ASSOCIATION`.

*What would make it feasible (not built, not tested):* a one-field change to free5GC's AMF, setting `Pei: ue.Pei` in
the `Amf3GppAccessRegistration` it sends the UDM. The UDM already stores that registration in the UDR, so the PEI would
land in `subscriptionData.contextData.amf3gppAccess`, and the swap recorder above could record IMEISV changes from it
too. This needs a patched AMF image, or the change accepted upstream.

### QoS Profiles: blocked by Quality-On-Demand

free5gc-em could serve a configured list of quality profiles, as open5gs-em does. But a profile exists to be named as
the `qosReference` of an AS session with QoS, and free5GC's PCF ignores `qosReference` (below). Listing profiles would
advertise QoS the core can't deliver, so the EM answers 501. If Quality-On-Demand becomes feasible, so does this.

### Quality-On-Demand: not feasible on stock free5GC

| Needs | free5GC has |
|---|---|
| A PCF that maps the session's `qosReference` to a 5QI, ARP and bit rates | A PCF with Npcf_PolicyAuthorization that ignores `qosReference` |
| An SMF that installs the new QoS flow at the UE (N1 QoS rules), the gNB (N2 QoS flow and DRB) and the UPF | An SMF that only reprograms the UPF |

**The PCF** (`pcf/internal/sbi/processor/policyauthorization.go`):

- It takes the 5QI from the media component's `medType` alone, through `MediaTypeTo5qiMap`
  (`pcf/internal/util/pcc_rule.go`): AUDIO to 1, VIDEO and APPLICATION to 2, anything else to 9.
- `qosReference` appears nowhere in the PCF.
- It fixes the ARP priority level at 8 (`CreateQosData(..., var5qi, 8)`, marked `TODO: use real arp`), ignoring
  `resPrio` and the pre-emption fields.
- It uses the requested bit rates only for a 5QI up to 4.

**The SMF:**

- On the PCF's policy update, `HandleSMPolicyUpdateNotify` (`smf/internal/sbi/processor/notifier.go`) applies the PCC
  rules and calls `ActivateUPFSession(smContext, nil)`: PFCP to the UPF only. On `main`, the new rule gets its own QFI
  with QERs at the UPF.
- The UE and the gNB are never told. `BuildGSMPDUSessionModificationCommand` (`smf/internal/context/gsm_build.go`) has
  no caller. The SMF sends a PDU Session Modification Command, and the N2 PDU Session Resource Modify Request Transfer,
  only in reply to a modification the UE requested (`PDUSessModReq` in `smf/internal/sbi/processor/pdu_session.go`).

So the UE gets no QoS rule, and the gNB no QoS flow or DRB. An AS session would report QoS the network doesn't give,
and free5gc-em answers 501 instead.

**The NEF** doesn't offer AsSessionWithQoS either: free5GC's NEF serves PFD management and traffic influence, and on
`main` also Monitoring Event.

*What would make it feasible:* changes to free5GC itself, not to TEP.

1. **SMF (large):** network-initiated PDU session modification on a policy update (TS 23.502, clause 4.3.3.2): an N1
   PDU Session Modification Command with the new QoS rules, and an N2 PDU Session Resource Modify Request with the new
   QoS flow, through Namf_Communication `N1N2MessageTransfer`.
2. **PCF (small):** map `qosReference` to a 5QI and ARP, as Open5GS's `qos_profiles` does, and use the requested ARP.

With both, free5gc-em could act as the NEF towards the PCF, as [open5gs-em does](open5gs.md#qos-on-open5gs), and
serve quality profiles too.

## Versions

| | free5GC v4.3.0 | free5GC `main` (after v4.3.0) |
|---|---|---|
| Subscribers | Yes | Yes: free5gc-em writes the documents in the forms both read |
| Status | Yes | Yes |
| Location | Yes, with the NRF's OAuth2 on | Only with the NRF's `oauth: false` ([Limit 2](#device-location-verification-supported-for-connected-ues)) |
| UPF kernel module | gtp5g v0.10.2 (the v4.3.0 UPF needs one older than 0.10.3) | As that UPF requires |

## Tested with

The three supported CAMARA APIs run on the demo, free5GC v4.3.0 with free5gc-em, with a real gNB and commercial 5G
standalone phones. The demo's settings, such as the SMF's usage-report threshold, come from running it that way: see
the demo's [TROUBLESHOOTING.md](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara/blob/main/TROUBLESHOOTING.md).

## Deployment

There are two ways to run TEP on free5GC:

- **The demo**, [free5gc-core-camara](deploy-demo-free5gc.md): free5GC v4.3.0 (AMF, SMF, UPF, NRF, AUSF, UDM,
  UDR, PCF, NSSF, CHF, NEF, WebUI, MongoDB), free5gc-em, and the reachability, roaming and location verification
  services behind one Swagger UI, with Docker Compose on one Ubuntu VM.
- **An existing free5GC** (v4.3.0), on Kubernetes (e.g. from free5gc-helm) or with Docker Compose (e.g. from
  free5gc-compose): free5gc-em and the three CAMARA APIs are installed next to it. free5gc-em registers with the
  core's NRF as an AF. See [Adding to an existing free5GC](deploy-existing-free5gc.md).

```mermaid
flowchart TB
    subgraph vm["VM: free5gc-core-camara (Docker Compose)"]
        camara["CAMARA APIs<br/>+ Swagger UI"]
        em["free5gc-em (TEP)"]
        core["free5GC NFs + MongoDB"]
        upf["UPF (gtp5g)"]
    end

    gnb(["gNB"]) -- "N2: SCTP 38412" --> core
    gnb -- "N3: GTP-U 2152" --> upf
    camara -- "TEP, Docker network" --> em
    em --> core
    upf -- PFCP --> core

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class em tepApi
```

In the demo, the gNB reaches the AMF (SCTP 38412) and UPF (UDP 2152) on the VM's N2 and N3 addresses. The WebUI (5000),
TEP (8080) and the CAMARA APIs (9090 to 9093) are published on `API_BIND_IP`. None of them except the WebUI asks for
credentials, and TEP returns K and OPc: keep `API_BIND_IP` on a management network.

### Releases

| Repository | Tag | Publishes |
|---|---|---|
| free5gc-em | `vX.Y.Z` | Image `pnetrepo/free5gc-em` and chart `pnetrepo/free5gc-em-chart` |
| free5gc-core-camara | | Nothing: it's cloned onto the VM. It pins the image tags in `docker-compose.yaml`, overridable in `.env`. |

Charts, releases and trust boundaries for the whole system are in [Deployment](deployment.md).
