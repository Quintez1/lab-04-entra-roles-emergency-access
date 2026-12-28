# Security validation matrix

I performed the following checks using separate sessions and the Microsoft Entra admin center. A pass establishes the specific observed result only.

| Test | Expected | Observed | Result | Evidence |
|---|---|---|---|---|
| Emergency account 01 provisioned | Enabled member | Enabled member | Pass | E02 |
| Emergency account 01 role | Global Administrator, directory | Role and scope shown | Pass | E03 |
| Emergency account 2 provisioned | Enabled member | Enabled member | Pass | E04 |
| Emergency account 2 role | Global Administrator, directory | Direct role assignment shown | Pass | E05 |
| Emergency account 01 sign-in | Admin center available | Roles page opened | Pass | E06 |
| Emergency account 2 sign-in | Admin center available | Roles page opened | Pass | E07 |
| Sally's assigned role | Reports Reader, directory | Assignment shown | Pass | E08 |
| Sally reads sign-in logs | Allowed | Sign-in events visible | Pass | E09 |
| Sally creates internal user | Restricted | Create new user disabled | Pass (portal) | E10 |
| Peak GA count | Four | Four | Pass | E11 |
| Final GA count | Three | Three | Pass | E12 |
| India's scope | IT and Finance only in shown list | Two scoped assignments displayed | Pass | E13 |
| Henry's AU membership | Outside IT and Finance | No AU found | Pass | E14 |
| India resets Henry's password | Denied | Reset error displayed | Pass | E15 |

## Outstanding verification

| Item | Status / follow-up |
|---|---|
| Emergency authentication methods | Not established by screenshots; verify configuration, phishing-resistant methods and independent recovery factors. |
| Credential storage / recovery resilience | Not independently evidenced; validate secure independent storage, monitoring and periodic recovery drills. |
| Extra role in emergency sessions | Investigate portal's “1 other roles” indication; do not assume its identity. |
| Role-assignment dates | Verify exact timestamps from role/audit records. |
| Full privileged inventory | Enumerate all roles, Helpdesk Administrator holders and assignment paths; register is scoped. |
| Sally's guest invitation capability | Menu option visible, actual authorization not tested. |
| Sales-only reporting | Reports Reader grants directory-level visibility; not a department-scoped reporting solution. |
| In-scope helpdesk reset | Not retested during this lab. |
| API-level authorization | Not tested; portal UI restriction is not exhaustive proof. |
| Emergency scenario resilience | Normal sign-in tested, not a simulated outage or policy lockout. |

[Evidence index](../evidence/README.md)
