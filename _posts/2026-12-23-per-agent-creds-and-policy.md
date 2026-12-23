---
title: "Agent Governance 07: Per-agent creds and policy"
date: 2026-12-23
toc: true
tags: ["kubernetes", "ai-agents", "security", "oauth", "jwt", "gateway", "policy"]
series: ["Governing AI agents on Kubernetes"]
excerpt: "Give each agent an identity including scopes. Scope enforcement doesn't require an enterprise license after all."
---

<!-- NEEDS-REVIEW checklist (delete before publishing)
- [ ] No secrets, tokens, internal hostnames or IPs — `keycloak.my-f5.com` is the external hostname used in this lab; confirm you're comfortable publishing it
- [ ] No unreleased F5 product details or internal F5 material
- [ ] Confirmed OK under F5 external publishing rules
- [ ] Post 05 said "OAuth scope restriction: Enterprise only" — this post corrects that. Confirm the correction is accurate for agentgateway v1.8.1.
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
    <a href="/assets/ai-agent-governance-series/ai-agent-header-medium-07.jpeg"><img src="/assets/ai-agent-governance-series/ai-agent-header-medium-07.jpeg"></a>
    <figcaption>Agents work on behalf of humans.</figcaption>
</figure>

*Previously in this series: [Dynamic client registration — control versus scale]({% post_url 2026-12-15-dynamic-client-registration %}) covered how agents can self-register with an OAuth server and what controls you need around that endpoint. Now we apply those credentials to tier 2.*

## Where we are

After Phase 3, the gateway is in the path for all three agents, but the enforcement is uneven. The knowledge-agent needs a **valid** JWT to reach docs-service. The ticket-agent and refund-agent pass through *without any authentication at all* — the gateway is there, but it isn't checking anything for them.

Tier 2 adds the missing pieces for the ticket-agent and refund-agent:

- Each agent gets its own Keycloak client with **narrow, named scopes**
- The gateway enforces that the right agent uses the right scope for the right operation
- A Rego policy file documents the same rules as code, independent of the gateway

The blog post also corrects something I got wrong in [post 05]({% post_url 2026-12-14-gateway-in-path-tier-1 %}): I said OAuth scope restriction requires an enterprise gateway license. It doesn't. That story is below.

## What I set out to do

The tier 2 controls from the architecture:

> Per-agent credentials, narrow scopes, per-agent rate limits, policy engine, full audit log.

In practice:
1. Create Keycloak clients for `ticket-agent` and `refund-agent`, each with its own scopes
2. Rewrite both agents to use JWTs (same pattern as knowledge-agent in Phase 3)
3. Add gateway policies that enforce scope (`scopes` claim) AND agent identity (`azp` claim) — so ticket-agent's token can't be used to call billing-service, even accidentally

## Tier 2 enforcement

### Scope enforcement update

I incorrectly thought that scope enforcement required the enterprise license of agentgateway from Solo.io. I was planning to either get a trial license or deploy OPA as a workaround.

Before starting Phase 4, I (well, my coding agent) ran `kubectl explain` against the installed CRD:

```bash
kubectl explain agentgatewaypolicy.spec.traffic
```

The output listed `authorization` as a field. It dug in:

```bash
kubectl explain agentgatewaypolicy.spec.traffic.authorization --recursive
```

```
FIELDS:
  action    <string>  enum: Allow, Deny, Require
  policy    <Object>
    matchExpressions  <[]string>
```

CEL expressions, evaluated inline by the gateway. This meant that:

- No enterprise license is needed for us to allow/deny traffic based on the`scopes` claim. 
- Therefore, no external service for auth, like Open Policy Agent (OPA) needed.

See the agentgateway CEL schema (published on GitHub as `schema/cel.md`) to understand what variables are available. The relevant lines:

```
|`jwt`     |object| jwt contains the claims from a verified JWT token |
|`jwt.*`   |any   |                                                   |
```

The `jwt.*` wildcard means every claim in the validated JWT is accessible as `jwt.<claim-name>`. So `jwt.azp`, `jwt.scope`, `jwt.sub` — all available. No special configuration.

This changes the story! Scope + identity enforcement is open-source, inline, available now.

#### A quick note on CEL

CEL (Common Expression Language) is a lightweight expression language, originally from Google. If you know Go or Python, the syntax is familiar. It's intentionally limited — no loops, no state — which makes it safe to evaluate untrusted expressions at high throughput.

For our purposes: CEL expressions return true or false. `allow` fires when the expression is true. The gateway uses this to decide whether to pass the request through.

An example expression that would match a valid ticket-agent GET request:

```
jwt.azp == "ticket-agent" && request.method == "GET" && "tickets:read" in jwt.scope.split(" ")
```

Three conditions joined with `&&`: the right agent, the right HTTP method, and the right scope in the token. All three must be true.

#### Understanding azp

The `azp` claim (authorized party) is worth calling out. It's the client ID that obtained the JWT — set by the authorization server when the token was issued.

For ticket-agent, `azp` is `"ticket-agent"`. For refund-agent, it's `"refund-agent"`. If a misconfigured refund-agent somehow obtained a token with `tickets:write` in its scopes, it would still fail the `jwt.azp == "ticket-agent"` check. The gateway binds each token to the specific client that requested it.

This means the security doesn't just rely on "does this token have the right scopes." It also asks: "did the right agent request this token?" Those are two different things.

### Keycloak setup

Three new custom client scopes in the `agent-lab` realm: `tickets:read`, `tickets:write`, `refunds:write`.

One thing to get right: when you create a custom scope in Keycloak, **"Include in token scope" is off by default.** The scope is defined, it can be assigned to clients, but it won't appear in issued JWTs. Toggle it on. I missed this originally, which ended up being a learning experience. I realized my tokens included default scopes but not the custom ones until I toggled this.

Then two new clients:

- `ticket-agent`: Client authentication ON, Service accounts enabled (this is what makes client credentials work). Default client scopes: `tickets:read`, `tickets:write`.
- `refund-agent`: Same settings. Default client scope: `refunds:write` only — read is not needed for the refund workflow.

Create Kubernetes Secrets for each:

```bash
kubectl create secret generic ticket-agent-credentials -n agents \
  --from-literal=client-id=ticket-agent \
  --from-literal=client-secret=<from-keycloak-credentials-tab>

kubectl create secret generic refund-agent-credentials -n agents \
  --from-literal=client-id=refund-agent \
  --from-literal=client-secret=<from-keycloak-credentials-tab>
```

### Rewriting the agents

The ticket-agent and refund-agent in Phase 2 used a static API key. Now they follow the same pattern as knowledge-agent: fetch a JWT from Keycloak on startup, cache it, refresh it 30 seconds before expiry.

The structure is the same for all three agents:

```javascript
function fetchToken() {
  // POST to /realms/agent-lab/protocol/openid-connect/token
  // grant_type=client_credentials, client_id, client_secret
  // stores result in cachedToken and sets tokenExpiry
}

async function getToken() {
  if (!cachedToken || Date.now() >= tokenExpiry) {
    await fetchToken();
  }
  return cachedToken;
}

// In the request function: Authorization: Bearer ${token}
```

One small code bug I introduced: I wrote a reusable `request(method, path, body)` helper function, then fetched the token in `runLoop()` as a local variable and tried to use it inside `request()`. JavaScript scope doesn't work that way — `request()` can't see local variables from `runLoop()`. Fix: add `token` as a fourth parameter to `request()`.

```javascript
function request(method, path, body, token) {  // token is now explicit
  // ...
  headers: { 'Authorization': `Bearer ${token}` }
}

async function runLoop() {
  const token = await getToken();
  const result = await request('POST', '/tickets', payload, token);  // passed in
}
```

### The gateway policies

Each tier 2 service gets its own `AgentgatewayPolicy` with two layers: JWT validation (same as tier 1) and an authorization block.

```yaml
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: ticket-jwt-auth
  namespace: tools
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: ticket-route
  traffic:
    jwtAuthentication:
      mode: Strict
      providers:
      - issuer: "https://keycloak.my-f5.com/realms/agent-lab"
        jwks:
          remote:
            url: "http://keycloak-service.identity.svc.cluster.local:8080/realms/agent-lab/protocol/openid-connect/certs"
    authorization:
      action: Allow
      policy:
        matchExpressions:
        - 'jwt.azp == "ticket-agent" && request.method == "GET" && "tickets:read" in jwt.scope.split(" ")'
        - 'jwt.azp == "ticket-agent" && request.method == "POST" && "tickets:write" in jwt.scope.split(" ")'
```

For `action: Allow` with multiple expressions: any single matching expression allows the request. So GET-with-read OR POST-with-write passes. Anything else — wrong agent, wrong method, missing scope — is denied.

The refund policy is simpler:

```yaml
    authorization:
      action: Allow
      policy:
        matchExpressions:
        - 'jwt.azp == "refund-agent" && request.method == "POST" && "refunds:write" in jwt.scope.split(" ")'
```

## Three things that broke

### 1. `authorization` is an Object, not an array

My first attempt:

```yaml
    authorization:
    - action: Allow
      policy:
        ...
```

Error from the server:

```
strict decoding error: unknown field "spec.traffic.authorization[0].action"
```

The `[0]` in the error is the tell. I'd written a YAML list; the CRD expects a single embedded object. `kubectl explain` shows `authorization <Object>` not `<[]Object>`. The fix is to remove the leading dash and unindent one level.

Rule of thumb: check `kubectl explain <resource>.<path>` before writing CRD-based YAML. The difference between `<Object>` and `<[]Object>` is a list vs a map, and the YAML looks completely different.

### 2. Keycloak scopes missing from tokens

After fixing the YAML, both agents still got 403 "authorization failed." I decoded a token from inside the agent pod to see what was actually there:

```bash
kubectl exec -n agents deployment/ticket-agent -- node -e "
const http = require('http');
const body = 'grant_type=client_credentials' +
  '&client_id=' + encodeURIComponent(process.env.CLIENT_ID) +
  '&client_secret=' + encodeURIComponent(process.env.CLIENT_SECRET);
const req = http.request({
  hostname: process.env.KEYCLOAK_HOST, port: 8080,
  path: '/realms/' + process.env.KEYCLOAK_REALM + '/protocol/openid-connect/token',
  method: 'POST',
  headers: {'Content-Type':'application/x-www-form-urlencoded','Content-Length':Buffer.byteLength(body)}
}, res => {
  let d=''; res.on('data',c=>d+=c);
  res.on('end',()=>{
    const t = JSON.parse(d).access_token;
    const claims = JSON.parse(Buffer.from(t.split('.')[1],'base64url').toString());
    console.log(JSON.stringify({azp: claims.azp, scope: claims.scope}, null, 2));
  });
});
req.write(body); req.end();
"
```

Output:

```json
{
  "azp": "ticket-agent",
  "scope": "email profile" ## where are my custom scopes?!
}
```

No `tickets:read` or `tickets:write`. I'd created the scopes and assigned them to the client, but "Include in token scope" was toggled off. It's off by default for custom scopes in Keycloak. Toggle it on for each scope, restart the pods, and the claims appear.

This also means the JWT was valid — the gateway accepted it. The CEL authorization rule evaluated `jwt.scope.split(" ")` and found `["email", "profile"]`. Neither contains `tickets:read`. Denied. So my enforcement system was working!

### 3. A scope name typo

After fixing the toggle, ticket-agent started returning 200s. Refund-agent was still getting 403s. I checked the token for refund-agent and found `"scope": "refund:write email profile"`. My gateway policy checked for `"refunds:write"`

Spot the difference? (One has an `s`). Keycloak had the scope named `refund:write`. I updated my custom scope in Keycloak, restarted the pod so it got a new JWT, and the JWT then satisfied the policy.

## Final updates

### Policy as code without deploying OPA

The original plan included deploying OPA as an 'external policy engine'. I was going to use it via the gateway's `extAuth` field. I decided against it, for now.

CEL already enforces the rules. OPA would add an external service, an HTTP adapter to translate between the gateway's extAuth protocol and OPA's REST API, and operational complexity. 

What OPA *would* add is a **separation between the enforcement point and the policy decision point.** With CEL, the policy lives inside the gateway config (an `AgentgatewayPolicy` YAML). With OPA, the policy lives in a separate Rego file that a security team can own, review, and test independently of the gateway config. If this was prod, we'd separate the policy engine (OPA) from enforcement (agentgateway).

### NetworkPolicy

The correct network control here is a Kubernetes NetworkPolicy on the `tools` namespace: allow ingress only from `agentgateway-system`, deny everything else.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-gateway-only
  namespace: tools
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: agentgateway-system
```

I applied it, now the agents cannot call the tools directly, they can only call the gateway. (Even if they could call the tools, the tools only accept connections from the gateway because the gateway is inserting a header they expect.)

### What's working now

```
ticket-agent
  → Keycloak (get JWT: azp=ticket-agent, scope=tickets:read tickets:write)
  → agent-gateway (validate JWT, check azp + scope via CEL)
  → ticket-service (x-api-key injected by gateway)

refund-agent
  → Keycloak (get JWT: azp=refund-agent, scope=refunds:write)
  → agent-gateway (validate JWT, check azp + scope via CEL)
  → billing-service (x-api-key injected by gateway)
```

If ticket-agent tries to reach billing-service: 403, `azp == "ticket-agent"` fails the refund policy. If anything tries to reach a tier 2 route without a token: 401. If the token is valid but missing the right scope: 403.

The accidental best test of the system came from the config bugs above: I had a working ticket-agent and a 403-ing refund-agent at the same time (due to typo in scope with missing 's'). That demonstrated scope enforcement.

## What's next

[Post 08: Tier 3 — token exchange and the delegation chain](/posts/08-tier-3-token-exchange) is where the architecture gets interesting. The refund-agent needs to carry the human user's identity into the billing-service call, so the finance approver's audit log shows who authorized the refund — not just which agent made the call. That requires RFC 8693 token exchange, an enterprise gateway feature, and a small approval service.
