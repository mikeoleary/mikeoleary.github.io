---
title: "Agent Governance 03: APM in front of Keycloak"
date: 2026-12-04
toc: true
tags: ["kubernetes", "f5", "bigip", "apm", "keycloak", "oidc", "oauth"]
series: ["Governing AI agents on Kubernetes"]
excerpt: "Configuring BIG-IP APM as an OIDC relying party trusting Keycloak — the object chain, three gotchas, and what a working login looks like."
---

<!-- NEEDS-REVIEW checklist (delete before publishing)
- [ ] No secrets, tokens, internal hostnames or IPs — check that app1.my-f5.com and keycloak.my-f5.com are OK to publish or replace with placeholders
- [ ] No unreleased F5 product details or internal F5 material
- [ ] Confirmed OK under F5 external publishing rules
- [ ] All APM field names and UI paths verified against running 21.1 system — this post makes specific claims about field names; double-check before publishing
- [ ] CVE-2026-94127: this post says the OAuth Client/RP path is not affected. Verify this claim against the CVE advisory before publishing.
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
    <a href="/assets/ai-agent-governance-series/ai-agent-header-medium-03.jpeg"><img src="/assets/ai-agent-governance-series/ai-agent-header-medium-03.jpeg"></a>
    <figcaption>Agents work on behalf of humans.</figcaption>
</figure>

*Previously in this series: [Keycloak and workload identity]({% post_url 2026-12-03-keycloak-and-workload-identity %}) covered standing up AKS, Keycloak via the K8s Operator, and SPIRE for pod identity.*

## Where we are

By the end of post 02, Keycloak was running in the cluster with the `agent-lab` realm, three human users, and SPIRE issuing SVIDs to agent pods. The missing piece: a human user can't log in through BIG-IP yet. APM doesn't know about Keycloak, and Keycloak doesn't know about APM.

This post covers APM as OIDC Relying Party. When it's done, a user who hits the BIG-IP VIP gets redirected to Keycloak's login page, authenticates there, and gets redirected back to APM which establishes an authenticated session.

### The design decision (from Phase 0)

APM is not the authorization server in this architecture. Keycloak is. APM is the **relying party** — it accepts tokens that Keycloak issues and trusts Keycloak as the identity provider. This matters because BIG-IP v21.1 doesn't support RFC 8693 token exchange as a native grant type, and token exchange is non-negotiable for the tier 3 flow. So all token issuance lives in Keycloak. APM adds the enterprise feel. A familiar place to orchestrate login, TLS termination, session management, and in future phases, device posture and additional controls.

## The object chain in APM

APM's OIDC RP configuration is a chain of four objects, each depending on the previous:

1. **Provider** — describes Keycloak: where its endpoints are, what keys it signs tokens with. APM auto-discovers this from Keycloak's `/.well-known/openid-configuration` endpoint.
2. **OAuth Server** — how APM identifies itself to Keycloak: mode (client), the client_id and client_secret you registered in Keycloak, which Provider to use.
3. **Request objects** — HTTP request templates for the two calls APM makes to Keycloak: the authorization redirect (sending the user to Keycloak's login page) and the token exchange (trading the auth code for tokens).
4. **Access Policy** — the VPE flow that ties it together: unauthenticated request → OAuth Client agent (which uses all of the above) → Allow.

Then you attach the access policy to a virtual server.

### Step 1 — Keycloak side: create the APM client

Before touching APM, create a client record in Keycloak for APM. In the `agent-lab` realm (check the realm selector — see below):

- Client type: OpenID Connect
- Client authentication: ON (confidential client, so it has a secret)
- Authentication flow: Standard flow (authorization code) only
- Redirect URIs: placeholder for now — you'll fill in the exact APM callback URI after creating the OAuth Server object

Save, go to the Credentials tab, copy the client secret.

Verify the discovery endpoint is reachable from BIG-IP's data plane:

```bash
# From BIG-IP bash (not tmsh)
curl -k https://keycloak.my-f5.com/realms/agent-lab/.well-known/openid-configuration
```

You should get back a JSON document with `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`. If this fails with a DNS error, the problem is data-plane routing — APM's OAuth objects resolve DNS through TMM, not the management interface. Check **Network > Routes** (not system routing) and your data-plane DNS resolver under **System > Configuration > Device > DNS**.

### Step 2 — APM: Provider object

<figure>
    <a href="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-1.png"><img src="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-1.png"></a>
</figure>

**Access → Federation → OAuth Client/Resource Server → Provider** → Create

| Field | Value |
|---|---|
| Name | keycloak-provider |
| Type | Custom (or the closest generic OIDC option available) |
| OpenID URI | `https://keycloak.my-f5.com/realms/agent-lab/.well-known/openid-configuration` |

Click **Discover**. APM fetches the discovery document and fills in the authorization, token, and JWKS endpoints. Verify the populated values match the curl output from step 1.

If Discover fails with an SSL error, APM's bundle doesn't trust Keycloak's certificate. Import the CA or use a cert from a trusted chain.

### Step 3 — APM: OAuth Server object

<figure>
    <a href="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-2.jpg"><img src="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-2.jpg"></a>
</figure>

**Access → Federation → OAuth Client/Resource Server → OAuth Server** → Create

| Field | Value |
|---|---|
| Name | keycloak-server |
| Mode | Client |
| Provider | keycloak-provider |
| DNS Resolver | (select a data-plane resolver) |
| Client ID | (the client_id from Keycloak — must match exactly) |
| Client Secret | (from Keycloak credentials tab) |
| Client's ServerSSL Profile | serverssl or a profile that trusts Keycloak's CA |

After saving, the APM UI will show you the callback URI APM expects. It's typically `https://<your-vip>/oauth/client/redirect`. Go back to Keycloak and update the client's Valid Redirect URIs to this exact value, no wildcard, no trailing slash.

### Step 4 — APM: Request objects

**Access → Federation → OAuth Client/Resource Server → Requests**

APM needs two request objects. If your version has pre-built defaults, use them as a starting point. If not, here's what each one needs.

<figure>
    <a href="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-3.jpg"><img src="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-3.jpg"></a>
</figure>

**Auth Redirect Request** (HTTP method: GET, Type: auth-redirect-request):

| Parameter Name | Parameter Type |
|---|---|
| `client_id` | client-id |
| `redirect_uri` | redirect-uri |
| `response_type` | custom — value: `code` |
| `scope` | scope |

Do not add `state` — APM adds it automatically.

<figure>
    <a href="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-4.jpg"><img src="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-4.jpg"></a>
</figure>

**Token Request** (HTTP method: POST, Type: token-request):

| Parameter Name | Parameter Type |
|---|---|
| `grant_type` | grant-type |
| `redirect_uri` | redirect-uri |
| `client_id` | client-id |
| `client_secret` | client-secret |

Do not add `code` — APM adds it automatically.

An empty Token Request object (no parameters) will silently fail — the token exchange call to Keycloak will be missing the required fields. This was my first blocker in this phase.

<figure>
    <a href="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-5.jpg"><img src="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-5.jpg"></a>
</figure>

### Step 5 — APM: Access Policy

**Access → Profiles/Policies → Access Profiles (Per-Session Policies)** → Create

Create a profile (type: LTM-APM or ALL), then click Edit to open the VPE.

The policy flow:

```
Start → [OAuth Client agent] → Allow
                ↓ (failure)
              Deny
```

OAuth Client agent settings:
- Grant Type: Authorization Code
- OpenID Connect: Enabled
- Server: keycloak-server
- Redirect URI: `/oauth/client/redirect`
- Scope: `openid profile email`
- Authentication Redirect Request: (the auth-redirect-request from step 4)
- Token Request: (the token-request from step 4)

Apply and close.

<figure>
    <a href="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-6.jpg"><img src="/assets/ai-agent-governance-series/part-03/big-ip-screenshot-6.jpg"></a>
</figure>

### Step 6 — Virtual Server

The access policy attaches to a virtual server. Port 443, with a client SSL profile. For Phase 1 the pool can be anything — Keycloak itself, or a simple test page. The APM policy runs before the request reaches the pool.

## Getting it working

### The three things that blocked me

**1. Empty Token Request parameters.** The Token Request object had no parameters when I created it. APM does not auto-populate them. The token exchange call to Keycloak was missing `grant_type`, `redirect_uri`, `client_id`, and `client_secret`, so Keycloak rejected it. Added the four parameters with their correct APM parameter types (see step 4 above) and it worked.

**2. Wrong parameter types on the Auth Redirect Request.** I had `response_type` configured as parameter type `response-type` (a named type in APM) rather than `custom` with value `code`. I also had `state` as an explicit parameter, which conflicts with APM adding it automatically. Removed `state`, changed `response_type` to type `custom`, value `code`.

**3. Client created in the wrong Keycloak realm.** APM was sending the right issuer (`agent-lab`) in the discovery URL, so the discovery and redirect were correct. But the actual client record had been created while the Keycloak admin UI was showing the `master` realm. Keycloak reported "Client not found." The fix: recreate the client in `agent-lab`. The lesson: the realm selector in the Keycloak UI is easy to miss. Check it before creating anything.

## What a working login looks like

```
Browser → https://app1.my-f5.com/
  → APM intercepts (not authenticated)
  → 302 redirect to https://keycloak.my-f5.com/realms/agent-lab/protocol/openid-connect/auth?
       client_id=f5-apm-client&redirect_uri=https://app1.my-f5.com/oauth/client/redirect&...
  → User logs in at Keycloak
  → 302 redirect to https://app1.my-f5.com/oauth/client/redirect?code=<auth-code>
  → APM exchanges code for tokens at Keycloak's token endpoint
  → Session established
  → Request proxied to pool
```

In APM's session viewer (**Access → Overview → Active Sessions**), you can see the policy trace with each step marked pass or fail. The session variables include `session.oauth.client.last.id_token` with the claims from Keycloak — `sub`, `email`, `realm_access`.

### Diagnostics when it doesn't work

Three places to look, in this order:

1. **APM session variables.** Access → Overview → Active Sessions → click the session → check `session.oauth.client.last.errMsg` and `session.logon.last.result`. These tell you the exact OAuth error.
2. **Keycloak admin console → Events → Login Events.** Keycloak logs every authentication attempt with the result and reason.
3. **DNS/routing.** If you get "HTTP error 503, DNS lookup failed" in APM logs, it's the data-plane DNS resolver, not the management-plane DNS. The OAuth calls go out through TMM. Check **Network → Routes**, not the system routing table.

## Phase 1 is done

The identity foundation is in place:
- AKS cluster, namespaces, CIS-based BIG-IP integration
- Keycloak as the user directory and authorization server
- SPIRE issuing SVIDs to agent pods
- APM as the human login gateway, trusting Keycloak

Nothing governs agents yet. Next we will build the ungoverned baseline — the three mock services and three simple agents with static credentials — so we have a concrete "before" to compare against.

### What's next

[Post 04: The ungoverned baseline]({% post_url 2026-12-07-the-ungoverned-baseline %}) — building the mock services and agents, and cataloguing everything that's wrong with static credentials before we fix it.
