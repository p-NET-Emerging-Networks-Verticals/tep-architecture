# Design decisions

The choices that shape this architecture, and why.

## The contract is an OpenAPI spec

The Telco Exposure & Programmability (TEP) API is one OpenAPI spec in [tep-openapi](https://github.com/p-NET-Emerging-Networks-Verticals/tep-openapi).
Each element manager generates its server from it, and camara-tep generates its client.

**Why:** a spec is language-neutral, so an element manager for another core needn't be Java.
It can also be read, reviewed and versioned on its own. Generating both sides means a
breaking change fails a build instead of a request at runtime.

## The CAMARA services share one repository

[camara-tep](https://github.com/p-NET-Emerging-Networks-Verticals/camara-tep) is one Maven reactor with shared
libraries (`tep-client`, `camara-common`) and one module per service. Each service has its
own version, tag, image and chart.

**Why:** what every service does the same way, like errors, auth, correlation, logging and
the TEP client, is written once. Each image contains exactly the library code of the commit
it was tagged on, and a change to shared code tests every service.

## OAuth2, as the CAMARA specs declare

Each service is an OAuth2 resource server enforcing the `openId` security of its CAMARA
spec, with scopes, and two- and three-legged tokens.

**Why:** it is what the CAMARA specs declare. A three-legged token also identifies the
subscriber, so the device can come from the token instead of the request.

## Phone numbers never in URLs

Every TEP lookup by phone number takes it in the request body (`TepDevice`), and subscribers
have an opaque id for `/subscriber/{id}`.

**Why:** proxies, ingresses and servers log URLs. A body stays out of access logs, and the
opaque id survives SIM swaps and number changes.

## QoS through 3GPP AsSessionWithQoS

TEP doesn't define its own QoS API. It mounts the 3GPP TS 29.122 AsSessionWithQoS API
unchanged, and quality profiles are referenced by name (`qosReference`).

**Why:** it is the standard northbound API of a NEF. A core with a NEF of its own can serve
it as is. For a core without one, the element manager acts as that NEF in front of the PCF
(as [open5gs-em](open5gs.md#qos-on-open5gs) and [oai-em](oai.md#qos-on-oai) do).

## The core decides roaming

TEP's subscriber status carries `roaming`. The element manager works it out from the home
PLMNs its deployment is configured with.

**Why:** home PLMNs belong to the core's deployment, not to an API on top of it.

## Swap history is a component of its own

Not every core keeps a history of IMSI or IMEISV changes. When it doesn't, a swap recorder
runs beside the element manager and records each change, and the EM only reads what it
records.

**Why:** the EM stays a reader of the core, and recording history is a separate job with its
own release cycle. A core that keeps the history itself needs no recorder. How the Open5GS
recorder works, and its trade-offs, is in [the Open5GS implementation](open5gs.md#repositories).

## A core that can't do something answers 501

When a core can't support a TEP operation, its element manager answers `501 Not Implemented` with a problem that
says why. It doesn't give a partial or best-effort answer. On free5GC, for example, AS sessions with QoS, quality
profiles and swaps all answer 501.

**Why:** an answer the core can't stand behind is worse than none. free5GC's PCF accepts an app session, but the UE
and gNB never get its QoS. An AS session would report QoS the network doesn't give, and a list of quality profiles
would advertise QoS the core can't deliver. Likewise, a swaps answer of "nothing recorded yet" would suggest a swap
could be recorded later. A 501 says plainly that the core can't, and the deployment leaves the CAMARA API out.

The same goes for half an answer. OAI exposes no device changes, so oai-em answers 501 for swaps as a whole: SIM swaps
alone would read as "this device never changed".

## Feasibility is checked in the core's code

Before an operation is mapped to a core, the core's code is read to check that it acts on the request end to end,
not just that it has the API. [Which CAMARA APIs free5GC can support](free5gc.md#which-camara-apis-free5gc-can-support)
is the record of that check for free5GC.

**Why:** open-source cores often accept a request their later stages ignore. free5GC's PCF serves
Npcf_PolicyAuthorization, but its SMF only reprograms the UPF. An API-level check would have called Quality-On-Demand
feasible.

## Charts for any cluster

Every chart's defaults fit any Kubernetes cluster: the cluster's default storage class,
NodePorts the cluster assigns, and test PLMNs. A deployment's own settings, like PLMNs,
storage, ports and hosts, go in its values file.

**Why:** the same released chart installs in a lab or in production. Only the values differ.

## The free5GC and OAI demos run on a VM

The free5GC demo, free5gc-core-camara, and the OAI demo, oai-core-camara, run with Docker Compose on one Ubuntu VM, not as
a Helm release.

**Why:** free5GC's UPF needs the gtp5g kernel module, built for the host's own kernel and loaded before the UPF
starts. One VM that a real gNB connects to straight away is the simplest setup that satisfies that. It also stays
close to free5GC's own free5gc-compose, which it's derived from. free5gc-em still has a Helm chart, for a free5GC that
runs on Kubernetes.

OAI's UPF needs no kernel module, but it runs on the host's network, so that a gNB sends user traffic straight to the VM's
own address. The demo follows the free5GC one, so both are set up the same way. oai-em has a Helm chart too.

## Not in scope

Simple Edge Discovery, One-Time Password SMS and Number Verification have no service.
