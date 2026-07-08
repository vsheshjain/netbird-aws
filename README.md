# NetBird on AWS — A Roadmap of Proof-of-Concepts

A progressive set of hands-on POCs that, taken together, exercise **every major NetBird capability** on a **self-hosted AWS deployment**. Do them in order — each phase assumes the previous one works.

> **Version note:** This roadmap assumes NetBird **v0.65+**, which uses the *combined single-container* server and *built-in local user management* (no external IdP needed to start). If you follow an older tutorial with 7+ containers and a mandatory Keycloak/Zitadel, you're on the deprecated path.

---

## Prerequisites — your AWS baseline

You'll build all of this on top of one small control-plane server.

| Item | Recommendation |
|---|---|
| Control-plane EC2 | `t3.small` (2 GB RAM) is enough; `t3.medium` for comfort |
| Elastic IP | Attach one so the public IP never changes |
| Domain + DNS | A public domain (Route 53 or any registrar). One `A` record `netbird.example.com` → Elastic IP, plus a wildcard `*.netbird.example.com` → same IP (needed later for the reverse proxy) |
| OS | Any Linux; Ubuntu 22.04/24.04 is well-trodden |
| Software | Docker + docker-compose plugin (v2+), plus `jq` and `curl` |

**Security group for the control plane:** inbound `TCP 80`, `TCP 443`, `UDP 3478`. That's it on the modern setup. (Older clients <v0.29 also need TCP 33073/10000/33080 — you almost certainly don't.)

**Cost sanity check:** one `t3.small` + Elastic IP + a couple of tiny test instances runs in the low-single-digit-dollars-per-day range if left on. Stop instances between sessions. Everything here fits comfortably in normal experimentation budgets; NetBird itself is free and open source.

---

## Phase 0 — Stand up the control plane

### POC 0 — Self-host the NetBird server
**Feature covered:** Management service, Signal, embedded relay/STUN, dashboard, built-in IdP, automatic TLS.

- **Build:** Launch the control-plane EC2, point DNS at it, install Docker, then run the getting-started script:
  ```bash
  export NETBIRD_DOMAIN=netbird.example.com
  curl -fsSL https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh | bash
  ```
  Choose the **built-in Traefik** option (handles Let's Encrypt TLS automatically). When asked about the proxy, you can say no for now — you'll enable it in Phase 5.
- **Done when:** You can open `https://netbird.example.com`, complete the first-owner setup at `/setup`, and log into the dashboard. TLS padlock is valid.
- **What you're learning:** The control plane vs. data plane split — this server holds network *state and policy*, but your actual traffic will flow peer-to-peer, not through it.

---

## Phase 1 — Core connectivity

### POC 1 — Enroll your first peers and prove the mesh
**Feature covered:** Agent enrollment (interactive/SSO login), peer-to-peer WireGuard tunnel.

- **Build:** Install the NetBird agent on your laptop and on one EC2 instance. Point both at your self-hosted management URL and log in. SSH from laptop → EC2 over the NetBird private IP.
- **Done when:** `netbird status --detail` shows a **direct** (P2P) connection, and you can SSH in with the instance's security group having **no public inbound SSH rule**.
- **Learning:** Overlay networks, NAT traversal, and the fact that you just removed a public attack surface.

### POC 2 — Non-interactive enrollment with setup keys
**Feature covered:** Setup keys (reusable, one-off, ephemeral), Docker sidecar enrollment.

- **Build:** Generate a **reusable** setup key and a **one-off** key in the dashboard. Enroll a second EC2 headlessly with the key (no browser login). Then enroll a **Docker container** using the sidecar pattern (`network_mode: "service:<app>"`) so a containerized app joins the mesh.
- **Done when:** A container and a headless VM both appear as peers without anyone logging in through a browser.
- **Learning:** How you'd automate enrollment in real infra (CI runners, autoscaling groups, containers). Ephemeral peers auto-clean-up when they disconnect — good for short-lived compute.

### POC 3 — Force and observe relay fallback
**Feature covered:** STUN/TURN via Coturn, embedded relay, encrypted fallback path.

- **Build:** Put a peer somewhere P2P will fail (e.g. behind a restrictive network or block UDP), and watch the connection fall back to the relay.
- **Done when:** `netbird status` shows a **relayed** connection for that peer while others stay direct.
- **Learning:** The relay only forwards *already-encrypted* packets — it never holds your keys. This is the mechanism that makes "works on any network" true.

---

## Phase 2 — Access control & segmentation

### POC 4 — Groups and access-control policies
**Feature covered:** Groups, ACL policies, default-deny microsegmentation.

- **Build:** Create groups (`dev`, `prod`, `laptops`). Assign peers. Start from **default-deny** and add explicit policies: e.g. `laptops → dev:SSH` allowed, everything else blocked. Optionally restrict by port/protocol.
- **Done when:** A laptop reaches `dev` but is *refused* by `prod`, purely from policy — no firewall edits on the hosts.
- **Learning:** Zero-trust least-privilege. Access follows *identity/group*, not network location.

### POC 5 — Peer approval
**Feature covered:** Peer approval gate.

- **Build:** Turn on peer approval. Enroll a new peer and confirm it stays **inactive** until an admin approves it in the dashboard.
- **Done when:** An unapproved peer cannot reach anything until you approve it.
- **Learning:** Controlling *who joins* separately from *what they can reach*.

### POC 6 — Posture checks
**Feature covered:** Device posture (OS version, NetBird client version, geolocation).

- **Build:** Add a posture check to a policy — e.g. require a minimum NetBird version, or block peers outside a country.
- **Done when:** A peer failing the check is denied even though its group would otherwise be allowed.
- **Learning:** Access decisions that factor in device *state*, not just identity.

---

## Phase 3 — Routing & reaching resources without an agent

### POC 7 — Routing peer to a whole VPC (retire the bastion)
**Feature covered:** Network routes, routing peers, reaching agent-less resources, masquerading.

- **Build:** In a VPC, designate one EC2 as a **routing peer**. Add a network route for the VPC CIDR (e.g. `10.0.0.0/16`) through it, enable IP forwarding on the peer. Now reach a private EC2 *and* an **RDS database** (which can't run an agent) at their private IPs from your laptop.
- **Done when:** You connect to RDS on its private endpoint over the mesh, with no bastion host and no public database endpoint.
- **Learning:** This is the single most useful AWS pattern — one gateway peer exposes an entire private subnet to authorized users. Repeat across a second VPC/region to prove **multi-VPC peering**.

### POC 8 — Resources, Networks, and private DNS
**Feature covered:** Resource-based access (Networks/Resources model), nameservers/DNS.

- **Build:** Model a site as a **Network** with **Resources** (single IPs, CIDRs, or domains) and policies from groups to those resources. Configure NetBird **nameservers** so peers resolve internal names (e.g. `db.internal`) instead of memorizing IPs.
- **Done when:** You reach a resource *by hostname* and access is scoped per-resource rather than per-whole-subnet.
- **Learning:** The finer-grained, more modern alternative to raw network routes; how NetBird's private DNS makes the mesh feel like a LAN.

### POC 9 — Exit node
**Feature covered:** Exit nodes (route all internet-bound traffic).

- **Build:** Configure an EC2 as an exit node and route `0.0.0.0/0` through it for a chosen group.
- **Done when:** A laptop's public IP (check via any "what's my IP" service) shows the EC2's region.
- **Learning:** Full-tunnel VPN behavior — useful for egressing from a fixed AWS IP or region.

---

## Phase 4 — Identity & security hardening

### POC 10 — External IdP (SSO) + MFA
**Feature covered:** OIDC integration, SSO, MFA. *(Self-hostable.)*

- **Build:** Connect an external OIDC provider (Microsoft Entra ID, Google Workspace, Okta, or a self-hosted Keycloak/Authentik) alongside or instead of the built-in IdP. Enforce MFA at the IdP.
- **Done when:** Users log in and enroll via corporate SSO with MFA challenge.
- **Learning:** How real organizations tie NetBird identity to their existing directory. *Note: user/group **provisioning** and **SCIM** sync are cloud/commercial-license features — you can integrate login without them.*

### POC 11 — Post-quantum cryptography
**Feature covered:** Rosenpass PQ layer over WireGuard.

- **Build:** Enable post-quantum cryptography on peers (a single toggle — NetBird sets up Rosenpass on top of the WireGuard tunnel automatically).
- **Done when:** Peers negotiate the extra PQ pre-shared-key layer with no manual key management.
- **Learning:** Defense against "harvest-now-decrypt-later" quantum threats, and why automation matters (manual Rosenpass key-sharing doesn't scale).

### POC 12 — NetBird SSH
**Feature covered:** Managed SSH access through NetBird.

- **Build:** Use NetBird's SSH feature to reach a peer, governed by the same policies/groups rather than distributing SSH keys manually.
- **Done when:** You open an SSH session gated by NetBird identity and policy.
- **Learning:** Consolidating remote access under one policy engine instead of scattered SSH keys.

---

## Phase 5 — Exposure, automation & scale

### POC 13 — Reverse proxy / ingress (expose a service without open ports)
**Feature covered:** NetBird Proxy / ingress (beta), automatic TLS, CrowdSec IP-reputation.

- **Build:** Enable the NetBird Proxy (re-run the getting-started proxy step or the "Enable Reverse Proxy" migration). Expose one internal web app to the public internet through the proxy — controlled from the dashboard — while the app's host keeps **no inbound ports open**. Turn on **CrowdSec** in observe, then enforce mode.
- **Done when:** A browser reaches your internal app over HTTPS via the proxy, and CrowdSec logs/blocks bad IPs. (This is why you set up the wildcard DNS record in prerequisites.)
- **Learning:** Selectively publishing internal resources without traditional port-forwarding or a public load balancer.

### POC 14 — API and Personal Access Tokens (infrastructure-as-code)
**Feature covered:** REST API, Personal Access Tokens, programmatic management.

- **Build:** Create a PAT and script common operations via the API — create groups, add routes, apply policies. Treat your network config as code.
- **Done when:** You can provision a group + policy + route end-to-end from a script, no dashboard clicks.
- **Learning:** How to manage NetBird at scale and integrate it into CI/CD or Terraform-style workflows.

### POC 15 — Kubernetes operator on EKS *(optional, if you use K8s)*
**Feature covered:** NetBird Kubernetes operator, routing peers as pods.

- **Build:** Install the operator on an EKS cluster. It deploys rootless NetBird clients as pods that forward traffic to cluster-internal services; manage access declaratively via CRDs.
- **Done when:** You reach an in-cluster service over the mesh without exposing it through an ingress/LoadBalancer.
- **Learning:** Extending the same zero-trust model into Kubernetes networking.

### POC 16 — Production hardening
**Feature covered:** PostgreSQL/MySQL store, backups, activity/audit event logging, upgrades, external relay scaling.

- **Build:**
  - Migrate the store from SQLite → **PostgreSQL** (use `pgloader`) for concurrency/HA.
  - Establish a **backup** routine for `store.db`/config and the data volume.
  - Review the **activity/audit event logs** in the dashboard.
  - Practice an **upgrade** (read release notes → backup → pull → restart).
  - Read the **scaling guide** and understand when you'd run **external/geo-distributed relays** (self-hosting your own relays is a real maintenance commitment — the cloud offers geo-distributed relay clusters as a managed convenience).
- **Done when:** You've done a clean backup-and-restore and a version upgrade without losing state.
- **Learning:** What it actually takes to *operate* NetBird, not just stand it up.

---

## Feature coverage checklist

- [ ] Self-hosted control plane (combined container, built-in IdP, auto-TLS) — POC 0
- [ ] Agent enrollment + P2P mesh — POC 1
- [ ] Setup keys (reusable / one-off / ephemeral) + Docker sidecar — POC 2
- [ ] Relay fallback (STUN/TURN) — POC 3
- [ ] Groups + access-control policies (default-deny) — POC 4
- [ ] Peer approval — POC 5
- [ ] Posture checks (OS / version / geo) — POC 6
- [ ] Network routes / routing peer / multi-VPC — POC 7
- [ ] Resources & Networks + private DNS — POC 8
- [ ] Exit node (full tunnel) — POC 9
- [ ] External IdP (SSO) + MFA — POC 10
- [ ] Post-quantum cryptography (Rosenpass) — POC 11
- [ ] NetBird SSH — POC 12
- [ ] Reverse proxy / ingress + CrowdSec — POC 13
- [ ] REST API + Personal Access Tokens — POC 14
- [ ] Kubernetes operator (EKS) — POC 15 *(optional)*
- [ ] Production hardening (Postgres, backups, logs, upgrades, relay scaling) — POC 16

## Cloud-only / commercial-license (out of scope for self-hosted POCs)
- User & group **provisioning from IdP** and **SCIM** sync
- **Geo-distributed managed relay** clusters
- Some **MDM/EDR** integrations and enterprise automation features
