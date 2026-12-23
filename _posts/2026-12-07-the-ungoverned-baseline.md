---
title: "Agent Governance 04: The ungoverned baseline"
date: 2026-12-07
toc: true
tags: ["kubernetes", "ai-agents", "security", "oauth", "identity"]
series: ["Governing AI agents on Kubernetes"]
excerpt: "Building three mock services and three agents with static credentials — and cataloguing exactly what's wrong before we fix it."
---

<!-- NEEDS-REVIEW checklist (delete before publishing)
- [ ] No secrets, tokens, internal hostnames or IPs — the API key values in this post are placeholders; confirm none are real values from the lab
- [ ] No unreleased F5 product details or internal F5 material
- [ ] Confirmed OK under F5 external publishing rules
- [ ] The ACR anonymous pull section: confirm you're comfortable publishing that this was enabled; it's a lab decision, not a security advisory
- [ ] The `kubectl exec -- env | grep KEY` output: confirm the actual key value shown (if any) is a placeholder, not a real key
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
    <a href="/assets/ai-agent-governance-series/ai-agent-header-medium-04.jpeg"><img src="/assets/ai-agent-governance-series/ai-agent-header-medium-04.jpeg"></a>
    <figcaption>Agents work on behalf of humans.</figcaption>
</figure>

*Previously in this series: [APM in front of Keycloak]({% post_url 2026-12-04-apm-in-front-of-keycloak %}) covered configuring BIG-IP APM as an OIDC relying party and the three gotchas that blocked us. Phase 1 is done: cluster, Keycloak, SPIRE, APM. Time to build something that uses it — badly, on purpose.*

## Where we are

The identity foundation is in place. Keycloak is running, SPIRE is issuing SVIDs, APM is federating to Keycloak for human logins. What we don't have yet is any application layer: no services for agents to call, no agents to call them.

Phase 2 adds those. The twist is that we're building them ungoverned first — no token issuance, no Keycloak integration for agents, no gateway, no policy engine. Just three services, three agents, and a static API key passed in an environment variable. The whole point is to have something concrete and broken to point at before we start fixing it.

## The six workloads

Three mock services in the `tools` namespace and three agents in the `agents` namespace. The services are intentionally boring: one or two HTTP endpoints, hardcoded responses, no database. The agents call their assigned service on a 10-second loop and log the result.

| Workload | Namespace | What it does |
|---|---|---|
| docs-service | tools | `GET /docs/:id` — returns a hardcoded policy document |
| ticket-service | tools | `GET /tickets/:id`, `POST /tickets` — returns/accepts ticket data |
| billing-service | tools | `POST /refunds` — accepts a refund request and says "ok" |
| knowledge-agent | agents | Calls `GET /docs/1` every 10 seconds |
| ticket-agent | agents | Calls `GET /tickets/1` and `POST /tickets` every 10 seconds |
| refund-agent | agents | Calls `POST /refunds` every 10 seconds |

Each service checks for an `X-API-Key` header. If it's missing or wrong, it returns 401. The key is set as an environment variable in the service's Deployment. The agent has the matching key in its own environment variable.

Here's the billing service in full — it's the most dangerous one, so I'll show it:

```javascript
app.post('/refunds', checkKey, (req, res) => {
  const { orderId, amount, reason } = req.body || {};
  if (!orderId || !amount) {
    return res.status(400).json({ error: 'orderId and amount are required' });
  }
  // No check on who the user is. No check on amount threshold. No human approval.
  console.log(`[billing-service] POST /refunds orderId=${orderId} amount=${amount} -> accepted`);
  res.json({ status: 'accepted', refundId: `REF-${Date.now()}`, orderId, amount });
});
```

No amount threshold. No check on who the human is. No approval step. It just accepts and responds. That's the point — the service is not the right place to put those controls, and this phase shows why.

The agent that calls it:

```javascript
// No human approval. No amount threshold check. No user identity on the call.
const result = await postRefund({ orderId: 'ORD-001', amount: 99.99, reason: 'Customer request' });
```

No on-behalf-of claim. No approval token. No audit trail of which support rep authorised this.

## Building for x86 from Apple Silicon

One practical issue worth documenting: I'm on an Apple M-series Mac. My Lima Ubuntu VM is ARM. The AKS cluster nodes are x86_64. Building with `docker build` produces ARM images that the cluster can't run.

The fix I ended up using: `az acr build`, which offloads the build to Azure Container Registry's cloud build service and produces x86 images directly.

```bash
az acr build --registry moleary --image docs-service:latest --platform linux/amd64 tools/docs-service
az acr build --registry moleary --image ticket-service:latest --platform linux/amd64 tools/ticket-service
az acr build --registry moleary --image billing-service:latest --platform linux/amd64 tools/billing-service
az acr build --registry moleary --image knowledge-agent:latest --platform linux/amd64 agents/knowledge-agent
az acr build --registry moleary --image ticket-agent:latest --platform linux/amd64 agents/ticket-agent
az acr build --registry moleary --image refund-agent:latest --platform linux/amd64 agents/refund-agent
```

### But wait, I need to use az cli from my work laptop
These commands need to run from a machine with `az` CLI installed and authenticated. For corporte reasons, this is my macOS terminal, not the Lima VM. I copied the six source directories to my laptop temporarily, ran the builds, then deleted the copies.

If you're on Apple Silicon: `az acr build` (or its equivalent in your cloud) is the right answer. `docker buildx build --platform linux/amd64` requires QEMU registered with the kernel, which many VMs don't have. I don't know if it's possible but I didn't want to do special things to my Lima VM, because I like it immutable.

I also enabled anonymous pull on the ACR to avoid creating image pull secrets in the cluster. This is not acceptable in production — anyone who knows your registry URL can pull your images without authentication. For a private lab with toy services, the tradeoff was worth it. In a real environment, attach the ACR to AKS using managed identity.

## What's wrong with this

Once the pods are running, one command makes the problem completely visible:

```bash
kubectl exec -n agents deployment/knowledge-agent -- env | grep KEY
# DOCS_API_KEY=docs-static-key-change-me
```

There it is. The secret, in plain text, readable by anyone with `kubectl exec` access to the namespace. No attack required. This is what "static credential in an environment variable" means in practice.

Here's the full catalogue of what's wrong, before we fix any of it.

**1. Static, non-rotating credential.** The API key doesn't expire. It doesn't rotate. If it leaks — via `kubectl exec`, via a log line, via a compromised node — it works until someone manually changes it in both the service and the agent deployment. That's a human process, which means it often doesn't happen.

**2. No human identity on downstream calls.** The billing service receives a refund request. It sees the agent's API key. It has no idea which support rep asked for this refund, whether that rep is authorised to issue refunds at this amount, or whether this action is within the rep's scope. The human identity is completely absent from every downstream call.

**3. Shared credential with no scope.** Right now all three services use different keys, but the design has no mechanism to prevent, say, the refund agent from calling the ticket service if it had the right key — or from calling billing endpoints it shouldn't touch. There are no scopes, no audience restrictions, no token that says "this credential is valid only for `/docs`." Any credential that authenticates also authorises everything.

**4. No agent registry.** There is no authoritative list of what agents exist, what they're allowed to do, or which ones are legitimate. Any process that gets hold of the right API key can impersonate an agent. SPIRE gives us a workload identity that the platform vouches for, but nothing in this baseline uses it.

**5. No enforcement point between agents and services.** Calls go directly from agent pods to service pods. Any security controls would have to be built into each service individually. That means every service team needs to implement auth, logging, rate limiting, and policy enforcement themselves — and they do it inconsistently, if at all. The governance layer needs to sit *between* agents and services, not inside the services.

**6. No policy engine.** Even if the gateway enforced identity, there's no place to express rules like "the ticket-agent can POST /tickets for the invoking rep but not for other reps" or "the refund-agent needs a human approval token for amounts over $50." Those rules need to live somewhere independent of the gateway config and the service code — in a policy engine, expressed as code, version-controlled.

**7. No observability.** The agent logs `{"agent": "refund-agent", "status": 200, "ts": "..."}`. It does not log who the human was, what trace the call belongs to, or whether any policy was checked. There is no way to reconstruct after the fact who authorised a given refund or whether the agent was operating within its allowed scope.

## Security controls for these weaknesses

Each problem in the catalogue maps to a specific Phase 3–5 control:

| Problem | Fix | When |
|---|---|---|
| Static credential | SPIRE SVID (X.509, rotates automatically) | Phase 3 |
| No human identity | Token exchange (RFC 8693) — token carries both agent and user | Phase 5 |
| No scope enforcement | Scoped tokens from Keycloak + gateway scope check | Phase 3–4 |
| No agent registry | Keycloak + DCR — agents register and get per-agent credentials | Phase 4 |
| No enforcement point | Gateway in the call path | Phase 3 |
| No policy engine | OPA with declarative tier rules | Phase 4 |
| No observability | OpenTelemetry traces across the delegation chain | Phase 5 |

The governance work in Phases 3–5 is not abstract hardening. Each control is the specific answer to a specific problem in this catalogue. That's why we built the ungoverned baseline first.

## What's next

[Post 05: A gateway in the path — tier 1]({% post_url 2026-12-14-gateway-in-path-tier-1 %}) — putting an enforcement point between agents and services, and requiring authenticated agent identity for the first time.
