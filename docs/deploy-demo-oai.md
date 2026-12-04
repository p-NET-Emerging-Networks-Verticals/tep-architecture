# Deploying the OAI demo

[oai-core-camara](https://github.com/p-NET-Emerging-Networks-Verticals/oai-core-camara) runs Telco Exposure & Programmability (TEP) end to end on one VM with
Docker Compose: the OpenAirInterface 5G core (OAI), its TEP element manager oai-em, and the five CAMARA APIs OAI supports,
behind one Swagger UI.

```mermaid
flowchart LR
    gnb(["gNB"]) -- "N2: SCTP 38412" --> amf
    gnb -- "N3: GTP-U 2152" --> upf
    user(["You"]) -- "Swagger UI, CAMARA APIs (9090)<br/>TEP (8080)" --> camara

    subgraph vm["VM (Docker Compose)"]
        camara["CAMARA APIs<br/>reachability, roaming,<br/>location verification,<br/>QoS profiles, quality-on-demand<br/>+ Swagger UI"]
        tep["oai-em<br/>(TEP)"]
        subgraph core["OAI CN5G"]
            amf["AMF"]
            smf["SMF"]
            pcf["PCF"]
            nfs["NRF, AUSF, UDM, UDR"]
            mysql[("MySQL")]
        end
        upf["UPF<br/>(simple switch)"]
    end

    camara -- "TEP API" --> tep
    tep --> mysql
    tep <-- "events" --> amf
    tep <-- "events" --> smf
    tep -- "QoS" --> pcf
    upf -- "PFCP" --> smf
    upf -- "N6, NAT" --> internet(["Internet"])

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class tep tepApi
```

The repository's [README](https://github.com/p-NET-Emerging-Networks-Verticals/oai-core-camara#readme) has every setting,
and its [TROUBLESHOOTING.md](https://github.com/p-NET-Emerging-Networks-Verticals/oai-core-camara/blob/main/TROUBLESHOOTING.md)
covers the gNB connection, the data path, TEP's view of UEs, and QoS.

There is no simulated radio: a real gNB connects to the AMF, and UEs attach through it. To add TEP and the CAMARA APIs to
an OAI core you already run, see [Adding to an existing OAI core](deploy-existing-oai.md) instead.

## Before you start

| You need | Why |
|---|---|
| A VM with Ubuntu 22.04 or 24.04, x86-64, 4 vCPU, 8 GB RAM, 20 GB disk | Besides the core, it runs six Java services and MySQL |
| Root access | To install Docker, and to load the `sctp` and `tun` kernel modules. There's no kernel module to build. |
| Internet access | Packages and images while installing, and UE traffic afterwards |
| A gNB that reaches the VM over IP | N2 (SCTP 38412) and N3 (UDP 2152) |
| SIMs whose PLMN, K and OPc you know | To add them as subscribers |

## 1. Prepare the host

Once per VM:

```bash
git clone https://github.com/p-NET-Emerging-Networks-Verticals/oai-core-camara.git
cd oai-core-camara
chmod +x scripts/*.sh
sudo scripts/prepare-host.sh
```

It installs Docker and its compose plugin, loads `sctp` and `tun` at every boot, and turns on IPv4 forwarding. It's safe
to run again. Log out and in again afterwards, to use Docker without `sudo`.

## 2. Choose your settings

```bash
cp .env.example .env
nano .env
scripts/configure.sh
```

The settings you will usually change:

| Setting | Example | What it is |
|---|---|---|
| `MCC`, `MNC` | `001`, `01` | The PLMN: must match the gNB and the SIMs. It is also the home PLMN TEP compares with for roaming. |
| `TAC` | `000064` | Tracking area code, **3-byte hex**: `000064` is TAC 100 |
| `SST`, `DNN` | `1`, `internet` | The single slice (no SD) and the data network UEs use |
| `N2_IP`, `N3_IP` | `192.168.10.5` | The VM's own addresses the gNB sends NGAP and GTP-U to. Empty: the address of the interface with the default route. |
| `N6_IF`, `N6_GW` | `ens7` | The interface UE traffic reaches the internet by. Empty: the host's default route. |
| `API_BIND_IP` | `10.0.0.5` | Where TEP and the CAMARA APIs are published. Default `0.0.0.0`. |

`configure.sh` checks the values, tests internet access, generates the database passwords, and renders the configuration
from `templates/`. Run it again after every change to `.env`.

On a VM with several networks, the host can have several default routes, and UEs then attach but get no data. Set `N6_IF`
to the interface with internet access, and run `sudo scripts/n6.sh install`: see the README's
[N6 section](https://github.com/p-NET-Emerging-Networks-Verticals/oai-core-camara#n6-internet-access-for-ues).

!!! warning
    TEP and the CAMARA APIs ask for no credentials, and TEP returns subscribers' K and OPc. Set `API_BIND_IP` to an
    address only trusted hosts reach, or firewall ports 8080 and 9090 to 9095.

## 3. Start, before any UE attaches

```bash
docker compose up -d
docker compose ps        # every service "Up"; mysql and oai-em "healthy"
```

The first start pulls a few GB of images.

**Wait until `oai-em` is healthy before connecting the gNB.** TEP learns about UEs only from the core's events, and
`oai-em` is healthy once it has subscribed to them. If a UE attached earlier, turn its airplane mode on and off.

## 4. Add subscribers

OAI has no web UI, so subscribers are managed through TEP. Add one per SIM at `http://<host>:8080/tep-api/v1`, where
`<host>` is `API_BIND_IP` or the VM's address:

```bash
curl -i -X POST http://<host>:8080/tep-api/v1/subscriber -H 'Content-Type: application/json' -d '{
    "imsi": "001010000000001",
    "phoneNumber": "+306912345678",
    "permanentKeyValue": "8baf473f2f8fd09487cccbd7097c6862",
    "opcValue": "8e27b6af0e692e750f32667a3b14605d",
    "authenticationManagementField": "8000",
    "dataNetworks": [{"dnn": "internet", "sst": "1"}]
  }'
```

- The IMSI starts with `MCC` and `MNC` from `.env`. `dataNetworks` takes `DNN` and `SST` from it, without an `sd`.
- `phoneNumber` is how the CAMARA APIs find the subscriber.
- TEP takes OPc only. If your SIM provider gives OP, derive OPc from K and OP.

TEP's own Swagger UI is at `http://<host>:8080/`.

## 5. Connect a gNB

Point the gNB at the AMF:

- **NGAP:** `N2_IP`, port 38412, over SCTP.
- **PLMN, TAC and slice:** as in `.env`. The gNB takes the TAC as a number: `000064` is 100.
- **GTP-U:** the SMF tells the gNB to send user traffic to `N3_IP`, UDP 2152.

`docker logs -f oai-amf` shows the gNB's NG Setup and every UE registration.

## 6. Register the cells

Location verification compares the UE's cell with an area, so TEP has to know where each cell is:

```bash
curl -i -X POST http://<host>:8080/tep-api/v1/cell -H 'Content-Type: application/json' -d '{
    "name": "site-a-cell-1",
    "plmn": {"mcc": "001", "mnc": "01"},
    "nci": "000000010",
    "center": {"lat": 37.9838, "lon": 23.7275},
    "radius": 500
  }'
```

The `nci` is the 36-bit NR cell identity in nine hex digits. The simplest way to find it is to ask TEP where a registered
UE is: `POST /tep-api/v1/subscriber/location` with `{"phoneNumber": "..."}` answers the cell id, `MCCMNC-nci`.

## 7. Try the CAMARA APIs

Swagger UI is at `http://<host>:9090/`, with the five APIs' specs. Tokens are off, so requests can be sent straight from
it, or with curl:

```bash
# Is the device reachable?
curl -s -X POST http://<host>:9090/device-reachability-status/v1/retrieve \
  -H 'Content-Type: application/json' -d '{"device": {"phoneNumber": "+306912345678"}}'

# 10 minutes of QOS_2 for the device's traffic with 198.51.100.0/24
curl -s -X POST http://<host>:9090/quality-on-demand/v1/sessions \
  -H 'Content-Type: application/json' -d '{
    "device": {"phoneNumber": "+306912345678"},
    "applicationServer": {"ipv4Address": "198.51.100.0/24"},
    "qosProfile": "QOS_2",
    "duration": 600
  }'
```

| To try | You need first |
|---|---|
| Reachability, roaming | A subscriber with a phone number; a UE attached for `reachable: true` |
| Location verification | The UE registered, and its cell registered in TEP (step 6) |
| QoS profiles | Nothing: the demo's profiles are `QOS_1` to `QOS_8` and `QOS_69` |
| Quality-On-Demand | The UE attached with a data session |

If a Quality-On-Demand session is `AVAILABLE` but the traffic doesn't change, the core may have refused the QoS flow,
which OAI doesn't report back: check `docker logs oai-smf` ([why](oai.md#qos-on-oai)).

SIM Swap and Device Swap aren't deployed: OAI can't support them today, and they would answer `503`. See
[Which CAMARA APIs OAI can support](oai.md#which-camara-apis-oai-can-support).

## Changing the quality profiles

Each profile is in two files, which must agree on its name, 5QI and rates:

- `templates/oai-em.yaml`: what TEP offers.
- `config/pcf/qos_references/qos_references.yaml`: the QoS the PCF applies.

Then apply the change:

```bash
scripts/configure.sh        # refuses a profile whose name or 5QI the PCF doesn't have; it doesn't compare rates
docker compose up -d --force-recreate oai-em oai-pcf
```

## Restarting the AMF or SMF

Use `docker compose restart oai-amf` (or `oai-smf`). It restarts oai-em too, which then subscribes to their events again.
After a restart any other way, run `docker compose restart oai-em`.

## Tokens

The demo runs the CAMARA APIs with `AUTH_ENABLED=false`. camara-tep's services support OAuth2, with Keycloak or another
authorization server: see camara-tep's [README](https://github.com/p-NET-Emerging-Networks-Verticals/camara-tep#readme).

## Removing it

```bash
docker compose down -v          # -v also deletes the volumes, with every subscriber
sudo scripts/n6.sh uninstall    # only if you installed the N6 routing
```
