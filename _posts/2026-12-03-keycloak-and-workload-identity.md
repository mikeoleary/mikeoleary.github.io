---
title: "Agent Governance 02: Keycloak and workload identity"
date: 2026-12-03
toc: true
tags: ["kubernetes", "keycloak", "spire", "spiffe", "identity", "aks"]
series: ["Governing AI agents on Kubernetes"]
excerpt: "Standing up the identity foundation: AKS, Keycloak via the K8s Operator, and SPIRE so agent pods have cryptographic identity without static secrets."
---

<!-- NEEDS-REVIEW checklist (delete before publishing)
- [ ] No secrets, tokens, internal hostnames or IPs — check that keycloak.my-f5.com and app1.my-f5.com are OK to publish or replace with placeholders
- [ ] No unreleased F5 product details or internal F5 material
- [ ] Confirmed OK under F5 external publishing rules
- [ ] SPIRE chart version is UNVERIFIED in the journal — fill in before publishing
- [ ] CIS version is UNVERIFIED — fill in or remove the reference
- [ ] Every command was verified against what actually ran, not what was planned
-->

*This is a series of posts on AI Agent Governance*

| Part | Title |
|------|-------|
| [Post 00]({% post_url 2026-11-21-why-im-building-a-tiered-governance-lab-for-ai-agents %}) | Why I’m building a tiered governance lab for AI agents |
| [Post 01]({% post_url 2026-11-22-oauth-for-the-infrastructure-person %}) | OAuth for the infrastructure person |
| [Post 02]({% post_url 2026-12-03-keycloak-and-workload-identity %}) | Keycloak and workload identity |
| [Post 03]({% post_url 2026-12-04-apm-in-front-of-keycloak %}) | APM in front of Keycloak |
| [Post 04]({% post_url 2026-12-07-the-ungoverned-baseline %}) | The ungoverned baseline |
| [Post 05]({% post_url 2026-12-14-gateway-in-path-tier-1 %}) | A gateway in the path - Tier 1 |
| [Post 06]({% post_url 2026-12-15-dynamic-client-registration %}) | Dynamic Client Registration |
| [Post 07]({% post_url 2026-12-23-per-agent-creds-and-policy %}) | Per-agent creds and policy |

<figure>
    <a href="/assets/ai-agent-governance-series/ai-agent-header-medium-02.jpeg"><img src="/assets/ai-agent-governance-series/ai-agent-header-medium-02.jpeg"></a>
    <figcaption>Agents work on behalf of humans.</figcaption>
</figure>

*Previously in this series: [OAuth for the infrastructure person]({% post_url 2026-11-22-oauth-for-the-infrastructure-person %}) covered the four-character mental model and why agents use client credentials while humans use authorization code flow.*

## Where we are

Phase 0 gave us the design decisions: Keycloak handles all token issuance and agent registration, APM handles human logins as an OIDC relying party, and BIG-IP VE runs in Azure alongside the cluster. Phase 1 is where we build the identity foundation — the infrastructure everything else depends on. No agents yet, no governance yet. Just: cluster, user directory, workload identity, and a human who can log in.

This post covers the cluster and Keycloak parts. The APM federation story — getting BIG-IP to trust Keycloak for human logins — is in [post 03]({% post_url 2026-12-04-apm-in-front-of-keycloak %}).

## The cluster

I went with AKS in Azure. You're thinking "kind or k3s, idiot" but my workstation is a Mac and so running BIG-IP locally isn't an option. AKS + BIG-IP is easy and I've done it a million times.

```bash
# The cluster, once it exists
kubectl get nodes
# NAME                                STATUS   ROLES   AGE   VERSION
# aks-agentpool-XXXXXXXX-vmssXXXXXX   Ready    agent   Xd    v1.36.5
```

Kubernetes 1.36.5. Two-node autoscaling pool. Five namespaces:

```bash
kubectl create namespace agents
kubectl create namespace tools
kubectl create namespace identity
kubectl create namespace gateway
kubectl create namespace observability
```

The base cluster manifests live in `cluster/` in the repo. F5 CIS (Container Ingress Services) is deployed so services in the cluster can be exposed through BIG-IP VIPs — that's how Keycloak and the eventual gateway VIPs get onto the network.

## Keycloak — the wrong way first

My first attempt was the Bitnami Helm chart. It failed with a Postgres image that no longer exists. Twenty minutes of debugging later, I read the actual Keycloak docs, which recommend the official Kubernetes Operator. I should have started there.

The Operator approach is cleaner anyway: you apply a `Keycloak` custom resource and the Operator manages the deployment, updates, and health checks. 

Create a secret called `keycloak-db-secret` with admin and password for keycloak. Deploy Postgres separately as a StatefulSet with a PVC. 

Then:

```bash
# Install the Operator (using kustomize to put it in the identity namespace)
cat <<EOF > kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: identity
resources:
  - github.com/keycloak/keycloak-k8s-resources/kubernetes?ref=26.8.2
EOF
kubectl apply -k ./
```

Then the Keycloak CR:

```yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: keycloak
  namespace: identity
spec:
  instances: 1
  db:
    vendor: postgres
    host: postgres-db
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  http:
    httpEnabled: true
  hostname:
    hostname: https://keycloak.my-f5.com
  proxy:
    headers: xforwarded
  ingress:
    enabled: false
```

`ingress` has `enabled: false` because we're exposing Keycloak via BIG-IP, not an in-cluster ingress controller.

### The realm mismatch gotcha

Keycloak's admin UI has a realm selector in the top-left corner. When you first log in, you're in the `master` realm. I created the `agent-lab` realm, then went to create clients — and didn't notice I was still looking at `master`. The clients ended up in the wrong realm.

This exact mistake caused the "Client not found" error when APM tried to authenticate against Keycloak's `agent-lab` discovery endpoint. The discovery URL was correct (pointing at `agent-lab`), but the client didn't exist there.

The fix is obvious in hindsight: check the realm selector before creating anything in Keycloak. The realm is a hard namespace boundary — a client in `master` is completely invisible to requests scoped to `agent-lab`.

**After creating the right realm:** three users (`support-rep`, `support-manager`, `finance-approver`), each with a password and a role matching their function. The APM client goes in here too (see the next post for that).

## SPIRE — workload identity for agent pods

The problem SPIRE solves is how does an agent pod prove who it is, without a static secret in the deployment?

The answer is platform-vouched identity. SPIRE's agent runs as a DaemonSet on every node. When a pod starts, it contacts the SPIRE agent on its node via a Unix socket. The SPIRE agent attestates the pod — checking its service account, namespace, and node — against registration entries in the SPIRE server. If a matching entry exists, SPIRE issues the pod a short-lived X.509 certificate called an SVID. That certificate is the pod's identity credential. It expires in hours and rotates automatically. No static secret, no manual rotation.

```bash
helm repo add spiffe https://spiffe.github.io/helm-charts-hardened/
helm repo update
helm install spire-crds spiffe/spire-crds -n spire-system --create-namespace
helm install spire spiffe/spire -n spire-system --create-namespace -f spire-values.yaml
```

The key value in `spire-values.yaml`:

```yaml
global:
  spire:
    trustDomain: agent-lab.local
    clusterName: example-cluster
```

The trust domain (`agent-lab.local`) is the namespace for all identities in this cluster. Every SVID will have a URI like `spiffe://agent-lab.local/ns/agents/sa/ticket-agent`.

### Registration entries

SPIRE doesn't automatically know about your pods. You register workloads explicitly by telling the SPIRE server: "*a pod matching these selectors should get this SPIFFE ID.*"

First, find the SPIFFE ID of the SPIRE agent on your node:

```bash
kubectl exec -n spire-system spire-server-0 -- \
  /opt/spire/bin/spire-server agent list
# spiffe://agent-lab.local/spire/agent/k8s_psat/example-cluster/<node-uid>
```

Then create the registration entry:

```bash
kubectl exec -n spire-system spire-server-0 -- \
  /opt/spire/bin/spire-server entry create \
  -spiffeID spiffe://agent-lab.local/ns/agents/sa/ticket-agent \
  -parentID spiffe://agent-lab.local/spire/agent/k8s_psat/example-cluster/<node-uid> \
  -selector k8s:ns:agents \
  -selector k8s:sa:ticket-agent
```

This says: a pod in the `agents` namespace, running with the `ticket-agent` service account, on the node with that parent ID, gets the SPIFFE ID `spiffe://agent-lab.local/ns/agents/sa/ticket-agent`.

### Verifying it works

Create a test pod in the `agents` namespace with the `ticket-agent` service account, with the SPIFFE CSI driver mounted as a volume. When the pod runs, it can call the SPIRE workload API and fetch its SVID:

```bash
kubectl logs spire-check -n agents
# ... X.509-SVID ...
# SPIFFE ID: spiffe://agent-lab.local/ns/agents/sa/ticket-agent
# ...
```

That log line is Phase 1's SPIRE deliverable. The pod has a verifiable cryptographic identity issued by the platform. We don't wire it into anything else until Phase 3.

## SPIRE in a learning lab - worth it?

SPIRE adds setup overhead. It's hard. The SVID is in a log line. Nothing talks mTLS yet. For a learning lab where you're trying to demonstrate governance, it feels like overkill. 

I included SPIRE because it's foundational. The whole point of workload identity is that you remove static secrets from the equation. If I skip SPIRE and use service account tokens instead, I'm teaching the wrong lesson about why the identity layer is designed the way it is. The pain of setting it up pays off in Phase 3 when the gateway uses the SVID for mTLS client authentication.

If you're building this for a demo where the SPIRE-to-gateway wiring won't be shown, Kubernetes service account tokens with strict RBAC are a simpler substitute.

## What's next

[Post 03: APM in front of Keycloak]({% post_url 2026-12-04-apm-in-front-of-keycloak %}) — configuring BIG-IP APM as an OIDC relying party, the three gotchas that blocked me, and what a successful login looks like in the APM session viewer.
