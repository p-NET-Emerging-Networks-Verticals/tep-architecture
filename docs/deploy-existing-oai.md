# Adding TEP and the CAMARA APIs to an existing OAI core

This guide adds Telco Exposure & Programmability (TEP) and the CAMARA APIs to an OpenAirInterface 5G core (OAI CN5G) you already run. No network function is
replaced: oai-em is added next to them. Quality-On-Demand also needs some settings in the core.

| Component | What it adds |
|---|---|
| oai-em | The TEP API, served from the core's database and the events of its AMF and SMF |
| The CAMARA APIs | Device Reachability Status, Device Roaming Status and Device Location Verification. With a PCF, also QoS Profiles and Quality-On-Demand. |

SIM Swap and Device Swap don't run on OAI, and would answer `503`: see
[Which CAMARA APIs OAI can support](oai.md#which-camara-apis-oai-can-support).

There are two ways to add it, depending on how your core runs:

- [On Kubernetes](#on-kubernetes), from Helm charts.
- [With Docker Compose](#with-docker-compose), e.g. next to
  [oai-cn5g-fed](https://github.com/openairinterface/oai-cn5g-fed)'s Compose files.

To try everything on an empty machine instead, see [Deploying the OAI demo](deploy-demo-oai.md).

```mermaid
flowchart LR
    consumer(["API consumers"]) --> camara

    camara["CAMARA APIs"]
    em["oai-em<br/>(TEP)"]

    subgraph existing["Your OAI core"]
        mysql[("MySQL")]
        amf["AMF"]
        smf["SMF"]
        pcf["PCF<br/>(for QoS)"]
    end

    camara -- "TEP API" --> em
    em -- "read/write" --> mysql
    em <-- "events" --> amf
    em <-- "events" --> smf
    em -- "Npcf_PolicyAuthorization" --> pcf

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class camara camaraApi
    class em tepApi
```

## What your OAI core must have

| Requirement | Why |
|---|---|
| Subscribers in **MySQL** (`oai_db`), through the UDR | TEP reads and writes them in the UDR's tables |
| `use_local_subscription_info: no` in the SMF | The SMF then uses the data networks TEP gives a subscriber |
| The **AMF and SMF** SBI reachable from TEP, and **TEP reachable from them** | TEP subscribes to their events, and they post the events back to it |
| For QoS Profiles and Quality-On-Demand: a **PCF**, and the [QoS settings](#qos-settings) below | The PCF applies the QoS of a session |

### A database user

TEP keeps its own tables in a schema named `tep`, on the same MySQL server. Give it a user for both:

```sql
CREATE USER 'oai-em'@'%' IDENTIFIED BY '<password>';
GRANT SELECT, INSERT, UPDATE, DELETE ON oai_db.* TO 'oai-em'@'%';
GRANT ALL PRIVILEGES ON tep.* TO 'oai-em'@'%';
```

### QoS settings

Skip this if you don't need QoS Profiles and Quality-On-Demand. In OAI's configuration file:

```yaml
http_version: 2                  # the PCF serves Npcf_PolicyAuthorization over HTTP/2 only

smf:
  support_features:
    use_local_pcc_rules: no      # take the rules from the PCF
  upfs:
    - host: <your UPF>
      config:
        enable_qers: yes         # send the UPF each flow's bit rates

upf:
  support_features:
    enable_qos: yes              # enforce them
```

oai-cn5g-fed's QoS setup (`docker-compose-basic-nrf-qos.yaml`) already has these. Then check the PCF's policy files:

1. **`qos_references`: one entry per quality profile**, with the profile's name, 5QI and rates. Use standardized 5QIs
   only, and no YAML anchors or aliases (`&x`, `*x`): the PCF exits on them. For example:

    ```yaml
    QOS_2:
      5qi: 2
      maxbrUl: "40 Mbps"
      maxbrDl: "40 Mbps"
      gbrUl: "10 Mbps"
      gbrDl: "10 Mbps"
      arp:
        priorityLevel: 8
        preemptCap: "NOT_PREEMPT"
        preemptVuln: "PREEMPTABLE"
      qnc: false
      averWindow: 2000
    ```

2. **`pcc_rules`: a high `precedence` on rules that match all traffic**, such as 65000. The lowest value wins, and the PCF
   gives Quality-On-Demand sessions 1000 and up. OAI's sample default rule, `non-gbr-rule-5qi-9`, has 24, so it takes all
   of a UE's traffic and the sessions have no effect.

Use recent `develop` images of the PCF and SMF: release v2.2.2 lacks fixes that Quality-On-Demand needs
([Versions](oai.md#versions)).

## On Kubernetes

### 1. Gather the addresses

Replace these placeholders with your own. `kubectl -n <ns> get svc` lists them:

| Placeholder | Example | |
|---|---|---|
| `<ns>` | `oai` | The namespace your core runs in |
| `<mysql>` | `mysql:3306` | The MySQL Service and port |
| `<amf>`, `<smf>` | `oai-amf:80`, `oai-smf:80` | Their SBI Services, with the port of `nfs.<nf>.sbi.port` in OAI's configuration |
| `<pcf>` | `oai-pcf:80` | The PCF's SBI Service and port, if you have one |

!!! note
    OAI's own `oai-5g-basic` chart has no PCF, and its SMF uses local rules. On that core, leave out QoS Profiles and
    Quality-On-Demand.

### 2. Install oai-em (TEP)

Create a Secret with the database user, in the core's namespace:

```bash
kubectl -n <ns> create secret generic oai-em-mysql \
  --from-literal=MYSQL_USER=oai-em --from-literal=MYSQL_PASSWORD='<password>'
```

Write `em-values.yaml`:

```yaml
mysql:
  uri: jdbc:mysql://<mysql>/oai_db
  existingSecret: oai-em-mysql
config:
  amfUrl: http://<amf>
  smfUrl: http://<smf>
  pcfBaseUrl: http://<pcf>/npcf-policyauthorization/v1   # leave out without a PCF
  httpVersion: 2                # your core's http_version
  servingPlmnIds: "00101"       # MCC + MNC of your core
# The subscribers' home PLMNs (MCC + MNC). A UE served by any other PLMN is roaming
homePlmns:
  - "00101"
# The quality profiles TEP offers; leave out without a PCF. Each must match its entry in the PCF's qos_references
qualityProfiles:
  - name: QOS_2
    fiveQi: 2
    description: GBR flow with 5QI 2
    status: ACTIVE
    maxUpstreamRate: { value: 40, unit: Mbps }
    maxDownstreamRate: { value: 40, unit: Mbps }
    targetMinUpstreamRate: { value: 10, unit: Mbps }
    targetMinDownstreamRate: { value: 10, unit: Mbps }
```

```bash
helm upgrade --install oai-em oci://registry-1.docker.io/pnetrepo/oai-em-chart --version 1.0.0 \
  -n <ns> -f em-values.yaml
kubectl -n <ns> rollout status deploy/oai-em
```

The pod is ready once it has subscribed to the AMF's and SMF's events. **UEs that were already attached are unknown to
TEP until they register again**, for example after airplane mode on and off.

TEP's address in the cluster is then `http://oai-em.<ns>:8080/tep-api/v1`. Check it answers:

```bash
kubectl -n <ns> port-forward svc/oai-em 8080 &
curl -s http://localhost:8080/tep-api/v1/subscriber
```

TEP has no authentication and returns subscriber credentials. Keep it ClusterIP, and restrict who reaches it, for example
with a NetworkPolicy allowing only the CAMARA namespace, the AMF and the SMF.

### 3. Install the CAMARA APIs

Write `camara-values.yaml`, enabling only the APIs your core supports. The camara chart has every API off by default:

```yaml
global:
  camara:
    tepBaseUrl: http://oai-em.<ns>:8080/tep-api/v1
    auth:
      enabled: false            # demo only; see below for tokens
reachability:
  enabled: true
roaming:
  enabled: true
locationverification:
  enabled: true
qosprofiles:
  enabled: true                 # false without a PCF
qualityondemand:
  enabled: true                 # false without a PCF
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
[README](https://github.com/p-NET-Emerging-Networks-Verticals/camara-tep/blob/main/charts/camara/README.md) covers every
option.

## With Docker Compose

This example fits oai-cn5g-fed's QoS setup, `docker-compose-basic-nrf-qos.yaml` on its `develop` branch: PLMN 208/95, and
the core's network `demo-oai-public-net`. Adjust the addresses, PLMN and network name to your own.

### 1. Write the two files

In a directory of their own, save the home PLMN and the quality profiles as `oai-em.yaml`. These two profiles are in
OAI's sample `qos_references`:

```yaml
tep:
  home-plmns:
    - "20895"
  quality-profiles:
    - name: OAI_QOS_GBR_VIDEO_1
      fiveQi: 2
      description: GBR video, 10 Mbps guaranteed, up to 15 Mbps
      status: ACTIVE
      maxUpstreamRate: { value: 15, unit: Mbps }
      maxDownstreamRate: { value: 15, unit: Mbps }
      targetMinUpstreamRate: { value: 10, unit: Mbps }
      targetMinDownstreamRate: { value: 10, unit: Mbps }
    - name: OAI_QOS_NON_GBR_DEFAULT
      fiveQi: 9
      description: Best effort, up to 25 Mbps up and 50 Mbps down
      status: ACTIVE
      maxUpstreamRate: { value: 25, unit: Mbps }
      maxDownstreamRate: { value: 50, unit: Mbps }
```

Save the services as `docker-compose.yaml` next to it. Only oai-em joins the core's network, at a fixed address that the
AMF and SMF send their events to:

```yaml
name: oai-tep

services:
  oai-em:
    image: pnetrepo/oai-em:v1.0.0
    environment:
      MYSQL_URI: jdbc:mysql://192.168.70.131:3306/oai_db
      MYSQL_USER: oai-em
      MYSQL_PASSWORD: <password>
      AMF_URL: http://192.168.70.132:8080
      SMF_URL: http://192.168.70.133:8080
      PCF_BASE_URL: http://192.168.70.139:8080/npcf-policyauthorization/v1
      NOTIFY_BASE_URL: http://192.168.70.150:8080      # this container, as the AMF and SMF reach it
      SERVING_PLMN_IDS: "20895"
      SPRING_CONFIG_IMPORT: file:/config/oai-em.yaml
      LOG_FORMAT: ""                       # plain-text logs; remove for ECS JSON
    volumes:
      - ./oai-em.yaml:/config/oai-em.yaml:ro
    networks:
      default:
      core:
        ipv4_address: 192.168.70.150       # any free address on the core's network
    ports:
      - "127.0.0.1:8080:8080"              # TEP and its Swagger UI: see the warning below
    healthcheck:                           # healthy once it has subscribed to the AMF's and SMF's events
      test: ["CMD", "bash", "-c", "exec 3<>/dev/tcp/127.0.0.1/8081 && printf 'GET /actuator/health/readiness HTTP/1.0\\r\\n\\r\\n' >&3 && grep -q '\"UP\"' <&3"]
      interval: 5s
      retries: 60

  camara-reachability:
    image: pnetrepo/reachability:v1.0.0
    environment: &camara-env
      TEP_BASE_URL: http://oai-em:8080/tep-api/v1
      SERVER_PORT: "8080"                  # each API's default port differs; one port for all keeps this simple
      MANAGEMENT_PORT: "8081"
      AUTH_ENABLED: "false"
      LOG_FORMAT: ""
    ports:
      - "9091:8080"                        # Device Reachability Status, with its Swagger UI

  camara-roaming:
    image: pnetrepo/roaming:v1.0.0
    environment: *camara-env
    ports:
      - "9092:8080"                        # Device Roaming Status

  camara-locationverification:
    image: pnetrepo/locationverification:v1.0.0
    environment: *camara-env
    ports:
      - "9093:8080"                        # Device Location Verification

  camara-qosprofiles:
    image: pnetrepo/qosprofiles:v1.0.0
    environment: *camara-env
    ports:
      - "9094:8080"                        # QoS Profiles

  camara-qualityondemand:
    image: pnetrepo/qualityondemand:v1.0.1
    environment:
      <<: *camara-env
      REDIS_HOST: camara-redis
      QOD_NOTIFICATION_DESTINATION: http://camara-qualityondemand:8080/tep-notifications
      QOD_API_ROOT: http://localhost:9095  # this API's address, as its consumers reach it
    ports:
      - "9095:8080"                        # Quality-On-Demand
    depends_on:
      - camara-redis

  camara-redis:                            # Quality-On-Demand's sessions
    image: redis:7.4-alpine

networks:
  core:
    name: demo-oai-public-net              # your core's Docker network
    external: true
```

### 2. Start them

With the core running, and before any UE attaches:

```bash
docker compose up -d
docker compose ps                          # wait for oai-em to be "healthy"
curl -s http://127.0.0.1:8080/tep-api/v1/subscriber
```

**UEs that were already attached are unknown to TEP until they register again.**

!!! warning
    TEP asks for no credentials and returns subscribers' K and OPc, so the example publishes it on `127.0.0.1` only. The
    CAMARA APIs also run without tokens here: publish them only on an address that trusted hosts reach. oai-core-camara
    shows a complete setup, with one Swagger UI for the five APIs.

## Check it end to end

1. **A subscriber with a phone number.** The CAMARA APIs find subscribers by it. Existing subscribers show in
   `GET /tep-api/v1/subscriber`; give one without a phone number its number with `PUT /tep-api/v1/subscriber/{id}`. New
   ones can be added through TEP, as in [Deploying the OAI demo](deploy-demo-oai.md#4-add-subscribers).
2. **Reachability.** With the UE attached, the reachability API answers `reachable: true` for its phone number. If it
   doesn't, register the UE again: it may have attached before oai-em subscribed.
3. **Location.** Register your cells in TEP, as in
   [Deploying the OAI demo](deploy-demo-oai.md#6-register-the-cells). Location verification then answers for an area.
4. **Quality-On-Demand.** Create a session for the attached UE, and check the new QoS flow in the SMF's log. The session
   can be `AVAILABLE` even if the SMF refused the flow ([why](oai.md#qos-on-oai)).

## Restarting the AMF or SMF

They keep TEP's event subscriptions in memory only. After restarting either, restart oai-em too, and register the UEs
again:

```bash
kubectl -n <ns> rollout restart deploy/oai-em     # on Kubernetes
docker compose restart oai-em                     # with Docker Compose
```

## Upgrading

oai-em and each CAMARA API are released on their own (see [Deployment](deployment.md#images-charts-and-releases)). Upgrade
one with the same `helm upgrade --install` command and a newer `--version`, or a newer image tag in
`docker-compose.yaml`. A change to the quality profiles needs the same change in the PCF's `qos_references`.
