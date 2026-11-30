# CSAD TEST 2 — MOCK PAPER B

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

**1.** Why does a mail server leak valid usernames by design, rather than because of a bug?

- **A.** It must decide for each recipient whether to accept or reject the message, and the reply differs for real and invented mailboxes
- **B.** It requires authentication before accepting any message
- **C.** It answers every recipient identically, which reveals the domain naming pattern
- **D.** It stores all addresses in a public directory that anyone can read

**2.** Why is a full UDP scan slow, and why can a silent port not be reported as closed?

- **A.** UDP ports must be probed twice to confirm the state
- **B.** UDP packets are larger, so the scan takes longer to send
- **C.** There is no handshake, so silence forces timeouts, and ICMP errors are rate-limited; silence could equally be an open service or a filter
- **D.** UDP requires authentication, so the scanner must negotiate first

**3.** What question does an ACK scan answer, and what can it never tell you?

- **A.** Which ports are open behind the firewall; it cannot tell you which are filtered
- **B.** Which ports a firewall lets through and whether it is stateful; it can never tell you which ports are open
- **C.** Which services are vulnerable; it cannot tell you the patch level
- **D.** Which operating system is running; it cannot tell you the service versions

**4.** Staff paste source code into personal AI accounts to work faster. Which attack class is this, and why is it hard to detect?

- **A.** Passive, because the data leaves without anyone attacking
- **B.** Insider, in its accidental form - the access is legitimate, so nothing is exploited and no rule is obviously broken
- **C.** Close-in, because the employee is physically inside the building
- **D.** Distribution, because a third-party service receives the code

**5.** An attacker already holds a user's password and floods them with approval prompts until they tap accept. Name the technique and the control that actually stops it.

- **A.** Brute force; account lockout stops it
- **B.** Session hijacking; forcing a re-login stops it
- **C.** MFA fatigue or push bombing; phishing-resistant MFA such as FIDO2, because it is not approval-based
- **D.** Credential stuffing; a longer password policy stops it

**6.** Which technique crosses the line from ordinary internet use into active reconnaissance, and why does that matter legally?

- **A.** Reading the company's job adverts on a recruitment site
- **B.** A zone transfer attempt or a brute-force DNS sweep - it reaches the target's own servers and appears in their logs
- **C.** A single DNS lookup through a public resolver, because it queries a name server
- **D.** Searching certificate transparency logs for subdomains

**7.** An individual freelancer in Singapore wants to sell penetration testing services. What must they hold, and does working for a licensed firm change it?

- **A.** A CSA licence - it covers companies and individual freelancers, so working for a licensed firm means the employer holds it
- **B.** A CREST certification, which replaces the need for any licence
- **C.** A police permit, because testing is a controlled activity
- **D.** Nothing, because licensing applies only to companies above a certain size

**8.** A FIN scan reports every port closed, but a SYN scan of the same host shows two ports open. Which do you trust, and why did the first one fail?

- **A.** The SYN scan - Windows and some network devices reset every probe regardless of state, so all ports look closed
- **B.** Neither - the host must be behind a firewall that blocks both
- **C.** The FIN scan - the SYN scan was probably rate limited
- **D.** The FIN scan - it is stealthier, so it sees the true state

**9.** The live site is clean, but the Wayback Machine shows an old staff page and a technology brochure. Why does that matter to a tester?

- **A.** It proves the organisation has poor change control, which is itself a finding
- **B.** It is legally unusable, because the content no longer exists
- **C.** Removed content still reveals names, roles and the technology stack, which build a credible pretext and a target list
- **D.** It only matters if the organisation confirms the pages were real

**10.** Why do testers and defenders report findings against ATT&CK tactics and techniques instead of keeping a plain list of bugs?

- **A.** It gives a shared vocabulary: findings become comparable, and each technique links to mitigations and detection guidance
- **B.** It scores severity, so CVSS is no longer needed
- **C.** It attributes the attack to a known group
- **D.** It replaces the need for a methodology, because the matrix covers every possible attack

**11.** The attacker needs only one way in while the defender must cover every way. What follows from that asymmetry?

- **A.** Concentrate the budget on the single strongest control available
- **B.** Remove every internet-facing service, because any exposure is fatal
- **C.** Layer people, process and technology so that when one control fails the next still catches the attack
- **D.** Prefer detection over prevention, since prevention always fails eventually

**12.** A vulnerability scanner reports 31 critical findings. Why is a human still required before this becomes a report?

- **A.** Scanners produce false positives and cannot interpret findings; the tester must confirm exploitability and business impact
- **B.** The scanner omits the CVSS score, which the tester must calculate
- **C.** Scanners are only licensed for internal networks
- **D.** The scanner cannot detect most vulnerabilities, so the tester must find them manually

**13.** You are using a government app and the screen shows another person's name and details. Which route do you take, and what must you not do?

- **A.** Report it to the app store, because the vendor is responsible
- **B.** Report it through the bug bounty programme, and test the flaw to confirm it first
- **C.** Post it publicly so the agency fixes it faster, then report it
- **D.** Report it through the vulnerability disclosure programme, and do not test, exploit, download data or disclose it publicly

**14.** A domain resolves to an address inside a provider's large range. What does that tell you about scope?

- **A.** The range belongs to the provider, not the client, so it is not the client's to authorise
- **B.** Scope is irrelevant once a domain resolves to an address
- **C.** The client owns the range, because their domain resolves into it
- **D.** The provider's range is in scope, because the client uses their service

**15.** Why does the absence of SMB signing matter during a test?

- **A.** Without signing, null sessions always succeed
- **B.** Without signing, a captured NTLM authentication can be relayed to another host and used to run code there
- **C.** Without signing, SMBv1 is enabled by default
- **D.** Without signing, SMB traffic is unencrypted and can be read directly

**16.** A client needs to show conformance to a security standard, and the reviewer will need to see policies, procedures and interviews as evidence. Which assessment fits, and why not a scanner?

- **A.** A red team exercise, because it tests the whole organisation
- **B.** A vulnerability assessment, because a scanner covers policies as well as hosts
- **C.** A penetration test, because exploitation proves the policies work
- **D.** A security audit - it is evidence-based and measured against criteria, and it is the only one that reviews policy

**17.** What separates a white hat from a black hat, and why is intent not enough on its own?

- **A.** Employment - white hats are always contractors and black hats never are
- **B.** Authorisation plus intent - a white hat has written permission and aims to improve security, while good intent without permission is still a crime
- **C.** Technical skill - white hats are more capable than black hats
- **D.** Intent alone - a helpful motive makes any access lawful

**18.** Why is a call-back rule stronger than awareness training alone?

- **A.** It stops shoulder surfing and dumpster diving as well
- **B.** It is a procedure that needs no judgement under pressure, while training asks a junior employee to challenge someone claiming authority
- **C.** It removes the need for any technical phishing controls
- **D.** It is cheaper to run than a training programme

**19.** After the report is delivered, the client asks you to patch the SQL injection yourself because your team found it. What is the correct response?

- **A.** Accept, because the tester understands the flaw better than the client's developers
- **B.** Decline, and also refuse to retest the fix afterwards
- **C.** Accept, provided the patch is applied outside business hours
- **D.** Decline - the tester recommends and verifies, while the client owns the fix through change management

**20.** Why is shipping logs off the host in near real time more valuable than keeping them only on the machine they describe?

- **A.** It makes the logs admissible in court, which local logs are not
- **B.** It compresses the logs, so more history fits on the disk
- **C.** It removes the need for log retention policies
- **D.** Deleting local logs cannot erase the copy, and the deletion itself becomes a visible signal

**21.** A certificate transparency search lists two hosts for a domain whose zone holds forty. Why the gap, and what do you pair it with?

- **A.** The logs are incomplete because they are rate limited; pair it with a second search engine
- **B.** The search is active and was blocked, so pair it with a passive technique
- **C.** Certificates only reveal the names written into them; pair it with DNS brute force or a transfer to reach the rest
- **D.** A wildcard certificate hides every name, so nothing further is discoverable

**22.** What does enumeration add that a port scan cannot, and why does that change the next phase?

- **A.** It finds ports the first scan missed, so the map is complete
- **B.** It fingerprints the operating system more accurately than Nmap
- **C.** It proves which vulnerabilities are exploitable on each service
- **D.** It queries each service to extract users, shares and policy, turning 'this port is open' into 'these are the accounts behind it'

## SECTION B — SHORT ANSWER (2 × 7 = 14 marks)

Answer **both** questions. Write in numbered points; each point earns a mark.

---

### SAQ 1 (7 marks)

A tester runs the following scan and receives the output shown.

**Command**

```bash
nmap -Pn -sC -sV -p- 10.20.30.40
```

**Output (trimmed)**

```text
Starting Nmap 7.94 ( https://nmap.org )
Nmap scan report for 10.20.30.40
Host is up (0.031s latency).
Not shown: 65528 closed tcp ports (reset)

PORT      STATE SERVICE       VERSION
22/tcp    open  ssh           OpenSSH 8.2p1 Ubuntu 4ubuntu0.5 (Ubuntu Linux; protocol 2.0)
80/tcp    open  http          Apache httpd 2.4.49 ((Unix))
445/tcp   open  netbios-ssn   Samba smbd 3.0.20-Debian
3389/tcp  open  ms-wbt-server xrdp
8080/tcp  open  http-proxy    Jetty 9.4.43.v20210629
```

**(a)** Explain what `-Pn`, `-sC`, `-sV` and `-p-` each do, and why a tester would use each one. **[4]**

**(b)** Identify **two** services in the output that a pentester would be attracted to. For each, give the **port number** and say **why** it is attractive. **[2]**

**(c)** Write the command you would run to **enumerate** the SMB service found on port 445. **[1]**

---

### SAQ 2 (7 marks)

**(a)** Name the **five phases** of an attack, in order, as described by EC-Council. **[2]**

**(b)** Explain the difference between **reconnaissance** and **scanning**, including what each phase produces. **[2]**

**(c)** Give **one common tool** for each of these three phases and state what it does: **reconnaissance**, **scanning**, **gaining access**. **[3]**

---

**END OF PAPER**

---
