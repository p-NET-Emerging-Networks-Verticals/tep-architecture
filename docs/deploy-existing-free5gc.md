# Adding TEP and the CAMARA APIs to an existing free5GC

This guide adds Telco Exposure & Programmability (TEP) and the CAMARA APIs to a free5GC 5G core you already run. Nothing in the core is replaced:
free5gc-em is added next to it, and registers with its NRF as an AF, as free5GC's WebUI does.

| Component | What it adds |
|---|---|
| free5gc-em | The TEP API, served from the core's database and network functions |
| The CAMARA APIs | Device Reachability Status, Device Roaming Status and Device Location Verification, calling TEP |

Only those three CAMARA APIs run on free5GC. The others would answer `503`: see
[Which CAMARA APIs free5GC can support](free5gc.md#which-camara-apis-free5gc-can-support). Unlike on Open5GS, there's
no swap recorder to install, and no QoS settings to add to the PCF.

There are two ways to add it, depending on how your free5GC runs:

- [On Kubernetes](#on-kubernetes), e.g. from the [free5gc-helm](https://github.com/free5gc/free5gc-helm) charts: from
  Helm charts.
- [With Docker Compose](#with-docker-compose), e.g. from [free5gc-compose](https://github.com/free5gc/free5gc-compose):
  as more services in the same Compose project.

To try everything on an empty machine instead, see [Deploying the free5GC demo](deploy-demo-free5gc.md).

```mermaid
flowchart LR
    consumer(["API consumers"]) --> camara

    camara["CAMARA APIs<br/>reachability, roaming,<br/>location verification"]
    em["free5gc-em<br/>(TEP)"]

    subgraph existing["Your free5GC (v4.3.0)"]
        mongo[("MongoDB")]
        nrf["NRF"]
        amf["AMF<br/>namf-oam, namf-loc"]
        smf["SMF<br/>nsmf-oam"]
    end

    camara -- "TEP API" --> em
    em -- "read/write" --> mongo
    em -- "register as an AF,<br/>discovery, tokens" --> nrf
    em --> amf
    em --> smf

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class em tepApi
```

## What your free5GC must have

| Requirement | Why |
|---|---|
| **free5GC v4.3.0** | The version free5gc-em targets. On a later `main`, location also needs the NRF's `oauth: false`: see [Versions](free5gc.md#versions). |
| **Read and write access** to the free5GC database (`free5gc`) in MongoDB | TEP reads and writes subscribers in the documents the WebUI uses, and keeps its own `cells` there |
| The **NRF** reachable from TEP, on its SBI port (8000 by default) | TEP registers with it as an AF, finds the AMF and SMF through it, and gets OAuth2 tokens from it |
| `cert/af.pem` in the NRF's certificate directory | The NRF issues an AF's tokens with it. free5GC ships it. |
| The **AMF's** `namf-oam` and `namf-loc` services, and the **SMF's** `nsmf-oam`, in their `serviceNameList` | Status comes from the AMF's and SMF's OAM APIs, and location from Namf_Location. free5GC's sample configurations list all three. |
| The AMF's and SMF's **registered addresses** reachable from TEP | The NRF answers discovery with the address each NF registered (`registerIPv4`). If TEP can't reach those, give it `AMF_URL` and `SMF_URL` instead. |

TEP's settings come from your core's configuration:

| Setting | Where it comes from |
|---|---|
| Serving PLMN (`SERVING_PLMN_ID`) | MCC + MNC that subscribers are stored under, as in the AMF's `servedGuamiList`, e.g. `20893` |
| Home PLMNs (`TEP_HOMEPLMNS`) | Your subscribers' home PLMNs, MCC + MNC. A UE served by any other PLMN is roaming. |
| NF instance id (`NF_INSTANCE_ID`) | A UUID v4 you generate once, e.g. `cat /proc/sys/kernel/random/uuid`. A fixed id makes restarts reuse one NRF profile instead of leaving stale ones behind. |

## On Kubernetes

### 1. Gather the addresses

Replace these placeholders with your own. `kubectl -n <ns> get svc` lists them:

| Placeholder | Example (free5gc-helm) | |
|---|---|---|
| `<ns>` | `free5gc` | The namespace your free5GC runs in |
| `<mongodb-uri>` | `mongodb://mongodb:27017/free5gc` | The free5GC database, with credentials if it has any |
| `<nrf-uri>` | `http://nrf-nnrf:8000` | The NRF's SBI Service and port |

The free5gc-em chart's defaults are the free5gc-helm values above.

### 2. Install free5gc-em (TEP)

Install it in the core's namespace, so it reaches the NRF, AMF and SMF by the names they registered with. Write
`em-values.yaml`:

```yaml
mongodb:
  uri: <mongodb-uri>            # or existingSecret: a Secret with a MONGODB_URI key
nrf:
  uri: <nrf-uri>
  nfInstanceId: ""              # empty: each pod registers with a new id at every start
config:
  servingPlmnId: "20893"        # the PLMN new subscribers are stored under
  amfUrl: ""                    # empty: found through the NRF
  smfUrl: ""
homePlmns:
  - "20893"
```

```bash
helm upgrade --install free5gc-em oci://registry-1.docker.io/pnetrepo/free5gc-em-chart --version 1.0.0 \
  -n <ns> -f em-values.yaml
```

The chart runs two replicas, and each pod registers with the NRF as an AF of its own. TEP's address in the cluster
is then `http://free5gc-em.<ns>:8080/tep-api/v1`. Check it answers:

```bash
kubectl -n <ns> port-forward svc/free5gc-em 8080 &
curl -s http://localhost:8080/tep-api/v1/subscriber
kubectl -n <ns> logs deploy/free5gc-em | grep -i nrf     # the registration with the NRF
```

Until the NRF registration succeeds, status and location answer 500 naming the NRF. Subscribers and cells only need
MongoDB.

TEP has no authentication and returns subscriber credentials. Keep it ClusterIP, and restrict who reaches it, for
example with a NetworkPolicy allowing only the CAMARA namespace.

### 3. Install the CAMARA APIs

Write `camara-values.yaml`, enabling only the three APIs free5GC supports. The camara chart has every API off by
default:

```yaml
global:
  camara:
    tepBaseUrl: http://free5gc-em.<ns>:8080/tep-api/v1
    auth:
      enabled: false            # demo only; see below for tokens
reachability:
  enabled: true
roaming:
  enabled: true
locationverification:
  enabled: true
swaggerUi:
  service:
    type: NodePort              # or ingress.enabled and ingress.host
```

```bash
helm upgrade --install camara oci://registry-1.docker.io/pnetrepo/camara-chart --version 1.0.0 \
  -n camara --create-namespace -f camara-values.yaml
```

**Tokens.** For real use, turn `global.camara.auth.enabled` on, as in
[Adding to an existing Open5GS](deploy-existing-open5gs.md#4-install-the-camara-apis). The camara chart's
[README](https://github.com/p-NET-Emerging-Networks-Verticals/camara-tep/blob/main/charts/camara/README.md) covers
every option.

## With Docker Compose

Add free5gc-em and the three CAMARA APIs to your free5GC's Compose project, on the same network as the core. This
example fits free5gc-compose: its MongoDB service is `db`, its NRF is `nrf.free5gc.org:8000`, and its network is
`privnet`. Adjust those names to your file.

### 1. Add the services

Save this as `docker-compose.tep.yaml` next to your `docker-compose.yaml`:

```yaml
services:
  free5gc-em:
    container_name: free5gc-em
    image: pnetrepo/free5gc-em:v1.0.0
    environment:
      MONGODB_URI: mongodb://db:27017/free5gc
      NRF_URI: http://nrf.free5gc.org:8000
      REGISTER_ADDRESS: em.free5gc.org
      NF_INSTANCE_ID: <a UUID v4>          # fixed, so restarts reuse one NRF profile
      SERVING_PLMN_ID: "20893"
      TEP_HOMEPLMNS: "20893"
      LOG_FORMAT: ""                       # plain-text logs; remove for ECS JSON
    networks:
      privnet:
        aliases:
          - em.free5gc.org
    ports:
      - "127.0.0.1:8080:8080"              # TEP and its Swagger UI: see the warning below
    depends_on:
      - db
      - free5gc-nrf

  camara-reachability:
    image: pnetrepo/reachability:v1.0.0
    environment: &camara-env
      TEP_BASE_URL: http://em.free5gc.org:8080/tep-api/v1
      SERVER_PORT: "8080"                  # each API's default port differs; one port for all keeps this simple
      MANAGEMENT_PORT: "8081"
      AUTH_ENABLED: "false"
      LOG_FORMAT: ""
    networks:
      - privnet
    ports:
      - "9091:8080"                        # Device Reachability Status, with its Swagger UI
    depends_on:
      - free5gc-em

  camara-roaming:
    image: pnetrepo/roaming:v1.0.0
    environment: *camara-env
    networks:
      - privnet
    ports:
      - "9092:8080"                        # Device Roaming Status
    depends_on:
      - free5gc-em

  camara-locationverification:
    image: pnetrepo/locationverification:v1.0.0
    environment: *camara-env
    networks:
      - privnet
    ports:
      - "9093:8080"                        # Device Location Verification
    depends_on:
      - free5gc-em
```

### 2. Start them

From the directory of your `docker-compose.yaml`:

```bash
docker compose -f docker-compose.yaml -f docker-compose.tep.yaml up -d
docker logs free5gc-em 2>&1 | grep -i nrf          # the registration with the NRF
curl -s http://127.0.0.1:8080/tep-api/v1/subscriber
```

Use the same two `-f` files for every later `docker compose` command, or the core is started without TEP.

!!! warning
    TEP asks for no credentials and returns subscribers' K and OPc, so the example publishes it on `127.0.0.1` only.
    The CAMARA APIs also run without tokens here: publish them only on an address that trusted hosts reach.
    free5gc-core-camara shows a complete setup, with one Swagger UI for the three APIs.

## Check it end to end

1. **A subscriber with a phone number.** Subscribers added in the WebUI need a GPSI (`msisdn-...`), which the CAMARA
   APIs find them by. Existing subscribers show in `GET /tep-api/v1/subscriber`. New ones can be added through TEP,
   as in [Deploying the free5GC demo](deploy-demo-free5gc.md#4-add-subscribers).
2. **Reachability.** With the UE attached, the reachability API answers `reachable: true` for its phone number.
3. **Location.** Register your cells in TEP (`POST /tep-api/v1/cell`), as in
   [Deploying the free5GC demo](deploy-demo-free5gc.md#6-register-the-cells). With the UE connected, location verification answers
   `TRUE` or `FALSE` for an area. An idle UE gets `422 UNABLE_TO_LOCATE`
   ([why](free5gc.md#device-location-verification-supported-for-connected-ues)).

## Upgrading

free5gc-em and each CAMARA API are released on their own (see
[Deployment](deployment.md#images-charts-and-releases)). Upgrade one with the same `helm upgrade --install` command
and a newer `--version`, or a newer image tag in `docker-compose.tep.yaml`. Before upgrading free5GC itself past
v4.3.0, check [Versions](free5gc.md#versions).
