# LAB04-002 — Cross-scope password reset

**Type:** Simulated support incident  
**Requester:** India Douglas, IT  
**Affected user:** Henry Dukes, HR  
**Disposition:** Expected access restriction; no privilege escalation.

## Investigation

I reviewed India's assigned roles and identified Helpdesk Administrator assignments scoped to the IT and Finance administrative units (E13). I checked Henry's administrative unit memberships; the portal showed no administrative units found (E14).

I authenticated as India and attempted to reset Henry's password. The portal returned a password-reset denial citing insufficient administrative privilege or a self-reset restriction (E15). Henry was a different user and outside the observed administrative scopes.

## Finding and resolution

I concluded that the denial was consistent with the configured scope boundary. I did not grant directory-wide privileges or expand India's scope. If HR support were required in a real organization, I would route the request to an authorized administrator or seek approval for a narrowly scoped HR delegation.

I did not independently retest a successful password reset inside IT or Finance in this lab; eligibility follows from the observed role assignments and is subject to other applicable restrictions.

[Evidence index](../evidence/README.md)
