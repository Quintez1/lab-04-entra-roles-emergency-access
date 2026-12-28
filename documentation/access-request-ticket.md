# LAB04-001 — Least-privilege access request

**Type:** Simulated IAM access request  
**Requester:** Sally Davis, Sales  
**Requested role:** Global Administrator  
**Business need:** Review sign-in activity  
**Disposition:** Requested role denied; Reports Reader granted for the lab.

## Assessment

I determined that read-only reporting did not justify full administrative privileges. I selected Reports Reader to meet the reporting requirement without granting unrestricted administrative modification capabilities.

I recognized that Reports Reader grants broader directory-level reporting visibility, not a Sales-only scope. In a production environment I would obtain approval for that visibility and consider an appropriately constrained reporting solution if only departmental data were permitted.

## Implementation and verification

- I assigned Reports Reader at directory scope (E08).
- I authenticated as Sally and verified that sign-in records were visible (E09).
- I confirmed the Create new user option was disabled (E10).
- The Invite external user option remained visible; I did not submit an invitation or verify effective guest-invitation permissions.

**Closure:** Lab scenario validated at the portal level. No external production approval or real service-desk system was involved.

[Evidence index](../evidence/README.md)
