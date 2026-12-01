# MOCK PAPER C — MARKING SCHEME

**Total: 25 marks.** Award **1 mark per distinct correct point** unless stated otherwise. Accept any wording that carries the same meaning.

---

## SECTION A — ANSWERS (0.5 marks each)

| Q | Ans | Answer | Week | Topic |
|---|---|---|---|---|
| 1 | **B** | A ping sweep of the client's address range | 2 | Passive vs active |
| 2 | **A** | Deletes every punctuation character from the file, reading standard input and writing to a new file | 2 | tr -d |
| 3 | **B** | Findings are meant to improve security, not to single out individuals | 2 | Reporting |
| 4 | **A** | A name can resolve to several machines, so results from two runs blend and may contradict each other | 6 | Scanning |
| 5 | **A** | Skips host discovery, scans all 65,535 TCP ports, and identifies service versions | 6 | nmap combination |
| 6 | **D** | The number of lines that contain ERROR | 2 | grep -c |
| 7 | **C** | SMB enumeration: users, groups, shares, password policy and OS information | 5 | enum4linux |
| 8 | **A** | Any other user could read it, so SSH requires owner-only access: chmod 600 | 1 | chmod |
| 9 | **B** | Insider — legitimate access misused by a trusted user | 2 | Attack classes |
| 10 | **C** | Host discovery across the range, with no port scan | 5 | nmap -sn |
| 11 | **A** | Close unused services, configure the rest securely, and scan yourself before they do | 2 | Defence |
| 12 | **C** | The registration record: registrar, creation and expiry dates, status and name servers | 4 | whois |
| 13 | **C** | A full zone transfer — every record in the zone, if the server answers anyone | 5 | dig |
| 14 | **A** | CVSS describes the flaw in the abstract; risk in context depends on the impact and likelihood for this business | 1 | Risk |
| 15 | **D** | Replaces every occurrence of CAKE with and on each line, writing to a new file | 2 | sed |
| 16 | **B** | A penetration test, because it chains weaknesses and exploits them; a scanner only lists candidates | 1 | Assessment types |
| 17 | **D** | `-r` searches every file under the directory; `2>/dev/null` discards the permission-denied errors | 2 | grep -r |
| 18 | **B** | Which ports a firewall filters and whether it is stateful; never which ports are open | 6 | nmap -sA |
| 19 | **C** | Which defences to expect, plus vocabulary that makes a pretext sound like an insider | 4 | Human intelligence |
| 20 | **D** | Actions on Objectives | 2 | Kill Chain |
| 21 | **D** | The rules of engagement: consent covers only access of the kind agreed, so a new exploit path may need approval | 1 | Scope |
| 22 | **B** | `dig` lets you choose which server to query and shows the full answer, authority and additional sections | 4 | dig vs nslookup |

### Why each distractor fails

**1 (B) — A ping sweep of the client's address range.** A sweep sends packets to every address and can be logged, so it is active and needs written authorisation. Archives, certificate logs and registries are all third-party data that never reaches the target.

**2 (A) — Deletes every punctuation character from the file, reading standard input and writing to a new file.** `tr` reads standard input only, which is why the `<` redirect is required. `-d` deletes the characters in the set rather than translating them, and `>` writes the result out. To replace a string rather than characters you need sed.

**3 (B) — Findings are meant to improve security, not to single out individuals.** Reporting the process weakness gives the client something they can fix, and it keeps the report about controls rather than blame. That is also why phishing metrics count how many people reported the message, not how many clicked.

**4 (A) — A name can resolve to several machines, so results from two runs blend and may contradict each other.** One name, many machines: load balancing means two runs can hit different servers. Resolve once, list every address, then scan only the addresses the client has put in scope.

**5 (A) — Skips host discovery, scans all 65,535 TCP ports, and identifies service versions.** `-Pn` treats the host as up so a blocked ping does not hide it, `-p-` covers every port rather than the top 1,000, and `-sV` turns open ports into named versions that can be compared with CVE data.

**6 (D) — The number of lines that contain ERROR.** `-c` counts matching lines instead of printing them. `-n` is the flag that adds line numbers, and `-v` inverts the match.

**7 (C) — SMB enumeration: users, groups, shares, password policy and OS information.** It wraps the Samba tools and runs all the basic null-session queries. The password policy matters most, because it tells you how many guesses a later attack gets before lockout.

**8 (A) — Any other user could read it, so SSH requires owner-only access: chmod 600.** 644 means group and others can read the key, and anyone who can read it can sign in as you. 600 is read and write for the owner only, which is the numeric form of rw-------.

**9 (B) — Insider — legitimate access misused by a trusted user.** Insider attacks are carried out with legitimate access, which is why nothing needs exploiting and the activity can look like normal work. That is also why it is hard to detect with technical controls alone.

**10 (C) — Host discovery across the range, with no port scan.** `-sn` is the ping scan: it finds live hosts and stops. It sends ICMP echo, TCP SYN to 443, TCP ACK to 80 and an ICMP timestamp, and uses ARP on the local segment.

**11 (A) — Close unused services, configure the rest securely, and scan yourself before they do.** You defend the scanning phase by shrinking what is reachable: every closed service is one fewer door, and scanning yourself finds the forgotten ones first. Blocking ICMP hides hosts from ping but not from the TCP probes that follow.

**12 (C) — The registration record: registrar, creation and expiry dates, status and name servers.** WHOIS/RDAP is the registration record held by the registrar. The name servers are the useful part, because they name the DNS provider and point to where you look next.

**13 (C) — A full zone transfer — every record in the zone, if the server answers anyone.** AXFR asks the primary to copy the whole zone to a secondary. If it answers an unauthorised host, the internal namespace leaks without any exploit, which is why allow-transfer lists and TSIG exist.

**14 (A) — CVSS describes the flaw in the abstract; risk in context depends on the impact and likelihood for this business.** Risk is likelihood multiplied by impact, and the CVSS base score knows nothing about where the host sits or what it holds. That is why a finding is prioritised in context, and why the tester reports business impact alongside the score.

**15 (D) — Replaces every occurrence of CAKE with and on each line, writing to a new file.** `s` is substitute and `g` means every match on the line, not just the first. Without `>` the result goes to the screen; `sed -i` is what edits the original file.

**16 (B) — A penetration test, because it chains weaknesses and exploits them; a scanner only lists candidates.** A scanner compares versions and configurations against known weaknesses and warns of high false-positive rates. Only a pentest exploits, and chaining small weaknesses is what turns a list of findings into a demonstrated path to the data.

**17 (D) — `-r` searches every file under the directory; `2>/dev/null` discards the permission-denied errors.** `-r` recurses, so every readable file under /etc is searched. Standard error is file descriptor 2, and /dev/null throws it away, which keeps permission noise out of the results without hiding real matches on standard output.

**18 (B) — Which ports a firewall filters and whether it is stateful; never which ports are open.** An ACK for a connection that does not exist is unexpected, so a stateful firewall drops it and a stateless filter passes it. Open and closed ports both reset, so the scan maps the ruleset and never reports a port as open.

**19 (C) — Which defences to expect, plus vocabulary that makes a pretext sound like an insider.** Job ads leak the stack, and the same words build a credible pretext. Passive findings like this are why social engineering and scanning both start from open sources rather than from packets.

**20 (D) — Actions on Objectives.** Encrypting data is the attacker's goal being achieved, which is the last link. Installation is establishing persistence and C2 is the remote control channel, both of which must already have happened.

**21 (D) — The rules of engagement: consent covers only access of the kind agreed, so a new exploit path may need approval.** Scope is about the kind of access as well as the address. Exploiting a new weakness is a different kind of access from the one agreed, so it goes back to the client's risk owner rather than being decided on the spot.

**22 (B) — `dig` lets you choose which server to query and shows the full answer, authority and additional sections.** `dig @server name` is the syntax that matters: you can ask a specific name server and read the full response. nslookup is the fallback because it exists on every Windows machine, and `host` gives short readable answers.


---

## SECTION B — SAQ 1: Methodology (7 marks)

| # | Point expected | Marks |
|---|---|---|
| 1 | **Phases 1–2 named in order**: Reconnaissance → Scanning | 1 |
| 2 | **Phases 3–5 named in order**: Gaining Access → Maintaining Access → Covering Tracks | 1 |
| 3 | **Reconnaissance explained**: gathers information **before touching the target** — passive first (no contact: public records, search engines, certificate logs) then active (interacts with it). Produces **entry points, people, domains, address ranges** | 1 |
| 4 | **Scanning explained**: probes the live hosts for **open ports, services and versions**, and finds weaknesses. Produces **live hosts, open ports, service versions, an OS guess** | 1 |
| 5 | **Reconnaissance tool + what it gives**: e.g. `whois`/RDAP → registrar, dates, **name servers**; `dig` → DNS records; theHarvester → emails and hosts; `crt.sh` → subdomains from certificate logs | 1 |
| 6 | **Scanning tool + what it gives**: e.g. `nmap` → host discovery, ports, `-sV` versions; `dnsrecon` → records, `axfr`, brute force; `enum4linux-ng` → SMB users and shares | 1 |
| 7 | **Gaining access tool + what it does**: e.g. Metasploit → runs an exploit module against the version found; `hydra` → online password attack; `searchsploit` → finds exploit code for a version; `msfvenom` → payload generation | 1 |

**Acceptable alternatives.** Maintaining access: Meterpreter, extra admin accounts, scheduled tasks, C2 frameworks. Covering tracks: log deletion, disabling EDR/IDS, living off the land.

**Common mistakes.** Naming the phases without explaining them (the question asks for both). Putting a tool in the wrong phase — Metasploit is **not** reconnaissance. Giving only three phases, which costs the first two marks.

---

## SECTION B — SAQ 2: Nmap and its options (7 marks)

| # | Point expected | Marks |
|---|---|---|
| 1 | **What Nmap is**: a **network scanner / port scanner** used to discover **live hosts, open ports, the services and versions behind them**, and optionally the operating system and scripted checks. (Accept "network mapper", "port scanner", "reconnaissance tool") | 1 |
| 2 | **`-Pn`**: **skip host discovery** and treat the host as **up**, so a target that drops ICMP is still scanned. **Cost:** slower, because dead addresses are probed too | 1 |
| 3 | **`-sC`**: run the **default NSE script set** (equivalent to `--script default`) — **safe, non-intrusive** checks such as banners and service titles. It is **not** the vulnerability scan (`--script vuln` is) | 1 |
| 4 | **`-sV`**: **service and version detection** — identifies the software and version behind each open port, because a service may run on a non-standard port. Its output is what a vulnerability scan compares against CVE/NVD | 1 |
| 5 | **Service 1 + port + why**: **445 SMB** (with 139) — null sessions expose users, groups, shares and **password policy**; Samba 3.x/4.x is old and maps to known CVEs; SMBv1 gives MS17-010 | 1 |
| 6 | **Service 2 + port + why**: **3306 MySQL** — default or empty root password, remote root login, schema and **hash dump** then crack; **or** 80 Apache **2.4.49**, the version affected by CVE-2021-41773; **or** 22 SSH for brute force once a username is known | 1 |
| 7 | **Next step against SMB**: `enum4linux-ng -A 10.10.10.5` (accept `smbclient -L //10.10.10.5 -N`, `nxc smb 10.10.10.5 -u '' -p ''`, or `nmap --script smb-enum-shares,smb-enum-users -p445`), **because** enumeration turns "this port is open" into "these are the users and shares behind it" | 1 |

**Marking note.** (e) needs **both** the service **and** the port for each of the two marks — "SMB" alone earns nothing. Any two services are acceptable if the reason is service-specific rather than generic ("it is open").

**Common mistakes.** Calling `-sC` the vulnerability scan, or confusing it with `-O` (OS detection). Saying `-Pn` makes the scan faster — it is slower. Confusing `-sV` with a vulnerability scan: `-sV` identifies the version, and a **separate** step compares it against known weaknesses.

---

**Marks summary:** Section A 11 + SAQ 1 (7) + SAQ 2 (7) = **25**
