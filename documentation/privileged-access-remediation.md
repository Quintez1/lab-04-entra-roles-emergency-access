# LAB04-F001 — Excessive Global Administrator access

**Review date:** December 28, 2026  
**Finding:** Original personal account retained broad administrative privileges after a dedicated admin identity and emergency accounts were available.  
**Status:** Remediated for the observed Global Administrator assignment.

| Stage | Count | Evidence |
|---|---:|---|
| Initial baseline | 2 | E01 |
| Emergency access provisioning complete | 4 | E11 |
| Personal account assignment removed | 3 | E12 |

I reviewed the original account's need for administrative access and retained the dedicated administrator plus both emergency identities. Before removal, I confirmed the pre-remediation checklist, including independently usable dedicated admin access and both emergency sign-ins. I removed the role assignment rather than deleting the user account and verified the resulting assignment list.

**Measured result:** (4 − 3) / 4 = 25% fewer Global Administrator assignments relative to the peak count. The final count is one higher than the initial baseline because I established two emergency accounts and removed one original assignment.

I did not independently verify the personal account's full effective permissions after the change or the absence of additional role assignments. The finding is limited to the observed Global Administrator role list.

[Evidence index](../evidence/README.md)
