---
title: "Agent Governance 06: DCR: control versus scale"
date: 2026-12-15
toc: true
tags: ["kubernetes", "ai-agents", "security", "oauth", "dcr", "keycloak"]
series: ["Governing AI agents on Kubernetes"]
excerpt: "Agents self-registering as OAuth clients"
---

<!-- NEEDS-REVIEW checklist (delete before publishing)
- [ ] No secrets, tokens, internal hostnames or IPs — the DCR exchange shows a client_id (UUID) and partial output; confirm no real secrets appear in the redacted output
- [ ] No unreleased F5 product details or internal F5 material
- [ ] Confirmed OK under F5 external publishing rules
- [ ] The SPIFFE+DCR integration section is conceptual, not implemented — make sure it reads as forward-looking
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
    <a href="/assets/ai-agent-governance-series/ai-agent-header-medium-06.jpeg"><img src="/assets/ai-agent-governance-series/ai-agent-header-medium-06.jpeg"></a>
    <figcaption>Agents work on behalf of humans.</figcaption>
</figure>

*Previously in this series: [A gateway in the path]({% post_url 2026-12-14-gateway-in-path-tier-1 %}) covered installing agentgateway, enforcing JWT at tier 1, and routing all three agents through a single enforcement point. By the end of that post, any registered Keycloak client could call docs-service. This post is about how clients get registered.*

## Where we are

The gateway is enforcing JWT validation on the docs route. The knowledge-agent is registered in Keycloak and getting tokens. So far I registered it by hand — clicked through the admin UI, copied a client secret, created a Kubernetes secret. That's documented with screenshots in the prev post.

That won't scale for a fleet of agents, so DCR is the way agents can register themselves.

**Dynamic Client Registration** is defined in [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591). This post walks through the full flow, explains what the initial access token does, and ends with a gotcha that sets up Phase 4.

## What DCR is

Normal OAuth client registration: an administrator logs into the authorization server's admin interface, creates a client, copies the credentials, and puts them somewhere the application can find them. Manual, synchronous, requires human involvement. I've done this to set up OAuth clients in APM. 

DCR: a client registers itself by calling the authorization server's registration endpoint directly. It says "here's my name, here are the grant types I need, here's how I'll authenticate." The server responds with a `client_id` and `client_secret`. The client can now use those to get tokens.

The registration endpoint is protected by an **initial access token** (IAT). Without a valid IAT, the registration request is rejected. This is the gate.

## The full flow in curl

### Step 1: Get an initial access token (admin does this once)

In the Keycloak admin UI: `agent-lab` realm → Clients → Initial access token → Create. Set an expiry (e.g. 300 seconds) and a use count (e.g. 2 — one for each agent instance expected). Copy the token value — you only see it once.

<figure>
    <a href="/assets/ai-agent-governance-series/part-06/screenshot1.png"><img src="/assets/ai-agent-governance-series/part-06/screenshot1.png"></a>
    <figcaption>Set up an IAT for DCR clients</figcaption>
</figure>


### Step 2: Register the new client

```bash
IAT="<initial-access-token>"

curl -s -X POST \
  "https://keycloak.my-f5.com/realms/agent-lab/clients-registrations/openid-connect" \
  -H "Authorization: Bearer ${IAT}" \
  -H "Content-Type: application/json" \
  -d '{
    "client_name": "docs-reader-2",
    "grant_types": ["client_credentials"],
    "token_endpoint_auth_method": "client_secret_basic"
  }' | python3 -m json.tool
```

Response (sensitive values redacted):

```json
{
    "client_id": "a379e4b7-2450-4d61-a360-789d464ba191",
    "client_secret": "<redacted>",
    "client_name": "docs-reader-2",
    "grant_types": ["client_credentials"],
    "scope": "profile email",
    "registration_client_uri": "https://keycloak.my-f5.com/realms/agent-lab/clients-registrations/openid-connect/a379e4b7-...",
    "registration_access_token": "<redacted>"
}
```

The `client_id` is a UUID — Keycloak generated it because I didn't specify one. The `registration_access_token` is a separate token used to update or delete this registration later.

### Step 3: Get an access token

One thing I got wrong: I specified `"token_endpoint_auth_method": "client_secret_basic"` during registration, then tried to use form body parameters to get a token. Those are two different methods.

- `client_secret_basic`: credentials go in an HTTP Basic Auth header (`Authorization: Basic base64(client_id:client_secret)`)
- `client_secret_post`: credentials go as form body fields (`client_id=...&client_secret=...`)

Basic auth is generally preferred because credentials in the Authorization header are less likely to appear in application logs than a request body. Use the `-u` flag in curl:

```bash
CLIENT_ID="a379e4b7-2450-4d61-a360-789d464ba191"
CLIENT_SECRET="<redacted>"

curl -s -X POST \
  "https://keycloak.my-f5.com/realms/agent-lab/protocol/openid-connect/token" \
  -u "${CLIENT_ID}:${CLIENT_SECRET}" \
  -d "grant_type=client_credentials" \
  | python3 -m json.tool
```

Response:

```json
{
    "access_token": "<redacted>",
    "expires_in": 300,
    "token_type": "Bearer",
    "scope": "profile email"
}
```

### Step 4: Call the gateway

```bash
TOKEN="<access_token>"
curl -s -H "Authorization: Bearer ${TOKEN}" "http://<gateway-ip>:8080/docs/1"
# {"id":"1","title":"Return Policy","content":"Items may be returned within 30 days..."}
```

It worked. A client that was never created by an admin — that registered itself at runtime — can authenticate and reach a governed service.

## So why have an IAT?

The initial access token is a time-limited, use-count-limited credential that permits registration. When it's used, the client exists in Keycloak and has its own permanent credentials. The IAT's job is done.

What the IAT controls: **who can register**. It's a gate. Without a valid IAT, the registration endpoint rejects the request.

What the IAT does not control: **what the registered client can do**. By default, `docs-reader-2` received `scope: "profile email"` — Keycloak's default scopes. Not `docs:read`. The gateway's Phase 3 JWT policy checks the issuer and validates the token signature. It does not check whether the token includes `docs:read`. Which means `docs-reader-2`, with no relevant scope at all, got a 200 from the docs endpoint.

My point is: any registered client in the `agent-lab` realm can call any gateway-protected service, regardless of what it's supposed to access. This is because agentgateway is validating the JWT issuer, and enforcing a rate limit, but not enforcing scopes. We'll tackle that in Phase 4 next.

## What the IAT doesn't prevent

**A leaked IAT enables unlimited self-registration** (up to the use count). Anyone who obtains the token before it expires can register new clients. The IAT is as sensitive as any other credential and must be stored and transmitted accordingly.

**The IAT use count is easy to underestimate.** If you're deploying 10 agent instances, you need a count of at least 10. Or you need a way to distribute the same `client_id` and `client_secret` to all instances (at which point DCR is not saving you from shared credentials — it's just pushing the sharing problem down one level). 

So, in my understanding, the IAT used in DCR is similar to actual client id and secret, except:
- DCR means you can have multiple *instances* of an agent register, and they each get their own client_id and client_secret
- An IAT can be scoped by time and use count

So this means that you still need to protect the IAT, and ideally you do that with SPIFFE.

## SPIFFE + DCR: the right architecture

SPIFFE is the most "low-level" answer I have for workload identity in this lab.

The idea: a workload should only be able to obtain the IAT — and therefore register — if it can prove it's the right workload running in the right place. SPIFFE/SPIRE's SVID is a cryptographic assertion that this exact pod image, on this node, in this cluster, is who it claims to be. IMHO, a SPIFFE selectors should include container image.

The integration point is not at Keycloak's registration endpoint directly — Keycloak doesn't speak SPIFFE. Instead, you put a **token dispenser service** in the middle:

```
SPIRE attests workload → pod receives SVID (X.509 cert)
  → pod presents SVID to token dispenser (mTLS)
    → dispenser validates SVID identity
      → dispenser calls Keycloak DCR with its own IAT
        → dispenser returns client_id + client_secret to pod
          → pod uses credentials to get access tokens
```

The IAT never leaves the dispenser. Any workload that gets through SPIRE attestation and matches the dispenser's identity policy gets credentials. Everything else gets nothing. The IAT becomes an internal detail of the dispenser, not a secret that needs distributing.

We haven't built this yet — that's Phase 4 depth. But it's worth understanding now because it shows what DCR is trying to become: not a convenience API for getting credentials, but an automated, policy-controlled entry point to the agent identity system.

## What's next

[Post 07: Tier 2 — per-agent credentials and policy]({% post_url 2026-12-23-per-agent-creds-and-policy %}) — scope enforcement at the gateway, NetworkPolicy to block gateway bypass, and OPA for declarative tier rules. The first post where `docs-reader-2` gets a 403 instead of a 200.
