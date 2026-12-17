---
title: "Eventually Consistent Homelab"
date: "2026-12-18"
tags: ["kubernetes", "k3s", "homelab", "gitops", "meetup"]
slug: "homelab-talk"
summary: "A talk about self-hosting on a bare-metal kubernetes cluster. Reasons, choices and the result."
status: "planned"
marp: true
theme: gaia
---

<!-- _class: lead title -->
<!-- footer: "Kubernetes Athens vol29, 18-12-2026" -->
<!-- _header: "" -->

# Eventually Consistent Homelab

by **Simonas Narbutas**

![w:400](./assets/coming-soon.gif)

---

# whoami

whoaminot...

![w:1000](./assets/hobby-cloud.png)

<!--
- who am I? who am I not? ... let's not
- Linux systems engineer building infrastructure, observability, CI/CD platforms
-->

---

## We are going to cover

- Motivation
- Choices/reasons
- Result


<!--
- not holding you back from drinks and pizzas: we go CHUGGING!
- some history that led me to work on this
- choices I picked and the reasons why
- demo, if we have time
- fly over lots of things: the goal is to inspire, not to teach
-->

![bg w:200 right:40% contain](./assets/chug.gif)

---

# Motivation
<hr>

- CGNAT - many users behind one public IP
- Scattered system resources
- Deployment versatility/speed

<!--
- home server for many years: website, Home Assistant, other things
- port forwarding on the ISP router: your mom could do it. I couldn't
- too many days later: Cosmote uses CGNAT, public IP shared with many users
- at work: the GitOps way. EKS, Terraform, Helm charts, ArgoCD keeps it running
- so why not do things at home the way I do at work?
- reasons not to: single 16G NUC is overkill territory, setup takes time, only ~10 services
- what tipped the scales: wanted to play with Cilium and Gateway API
- saw people running lightweight k3s, maybe it does make sense on the NUC

-->
---

# Previous state

```sh
services.cloudflare.enable = true;
services.traefik.enable = true;
services.{vaultwarden,plex,immich,etc}.enable = true;
virtualisation.oci-containers.containers.mywebsite = { ... };
```

![ w:800 ](./assets/old-setup.png)

<!--
- CGNAT fix: Cloudflare tunnel, DNS zone moved
- everything as systemd services on NixOS: enable, configure, rebuild
- request path: Cloudflare edge, tunnel, Traefik, then a systemd service or a docker container
- Authelia as ID provider
- okay for a home setup; not happy with the process of adding another service
-->

---

# Project Moires(Fates)

<hr>

- Clotho (spins the thread of life)
- Lachesis (measures it)
- Atropos (cuts it)

<!--
- started designing the new setup, called it Moires
- you know them better than I do, will not explain spookiness, strictness, responsibility
-->
---

<!-- _header: "The drawing board" -->
# Network


![ w:1000 ](./assets/network-setup.png)
<!--
- Cloudflare: handles DNS, issues certificates, terminates HTTPS on the edge
- Cloudflare Access in front of the tunnel: one-time email PIN or GitHub/Google, no self-hosted auth service
- Cilium Gateway: HTTPS listener, wildcard certificate from cert-manager
- tunnel traffic lands on the Gateway, TLS terminated, HTTPRoute decides which service per hostname
-->

---

# Layout

<!-- _header: "The drawing board" -->

![ w:1150 ](./assets/homelab-setup.png)

<!--
- first repo: OS state
- second repo: Kubernetes cluster state
- cluster state has two parts: infra components and applications
- ArgoCD keeps track of that state and catches the drift
-->

---

<!-- _header: "NixOS configuration" -->

repo: https://github.com/simisimis/s
path: `modules/k3s/default.nix`


```sh
"--disable=servicelb" # Disable built-in Klipper LoadBalancer
"--disable=traefik" # Disable built-in ingress controller
"--disable=metrics-server" # Managed by ArgoCD
"--flannel-backend=none" # Disable k3s default CNI (Flannel)
"--disable-network-policy" # Let Cilium handle network policies
"--disable-cloud-controller" # No cloud to talk to
"--disable-kube-proxy" # Let Cilium handle kube-proxy duties with eBPF
"--disable-helm-controller" # Manage helm charts differently
```

<!--
- chose k3s: sold to me as a lightweight k8s cluster
- turned out more of an opinionated, stripped k8s server: your etcd can be sqlite
- had my own idea of what a cluster should be, went crazy disabling the in-house components
- mostly because Cilium came with its own crew
-->
---

<!-- _header: "Moires repo layout" -->

repo: https://github.com/simisimis/moires

```sh
eza --tree --level=3 ./moires/
├── applications
│   ├── applicationset.yaml
│   ├── home-automation/{esphome, hass, zigbee2mqtt}
│   ├── mediaserver/{jellyfin, immich}
│   └── vaultwarden
└── infrastructure
    ├── applicationset.yaml
    ├── controllers/argocd
    ├── monitoring/{kube-prometheus, metrics-server, opentelemetry, victoriametrics}
    ├── networking/{adguard, cert-manager, cilium, cloudflared, gateway}
    └── storage/openebs
```

<!--
- two folders: apps and infra
- each has an ArgoCD ApplicationSet resource
- one defines the cluster state, one contains all the applications
- will demonstrate later in the ArgoCD UI
-->

---

<!-- header: "Choices/reasons: CNI" -->

![ bg w:600 ](./assets/cilium.png)

<!--
"learning project"? sure, but in truth, I was dazzled by all the specs
-->

---

<!-- header: "Choices/reasons: CNI" -->
<!-- _class: small -->
# Why Cilium

- CNI & kube-proxy replacement
- LoadBalancer IPs - allocation (LB IPAM) and L2 announcement
- Gateway API - L4-7 routing: HTTPRoute; GRPCRoute, TCPRoute, UDPRoute
- Advanced Network Policies - L3 to L7, cluster-wide
- Network Observability - Hubble
<!--
- efficient packet processing without traversing large iptables rule chains.
- fewer independent components. e.g. MetalLB, ingress nginx. I can dedicate LAN addresses, it hands them out to services
- integrated L7 traffic management without a separate controller.
- granular policies, FQDN, path based, cluster wide
- real-time traffic visibility and easier network troubleshooting with Hubble.


-->
---
<!-- header: "Choices/reasons: Certificates" -->
<!-- _class: small -->

#### cert-manager

- Let's Encrypt issuer
- DNS-01 through Cloudflare
- one wildcard certificate
<!--
- learned yesterday: it only covers encryption between the Cloudflare tunnel and the gateway
- not adding much security, but removing it seems harder than using it
-->
---

<!-- header: "Choices/reasons: CD" -->

# ArgoCD with Helmfile

##### ArgoCD
- Keeps track of the state of the cluster

##### Helmfile vs Helm
- Renders its `helmfile.yaml.gotmpl` before calling Helm.
- Allows groupping multiple releases in one directory.

<!--

- Argo CD for delivery: watches the repo, shows any drift in the cluster
- supports Helm natively; but not good enough. Why not kustomization.yaml
- Helmfile on top: group several releases in one file.
- Ships with vals: pulls secrets in at render time.

-->

---

<!-- header: "Choices/reasons: Secrets" -->
<!-- _class: small -->

# Vault by HashiCorp

#### Vault
1. ArgoCD repo-server SA (in Kubernetes)
2. Policy (in Vault): i.e. `read` on `kv/moires/*`.
3. Role (in Vault): the links SA and a policy

#### Helmfile
1. Secret refs in Helm values can be committed
`token: {{ fetchSecretValue "ref+vault://kv/moires/github#pat" }}`
2. Helmfile expands them during templating
3. Resources are applied

<!--
- first idea: reuse what I had, self-hosted Vaultwarden. vals supports it (<40 secret and configuration providers)
- how hard could it be? a few weeks hard
- needs a session that you unlock and that expires: wrote a sidecar just to keep it unlocked
- it worked, would not recommend it to anyone

- Vault runs inside the cluster: cluster secrets shouldn't outlive the cluster
- repo-server service account, Vault policy for one path, role ties them together
- Git holds only a reference, Helmfile resolves it at render time
- one catch: Vault starts sealed, I unseal by hand
-->
---

<!-- header: "Choices/reasons: Storage" -->
<!-- _class: small -->

#### OpenEBS with ZFS

2 storage classes:

- openebs-zfs (_Delete_)
- openebs-zfs-retain (_Retain_)

Mounting existing storage: locally with hostPath
- use `nodeSelector` to spin up service on wanted node
- use volume of type `hostPath`

<!--
- OpenEBS for one reason: it speaks ZFS
- every persistent volume is a regular ZFS dataset: snapshot it, mount it, look inside from the server
- two storage classes: one deletes with the claim, one retains (Vaultwarden)
- data older than the cluster (photos, videos): not migrated, hostPath volume into Jellyfin
- that ties the pod to one node: pin it with nodeSelector
- same for hardware: Zigbee2MQTT on Clotho (Zigbee USB dongle), Home Assistant on the node with the Bluetooth adapter (solar battery)
-->

---

<!-- header: "" -->
# The hardware

At the moment the setup:
2xN150 16G NUC boxes
2 Nodes and 1 vm. For etcd quorum

<!--
- Prices went up, never bought the 3rd one
-->
---
<!-- _class: small -->
<!-- header: "" -->
# Questions?
<hr>

<br>
<br>

**Some urls while we're at it:**

My NixOS/home-manager host configurations
https://github.com/simisimis/s

Homelab
https://github.com/simisimis/moires

This talk logged in
https://github.com/simisimis/project-blog
