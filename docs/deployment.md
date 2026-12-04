# Deployment

Everything runs on Kubernetes, installed with Helm charts from Docker Hub
(`oci://registry-1.docker.io/pnetrepo`). Next to a 5G core, a deployment adds two things: the
core's element manager (with any helpers it needs), and the CAMARA APIs.

The exceptions are the free5GC and OAI demos, which run the same images with Docker Compose on one VM that a real gNB
connects to (see [below](#ways-to-deploy), and [why](decisions.md#the-free5gc-and-oai-demos-run-on-a-vm)).

```mermaid
flowchart TB
    internet(["API consumers"])

    subgraph rel_camara["camara chart"]
        ingress["Ingress<br/>one host: API paths, Swagger UI, Keycloak"]
        apis["CAMARA services<br/>(those enabled)"]
        kc["Keycloak"]
        redis[("Redis")]
    end

    subgraph rel_em["element manager charts"]
        em["Element manager"]
        helpers["EM helpers<br/>(e.g. swap recorder)"]
    end

    core["5G core NFs + data store"]
    ran(["RAN / user plane"]) --> core

    internet --> ingress
    ingress --> apis
    ingress --> kc
    apis --> redis
    apis -- "TEP, cluster-internal" --> em
    em --> core
    helpers --> core

    classDef camaraApi stroke:#098ff1,stroke-width:3px
    classDef tepApi stroke:#f07d00,stroke-width:3px
    class apis camaraApi
    class em,helpers tepApi
```

## The releases

| Release | Chart | What it deploys |
|---|---|---|
| CAMARA APIs | `oci://registry-1.docker.io/pnetrepo/camara-chart` | Any set of the seven services, each from its own released chart. Also one Ingress host, one Swagger UI with every enabled API's spec, and Keycloak and Redis when needed, in the release or external. |
| Element manager | `oci://registry-1.docker.io/pnetrepo/<core>-em-chart` | TEP for that core, pointed at the core's data store and network functions |
| EM helpers | One chart each, e.g. `<core>-swap-events-chart` | What the EM needs that the core lacks |

The camara chart reaches TEP through `global.camara.tepBaseUrl`. That URL is the only link
between the CAMARA APIs and the core side, and the only thing that changes when the core changes.

The quality profiles the EM serves must match the QoS configuration of the core's policy
control, so a profile name always maps to the 5QI it promises.

Every chart installs on any cluster with its defaults. A deployment sets its own addresses,
PLMNs, storage class, NodePorts and Ingress host in its values files.

## Ways to deploy

| | Core | For | Guide |
|---|---|---|---|
| The Open5GS demo | Open5GS | Trying TEP end to end on an empty cluster: one Helm release with Open5GS, its UPF, the EM, its helpers and all seven CAMARA APIs | [Deploying the Open5GS demo](deploy-demo-open5gs.md) |
| The free5GC demo | free5GC | Trying TEP end to end on one VM with a real gNB: Docker Compose with free5GC, the EM and the three CAMARA APIs free5GC supports | [Deploying the free5GC demo](deploy-demo-free5gc.md) |
| The OAI demo | OpenAirInterface | Trying TEP end to end on one VM with a real gNB: Docker Compose with OAI, the EM and the five CAMARA APIs OAI supports | [Deploying the OAI demo](deploy-demo-oai.md) |
| Next to an existing core | Open5GS | An Open5GS you already run: the EM, its helpers and the CAMARA APIs, each from its own chart | [Adding to an existing Open5GS](deploy-existing-open5gs.md) |
| Next to an existing core | free5GC | A free5GC you already run, on Kubernetes or with Docker Compose: the EM and three CAMARA APIs | [Adding to an existing free5GC](deploy-existing-free5gc.md) |
| Next to an existing core | OpenAirInterface | An OAI core you already run, on Kubernetes or with Docker Compose: the EM and up to five CAMARA APIs | [Adding to an existing OAI core](deploy-existing-oai.md) |

Only enable the CAMARA APIs the core's element manager can serve. The others would answer `503 UNAVAILABLE`.
Each core's specifics are on its page: [Open5GS](open5gs.md#deployment), [free5GC](free5gc.md#deployment),
[OpenAirInterface](oai.md#deployment).

## Images, charts and releases

Every component is versioned and released on its own, from a tag. GitHub Actions builds and
publishes it to Docker Hub (`pnetrepo`), and creates a GitHub Release with its notes:

| Repository | Tag | Publishes |
|---|---|---|
| camara-tep | `<service>-vX.Y.Z` | Image `pnetrepo/<service>` and chart `pnetrepo/<service>-chart` |
| camara-tep | `camara-vX.Y.Z` | Chart `pnetrepo/camara-chart`, which pins one released version of each service chart |
| An element manager or helper | `vX.Y.Z` | Image `pnetrepo/<component>` and chart `pnetrepo/<component>-chart` |
| A demo chart | `vX.Y.Z` | Chart `pnetrepo/<core>-core-camara`, which pins one version of each chart it combines |
| free5gc-core-camara, oai-core-camara | | Nothing: they're cloned onto the VM, and pin their images in `docker-compose.yaml` |

Upgrading a component in a deployment therefore takes one or two steps. Release the component,
then either upgrade its own release, or bump its pinned version in the umbrella chart (camara or
the demo) and release that.

## Trust boundaries

| Boundary | Protection |
|---|---|
| API consumers → CAMARA services | OAuth2 access tokens with the API's scope. Only the Ingress is exposed: API paths, spec files, Swagger UI and Keycloak. |
| Actuator (health, metrics) | Its own management port, which the Ingress never exposes |
| CAMARA services → TEP | **None.** TEP is cluster-internal and unauthenticated. It returns subscriber credentials, so it must never be exposed. |
| TEP → CAMARA QoD notifications | **None.** `/tep-notifications` is outside the Ingress's paths. |
| Element manager → core | Cluster-internal. The core's data store, SBI and metrics endpoints stay ClusterIP. |
| Outside → core | Only what the RAN needs (NGAP for gNBs) and any operator UI the core ships. Each core's page lists its exposed ports. |
| The free5GC and OAI demos | **None on TEP or the CAMARA APIs**: both are published on the VM's `API_BIND_IP`, along with free5GC's WebUI. Keep that address on a management network, or firewall the ports. |

Phone numbers never appear in URLs on any hop, and the services mask them in logs.
