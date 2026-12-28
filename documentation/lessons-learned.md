# Lessons learned

- **Least privilege is a decision, not merely a role assignment.** I matched access to a read-only business need rather than granting the requested broad role.
- **Scope matters as much as the role.** India's Helpdesk Administrator role did not authorize a reset outside the IT and Finance units. The denial was evidence of the intended boundary, not automatically a defect.
- **Test allowed and denied behavior.** I validated reporting access and the inability to create an internal user through the portal. I distinguish a disabled interface from proof of all API-level authorization.
- **Emergency access needs redundancy and verification.** I provisioned and tested two separate identities. A successful ordinary sign-in does not by itself prove recovery resilience; authentication factors, monitoring and periodic tests need separate validation.
- **Reassess historical privilege.** I removed an unnecessary personal-account Global Administrator assignment after confirming continued administrative access. The change reduced the peak count from four to three.
- **Evidence must be safe to publish.** I excluded credential-bearing material and masked identifiers. In a real implementation, I would keep full audit records privately and use a secure secret manager.
- **Avoid overclaiming.** I documented untested permissions, incomplete assignment inventories and open verification items rather than treating a successful lab as proof of production compliance.
