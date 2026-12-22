---
name: pending-saml-cert-kb-save
description: Queued KB save — Domo SAML auth request signing cert rotation (Jan 2027 forum announcement); blocked on mdrag graphiti bug fix.
type: project
---

# Pending KB save: Domo SAML cert rotation announcement

**Why queued:** Jae said "let's file this away" (2026-12-22, DUG thread 1797878202.645439). Ingest attempted; mdrag pipeline down — `ingest/web` fails with `Graphiti.__init__() got an unexpected keyword argument 'llm_client'`, `ingest/text` 500s. Details: [[reference/gotchas/environment-tooling.md]].

**Source:** https://community-forums.domo.com/main/discussion/71395/important-domo-to-rotate-saml-auth-request-signing-certificate-jan-2027 (Dan Brinton, Domo, 2026-12-21)
**Route:** `domo-community-forums` collection, id `6a78011bebca85fd17cbe211`

**Key content to preserve on retry:**
- Domo's SAML auth request signing cert expires Jan 27, 2027; new cert (expires June 2028) downloadable early Jan 2027; cutover on/before Jan 27 (exact time TBD)
- Affects instances using SAML SSO AND whose IdP verifies Domo's auth request signatures
- Step 1: Domo Admin → Authentication → SSO → SAML → Edit → Settings → "Sign authentication requests" (this setting does NOT control IdP enforcement)
- Step 2: check IdP-side validation config
- Install: Admin → Authentication → SSO → SAML → Edit → Information your IdP may need → Domo x.509 certificate download; multi-cert IdPs can install before cutover, single-cert IdPs must coordinate with Domo's cutover

**Retry:** re-fetch URL content, `POST /api/v1/ingest/text` with top-level `collection_id`, curl + X-DC-Token from service env, browser UA. Verify job succeeded. Then tell Jae in thread.