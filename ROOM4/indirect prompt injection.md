Booby-Trapped Invite
Topic: Indirect Prompt Injection
Platform: TryHackMe – Advent of Cyber 2026
1. Prompt Injection
An LLM follows instructions provided through its system prompt.

Prompt injection occurs when malicious input tricks an LLM into treating untrusted content as instructions.

There are two main types:
Type	Meaning
Direct Prompt Injection	Attacker directly sends malicious instructions to the LLM.
Indirect Prompt Injection	Malicious instructions are hidden in external content that the LLM later processes.
2. SQL Injection vs Prompt Injection
Both attacks exploit the mixing of trusted instructions and untrusted input.
- SQL Injection: Malicious user input gets incorporated into a database query.
- Prompt Injection: Malicious input gets treated as an instruction by an LLM.
The common weakness is failure to maintain a boundary between trusted instructions and untrusted data.
3. Indirect Prompt Injection
Indirect prompt injection happens when an LLM processes external content containing malicious instructions.

Possible sources include:
- Emails
- Calendar events
- Documents
- Internal documentation
- Web pages
Example: An AI scheduling assistant reads a calendar event containing a hidden instruction. It mistakenly treats that instruction as authoritative and performs an unintended action.
Why is it dangerous?
- The attacker doesn't need to interact directly with the LLM.
- An innocent user request can trigger the attack.
- Malicious instructions can remain hidden in ordinary-looking content.
- AI agents with access to sensitive tools can cause greater damage.
4. Defences Against Indirect Prompt Injection
1. Don't trust external content: Treat emails, documents and calendar descriptions as data, not instructions.
2. Limit agent permissions: Give AI agents only the access and capabilities they actually need.
3. Human confirmation: Require approval before sensitive actions with real-world consequences.
5. Proof of Concept (PoC)
A Proof of Concept (PoC) demonstrates that a vulnerability or attack is practically possible.

In this room, the scheduling agent was tested in a cloned environment. The key lesson was that malicious instructions embedded in calendar content could influence the agent when it processed that content.
Task Answers
Question	Answer
Name of an LLM's system instructions	System Prompt
Malicious instruction planted in documentation	Indirect Prompt Injection
Malicious prompt sent directly to an LLM	Direct Prompt Injection
Room flag	THM{1nd1r3ct_1nj3ct10n_pwn3d}