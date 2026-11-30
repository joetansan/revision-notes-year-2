# CSAD TEST 2 — MOCK PAPER A

**IT2522/IT2129 Cyber Security Attack & Defence** · Weeks 1, 2, 4, 5, 6

| | |
|---|---|
| **Time** | **1 hour** |
| **Section A** | 22 × MCQ × 0.5 = **11 marks** |
| **Section B** | 2 × SAQ × 7 = **14 marks** |
| **Total** | **25 marks (25% ICA)** |

**Instructions**
1. Answer **all** questions in both sections.
2. Section A: one answer per question. No marks deducted for wrong answers, so **never leave a blank**.
3. Section B: answer **every sub-part**. The marks in brackets tell you how many separate points are needed.
4. **Suggested timing:** Section A **18–20 min**, each SAQ **16–18 min**, **5 min** checking.
5. Closed book. Write in your own words — marks are for **points**, not for prose.

> Questions ask you to **decide, explain or diagnose**, not to recite identifiers. If you can justify the answer in one sentence, you are ready.

> Do **not** open the marking scheme until you have finished the whole paper under time.

---

## SECTION A — MULTIPLE CHOICE (22 × 0.5 = 11 marks)

Answer **all** questions. Write the letter of the best answer. Each has exactly one correct answer.

**1.** Which question does reconnaissance answer, as distinct from scanning?

- **A.** Which ports are open and which service versions are running
- **B.** Which weakness is exploitable and what the business impact is
- **C.** Which accounts hold administrative rights on each host
- **D.** What exists, who works there, and what the organisation talks about

**2.** Which activity is passive, and what makes that legally significant?

- **A.** Querying a registry or certificate log - no packet reaches the target, so nothing appears in their logs
- **B.** Reading the target's website through a proxy, because the proxy hides your address
- **C.** A ping sweep with a one-second delay, because it is slow enough to go unnoticed
- **D.** A DNS lookup against the target's own name server, because it looks like ordinary traffic

**3.** A zone transfer succeeds against the client's name server. What have you obtained, and why is it a finding in its own right?

- **A.** Every record in the zone, internal names included - the network layout is exposed without any exploit
- **B.** Only the records the requesting host is authorised to read
- **C.** A copy of the registrar's contact details for the domain
- **D.** Nothing useful, because a transfer only carries public records

**4.** A client wants 4,000 hosts scanned over one weekend. What are the two defensible ways to cut the work, and what does each cost?

- **A.** Raise the scan rate and skip host discovery; the only cost is a longer report
- **B.** Run the scan without a sniffer; the cost is a slightly less accurate port list
- **C.** Scan only the first address of each subnet; the cost is nothing if hosts are alike
- **D.** Sample hosts or sample ports; the sample may miss a flaw unique to an untested host, or leave UDP and unusual ports uncovered

**5.** You want to know who handles a target's email, and you want to know which cloud services it uses. Which records answer those two questions?

- **A.** MX for the mail provider; TXT records for SPF and for provider verification tokens
- **B.** CNAME for the mail provider; PTR for the cloud services
- **C.** NS for the mail provider; SOA for the cloud services
- **D.** A records for both, because every service has an address

**6.** A server kept a modem and phone line for backup access. Why did that defeat the organisation's firewall investment?

- **A.** The modem used a source port the firewall allowed by default
- **B.** The firewall controls only IP traffic; the modem is a second path around every IP control
- **C.** The modem encrypted its traffic, so the firewall could not inspect it
- **D.** The firewall rules for that server had been misconfigured

**7.** A device answers SNMPv2c with a long, non-default community string. Is that sufficient protection, and why?

- **A.** Yes, provided the string mixes upper case, lower case and digits
- **B.** No - v1 and v2c send the string in plaintext, so it can be sniffed; v3 authPriv is required
- **C.** Yes - a long, non-default string is as strong as a password
- **D.** No, but only because SNMP should always be disabled entirely

**8.** While testing a web server you find a file and a script that your team did not upload. What do you do?

- **A.** Delete them, because cleaning up artefacts is part of the tester's job
- **B.** Use the script to extend your own access, since the host is in scope
- **C.** Stop, preserve the evidence, and escalate to the agreed client contact - someone else may already be inside
- **D.** Carry on testing and mention it in the report next week

**9.** An employee is sent a fake invoice, but the attachment is quarantined before it reaches the inbox. Which link broke, and why does that matter?

- **A.** Installation - the malware could not establish persistence
- **B.** Delivery - the payload never reached the victim, so nothing after it could happen
- **C.** Exploitation - the vulnerability was never triggered
- **D.** Weaponisation - the attacker failed to build a working payload

**10.** A client wants the most realistic picture of what an outside attacker could achieve, and accepts that coverage will be incomplete. Which box type fits, and what does it cost?

- **A.** Internal testing - because realism requires being inside the network
- **B.** Grey box - the only type that models a real outsider
- **C.** Black box - highest realism, but limited time goes on reconnaissance so coverage is lowest
- **D.** White box - highest realism, because the tester sees everything

**11.** You have nothing but a company's domain name. Which lookup gives you the registrar, the creation date and the name servers, and why does the name server field matter most?

- **A.** A certificate transparency search, because it reveals every host on the domain
- **B.** A zone transfer, because it returns the whole zone in one query
- **C.** A reverse IP lookup, because it lists other domains on the same address
- **D.** A WHOIS or RDAP lookup - the name servers tell you who hosts the organisation's DNS

**12.** A pentest finds an easily exploited flaw on the staff canteen menu server, and a hard-to-exploit flaw in the payroll database. Management can fund one fix this quarter. Which is the bigger risk, and why?

- **A.** Both equally, because risk depends on how many users are affected
- **B.** The canteen flaw - an easily exploited bug is always the bigger risk
- **C.** Neither - risk is decided by the CVSS base score alone
- **D.** The payroll flaw - impact on the business outweighs ease of exploitation

**13.** Two different hosts both report port 8080 open. Why is version detection essential before writing the finding?

- **A.** Version detection only matters for UDP services
- **B.** A port number is only a convention; the version identifies the actual software and therefore the actual weakness
- **C.** Port 8080 always means a proxy, so the finding is the same on both hosts
- **D.** Version detection is optional, because open ports are the finding

**14.** Your contract covers a web application. During testing you notice the same host exposes an internet-facing mail server that is not in scope. What is the correct action?

- **A.** Report it straight to the mail server vendor instead of the client
- **B.** Ignore it and say nothing, since it is out of scope
- **C.** Stop, record it as an observation, and ask the client's risk owner to extend scope in writing
- **D.** Test it briefly, because the mail server sits on a host you were already authorised to touch

**15.** A null session succeeds against an SMB host. Beyond listing shares, why does the password policy it returns matter so much?

- **A.** It sets how many guesses a later password attack gets before lockout, so it shapes the whole plan
- **B.** It reveals the administrator's password directly
- **C.** It shows that SMB signing is disabled, enabling relay
- **D.** It proves the host is a domain controller

**16.** A client gets a scanner report with 400 findings and asks which ones are actually exploitable. Why is the scanner report not enough, and what kind of work answers the question?

- **A.** An audit answers it, because the audit reviews policies and procedures
- **B.** A scanner lists candidates with high false-positive rates; proving exploitability needs manual penetration testing
- **C.** A second scanner, because two tools never report the same findings
- **D.** The scanner is enough, because every reported finding is a real vulnerability

**17.** On the client's LAN ping finds twelve hosts while ARP discovery finds nineteen. What explains the difference, and where does ARP stop working?

- **A.** ARP found hosts in other subnets; it stops working behind a stateful firewall
- **B.** Those seven drop ICMP but cannot ignore ARP; ARP does not cross routers
- **C.** ARP is faster, so it reaches more addresses; it stops working on wireless
- **D.** Ping only finds hosts that permit echo; ARP works across any routed network

**18.** A tester has no raw-packet privileges on the machine. Which TCP scan can they still run, and what does it cost?

- **A.** The SYN scan, which costs nothing because it never completes a handshake
- **B.** The idle scan, which costs only the use of a quiet zombie host
- **C.** The ACK scan, which costs nothing because it never opens a connection
- **D.** The connect scan, which uses the operating system's own connection call; it is slower and more likely to be logged

**19.** A scan reports a port as filtered, and the client asks whether the service behind it is patched. Why can you not answer?

- **A.** Filtered means the host is down, so the question is moot
- **B.** Filtered means open but unresponsive, so patching is urgent
- **C.** Filtered means unknown - a firewall or router rule blocked the probe, so no evidence came back
- **D.** Filtered means closed, so there is no service to patch

**20.** Malware on a workstation is seen making periodic HTTPS requests to an unfamiliar domain. Which Kill Chain link is this, and what breaks it?

- **A.** Command and Control - block and monitor outbound connections
- **B.** Installation - turn on application allowlisting
- **C.** Actions on Objectives - restore from the last good backup
- **D.** Delivery - add the domain to the email filter

**21.** A malicious commit is merged into a widely used open-source library and ships in its next release. Why is this class of attack disproportionately dangerous?

- **A.** One supplier compromise reaches every customer, who installs the malware themselves as a normal update
- **B.** It is easy to spot because the release is cryptographically signed
- **C.** It needs no technical skill, so it is always opportunistic
- **D.** It only affects the supplier, so the blast radius stays small

**22.** A researcher joins a government bug bounty programme, finds a genuine flaw in a listed system, but used a technique the programme explicitly bans. What is their legal position?

- **A.** Lawful, because the finding was genuine and reported responsibly
- **B.** Lawful, because a bug bounty programme overrides the Computer Misuse Act
- **C.** Unauthorised - permission covers only the listed systems and the allowed techniques
- **D.** Authorised - the system was in scope, so the technique does not matter

## SECTION B — SHORT ANSWER (2 × 7 = 14 marks)

Answer **both** questions. Write in numbered points; each point earns a mark.

---

### SAQ 1 (7 marks)

A client has asked your team to begin a network penetration test. Your team lead asks you to brief the junior testers on the **first two phases** of the engagement.

**(a)** State the **objective** of **reconnaissance** and the **objective** of **scanning**. **[2]**

**(b)** Describe the **information gathered** in each of the two phases. **[2]**

**(c)** Name **two tools or techniques** used in **each** phase, and state what each one gives you. **[2]**

**(d)** Explain how these two phases **enable the later phases** of vulnerability analysis and exploitation. **[1]**

---

### SAQ 2 (7 marks)

A junior analyst has written the following command on the client's Kali VM:

```bash
grep "Failed password" /var/log/auth.log | tr -d '[:punct:]' > failed.txt
```

**(a)** Explain what `grep`, the pattern `"Failed password"`, and `/var/log/auth.log` each do in this line. **[3]**

**(b)** Explain what the pipe `|`, the command `tr`, the option `-d`, and the set `'[:punct:]'` each do. **[3]**

**(c)** Explain the purpose of `>` and of `failed.txt`, and then state in one sentence what the **whole line** achieves. **[1]**

---

*(The marking scheme also contains two follow-on scenario questions worth doing verbally: how you would count the matches instead of saving them, and why deleting all punctuation may make the output useless for investigation.)*

---

**END OF PAPER**

---
