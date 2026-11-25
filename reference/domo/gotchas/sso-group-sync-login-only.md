---
description: "SSO directory group membership is only refreshed at user login — no Domo-side API, admin trigger, or automation forces re-sync. SCIM (beta) is the proper solution for real-time sync."
---

# Domo SSO Directory Group Sync: Login-Only, No API Trigger

**Doc gap resolved:** `gap-1795555468959-vobagq` — "How to refresh directory group membership in Domo without waiting for the next user login" (flagged by Phil Nussbaum, #DUG Slack, 2026-11-24)

## Summary

When using Domo SSO (SAML or OIDC) with the **"Import groups from identity provider"** setting enabled, directory group membership is **only refreshed when users log in via SSO**. There is no Domo-side API, admin trigger, or programmatic mechanism to force a group re-sync for existing users. If groups change in the identity provider, users must log in again for Domo to detect and apply the changes.

## Evidence

### 1. SSO Configuration Article (000005827)

The Domo SSO article describes the "Import groups from identity provider" setting:

> "This setting determines whether Domo directory groups will be created and their membership maintained by the SSO integration. **If enabled, users are added to and/or removed from Domo directory groups as required when users log in via SSO.**"

Key phrase: **"when users log in via SSO"** — the sync is event-driven by login, not scheduled or API-triggerable.

The article also describes custom attribute ingestion:
> "If enabled, Domo will inherit values for custom Domo user attributes **as users log in via SSO**."

### 2. SCIM Article (000005241) — Explicit Contrast

The SCIM article (updated May 2025) explicitly contrasts SCIM with traditional SSO:

> **"Unlike traditional SSO, which updates group memberships only at login"** ...

This confirms that login-only update is the standard behavior for traditional SSO, and SCIM was introduced specifically to address this limitation.

### 3. Community Forum Confirmation (2018)

From [Domo Community Forums](https://community.domo.com/) (2018, user `jwilson`, confirmed as Jae Wilson):

> "Domo does not sync down groups from AD **until a user in that group has authenticated**."

### 4. No Domo-Side Trigger Exists

No Domo admin API, admin panel button, scheduled task, or webhook can force a directory group re-sync. The only Domo-supported trigger for group membership refresh is user authentication.

## Workarounds

If you need directory group membership to reflect recent changes without waiting for users to naturally log in:

| Approach | Description |
|----------|-------------|
| **Have users log in** | Simplest option — just get users to log in once; their groups update at next SSO login. May not be feasible for large orgs or urgent changes. |
| **Enable SCIM (beta)** | The proper solution for real-time group sync. SCIM automatically provisions/deprovisions users and manages group membership as changes occur in the identity provider, without requiring login. [Domo SCIM documentation](/s/article/000005241) |
| **Use Dynamic Groups** | Create Domo Dynamic Groups based on user attributes that are set at login (name, email, custom attributes). These update automatically as attributes are refreshed at login. [Learn about Dynamic Groups](/s/article/360042934294) |
| **Use Ad Hoc Groups** | Manually manage group membership within Domo for smaller, more stable groups. Not scalable but avoids sync timing issues entirely. |

## Caveats

- **SCIM is beta** — verify current status and limitations before relying on it for production.
- **Custom attributes** follow the same login-only update pattern as groups.
- **Role changes** via SSO also follow the login-only pattern (role is reassigned at login based on incoming assertions).
- **OIDC and SAML behave identically** — the login-only limitation applies to both protocols.

## Related

- [Domo SSO Configuration Article](/s/article/000005827)
- [Domo SCIM Article](/s/article/000005241)
- [Domo Groups Documentation](/s/article/360042934294)
