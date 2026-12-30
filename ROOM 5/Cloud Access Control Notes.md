# Cloud Access Control — Revision Notes

## Core concepts

### Authentication vs authorisation
- **Authentication** verifies an identity (who you are).
- **Authorisation** determines what an authenticated identity is allowed to do.

### IAM building blocks
- **Principal:** The identity making a request, such as a user, role, or service.
- **Policy:** A set of rules that defines permitted or denied actions on resources.
- **Resource:** The cloud object an action targets, such as a storage bucket.
- **Role assumption:** A process that lets an identity obtain a role's permissions, commonly through temporary credentials.

## Secure access principles
1. Apply least privilege: grant only the actions and resources required.
2. Prefer temporary credentials over long-lived access keys when possible.
3. Avoid sharing identities; use separate identities for separate people or services.
4. Review permissions periodically and remove access that is no longer needed.
5. Protect privileged accounts with strong authentication and careful monitoring.

## Quick comparison
| Term | Main question |
|---|---|
| Authentication | Who is making the request? |
| Authorisation | Is this action allowed? |
| Policy | Which actions are allowed or denied? |
| Role | Which permissions can be assumed temporarily? |

## Self-test
- Explain authentication and authorisation in one sentence each.
- Why is an application better served by its own identity than a shared human account?
- What risk can long-lived access keys introduce?
- How does least privilege reduce the impact of a compromised identity?

---
*Revision note for the cloud and IAM section of these TryHackMe study notes.*
