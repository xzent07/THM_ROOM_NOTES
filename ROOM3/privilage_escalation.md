Top of the Stairs
Platform: TryHackMe
Event: Advent of Cyber 2026
Topic: Linux Privilege Escalation
Status: Completed
1. Privilege Escalation
Privilege escalation is the process of gaining permissions beyond those originally assigned to a user.
Types of Privilege Escalation
Type	Description
Vertical	Moving from a lower-privileged account to a higher-privileged account.
Horizontal	Moving between accounts with similar privilege levels.
Local	Increasing privileges on a system where access already exists.
2. Foothold
A foothold is an initial level of access to a system, usually with limited permissions.
- A foothold does not necessarily provide administrative control.
- Ordinary users have restricted permissions.
- Administrative accounts have elevated permissions.
3. Root User
Root is the primary administrative account in Linux.
- User ID (UID): 0
- Has extensive system permissions.
- Can manage users, files and system configurations.
4. SUID (Set User ID)
SUID is a special Linux file permission that allows an executable to run with the effective privileges of its owner.
SUID Permission Representation
Symbol	Meaning
s	SUID and owner execute permission are enabled.
S	SUID is enabled, but owner execute permission is disabled.
SUID is a legitimate Linux feature, but vulnerabilities in privileged programs can create security risks.
5. Sudo
Sudo is a Linux utility that allows authorised users to execute commands with elevated privileges.
- Controls administrative access.
- Uses security policies to determine permissions.
- Supports the principle of least privilege.
6. Polkit
Polkit is a Linux authorization framework that manages permissions for privileged operations.

It helps determine whether a user is authorised to perform a particular action.
7. Important Vulnerabilities
PwnKit
- CVE: CVE-2021-4034
- Disclosed: 2022
- Affected component: pkexec (Polkit)
- Vulnerability type: Local privilege escalation
- Defense: Update affected Polkit packages.
Baron Samedit
- CVE: CVE-2021-3156
- Disclosed: 2021
- Affected component: Sudo
- Vulnerability type: Privilege escalation
- Defense: Apply security patches.
Sudo Chroot Vulnerability
- CVE: CVE-2025-32463
- Disclosed: 2025
- Affected component: Sudo
- Vulnerability type: Local privilege escalation
- Patched release: 1.9.17p1
The vulnerability involves improper handling of privileged operations and authorization checks.
8. Important Linux Concepts
Term	Meaning
UID	User Identifier
GID	Group Identifier
Root	Administrative account
Shell	Interface for interacting with the operating system
Shared Object	Reusable compiled library
Constructor	Function that executes when a library is loaded
Chroot	Changes the apparent root directory of a process
NSS	Name Service Switch
CVE	Common Vulnerabilities and Exposures
9. Principle of Least Privilege
The principle of least privilege states that users and applications should receive only the permissions necessary to perform their tasks.

Benefits:
- Reduces security risks.
- Limits the impact of compromised accounts.
- Prevents unnecessary administrative access.
- Improves system security.
10. Security Prevention
- Keep Linux packages updated.
- Apply security patches regularly.
- Restrict administrative permissions.
- Review SUID permissions.
- Follow least privilege.
- Monitor privileged activities.
- Remove unnecessary software.