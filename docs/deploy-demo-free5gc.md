# Deploying the free5GC demo

[free5gc-core-camara](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara) runs Telco Exposure & Programmability (TEP) end to end on
one VM with Docker Compose: free5GC v4.3.0, its TEP element manager free5gc-em, and the three CAMARA APIs free5GC
supports, behind one Swagger UI. It runs on a VM rather than Kubernetes because free5GC's UPF needs the gtp5g kernel
module, built for the host's own kernel.

```mermaid
flowchart LR
    gnb(["gNB"]) -- "N2: SCTP 38412" --> amf
    gnb -- "N3: GTP-U 2152" --> upf
    user(["You"]) -- "Swagger UI, CAMARA APIs (9090)<br/>TEP (8080), WebUI (5000)" --> camara

    subgraph vm["VM (Docker Compose)"]
        camara["CAMARA APIs<br/>reachability, roaming,<br/>location verification<br/>+ Swagger UI"]
        tep["free5gc-em<br/>(TEP)"]
        subgraph core["free5GC v4.3.0"]
            amf["AMF"]
            smf["SMF"]
            nrf["NRF"]
            nfs["AUSF, UDM, UDR, PCF,<br/>NSSF, CHF, NEF, WebUI"]
            mongo[("MongoDB")]
        end
        upf["UPF<br/>(gtp5g)"]
    end

    camara -- "TEP API" --> tep
    tep --> mongo
    tep --> nrf
    tep --> amf
    tep --> smf
    upf -- "PFCP" --> smf
    upf -- "N6, NAT" --> internet(["Internet"])

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class tep tepApi
```

The repository's [README](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara#readme) has every
setting, and its [TROUBLESHOOTING.md](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara/blob/main/TROUBLESHOOTING.md)
covers the gNB connection, the data path and connection drops.

There is no simulated radio: a real gNB connects to the AMF, and UEs attach through it. To add TEP and the CAMARA APIs
to a free5GC you already run, see [Adding to an existing free5GC](deploy-existing-free5gc.md) instead.

## Before you start

| You need | Why |
|---|---|
| A VM with Ubuntu 20.04, 22.04 or 24.04, x86-64, 2 vCPU, 4 GB RAM, 20 GB disk | The stack uses about 1.3 GB of RAM when idle |
| Root access, and kernel headers for the running kernel | To install Docker, and to build the **gtp5g** kernel module the UPF needs |
| Internet access | Packages, images and the gtp5g sources while installing, and UE traffic afterwards |
| A gNB that reaches the VM over IP | N2 (SCTP 38412) and N3 (UDP 2152) |
| SIMs whose PLMN, K and OPc you know | To add them as subscribers |

## 1. Prepare the host

Once per VM:

```bash
git clone https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara.git
cd free5gc-core-camara
chmod +x scripts/*.sh
sudo scripts/prepare-host.sh
```

It installs Docker and its compose plugin, builds **gtp5g v0.10.2** with DKMS (the v4.3.0 UPF needs one older than
0.10.3), loads `sctp` and `gtp5g` at every boot, and turns on IPv4 forwarding. It's safe to run again. Log out and in
again afterwards, to use Docker without `sudo`.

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
| `N2_IP`, `N3_IP` | `192.168.10.5` | The VM's addresses the gNB sends NGAP and GTP-U to. Empty: the address of the interface with the default route. |
| `N6_IF`, `N6_GW` | `ens7` | The interface UE traffic reaches the internet by. Empty: the host's default route. |
| `API_BIND_IP` | `10.0.0.5` | Where the WebUI, TEP and the CAMARA APIs are published. Default `0.0.0.0`. |

`configure.sh` checks the values, tests internet access, and renders the network functions' configuration from
`templates/`. Run it again after every change to `.env`.

On a VM with several networks, the host can have several default routes, and UEs then attach but get no data. Set
`N6_IF` to the interface with internet access, and run `sudo scripts/n6.sh install`: see the README's
[N6 section](https://github.com/p-NET-Emerging-Networks-Verticals/free5gc-core-camara#n6-internet-access-for-ues).

!!! warning
    TEP and the CAMARA APIs ask for no credentials, and TEP returns subscribers' K and OPc. Set `API_BIND_IP` to an
    address only trusted hosts reach, or firewall ports 5000, 2121, 2122, 8080 and 9090 to 9093.

## 3. Start

```bash
docker compose up -d
docker compose ps        # every service "Up", nrf "healthy"
```

The first start pulls a few GB of images.

## 4. Add subscribers

Add one subscriber per SIM through TEP, at `http://<host>:8080/tep-api/v1`, where `<host>` is `API_BIND_IP` or the
VM's address:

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
- `phoneNumber` is how the CAMARA APIs find the subscriber. free5GC stores it as digits only, without the `+`.
- A subscriber added through TEP shows in free5GC's WebUI on port 5000, and one added there shows in TEP. The WebUI
  (user `admin`, password `free5gc`: change it) also takes OP instead of OPc. Give a subscriber added there a phone
  number (GPSI), or the CAMARA APIs can't find it.

TEP's own Swagger UI is at `http://<host>:8080/`.

## 5. Connect a gNB

Point the gNB at the AMF:

- **NGAP:** `N2_IP`, port 38412, over SCTP.
- **PLMN, TAC and slice:** as in `.env`. The gNB takes the TAC as a number: `000064` is 100.
- **GTP-U:** the SMF tells the gNB to send user traffic to `N3_IP`, UDP 2152.

`docker logs -f amf` shows the gNB's NG Setup and every UE registration.

## 6. Register the cells

Location verification compares the UE's current cell with an area, so TEP has to know where each cell is:

```bash
curl -i -X POST http://<host>:8080/tep-api/v1/cell -H 'Content-Type: application/json' -d '{
    "name": "site-a-cell-1",
    "plmn": {"mcc": "001", "mnc": "01"},
    "nci": "000000010",
    "center": {"lat": 37.9838, "lon": 23.7275},
    "radius": 500
  }'
```

The `nci` is the 36-bit NR cell identity in nine hex digits. The simplest way to find it is to ask TEP where a
connected UE is: `POST /tep-api/v1/subscriber/location` with `{"phoneNumber": "..."}` answers the cell id,
`MCCMNC-nci`.

## 7. Try the CAMARA APIs

Swagger UI is at `http://<host>:9090/`, with the three APIs' specs. Tokens are off, so requests can be sent straight
from it, or with curl:

```bash
curl -s -X POST http://<host>:9090/device-reachability-status/v1/retrieve \
  -H 'Content-Type: application/json' -d '{"device": {"phoneNumber": "+306912345678"}}'
```

| To try | You need first |
|---|---|
| Reachability, roaming | A subscriber with a phone number; a UE attached for `reachable: true` |
| Location verification | The UE's cell registered (step 6), and the UE **connected**: free5GC gives no location for an idle UE, so the API answers `422 UNABLE_TO_LOCATE` until it sends data again ([why](free5gc.md#device-location-verification-supported-for-connected-ues)) |

SIM Swap, Device Swap, QoS Profiles and Quality-On-Demand aren't deployed: free5GC can't support them today, and they
would answer `503`. See [Which CAMARA APIs free5GC can support](free5gc.md#which-camara-apis-free5gc-can-support).

## Tokens

The demo runs the CAMARA APIs with `AUTH_ENABLED=false`. camara-tep's services support OAuth2, with Keycloak or
another authorization server: see camara-tep's
[README](https://github.com/p-NET-Emerging-Networks-Verticals/camara-tep#readme).

## Removing it

```bash
docker compose down -v          # -v also deletes MongoDB's volume, with every subscriber
sudo scripts/n6.sh uninstall    # only if you installed the N6 routing
```

gtp5g stays installed through DKMS: `sudo dkms remove gtp5g/0.10.2 --all` removes it.
