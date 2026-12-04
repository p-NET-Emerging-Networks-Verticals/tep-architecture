# Element managers

An element manager (EM) serves the Telco Exposure & Programmability (TEP) API for one 5G core. It answers every TEP operation
from that core's own data and network functions. Everything core-specific lives in the EM,
and nothing core-specific lives anywhere else.

## What a core must provide

| TEP needs | Why |
|---|---|
| Read and write subscribers (IMSI, MSISDN, K, OPc, AMF, slices and DNNs) | Subscriber provisioning |
| The UE's registration and connection state, serving PLMN, and PDU sessions with their addresses and QoS flows | `POST /subscriber/status`, and so reachability, roaming and QoD |
| The UE's current cell (NCGI) and when it was reported | `POST /subscriber/location` |
| A record of IMSI and IMEISV changes per MSISDN | `POST /subscriber/swaps` |
| Policy control that applies a QoS level to an application flow, keyed by a QoS reference that maps to a 5QI | AS sessions with QoS |
| Notifications when the network ends such a flow | QoD's `NETWORK_TERMINATED` |

A core that lacks one of these can still serve TEP. The operations that depend on it answer
501 Not Implemented, with a problem that says why, and the CAMARA APIs built on them aren't available on that
core. Those APIs shouldn't be deployed in front of it: the CAMARA services turn a TEP 5xx into `503 UNAVAILABLE`.

## Implemented cores

| Core | Element manager | TEP operations | CAMARA APIs | Details |
|---|---|---|---|---|
| Open5GS | [open5gs-em](https://github.com/p-NET-Emerging-Networks-Verticals/open5gs-em) | All | All seven | [Open5GS implementation](open5gs.md) |
| free5GC | [free5gc-em](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-em) | Subscribers, status, location, cells. Swaps, quality profiles and AS sessions with QoS answer 501. | Reachability, roaming, location verification | [free5GC implementation](free5gc.md) |
| OpenAirInterface (OAI) | [oai-em](https://github.com/p-NET-Emerging-Networks-Verticals/oai-em) | All but swaps, which answer 501 | All but SIM swap and device swap | [OpenAirInterface implementation](oai.md) |

How each core meets the table above:

| TEP needs | Open5GS | free5GC | OAI |
|---|---|---|---|
| Read and write subscribers | MongoDB, the WebUI's collection | MongoDB, the WebUI's documents | MySQL, the UDR's tables |
| UE state, serving PLMN, PDU sessions | AMF and SMF metrics servers (`/ue-info`, `/pdu-info`) | AMF and SMF OAM APIs, with an NRF token. No QoS flows. | AMF and SMF events, from when the EM subscribes. No QoS flows. |
| The UE's current cell | AMF `/ue-info` | AMF Namf_Location, for connected UEs only | AMF events, at registration and handover |
| IMSI and IMEISV changes | open5gs-swap-events | None. IMSI changes could be recorded; the IMEISV isn't exposed. | None: the IMEISV isn't exposed |
| QoS on an application flow | PCF Npcf_PolicyAuthorization with `qos_profiles` | None: the PCF ignores `qosReference`, and the SMF never signals the new flow to the UE or gNB | PCF Npcf_PolicyAuthorization with `qos_references` |
| Notifications when the network ends a flow | PCF app session termination | None | The SMF's PDU session release event. The PCF sends none. |

## Adding another core

1. **Check what the core can give.** For each row of [What a core must provide](#what-a-core-must-provide), find
   where the core keeps it and how an EM can reach it, in the core's code. Check that the core *acts* on what it
   accepts, not just that the API exists. free5GC's PCF accepts AS sessions, for example, but no QoS ever reaches
   the UE. [Which CAMARA APIs free5GC can support](free5gc.md#which-camara-apis-free5gc-can-support) is a worked
   example.
2. **Create the EM** in its own repository, e.g. `<core>-em`. Copy the two spec files from
   [tep-openapi](https://github.com/p-NET-Emerging-Networks-Verticals/tep-openapi) and generate the server
   from them.
3. **Map each operation** to the core's data and network functions, using
   [the Open5GS mapping](open5gs.md#where-each-answer-comes-from),
   [the free5GC mapping](free5gc.md#where-each-answer-comes-from) and
   [the OAI mapping](oai.md#where-each-answer-comes-from) as references. Operations the core can't support
   answer 501, with a problem that says why.
4. **Keep the conventions:** opaque subscriber ids, phone numbers only in bodies, the
   `x-correlator` echo, and RFC 9457 errors.
5. **Provide what the deployment needs:** quality profiles mapped to 5QIs in the core's
   policy control, and a swap recorder if the core keeps no history of IMSI and IMEI changes.
6. **Point the CAMARA services at it** through `TEP_BASE_URL` (the camara chart's
   `global.camara.tepBaseUrl`), and enable only the APIs the EM can serve. Nothing in camara-tep changes.
