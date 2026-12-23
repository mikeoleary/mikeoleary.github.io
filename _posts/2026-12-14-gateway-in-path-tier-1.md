---
title: "Agent Governance 05: A gateway in the path"
date: 2026-12-14
toc: true
tags: ["kubernetes", "ai-agents", "security", "oauth", "jwt", "gateway"]
series: ["Governing AI agents on Kubernetes"]
excerpt: "Putting an enforcement point between agents and services"
gallery:
  - url: /assets/ai-agent-governance-series/part-05/screenshot1.jpg
    image_path: /assets/ai-agent-governance-series/part-05/screenshot1.jpg
  - url: /assets/ai-agent-governance-series/part-05/screenshot2.jpg
    image_path: /assets/ai-agent-governance-series/part-05/screenshot2.jpg
  - url: /assets/ai-agent-governance-series/part-05/screenshot3.jpg
    image_path: /assets/ai-agent-governance-series/part-05/screenshot3.jpg
---

<!-- NEEDS-REVIEW checklist (delete before publishing)
- [ ] No secrets, tokens, internal hostnames or IPs — `keycloak.my-f5.com` is the external hostname used in this lab; confirm you're comfortable publishing it
- [ ] No unreleased F5 product details or internal F5 material
- [ ] Confirmed OK under F5 external publishing rules
- [ ] agentgateway is an open-source project (Apache 2.0); confirm the description of Solo.io enterprise vs open-source tier boundary is accurate for the current release
- [ ] Every command and config in the post was run against the real cluster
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
    <a href="/assets/ai-agent-governance-series/ai-agent-header-medium-05.jpeg"><img src="/assets/ai-agent-governance-series/ai-agent-header-medium-05.jpeg"></a>
    <figcaption>Agents work on behalf of humans.</figcaption>
</figure>

*Previously in this series: [The ungoverned baseline]({% post_url 2026-12-07-the-ungoverned-baseline %}) catalogued what's wrong with static agent credentials — secret in plain text in an env var, no human identity on calls, no enforcement point. Now we start fixing it.*

## Where we are

Now that are agents and services are working, we'll create an **enforcement point between agents and services.** Every agent currently calls every service directly, by DNS name, with a static key. Any security control would currently sit within the service's code.

The fix is a **gateway** in the path of every agent-to-service call, where we can enforce identity, rate limits, and eventually policy — without touching the service code.

This post covers Phase 3: getting that gateway installed, putting tier 1 controls on it (JWT enforcement and rate limiting for the knowledge-agent), and routing all three agents through it. It is not a clean story so I'll explain what broke too. 

## Choosing the gateway

I settled on [agentgateway](https://agentgateway.dev) — an open-source project purpose-built for AI agent traffic, built on top of the Kubernetes Gateway API.

One thing I got wrong early: I was reading the enterprise docs at `docs.solo.io/agentgateway/kubernetes/` and concluded that JWT validation required a commercial license. The Solo.io sales team pushed back adn didn't give me a trial licencse to cover licensed features. The open-source docs are at `agentgateway.dev`, and they show most of this can be done with open source.

Feature tier breakdown for what we need in this lab:

| Feature | Tier |
|---------|------|
| JWT authentication | Open-source |
| Local rate limiting | Open-source |
| RFC 8693 token exchange | Open-source |
| OAuth scope restriction | Enterprise |
| On-behalf-of identity propagation | Enterprise |

For Phase 3 (JWT enforcement, rate limiting), open-source is enough. I'll need an enterprise license in Phase 4 for scope enforcement. That's actually a better story for this blog — here's what open-source buys you, here's the exact moment you need a license.

## Installing agentgateway

agentgateway runs on top of the [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/), so set that up first:

```bash
# Step 1: Kubernetes Gateway API CRDs (v1.7.0)
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml

# Step 2: agentgateway CRDs
helm upgrade --install agentgateway-crds \
  oci://ghcr.io/agentgateway/charts/agentgateway-crds \
  --version 1.8.1 --namespace agentgateway-system --create-namespace --wait

# Step 3: agentgateway control plane
helm upgrade --install agentgateway \
  oci://ghcr.io/agentgateway/charts/agentgateway \
  --version 1.8.1 --namespace agentgateway-system --create-namespace --wait
```

The control plane comes up in `agentgateway-system`. Verify with `kubectl get pods -n agentgateway-system` and `kubectl api-resources --api-group=agentgateway.dev`.

## The Gateway API model

If you haven't used Gateway API before, there are three resources to understand:

**GatewayClass** — created by the Helm chart. Names the controller (`agentgateway.dev/agentgateway`). You don't create this.

**Gateway** — you create this. Declares a listener (port and protocol). The controller reads it and creates a proxy pod.

**HTTPRoute** — attaches to a Gateway. Matches requests by path, routes them to a backend Service. This is where you add header modifications.

**AgentgatewayPolicy** — agentgateway's own CRD. Attaches to a Gateway or HTTPRoute. This is where JWT validation and rate limiting live.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: agent-gateway
  namespace: agentgateway-system
spec:
  gatewayClassName: agentgateway
  listeners:
  - name: http
    port: 8080
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: All
```

## JWT enforcement for the knowledge-agent

The knowledge-agent needs to present a valid JWT to reach the docs-service. That means two things:

1. Register the agent as a Keycloak client so it can get tokens.
2. Create an `AgentgatewayPolicy` that tells the gateway what to look for.

Keycloak client registration is manual for now (Phase 4 handles this via DCR for all agents). In the Keycloak admin UI: `agent-lab` realm → Clients → Create. Client authentication ON, grant types: service accounts only. Assign the `docs:read` scope.

{% include gallery id="gallery" caption="Creating client in KeyCloak" %}

The policy that configures agentgateway to validate a JWT, checking the issuer field:

```yaml
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: docs-jwt-auth
  namespace: tools
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: docs-route
  traffic:
    jwtAuthentication:
      mode: Strict
      providers:
      - issuer: "https://keycloak.my-f5.com/realms/agent-lab"
        jwks:
          remote:
            url: "http://keycloak-service.identity.svc.cluster.local:8080/realms/agent-lab/protocol/openid-connect/certs"
```

Notice: the `issuer` is the external Keycloak URL, but the JWKS `url` is the internal service DNS name. These are independent. The issuer must match the `iss` claim in the JWT. The JWKS URL is just where the gateway fetches public keys — using the internal URL is fine and avoids an external hop.

The rate limit policy is a separate `AgentgatewayPolicy` on the same route:

```yaml
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: docs-rate-limit
  namespace: tools
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: docs-route
  traffic:
    rateLimit:
      local:
      - requests: 100
        unit: Minutes
```

One thing I got wrong here: I used the standalone (non-Kubernetes) config format and wrote `localRateLimit` with `maxTokens`/`tokensPerFill`/`fillInterval`. All of those are wrong in the Kubernetes CRD. The correct path is `spec.traffic.rateLimit.local[]` with `requests` and `unit`. The standalone format and the Kubernetes CRD have different field names for the same features — always check the type definitions, not the standalone examples.

## Updating the knowledge-agent

The agent needs to do two new things: get a JWT from Keycloak before making calls, and cache it so it doesn't fetch a new one every 10 seconds.

The core of the new agent loop:

```javascript
async function getToken() {
  if (!cachedToken || Date.now() >= tokenExpiry) {
    await fetchToken(); // POST to Keycloak token endpoint
  }
  return cachedToken;
}

async function callDocsService() {
  const token = await getToken();
  // Authorization: Bearer <token> header instead of x-api-key
}
```

The client ID and secret come from a Kubernetes Secret — not a plain `env:` block. That's the first tangible improvement over Phase 2:

```bash
kubectl create secret generic knowledge-agent-credentials \
  --namespace agents \
  --from-literal=client-id=knowledge-agent \
  --from-literal=client-secret=<from-keycloak>
```

```yaml
env:
- name: CLIENT_ID
  valueFrom:
    secretKeyRef:
      name: knowledge-agent-credentials
      key: client-id
- name: CLIENT_SECRET
  valueFrom:
    secretKeyRef:
      name: knowledge-agent-credentials
      key: client-secret
```

The client secret is no longer hardcoded in the Deployment YAML — it comes from a Kubernetes Secret via secretKeyRef.

## The five things that broke

**1. Old image still running.** I updated the source code for the knowledge agent container image, but didn't run `az acr build`, so my first test was running the old agent (using static API keys) instead of the new agent (which calls keycloak and gets an access token). This was obvious once I saw the agent fail because it didnt have it's expected API key value. 

**2. Wrong Keycloak service name.** I hardcoded `keycloak.identity.svc.cluster.local` in both the agent deployment and the JWT policy JWKS URL. The actual Kubernetes Service is named `keycloak-service`. Always `kubectl get services -n identity` before hardcoding a DNS name.

**3. JWT issuer mismatch.** The gateway returned 401 with "authentication failed." I'd written the policy issuer as the internal service URL. But Keycloak stamps tokens with its configured `frontendUrl` — in this lab, `https://keycloak.my-f5.com/realms/agent-lab`. The two don't match, and JWT validation is a string equality check on the `iss` claim. **This was actually nice to see**: it meant that agentgateway was enforcing the issuer field from my configuration CRD. Once I updated the policy, things worked fine. 

Diagnosis: exec into the agent pod and decode the token to see what `iss` actually says:

```bash
kubectl exec -n agents deployment/knowledge-agent -- node -e "
const http = require('http');
const body = 'grant_type=client_credentials&client_id=' + encodeURIComponent(process.env.CLIENT_ID) + '&client_secret=' + encodeURIComponent(process.env.CLIENT_SECRET);
const req = http.request({
  hostname: process.env.KEYCLOAK_HOST,
  port: parseInt(process.env.KEYCLOAK_PORT),
  path: '/realms/' + process.env.KEYCLOAK_REALM + '/protocol/openid-connect/token',
  method: 'POST',
  headers: {'Content-Type': 'application/x-www-form-urlencoded', 'Content-Length': Buffer.byteLength(body)}
}, res => {
  let d=''; res.on('data', c => d+=c); res.on('end', () => {
    const t = JSON.parse(d).access_token;
    const claims = JSON.parse(Buffer.from(t.split('.')[1], 'base64url').toString());
    console.log(JSON.stringify({iss: claims.iss, azp: claims.azp, scope: claims.scope}, null, 2));
  });
});
req.write(body); req.end();
"
```

That showed `"iss": "https://keycloak.my-f5.com/realms/agent-lab"`. Fixed the policy issuer. The lesson: **always decode a real token from your environment before writing a JWT policy.**

**4. docs-service still checking x-api-key.** After JWT started passing, the error changed from "authentication failed" (gateway rejecting the token) to `{"error":"invalid or missing api key"}` (docs-service rejecting the request). The gateway validated the JWT and forwarded the request — but docs-service has its own API key check from Phase 2.

This is an interesting design question. Should docs-service re-implement auth? No: the gateway is the enforcement point. Duplicating auth logic in the backend means two places to update when policy changes.

The fix: the HTTPRoute injects the `x-api-key` header before the request reaches the backend.

```yaml
rules:
- matches:
  - path:
      type: PathPrefix
      value: /docs
  filters:
  - type: RequestHeaderModifier
    requestHeaderModifier:
      add:
      - name: x-api-key
        value: "docs-static-key-change-me"
  backendRefs:
  - name: docs-service
    port: 3000
```

This reframes what the docs-service check *means*: it's no longer verifying the agent's identity (the gateway does that). It's verifying that the request came through the gateway — a **gateway-origin check**. The agent credential is gone; only the gateway knows the value being injected.

In production you'd use mTLS between the gateway and backend for this. For the lab I'll use header injection. 

**5. Duplicate headers on ticket and billing routes.** The ticket-agent and refund-agent still send their own `x-api-key` headers. I used `add` on those routes initially, which appends a header value rather than replacing. Node.js joins duplicate headers with a comma, so the backend saw `ticket-static-key-change-me, ticket-static-key-change-me` — a string, not what the equality check expected. Fix: use `set` on those routes, which replaces any existing value.

## Routing all agents through the gateway

After tier 1 was working, I added HTTPRoutes for the ticket and billing services and updated the ticket-agent and refund-agent env vars to point at the gateway instead of the services directly.

No code changes, no image rebuilds — just env var updates. The agents still use their old API key headers; the gateway injects the correct values and proxies the request. This shows something useful: **you can put a gateway in the call path without touching agent code.** The governance layer is independent of the agent implementation.

At this point, only knowledge-agent has JWT enforcement. Ticket-agent and refund-agent pass through unauthenticated. That's intentional — they demonstrate the gateway is in the path for all traffic, but tier 2 and 3 controls come in Phases 4 and 5.

## The state after Phase 3

```
knowledge-agent → JWT (Keycloak) → agent-gateway (validate JWT, inject x-api-key) → docs-service
ticket-agent → agent-gateway (inject x-api-key, no JWT check yet) → ticket-service
refund-agent → agent-gateway (inject x-api-key, no JWT check yet) → billing-service
```

What's better than Phase 2:
- An enforcement point exists. All agent traffic passes through one place.
- knowledge-agent credentials are in a Kubernetes Secret, not a plain env var.
- Unauthenticated requests to docs-service return 401.
- Rate limiting is in place for tier 1.

What's still missing:
- No NetworkPolicy to block agents calling services directly (bypassing the gateway). That's Phase 4.
- Ticket-agent and refund-agent have no JWT enforcement yet.
- No scope checking — any registered client in the `agent-lab` realm can call docs-service. That becomes obvious in the DCR post.

## What's next

[Post 06: Dynamic client registration — control versus scale](/posts/06-dynamic-client-registration) — using an initial access token to self-register a new agent client without admin intervention, and demonstrating exactly why scope enforcement needs to come next.
