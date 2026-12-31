# December 31 Security Learning Review

## Topics Reviewed

### Identity and Access Management (IAM)
- **Identity:** A user, service, or workload that needs access to a resource.
- **Authentication:** Verifies who or what is requesting access.
- **Authorization:** Determines what an authenticated identity is allowed to do.
- **Least privilege:** Grant only the permissions required for a task.
- **Role-based access control (RBAC):** Assign permissions through roles rather than managing every user's permissions individually.
- **Multi-factor authentication (MFA):** Uses more than one authentication factor to strengthen account security.

### Cloud Access Control
- Follow least-privilege principles when assigning cloud permissions.
- Avoid long-lived credentials when a short-lived or role-based option is available.
- Review access policies regularly and remove unused permissions.
- Protect privileged accounts with MFA and stronger monitoring.
- Separate administrative accounts from everyday user accounts.

## Quick Revision Questions

1. How is authentication different from authorization?
2. Why is least privilege important in cloud environments?
3. What problem does RBAC help solve?
4. Why should exposed or unused credentials be revoked?
5. What additional protection does MFA provide?

## Practical Checklist

- [ ] Identify identities that can access a cloud resource.
- [ ] Review the permissions assigned to each identity.
- [ ] Check for overly broad permissions.
- [ ] Confirm privileged accounts use MFA.
- [ ] Remove access that is no longer needed.
- [ ] Record and investigate unexpected access.

## Key Takeaway

Secure access is not just about verifying identity. It also requires limiting permissions, protecting credentials, reviewing access regularly, and monitoring privileged activity.

---
*Personal revision notes for ongoing cybersecurity study. Validate commands and provider-specific settings against the relevant platform documentation before applying them.*
