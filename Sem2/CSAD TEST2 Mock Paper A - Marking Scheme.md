# MOCK PAPER A — MARKING SCHEME

**Total: 25 marks.** Award **1 mark per distinct correct point** unless stated otherwise. Accept any wording that carries the same meaning; the bracketed text is the idea being looked for, not the exact phrase.

---

## SECTION A — ANSWERS (0.5 marks each)

| Q | Ans | Answer | Week | Topic |
|---|---|---|---|---|
| 1 | **D** | What exists, who works there, and what the organisation talks about | 4 | Reconnaissance |
| 2 | **A** | Querying a registry or certificate log - no packet reaches the target, so nothing appears in their logs | 2 | Passive vs active |
| 3 | **A** | Every record in the zone, internal names included - the network layout is exposed without any exploit | 5 | DNS enumeration |
| 4 | **D** | Sample hosts or sample ports; the sample may miss a flaw unique to an untested host, or leave UDP and unusual ports uncovered | 6 | Large scans |
| 5 | **A** | MX for the mail provider; TXT records for SPF and for provider verification tokens | 4 | DNS records |
| 6 | **B** | The firewall controls only IP traffic; the modem is a second path around every IP control | 2 | War dialing |
| 7 | **B** | No - v1 and v2c send the string in plaintext, so it can be sniffed; v3 authPriv is required | 5 | SNMP |
| 8 | **C** | Stop, preserve the evidence, and escalate to the agreed client contact - someone else may already be inside | 2 | Ethics and escalation |
| 9 | **B** | Delivery - the payload never reached the victim, so nothing after it could happen | 2 | Kill Chain |
| 10 | **C** | Black box - highest realism, but limited time goes on reconnaissance so coverage is lowest | 1 | Box types |
| 11 | **D** | A WHOIS or RDAP lookup - the name servers tell you who hosts the organisation's DNS | 4 | Tool choice |
| 12 | **D** | The payroll flaw - impact on the business outweighs ease of exploitation | 1 | Risk |
| 13 | **B** | A port number is only a convention; the version identifies the actual software and therefore the actual weakness | 6 | Version detection |
| 14 | **C** | Stop, record it as an observation, and ask the client's risk owner to extend scope in writing | 1 | Scope |
| 15 | **A** | It sets how many guesses a later password attack gets before lockout, so it shapes the whole plan | 5 | SMB enumeration |
| 16 | **B** | A scanner lists candidates with high false-positive rates; proving exploitability needs manual penetration testing | 1 | Assessment types |
| 17 | **B** | Those seven drop ICMP but cannot ignore ARP; ARP does not cross routers | 4 | ARP |
| 18 | **D** | The connect scan, which uses the operating system's own connection call; it is slower and more likely to be logged | 6 | Scan choice |
| 19 | **C** | Filtered means unknown - a firewall or router rule blocked the probe, so no evidence came back | 6 | Port states |
| 20 | **A** | Command and Control - block and monitor outbound connections | 2 | Kill Chain |
| 21 | **A** | One supplier compromise reaches every customer, who installs the malware themselves as a normal update | 2 | Attack classes |
| 22 | **C** | Unauthorised - permission covers only the listed systems and the allowed techniques | 1 | Bug bounty scope |

### Why each distractor fails

**1 (D) — What exists, who works there, and what the organisation talks about.** Reconnaissance finds entry points, the organisation's people and vocabulary, and the technical footprint. Ports and versions come from scanning, exploitability from the pentest, and privilege from enumeration and exploitation.

**2 (A) — Querying a registry or certificate log - no packet reaches the target, so nothing appears in their logs.** Passive means no contact: the query goes to a third party, so the target's systems never see it and no permission beyond ordinary research is implied. A DNS query to the target's own server, a sweep, and a proxied request all touch the target and can be logged.

**3 (A) — Every record in the zone, internal names included - the network layout is exposed without any exploit.** AXFR copies the entire zone from primary to secondary, and the same file defines public services and internal hosts. That is exactly why allow-transfer lists, TSIG and split-horizon DNS exist: a leaked zone maps the inside of the network with no vulnerability exploited.

**4 (D) — Sample hosts or sample ports; the sample may miss a flaw unique to an untested host, or leave UDP and unusual ports uncovered.** NIST accepts sampling a small set of similarly configured hosts, or the ports that matter, because both are nearly as effective on managed estates. The cost is coverage: a unique host escapes a host sample, and the top 1,000 ports catch only about half of UDP. Ruleset review avoids both costs but loses the black-box view.

**5 (A) — MX for the mail provider; TXT records for SPF and for provider verification tokens.** MX names the mail exchangers, so it identifies the mail provider. TXT carries SPF, which lists what may send mail for the domain, plus verification tokens that name cloud services. Two queries can reveal both the mail host and the cloud estate without touching the organisation's own servers.

**6 (B) — The firewall controls only IP traffic; the modem is a second path around every IP control.** A firewall guards one path and nothing else. That is why war dialing found forgotten dial-in access, and why the modern equivalent is an exposed controller, a VoIP extension or a forgotten VPN, all of which route around the controls rather than through them.

**7 (B) — No - v1 and v2c send the string in plaintext, so it can be sniffed; v3 authPriv is required.** The weakness is the protocol rather than the string: v1 and v2c pass it in the clear, and a successful SET changes device configuration. Only v3 authPriv both authenticates and encrypts, which is why default strings keep appearing in compromise reports.

**8 (C) — Stop, preserve the evidence, and escalate to the agreed client contact - someone else may already be inside.** A stranger's backdoor means a real intruder, not a finding. You must not destroy the evidence and must not keep exploiting. Testers remove their own artefacts and never the client's, and a sign that an attacker is already inside is a hard stop.

**9 (B) — Delivery - the payload never reached the victim, so nothing after it could happen.** Nothing was delivered, so exploitation could not occur. The Kill Chain is a chain of dependencies: the attacker must complete every link, so breaking any one of them stops the intrusion. That is why a single well-placed control is enough at the right stage.

**10 (C) — Black box - highest realism, but limited time goes on reconnaissance so coverage is lowest.** Realism and coverage run in opposite directions: the more the tester is told, the less realistic the test but the more ground it covers. Black box models an outsider best, and much of the limited time is spent on reconnaissance rather than on the interesting depths.

**11 (D) — A WHOIS or RDAP lookup - the name servers tell you who hosts the organisation's DNS.** RDAP and WHOIS are the registration record: registrar, dates, status, name servers. The name servers are the most useful field because they name the DNS provider, which shapes where you look next. Certificate transparency gives names rather than registration data, and a transfer depends on the target misconfiguring its server.

**12 (D) — The payroll flaw - impact on the business outweighs ease of exploitation.** Risk is likelihood multiplied by impact. An easy exploit on a low-value system can rank below a hard exploit in a system holding payroll data, because impact (customer data, money, reputation, ability to operate) dominates the product. That product is what prioritisation and CVSS are trying to express, not exploitability on its own.

**13 (B) — A port number is only a convention; the version identifies the actual software and therefore the actual weakness.** An administrator can run any service on any port, so the number alone cannot tell you what is there or whether it is vulnerable. The version is what a vulnerability scan compares against CVE and NVD, and it is what makes a finding specific enough to act on.

**14 (C) — Stop, record it as an observation, and ask the client's risk owner to extend scope in writing.** Consent is limited to access of the kind in question, so web-app testing is not permission to test mail. The client's risk owner decides whether to expand scope or record it as a limitation of the test. Testing it briefly is precisely the mistake the Act punishes.

**15 (A) — It sets how many guesses a later password attack gets before lockout, so it shapes the whole plan.** Enumeration exists to feed the next phase. The password policy decides whether spraying or brute force is viable and how many attempts you get, which is why a successful null session is a reportable finding even when the shares hold nothing interesting.

**16 (B) — A scanner lists candidates with high false-positive rates; proving exploitability needs manual penetration testing.** NIST warns that scanners have high false-positive rates, and port scanners specifically 'do not identify vulnerabilities'. A vulnerability assessment gives breadth; only a penetration test gives depth, proving the weakness can be exploited and what an attacker reaches with it.

**17 (B) — Those seven drop ICMP but cannot ignore ARP; ARP does not cross routers.** A host can block ping and still speak on the segment, so it must answer ARP. Broadcasts stay inside one segment, which is the limit: for remote servers you fall back to IP probes such as TCP SYN and ACK alongside ICMP.

**18 (D) — The connect scan, which uses the operating system's own connection call; it is slower and more likely to be logged.** The connect scan needs no privileges because the operating system builds the packets, but a completed connection is visible to the service and usually logged, and open ports cost two extra packets. SYN, ACK, idle and the odd-flag scans all craft raw packets.

**19 (C) — Filtered means unknown - a firewall or router rule blocked the probe, so no evidence came back.** Only a reset proves a port is closed, and only a handshake proves it is open. Filtered records the absence of evidence, which is why an uncertain state is a result to follow up with another scan type rather than a verdict. Reporting it as closed is the classic error.

**20 (A) — Command and Control - block and monitor outbound connections.** Periodic callbacks are command and control: the implant checking in for instructions. Delivery and installation have already happened, so filtering email or allowlisting cannot stop an existing beacon. Outbound filtering and monitoring can.

**21 (A) — One supplier compromise reaches every customer, who installs the malware themselves as a normal update.** This is a distribution or supply-chain attack, and the scaling is the point: victims pull the payload through their own trusted update path. Third parties featured in 48% of breaches, which is why supplier assessment exists as a test type of its own.

**22 (C) — Unauthorised - permission covers only the listed systems and the allowed techniques.** A bounty grants permission only within its terms. Step outside the listed systems or the permitted techniques, with denial of service the usual exclusion, and you are back to unauthorised access whatever the quality of the finding. Consent is always for access of a particular kind.


---

## SECTION B — SAQ 1: Reconnaissance and scanning (7 marks)

> **Marking principle:** this question is a **comparison**, so the marks are split evenly between the two phases and then one mark for the link forward. Award 1 mark per point below, **maximum 7**.

| # | Point expected | Marks |
|---|---|---|
| 1 | **Reconnaissance = the preliminary survey of the target that gathers information before any attack** — L02 defines it as *"a preliminary survey or observation of your target without alerting them"*. **Scanning = probing the live hosts found by recon to discover what they offer**: open ports, running services, versions, weaknesses | 1 |
| 2 | **Objective of recon:** find the **entry points** — **physical** (a building, a door, a bin), **electronic** (website, mail server, VPN) and **human** (receptionist, help-desk agent, employee on social media); learn the organisation's **people, structure and the words it uses**; and **spot weak points** — a habit, a forgotten server, an old system | 1 |
| 3 | **Objective of scanning:** **verify the host exists**, **find ports that accept connections**, and **name the service behind each port**. ⭐ Must include the NIST distinction: port scanners *"identify active hosts, operating systems, ports, services and applications"* but **"do not identify vulnerabilities"** — scanning gives **facts**, a later step **judges** them | 1 |
| 4 | **Information gathered by recon:** domains and **address ranges**, **subdomain names**, **people** (names, roles, email patterns), **providers** (DNS host, mail host, cloud services from TXT/DNSSEC/JOB ADS), **technology in use**, **leaked documents** from search engines and archives | 1 |
| 5 | **Information gathered by scanning:** **live hosts**, **open / closed / filtered ports**, **service names and versions**, an **OS guess**, and from those, **candidate weaknesses** | 1 |
| 6 | **Two tools per phase, with what each gives.** Recon: **`whois`/RDAP** → registrar, dates, **name servers**; **`crt.sh`** → **subdomain names from certificate logs**; **theHarvester** → emails/hosts; **Wayback Machine** → removed pages. Scanning: **`nmap`** → host discovery, ports, `-sV` versions; **`dnsrecon`/`dig`** → DNS records and `axfr`; **`enum4linux-ng`** → SMB users/shares. **Both names must be tools, and both must be in the right phase** | 1 |
| 7 | **Link forward:** recon **gives the scope and the names** — the domain found passively tells you which servers to scan, and staff names feed social engineering and password guessing. Scanning **gives the targets and the versions** — the open ports tell **enumeration** what to interrogate, and the **service versions are exactly what the vulnerability scan compares against known weaknesses (CVE/NVD)**; exploitation then uses that version to pick an exploit. **Every phase feeds the next; each new foothold starts the cycle again** | 1 |

**Acceptable alternatives**
- A candidate may frame the phases as **passive recon → active recon → scanning**. That is fine **provided** the objectives and information are clearly attached to the right phase.
- Naming SMB/SNMP/SMTP enumeration under **scanning** is acceptable **only if** they call it elsewhere; strictly it belongs to the separate **enumeration** phase. Do not penalise if the phase list is otherwise correct.
- `ping`, `traceroute` and `arp-scan` are valid **scanning** tools (host discovery / network mapping) even though they are covered in the recon lecture.

**Common mistakes that lose marks**
- Writing "reconnaissance gathers information about the target" and stopping — no **objective**, no **categories**.
- Confusing the two: saying **scanning** finds employee names, or that **recon** finds open ports.
- Describing **exploitation** under the heading of scanning.
- Giving **tool names with no output**: "`crt.sh`" alone is weaker than "`crt.sh`, which lists subdomains from public certificate logs".
- Missing the **NIST sentence** — that is the single most quotable line for the "objective of scanning" mark.

---

## SECTION B — SAQ 2: Command line (7 marks)

> **Marking principle:** award **1 mark per correctly explained element**, **maximum 7**. The whole line must also be summarised; do not award the summary mark for a restatement of the parts.

| # | Element | Mark |
|---|---|---|
| 1 | **`grep`** — searches its input **line by line** and **prints every line that matches** the pattern. (Case-**sensitive** by default; `-i` would make it insensitive) | 1 |
| 2 | **`"Failed password"`** — the **pattern** to match. **Quoted** so the **space** is part of a single argument rather than splitting it into two words, and so the shell does not expand anything | 1 |
| 3 | **`/var/log/auth.log`** — the **input file**: the Debian/Ubuntu log that records **authentication events** (SSH logins, `sudo`, `su`, failed passwords) | 1 |
| 4 | **Pipe** — sends the **standard output of `grep`** into the **standard input of `tr`**, so no temporary file is needed | 1 |
| 5 | **`tr`** — **translate** characters: it reads **standard input only** and maps each character in SET1 to the character **in the same position** in SET2 (it cannot take a filename, which is why it needs `<` or a pipe) | 1 |
| 6 | **`-d`** — **delete** mode. Instead of translating, `tr` **removes every occurrence of the characters in the set**. With `-d` you give **one set, not two** | 1 |
| 7 | **`'[:punct:]'`** — the **set / character class**: **all punctuation**. Quoted so the shell does not interpret the brackets. (Other classes: `[:alpha:]`, `[:digit:]`, `[:lower:]`, `[:upper:]`, `[:space:]`; **`[:beta:]` is not a class**) | 1 |
| 8 | **`>`** — **redirects standard output** to a file, **overwriting** whatever was there (`>>` would append) | 1 |
| 9 | **`failed.txt`** — the **output file** that receives the result | 1 |
| 10 | **Whole line** — *"search the authentication log for failed-password lines, delete all punctuation from them, and save the cleaned result to `failed.txt`."* | 1 |

**TOTAL: 10 available points, award any 7.** A candidate who explains all of `grep`, the pattern, the pipe, `tr`, `-d`, `>` and the whole-line purpose has 7/7.

**Follow-on scenario (do these verbally; they are what the "last part" of the real question looked like)**

| Scenario | Model answer |
|---|---|
| **Count the matches instead of saving them** | **`grep -c "Failed password" /var/log/auth.log`** — `-c` prints the **number of matching lines**, not the lines. (Equivalent: pipe to **`wc -l`**, which counts **lines**, `-w` words, `-c` bytes, `-m` characters) |
| **Keep the results of an earlier run** | Use **`>>`** instead of `>` |
| **Match regardless of case** | Add **`-i`** to `grep` |
| **Search every log in the directory** | **`grep "Failed password" /var/log/*`** — and note that with several files **each output line is prefixed with the file name**, or use **`-r`** to recurse |
| **One real drawback of the line** ⭐ | Deleting `[:punct:]` also deletes **`:`**, **`.`**, **`/`** and **`-`**, so **timestamps and IP addresses become unreadable**. The file is still fine for **counting** or word-frequency work but is **useless for attribution** — you can no longer tell which host or which minute the failures came from |
| **Why not `tr` to fix that** | `tr` maps **single characters**; to replace a **string** you need **`sed 's/OLD/NEW/g'`** (and `sed -i` to edit in place) |

**Common mistakes that lose marks**
- Saying `-d` means "delete the file" or "delete the lines" — it **deletes characters**, never lines.
- Treating `'[:punct:]'` as a **grep pattern** rather than the **set** passed to `tr`.
- Claiming `>` **appends**.
- Saying `tr` can "replace the word Failed" — it cannot replace strings.
- Forgetting that `tr` **reads standard input only**.

---

**Marks summary:** Section A 11 + SAQ 1 (7) + SAQ 2 (7) = **25**

**Grade bands (indicative):** 22–25 strong · 18–21 solid · 14–17 needs targeted revision · below 14 re-read §3–§6 before resitting
