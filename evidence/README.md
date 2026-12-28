# Evidence index

I captured these 15 screenshots during the lab. Public copies retain original portal pixels except for opaque privacy masks; no portal results were reconstructed. Account labels and filenames map to the original captured sessions. Sign-in identifiers, tenant identifiers, personal email addresses, object IDs and request IDs are masked. I excluded credential-bearing material.

| ID | Screenshot | Observation |
|---|---|---|
| E01 | [Global Administrator baseline](01-global-admin-baseline.png) | Two existing assignments: original account and dedicated admin. |
| E02 | [Emergency 01 overview](02-emergency-account-01-overview.png) | Enabled member account created; one assigned role. |
| E03 | [Emergency 01 role](03-emergency-account-01-assigned-role.png) | Global Administrator at directory scope. |
| E04 | [Emergency 02 overview](04-emergency-account-02-overview.png) | Second enabled member account created. |
| E05 | [Emergency 02 role](05-emergency-account-02-assigned-role.png) | Direct Global Administrator assignment at directory scope. |
| E06 | [Emergency 01 sign-in](06-emergency-account-01-authentication-success.png) | Roles page accessible; Global Administrator recognized. |
| E07 | [Emergency 02 sign-in](07-emergency-account-02-authentication-success.png) | Separate successful administrative session; same extra-role indication. |
| E08 | [Sally's Reports Reader assignment](08-sally-reports-reader-assignment.png) | Directory-level role shown. |
| E09 | [Authorized reporting](09-sally-sign-in-logs-authorized.png) | Sign-in events visible in Sally's session. |
| E10 | [Internal user creation restricted](10-sally-user-creation-denied.png) | Create new user disabled; Invite external user visible but not tested. |
| E11 | [Peak privileged assignments](11-global-admin-post-implementation-review.png) | Four Global Administrators before remediation. |
| E12 | [Final privileged assignments](12-global-admin-least-privilege-remediation.png) | Three Global Administrators after role removal. |
| E13 | [India's Helpdesk Administrator scopes](13-india-helpdesk-administrator-scope.png) | IT and Finance scoped assignments. |
| E14 | [Henry's administrative unit memberships](14-henry-administrative-unit-membership.png) | No administrative units found. |
| E15 | [Out-of-scope password reset](15-india-cross-scope-password-reset-denied.png) | Password reset denied in India's session. |

**Privacy note:** Account/session identifiers are intentionally masked; labels in this index describe the original observed session. The public images cannot independently identify the redacted sign-in principal. See the [validation matrix](../documentation/security-validation.md) for test boundaries and outstanding checks.
