# Azure workshop: security-focused architecture

Inspected on 2026-10-30 using read-only Azure CLI and Kubernetes API queries.

## Scope

This report covers **`NL-AI-Workshop-Desktop`** and the workshop applications in **`dp1-aks-aauk-kul`, namespace `ai`**.

No Azure or Kubernetes resources, active subscription, or active Kubernetes context were changed. No secrets, kubeconfig credentials, or workload environment variables were retrieved. No workload execution, guest login, active port scanning, or connectivity tests were performed. Local DNS resolution was used for three application names.

## Architecture diagram

Solid arrows show configured network paths, not successful connection tests. Dashed arrows show expected client behavior or potential paths that were not tested. Public IPs denote public frontends, not necessarily unrestricted internet access.

```mermaid
flowchart TB
    users["Workshop users<br/>Approved source IPs"]
    allowed["Other approved external clients"]
    admins["Approved administrators"]
    internet["Internet destinations<br/>Model downloads, APIs, repositories"]

    subgraph workshop["Workshop VNet: dp1-aks-aauk-kul-vnet - 10.4.0.0/16"]
        subgraph shared["Shared desktop / AKS subnet: 10.4.0.0/20"]
            rdp["Desktop NIC NSG<br/>RDP 3389 source-IP allowlist<br/>SSH 22 and 8089 also restricted"]
            vm["NL-AI-Workshop-Desktop<br/>Public: 20.67.24.154<br/>Private: 10.4.0.18"]
            subgraph aks["AKS: dp1-aks-aauk-kul"]
                edge["Standard public LB + node NIC NSG<br/>Traefik VIP: 40.114.164.16<br/>443 and 30080 / 30100 / 30101<br/>Source-IP restricted"]
                traefik["Traefik<br/>HTTPS termination<br/>TLS minimum 1.2"]
                apps["Namespace ai: ClusterIP services<br/>Open WebUI, Ollama, Docling<br/>Document / vector stores, FTL<br/>pgAdmin, pipelines, Redis"]
                dbedge["Separate public database LB<br/>40.74.47.190:5432<br/>Source-IP restricted"]
                db["PostgreSQL pod<br/>Ingress NetworkPolicy<br/>Allows pods from every namespace"]
                nginx["Separate NGINX public LB<br/>20.76.101.195:80 / 443<br/>Source-IP restricted<br/>Not the ai Ingress class"]
            end
        end
        nat["Shared NAT Gateway<br/>Internet egress: 108.142.236.62<br/>No destination filtering by NAT"]
        api["AKS public API: HTTPS 443<br/>Authorized source-IP ranges<br/>Includes NAT egress IP<br/>RBAC; local accounts enabled"]
    end

    users -->|"TCP 3389 to public VM IP"| rdp
    rdp --> vm
    allowed -->|"Only allowlisted sources"| edge
    edge --> traefik
    traefik -->|"Application backend connections"| apps
    allowed -->|"Separate database allowlist"| dbedge
    dbedge -->|"NetworkPolicy also applies"| db
    vm -.->|"Expected HTTPS application path; untested"| edge
    vm -.->|"Potential direct pod / NodePort access<br/>Bypasses ingress; untested"| apps
    vm --> nat
    apps --> nat
    db --> nat
    nat -->|"Broad IPv4 internet egress allowed"| internet
    admins -->|"Authorized sources only"| api
    vm -.->|"API access via allowlisted NAT IP"| api
    classDef caution fill:#fff3cd,stroke:#9a6700,color:#222
    classDef boundary fill:#e7f1ff,stroke:#0969da,color:#222
    class vm,apps,db,nat caution
    class edge,dbedge,rdp,api,nginx boundary
```

## What protects ingress today

| Surface | Verified configuration | Security interpretation |
|---|---|---|
| Desktop RDP | Public IP `20.67.24.154`; TCP 3389 allowed from individually configured IPs and the `WorkshopParticipants` list | **Not open to the whole internet.** Still a directly exposed remote-login service for allowed sources. Guest firewall, xrdp security, account isolation and MFA were not inspected. |
| Other desktop ports | SSH TCP 22 and port 8089, each with selected source IPs | Additional public entry points, not just RDP. Service presence and application authentication were not tested. |
| Workshop application ingress | Traefik public VIP `40.114.164.16`; Service source ranges agree with AKS NSG rule priority 501 | Only allowed source ranges reach the configured frontend ports. The allowlist includes `10.4.0.0/16` plus selected external `/32` addresses. |
| Traefik TLS | `websecure.http.tls=true`; default TLSOption minimum TLS 1.2; default certificate reference configured | Most Ingress objects have no individual TLS block, but this **does not mean external traffic is plaintext**: the exposed web entrypoint has TLS enabled globally. Certificate contents, expiry and actual handshake behavior were not inspected. |
| Additional Traefik TCP listeners | Public ports 30080, 30100 and 30101 under the same source restriction | These route to FTL services in namespace `as-rag`, not `ai`. Their IngressRouteTCP objects have no TLS configuration; do not assume these TCP paths have transport encryption. |
| PostgreSQL | Separate public VIP `40.74.47.190:5432`, Service source ranges and NSG priority 502 | Public database frontend bypasses Traefik. A pod NetworkPolicy adds a separate enforcement layer; successful external connectivity was not established. |
| NGINX | Separate public VIP `20.76.101.195`, ports 80/443, NSG priority 500 | Another ingress surface in the same cluster. The `ai` Ingress class is Traefik, not NGINX. |
| Workshop AKS API | Public endpoint; authorized IP ranges include NAT IP `108.142.236.62`; Kubernetes RBAC enabled | Network access from the desktop's egress IP is permitted, but authentication and Kubernetes authorization are still required. Entra integration is absent and local accounts are enabled. |

The desktop NIC has an effective NSG and no subnet-level NSG. Its effective rules also show a Network Manager IPv6-specific outbound deny; this does not restrict the observed IPv4 internet path. The AKS NSG is attached to node NIC configurations.

### Application routes

Suffix below: `.dp1.atsnl-emea.azure.dataplanes.pro`.

| Host prefix | Service backend |
|---|---|
| `openwebui` | `open-webui:80` -> pod port 8080 |
| `ai-ollama` | `ollama-ai-workshop-ollama:80` -> pod port 11434 |
| `ai-docling` | `docling-serve:5001` |
| `ai-documentstore` | `as-vdb-grpc-documentstore:50052` |
| `ai-vectorstore` | `as-vdb-grpc-vectorstore:50051` |
| `ai-ftl-server` | `as-vdb-grpc-ftlserver:13031` |
| `ai-pgadmin` | `postgresql-pgadmin:80` |
| `ai-postgresql` | HTTP Ingress points at PostgreSQL port 5432; this is not a valid native PostgreSQL TCP proxy configuration by itself |

The ordinary `ai` Ingress objects report Traefik address `40.114.164.16`. DNS lookup from the inspection terminal confirms that address for Open WebUI and Ollama. However, **`ai-postgresql` resolves to `20.54.225.126`**, which matches neither the reported Traefik VIP nor the current PostgreSQL VIP. No matching public-IP resource was found in the active subscription. Desktop-local DNS resolution was not inspected.

## Internet egress and internal trust boundaries

1. **Desktop and workshop AKS share NAT egress `108.142.236.62`.** The desktop's public inbound IP is not its normal internet egress identity. Both use the same subnet, which has NAT Gateway attached, no route table, and no VNet peerings. The VM's effective default route is `0.0.0.0/0 -> Internet`; NAT Gateway performs outbound translation on that path.
2. **No destination-aware egress control was found on the inspected IPv4 path.** Desktop and AKS NSGs retain the default allow-to-Internet rule. Workshop AKS uses `userAssignedNATGateway`. NAT Gateway provides SNAT, not URL filtering, destination allowlisting, or exfiltration prevention. Guest-level controls, application proxies and any uninspected organization-wide controls remain outside this assessment.
3. **The desktop is inside the workload network.** Azure CNI gives the inspected `ai` pods addresses in the same `10.4.0.0/20` subnet as the desktop. Direct pod IP and NodePort paths can avoid ingress-layer TLS, source restrictions and authentication. This is a configuration-derived risk, not a tested connection.
4. **Most `ai` pods have no NetworkPolicy isolation.** Only one policy exists in `ai`, selecting PostgreSQL. There is no namespace-wide ingress default deny or egress policy. The PostgreSQL policy allows port 5432 from pods in **any namespace** (`namespaceSelector: {}`), not just pgAdmin. This does not itself permit arbitrary external or VM IPs; source translation and node-traffic behavior also matter.
5. **Application ingress can use a public VIP without leaving Azure's network.** The expected desktop browser path is to the Traefik public VIP, based on the observed DNS and Ingress objects. Same-VNet public-load-balancer flows need not use the NAT internet-egress identity. Actual client traffic, source translation and browser configuration were not captured.
6. **North-south TLS is not end-to-end TLS.** Traefik terminates HTTPS. Backend schemes include HTTP/h2c configurations; backend encryption is not assured. Traefik also has `--serversTransport.insecureSkipVerify=true`, weakening certificate verification for HTTPS backends using that transport.

## Prioritized improvements - recommendations only

| Priority | Concern | Recommended direction |
|---|---|---|
| High | Desktop and workloads share a subnet; ingress can be bypassed through internal paths | Put desktops in a separate subnet with explicit NSG rules. Apply supported default-deny policies to application pods, then allow required ingress and dependencies. |
| High | Broad outbound IPv4 internet access from desktop and workloads | Route egress through a policy-enforcing firewall or proxy with destination allowlists and logging. Separate desktop and workload egress identities where attribution matters. |
| High | No general `ai` NetworkPolicy isolation; PostgreSQL admits pods from every namespace | Replace broad namespace access with specific namespace/pod selectors and introduce tested ingress/egress policies. |
| Medium | Direct public RDP, plus public SSH and 8089 | Prefer controlled private access via Bastion/VPN or an appropriate authenticated remote-access gateway. Until then, retain narrow source allowlists, remove stale entries and harden guest accounts. |
| Medium | PostgreSQL has a separate public frontend | Prefer private-only database access. If public access is essential, verify source-IP enforcement, database TLS, authentication and NetworkPolicy behavior together. |
| Medium | TLS ends at ingress; HTTPS backend certificate verification is disabled | Use authenticated backend TLS where required and remove insecure verification bypass after establishing trusted certificates. Validate TCP FTL encryption separately. |
| Medium | Public Kubernetes APIs and local accounts | Consider private API access or tighter authorized ranges; use Entra-integrated RBAC and disable local accounts after establishing and testing an appropriate recovery path. |
| Medium | PostgreSQL DNS and HTTP/TCP configuration disagree | Reconcile authoritative DNS, the intended endpoint, and the protocol-specific route before relying on this hostname. |
| Review | Multiple ingress controllers and stale custom routes | Remove unused exposure after dependency checks. The extra documentstore IngressRoute targets a service absent from the current `ai` service list; two `grpc-test.local` TCP routes also reference an absent service. |

Source IP filtering is a useful network control, but it does not establish application identity, authorization or per-user workshop isolation. Those controls were not verified and should not be inferred from this diagram.

## Evidence and limits

Evidence: Azure VM/NIC/public-IP metadata, effective desktop routes and security rules, workshop VNet and subnet associations, NAT Gateway, AKS network and API profiles, load-balancer rules, node NIC NSG associations, Kubernetes namespaces, Services, Ingresses, custom Traefik routes, TLS resource references, controller arguments, NetworkPolicies, pods and EndpointSlices.

The diagram is a configuration snapshot, not proof of live reachability or an exhaustive security audit. It does not verify guest firewall settings, user credentials/MFA, application authentication, certificate contents, backend TLS handshakes, WAF rules outside the inspected path, actual external API destinations, or successful remote connections. No Application Gateway was found in the workshop resource group, and the verified AI path is Standard Load Balancer -> Traefik; an NSG or load balancer is not a WAF.

## Appendix A: Original prompt

The original prompt is reproduced verbatim below, including its original cluster name. The report's scope remains the workshop desktop and `dp1-aks-aauk-kul / ai`.

> I have an workshop destop (ubutnu) vm running in Azure. The name is NL-AI-Workshop-Desktop.
> I have opened the RDS service on this VM to allow access to users in our workshop to connect to it via RDS protocol.
> In our AKS cluster named afklm-ha-proxy we have a namespace ai and several application running which are used by the users from their deskstop VM.
> Can you introspect these objects in azure and come up with an archtiectural diagram which focusses on security especially focussing on ingress and internet access.
> You can connect to the azure artifacts in the terminal where I am logged in but you may never make any changes.
