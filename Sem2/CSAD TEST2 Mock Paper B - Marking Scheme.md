# MOCK PAPER B — MARKING SCHEME

**Total: 25 marks.** Award **1 mark per distinct correct point** unless stated otherwise. Accept any wording that carries the same meaning; the bracketed text is the idea being looked for, not the exact phrase.

---

## SECTION A — ANSWERS (0.5 marks each)

| Q | Ans | Answer | Week | Topic |
|---|---|---|---|---|
| 1 | **A** | It must decide for each recipient whether to accept or reject the message, and the reply differs for real and invented mailboxes | 5 | SMTP |
| 2 | **C** | There is no handshake, so silence forces timeouts, and ICMP errors are rate-limited; silence could equally be an open service or a filter | 6 | UDP scanning |
| 3 | **B** | Which ports a firewall lets through and whether it is stateful; it can never tell you which ports are open | 6 | Scan types |
| 4 | **B** | Insider, in its accidental form - the access is legitimate, so nothing is exploited and no rule is obviously broken | 2 | Insider |
| 5 | **C** | MFA fatigue or push bombing; phishing-resistant MFA such as FIDO2, because it is not approval-based | 2 | MFA attacks |
| 6 | **B** | A zone transfer attempt or a brute-force DNS sweep - it reaches the target's own servers and appears in their logs | 4 | Passive vs active |
| 7 | **A** | A CSA licence - it covers companies and individual freelancers, so working for a licensed firm means the employer holds it | 1 | Licensing |
| 8 | **A** | The SYN scan - Windows and some network devices reset every probe regardless of state, so all ports look closed | 6 | Scan types |
| 9 | **C** | Removed content still reveals names, roles and the technology stack, which build a credible pretext and a target list | 4 | Archives |
| 10 | **A** | It gives a shared vocabulary: findings become comparable, and each technique links to mitigations and detection guidance | 2 | ATT&CK |
| 11 | **C** | Layer people, process and technology so that when one control fails the next still catches the attack | 2 | Defence |
| 12 | **A** | Scanners produce false positives and cannot interpret findings; the tester must confirm exploitability and business impact | 6 | Vulnerability identification |
| 13 | **D** | Report it through the vulnerability disclosure programme, and do not test, exploit, download data or disclose it publicly | 1 | Disclosure |
| 14 | **A** | The range belongs to the provider, not the client, so it is not the client's to authorise | 4 | IP registry |
| 15 | **B** | Without signing, a captured NTLM authentication can be relayed to another host and used to run code there | 5 | SMB |
| 16 | **D** | A security audit - it is evidence-based and measured against criteria, and it is the only one that reviews policy | 1 | Assessment types |
| 17 | **B** | Authorisation plus intent - a white hat has written permission and aims to improve security, while good intent without permission is still a crime | 1 | Hats |
| 18 | **B** | It is a procedure that needs no judgement under pressure, while training asks a junior employee to challenge someone claiming authority | 5 | Social engineering |
| 19 | **D** | Decline - the tester recommends and verifies, while the client owns the fix through change management | 1 | Pentester limits |
| 20 | **D** | Deleting local logs cannot erase the copy, and the deletion itself becomes a visible signal | 2 | Covering tracks |
| 21 | **C** | Certificates only reveal the names written into them; pair it with DNS brute force or a transfer to reach the rest | 4 | Certificate transparency |
| 22 | **D** | It queries each service to extract users, shares and policy, turning 'this port is open' into 'these are the accounts behind it' | 5 | Enumeration |

### Why each distractor fails

**1 (A) — It must decide for each recipient whether to accept or reject the message, and the reply differs for real and invented mailboxes.** The accept-or-reject decision is the weakness itself: nothing has to be exploited to learn which accounts exist. That is why valid usernames are half of a login and valid addresses are phishing targets. A catch-all domain hides this but returns false positives.

**2 (C) — There is no handshake, so silence forces timeouts, and ICMP errors are rate-limited; silence could equally be an open service or a filter.** Only an ICMP port-unreachable error proves a UDP port closed, and only a reply proves it open. Everything else is silence, which an open service ignoring an empty probe produces just as readily as a firewall. With errors capped at roughly one per second, all 65,536 ports can take more than eighteen hours.

**3 (B) — Which ports a firewall lets through and whether it is stateful; it can never tell you which ports are open.** An ACK for a connection that does not exist is unexpected: a stateful firewall drops it while a stateless filter passes it. So a reset means unfiltered and silence means filtered, and since open and closed ports both reset, the scan never reports a port as open. Run it to map the ruleset, then scan again to find the services.

**4 (B) — Insider, in its accidental form - the access is legitimate, so nothing is exploited and no rule is obviously broken.** The insider class covers the trusted user who misuses legitimate access, and its accidental form needs no malice at all. Nothing is exploited and the traffic looks like normal work, which is precisely why the risk is handled by policy and data controls rather than by detection alone.

**5 (C) — MFA fatigue or push bombing; phishing-resistant MFA such as FIDO2, because it is not approval-based.** The attacker does not need to break the factor, only to exhaust the user. Number matching is an interim mitigation, but only phishing-resistant MFA removes the approval step entirely, which is also why it resists SIM swap.

**6 (B) — A zone transfer attempt or a brute-force DNS sweep - it reaches the target's own servers and appears in their logs.** Asking a target's name server hundreds of questions is not ordinary use, so consent must cover access of that kind. Each guess can be logged, and permission to test the web server does not automatically extend to a DNS sweep.

**7 (A) — A CSA licence - it covers companies and individual freelancers, so working for a licensed firm means the employer holds it.** Providing penetration testing as a business is licensed under the Cybersecurity Act, and the definition deliberately includes freelancers and red teaming. A tester employed by a licensed firm is covered by the employer's licence, but a breach of ethics can still put that licence at risk.

**8 (A) — The SYN scan - Windows and some network devices reset every probe regardless of state, so all ports look closed.** The odd-flag scans depend on RFC-compliant behaviour: a closed port resets any segment that lacks a reset, and an open port drops it silently. Some stacks reset everything, so an all-closed result reflects the stack rather than the services. Only connect and SYN read the handshake directly.

**9 (C) — Removed content still reveals names, roles and the technology stack, which build a credible pretext and a target list.** The archive is a record of what was once published, and organisations rarely rewrite the people and products behind it. Old staff pages give names and roles, old brochures give vendors, and both feed social engineering, which is built from exactly these findings.

**10 (A) — It gives a shared vocabulary: findings become comparable, and each technique links to mitigations and detection guidance.** ATT&CK is a knowledge base of observed behaviour, not a scoring or attribution tool. Its value is the common language: a finding maps to a technique, and that technique page carries the mitigations and detection analytics that make the next test or control decision concrete.

**11 (C) — Layer people, process and technology so that when one control fails the next still catches the attack.** One-versus-all is the argument for depth: a phishing email meets the filter, trained staff, MFA, EDR and central logging in turn. A single control, however strong, is a single point of failure, which is exactly what the attacker only needs to find once.

**12 (A) — Scanners produce false positives and cannot interpret findings; the tester must confirm exploitability and business impact.** NIST notes that scanning is highly automated but interpretation of the scanned data is not. The scanner compares versions and configurations against known weaknesses, and naming which of those actually matters, and what an attacker could reach with them, is the judgement the client is paying for.

**13 (D) — Report it through the vulnerability disclosure programme, and do not test, exploit, download data or disclose it publicly.** A VDP is report-only: it gives a route to the owner and explicitly no exemption from liability, so testing or downloading data would still be unauthorised. Public disclosure before a fix is also out. Only a bug bounty, within its listed systems and techniques, grants permission to test.

**14 (A) — The range belongs to the provider, not the client, so it is not the client's to authorise.** A shared or CDN address is one of many customers on the same infrastructure. Scanning it would probe systems outside the contract, which is why you resolve several hosts and confirm the client's own ranges before setting scope.

**15 (B) — Without signing, a captured NTLM authentication can be relayed to another host and used to run code there.** Signing protects each message and binds it to the session. With signing not required, a relay attack can pass a captured login to another machine, which is why the enumeration output reports the dialect and signing status as a finding in its own right.

**16 (D) — A security audit - it is evidence-based and measured against criteria, and it is the only one that reviews policy.** A vulnerability assessment is technical and does not review policies; a pentest proves exploitability rather than conformance. The audit is independent, evidence-based, measured against a standard or the company's own policy, and gathers evidence from interviews, documents and records.

**17 (B) — Authorisation plus intent - a white hat has written permission and aims to improve security, while good intent without permission is still a crime.** Two questions separate the hats: authorised, and what is the intent. But only the authorisation column decides legality, which is why a grey hat with helpful intentions is still exposed under the Computer Misuse Act. Box colours describe the test, not the person.

**18 (B) — It is a procedure that needs no judgement under pressure, while training asks a junior employee to challenge someone claiming authority.** Training asks for exactly the judgement people are most reluctant to make, and blaming users does not work. A rule the help desk can point to ends the argument with a caller, which is why NCSC measures how many people report a phish rather than how many click.

**19 (D) — Decline - the tester recommends and verifies, while the client owns the fix through change management.** Production changes go through the client's change management, and risk acceptance is the client's decision. The tester still helps: explains the finding, advises on the fix, and retests it. What the tester does not do is take over the client's job.

**20 (D) — Deleting local logs cannot erase the copy, and the deletion itself becomes a visible signal.** If the only copy is on the compromised host, the intruder can delete the evidence, and Mandiant notes that short retention blinds organisations to long intrusions. A remote copy preserves the record and turns the deletion into an alarm, because normal users do not clear logs.

**21 (C) — Certificates only reveal the names written into them; pair it with DNS brute force or a transfer to reach the rest.** A certificate shows only the names placed on it, so internal hosts and wildcard-covered names never appear. CT is free, passive intelligence and never a complete inventory, which is why it is combined with DNS enumeration rather than relied on alone.

**22 (D) — It queries each service to extract users, shares and policy, turning 'this port is open' into 'these are the accounts behind it'.** Enumeration connects to the service and asks it questions: DNS for host names, SMB for users and shares, SNMP for interfaces, SMTP for addresses. Three of those four can hand over usernames, which is what makes password attacks possible afterwards.


---

## SECTION B — SAQ 1: Nmap command and output (7 marks)

| # | Point expected | Marks |
|---|---|---|
| 1 | **`-Pn`** — **skip host discovery**, treat the host as **up** whatever it answers. Used because many hosts and firewalls **drop ICMP**, so a normal scan would report the target down. **Cost:** slower and noisier, because you probe addresses that may be dead | 1 |
| 2 | **`-sC`** — run the **default NSE script set** (equivalent to `--script default`). Adds **safe, non-intrusive** checks: banners, service titles, TLS details, basic SMB/HTTP information. ⭐ It is **"default", not "vuln"** — `--script vuln` is the intrusive category | 1 |
| 3 | **`-sV`** — **service and version detection**. Probes open ports to learn **the service and its version**, because an administrator may run a service on an **alternative port**, so the port number alone can lie. ⭐ **This output is what the vulnerability scan compares against CVE/NVD** | 1 |
| 4 | **`-p-`** — scan **all 65,535 TCP ports** rather than the default top 1,000. Used because **hidden or non-standard services** (a telnet or backdoor on an odd port) are exactly what the default scan misses | 1 |
| 5 | **Service 1 with port and reason** — e.g. **445 SMB**: **null sessions** list users, groups, shares and **password policy**; **guest shares** expose files; **RID cycling** enumerates accounts; **NTLM relay** if signing is off; **SMBv1 MS17-010 / EternalBlue** gives code execution with no login. **The version shown is Samba 3.0.20, which is old and maps to known CVEs** | 1 |
| 6 | **Service 2 with port and reason** — e.g. **3389 RDP** (exposed remote desktop → credential attacks, BlueKeep-class flaws) or **8080 Jetty 9.4.43** (web attack surface, admin consoles) or **80 Apache 2.4.49** (⭐ this exact version is **CVE-2021-41773**, path traversal/RCE) or **22 SSH** (brute force once a username is known). **Port and reason must both be present** | 1 |
| 7 | **Enumeration command** — a **correct, specific command for SMB**, e.g. **`enum4linux-ng -A 10.20.30.40`** or **`smbclient -L //10.20.30.40 -N`** (accept `enum4linux -a`, `nxc smb 10.20.30.40 -u '' -p ''`, or `nmap --script smb-enum-shares,smb-enum-users -p445 10.20.30.40`) | 1 |

**Acceptable alternatives**
- Any **two** services are acceptable if the port number is right and the reason is service-specific. Do not award a mark for "port 445 is interesting" with no reason.
- **`-sV`** may be described as "version scanning" or "service detection" — both fine.
- If the candidate says `-sC` runs "vulnerability scripts", that is **wrong** (`--script vuln` does) — but award the mark if they correctly say it runs **default/safe NSE scripts**.

**Common mistakes that lose marks**
- Calling `-sC` the "vulnerability scan" or the "OS detection" (`-O` is OS detection).
- Saying `-Pn` means "no ping, so faster" — it is **slower**, because nothing is skipped.
- Confusing `-p-` (all ports) with `-F` (top 100).
- Naming a service but no port, or a port but no service.

---

## SECTION B — SAQ 2: The five phases (7 marks)

| # | Point expected | Marks |
|---|---|---|
| 1 | **Five phases named in order, part 1** — **1 Reconnaissance → 2 Scanning** | 1 |
| 2 | **Five phases named in order, part 2** — **3 Gaining Access → 4 Maintaining Access → 5 Covering Tracks** | 1 |
| 3 | **Reconnaissance explained** — gathering information about the target **before touching it**; **passive** first (no contact: web search, social media, public records) then **active** (interacts with the target); produces **entry points, people, domains, address ranges** | 1 |
| 4 | **Scanning explained** — probing the live hosts for **open ports, services and versions**, and finding weaknesses; produces **live hosts, open ports, service versions, an OS guess** | 1 |
| 5 | **Tool for reconnaissance** — e.g. **`whois`/RDAP** (registrar, name servers), **`dig`** (DNS records), **theHarvester** (emails, hosts), **`crt.sh`** (subdomains from certificate logs) — **with what it gives** | 1 |
| 6 | **Tool for scanning** — e.g. **`nmap`** (host discovery, ports, `-sV`), **`dnsrecon`** (records, `axfr`, brute force), **`enum4linux-ng`** (SMB users/shares) — **with what it gives** | 1 |
| 7 | **Tool for gaining access** — e.g. **Metasploit** (exploitation framework), **`hydra`** (online password attack), **`searchsploit`** (find exploit code for a version), **`msfvenom`** (payload generation) — **with what it does** | 1 |

**Acceptable alternatives**
- **Maintaining access:** Meterpreter, extra admin accounts, cron jobs, C2 frameworks. **Covering tracks:** log deletion, disabling EDR/IDS, living off the land.
- A candidate may use the **Cyber Kill Chain** instead of the CEH five phases **only if** the question's wording allows it; here the marks are for the **five phases**, so a Kill Chain answer earns at most the two naming marks unless the phase content is also correct.
- A **bonus point** (do not exceed 7) if they add that an authorised tester behaves differently in every phase: proves the flaw with a **minimum-data PoC**, **records every account and tool**, **removes them at the end**, and **never destroys the client's logs** — while an attacker plants hidden backdoors and deletes logs.

**Common mistakes that lose marks**
- Naming phases but **not explaining** them (the question asks for both).
- Putting **enumeration** in place of scanning, or **exploitation** in place of gaining access — acceptable synonyms only if the content matches.
- Giving tools with **no description**, or tools in the **wrong phase** (e.g. Metasploit under reconnaissance).
- Only **three** phases — the first two marks depend on all five.

---

**Marks summary:** Section A 11 + SAQ 1 (7) + SAQ 2 (7) = **25**

**Grade bands (indicative):** 22–25 strong · 18–21 solid · 14–17 needs targeted revision · below 14 re-read §3–§6 before resitting
