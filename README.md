# Lab 04 — Microsoft Entra ID: Roles & Administrators

**Author:** Quintez Pearson | **Date:** December 28, 2026  
**Focus:** Identity and Access Management (IAM), privileged access governance, least privilege and role-based access control (RBAC)

## Project overview

I configured and audited privileged access in my dedicated Microsoft Entra ID lab tenant. I established two emergency access identities, evaluated a simulated access request against its business need, tested role enforcement, removed an unnecessary Global Administrator assignment, and investigated an out-of-scope password reset.

I adapted the scenarios to my existing identities: Sally Davis (Sales), India Douglas (IT), and Henry Dukes (HR). This project builds on my administrative unit delegation work from Lab 03.

## Results at a glance

| Outcome | Result |
|---|---|
| Emergency accounts created and independently signed in | 2 of 2 |
| Global Administrators | 2 baseline → 4 after provisioning → 3 after remediation |
| Reduction from peak Global Administrator count | 25% (4 to 3) |
| Least-privilege reporting | Reports Reader assigned; sign-in logs accessible |
| Internal user creation | Disabled in the Sales user's portal session |
| Out-of-scope password reset | Denied |
| Documented role assignments | 6 across 5 identities; not a full tenant inventory |

## Architecture

![Privileged access architecture](architecture/privileged-access-architecture.svg)

![Scoped delegation architecture](architecture/administrative-scope-architecture.svg)

## Implementation

1. **Baseline and emergency access:** I reviewed two existing Global Administrators, created two enabled cloud member accounts, assigned Global Administrator at directory scope, and signed into the admin center separately as each account. See [E01–E07](evidence/README.md).
2. **Least-privilege decision:** I evaluated a simulated request for Global Administrator from a Sales user who needed sign-in reporting. I assigned Reports Reader instead. See [access request](documentation/access-request-ticket.md) and E08.
3. **Permission validation:** I signed in as Sally, accessed sign-in logs, and verified the internal user creation option was disabled. See E09–E10.
4. **Privileged access review:** I audited four Global Administrators, confirmed recovery access and removed the original personal account's unnecessary assignment. I verified three remained. See [remediation record](documentation/privileged-access-remediation.md) and E11–E12.
5. **Scope troubleshooting:** I confirmed India's Helpdesk Administrator assignments at IT and Finance scope, checked Henry's administrative unit memberships, and reproduced the password-reset denial. See [incident record](documentation/incident-troubleshooting.md) and E13–E15.

## Selected evidence

| Baseline/after | Least privilege |
|---|---|
| ![Three retained Global Administrators](evidence/12-global-admin-least-privilege-remediation.png) | ![Internal user creation disabled](evidence/10-sally-user-creation-denied.png) |
| E12 — three retained administrators | E10 — creation restricted |

## Repository guide

- [Evidence index](evidence/README.md) — 15 sanitized screenshots and what each establishes.
- [Privileged role register](documentation/role-register.md)
- [Access request ticket](documentation/access-request-ticket.md)
- [Incident troubleshooting](documentation/incident-troubleshooting.md)
- [Privileged access remediation](documentation/privileged-access-remediation.md)
- [Security validation matrix](documentation/security-validation.md)
- [Lessons learned](documentation/lessons-learned.md)

## Scope and limitations

I verified the observed portal behavior, not every API permission or every possible recovery scenario. Reports Reader is directory-wide, not restricted to Sales. MFA methods, independence of recovery factors, exact role-assignment dates, all Helpdesk Administrator holders and the extra role indicated in both emergency sessions remain outstanding verification items. In-scope password reset success was not retested in this exercise. I did not validate guest invitation capability or claim production readiness.

The screenshots are sanitized copies with opaque masks over account sign-in identifiers, tenant identifiers, personal email addresses, object IDs and request IDs. I use descriptive account labels rather than emergency account usernames. Credentials and credential-bearing screenshots are excluded.

## Key takeaway

I learned that effective IAM requires both the right role and the right scope. Provisioning is only the beginning: I also need to validate expected access, verify denied actions, review existing privileges and document why every privileged assignment exists.
