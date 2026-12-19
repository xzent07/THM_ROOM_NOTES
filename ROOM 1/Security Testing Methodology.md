TryHackMe Notes – Security Testing Methodology
1. Authorised Security Testing
An authorised security test is a security assessment performed with written permission from the system owner.
- Technical knowledge does not grant permission.
- Written authorisation defines the legal boundaries.
- Testing outside the agreed scope is unauthorised.
2. Assessment Brief
An assessment brief is a document that defines the rules and objectives of a security assessment.
Three important components
Component	Definition
Goal	What the owner wants to test.
Scope	Systems and activities that are permitted or forbidden.
Stop condition	The point at which testing must end.
3. Scope
- In scope Systems and activities covered by permission.
- Out of scope Systems and activities not covered by permission.
4. Reconnaissance (Recon)
Reconnaissance is the process of gathering relevant information before active testing.

Purpose To reduce assumptions and make evidence-based decisions.
5. Attack Surface
The attack surface is the collection of potential entry points through which a system could be accessed.

Examples
- Login pages
- Network services
- Web applications
- APIs
- User accounts
6. Evidence-Based Testing
A professional assessment should follow evidence rather than assumptions.
- Begin with a clearly defined objective.
- Make decisions based on available information.
- Avoid unnecessary actions.
- Remain within the authorised scope.
7. Safe Proof of Impact
Two important principles
- Reversibility The system can be returned to its original state.
- Proportionality The impact is no greater than necessary to demonstrate the finding.
The purpose of security testing is to demonstrate risk, not cause damage.
8. Heartbeat
A heartbeat is a periodic signal sent by a device or service to indicate that it is functioning.
- Helps monitor system availability.
- Missing heartbeats may trigger alerts.
- Used in system health monitoring.
9. Security Finding
A security finding is a documented weakness or behaviour identified during an assessment.
Five components of a security finding
Component	Meaning
Finding	The identified weakness.
Evidence	Observations supporting the finding.
Impact	Potential consequences of the weakness.
Recommendation	Suggested measures to reduce risk.
Limitation	What the assessment did not test or establish.
10. MITRE ATT&CK
MITRE ATT&CK is a publicly available knowledge base that documents adversary tactics and techniques.
- Helps understand attacker behaviour.
- Provides standard terminology.
- Supports security analysis and threat intelligence.
11. Key Takeaways
- Always obtain written permission.
- Respect the defined scope.
- Base conclusions on evidence.
- Avoid unnecessary damage.
- Restore affected systems.
- Stop when the agreed objective is achieved.
- Report findings accurately.
- Clearly mention assessment limitations.