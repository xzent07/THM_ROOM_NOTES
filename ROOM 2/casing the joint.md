Platform TryHackMe
Room Advent of Cyber 2026 – Day 20
Topic Nmap, Port Scanning & Service Enumeration
Status Completed
1. Nmap (Network Mapper)
Nmap is a network discovery and security auditing tool used to identify hosts, open ports and running services.
2. Port Scanning
Port scanning is the process of identifying the status of ports on a networked device.
Port States
State	Description
Open	A service is listening on the port.
Closed	The port is reachable but no service is listening.
Filtered	Network filtering prevents a clear determination.
OpenFiltered	Nmap cannot distinguish between open and filtered.
3. TCP and UDP
TCP	UDP
Connection-oriented	Connectionless
Reliable delivery	No guaranteed delivery
Uses a handshake	No handshake
HTTP, SSH	DNS, DHCP
4. Service and Version Detection
Identifies the software and version associated with a network service.

Importance
- Asset inventory
- Identifying outdated software
- Patch management
- Security assessment
5. Banner Grabbing
Banner grabbing refers to collecting identification information provided by a network service.

A banner may contain
- Software name
- Version number
- Service information
- System details
6. Netcat
Netcat is a networking utility that supports TCP and UDP communication.

Common uses
- Network connectivity testing
- Service diagnostics
- Banner inspection
- Troubleshooting
7. Port Knocking
Port knocking is a network access-control mechanism that uses a predefined sequence of connection attempts to temporarily modify firewall access rules.

It is not a replacement for strong authentication.
8. Firewall
A firewall monitors and controls network traffic according to predefined security rules.
9. Important Terms
- Enumeration Collecting detailed information about network resources.
- Service Software providing functionality over a network.
- Port A logical communication endpoint.
- Protocol A set of rules governing communication.
- CVE Common Vulnerabilities and Exposures.
- Fingerprinting Identifying characteristics of a system or service.
10. Key Takeaways
- Nmap supports network discovery and service identification.
- TCP and UDP behave differently.
- Service versions are important for security management.
- Exposed banners can disclose unnecessary information.
- Firewalls help control network access.
- Security assessments must remain within authorised scope.