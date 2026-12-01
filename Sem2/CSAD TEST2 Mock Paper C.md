# CSAD TEST 2 — MOCK PAPER C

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
4. **Suggested timing:** do not assume Section A is the easy half — students reported the **MCQ was harder than the SAQs**. Budget **20–22 min** there, **14–16 min** per SAQ, **4 min** checking.
5. Closed book.

> Paper C is built to the shape most recently reported: MCQ weighted towards **reading a command and knowing what it does**, and two SAQs of the **"methodology + one tool"** and **"what is Nmap / define these flags"** kind.

> Do **not** open the marking scheme until you have finished the whole paper under time.

---

## SECTION A — MULTIPLE CHOICE (22 × 0.5 = 11 marks)

Answer **all** questions. Write the letter of the best answer. Each has exactly one correct answer.

**1.** Which of these touches the target's own systems?

- **A.** Reading an archived copy of their staff page
- **B.** A ping sweep of the client's address range
- **C.** Searching certificate transparency logs for subdomains
- **D.** Looking up the domain in a public registry

**2.** What does `tr -d '[:punct:]' < quotes > nopunct` do?

- **A.** Deletes every punctuation character from the file, reading standard input and writing to a new file
- **B.** Replaces punctuation with spaces and edits the file in place
- **C.** Counts the punctuation characters in the file
- **D.** Translates punctuation into other characters

**3.** Why should a report describe a missing call-back rule instead of naming the staff who fell for a pretext?

- **A.** Individuals cannot be named without a court order
- **B.** Findings are meant to improve security, not to single out individuals
- **C.** The report is only read by the IT department
- **D.** Naming staff is a data protection breach in every case

**4.** Why should you scan the address rather than the hostname?

- **A.** A name can resolve to several machines, so results from two runs blend and may contradict each other
- **B.** Scanning a name is unauthorised under the Act
- **C.** Nmap will not scan a hostname at all
- **D.** Names resolve more slowly, so the scan times out

**5.** What does `nmap -Pn -p- -sV 10.10.10.5` do?

- **A.** Skips host discovery, scans all 65,535 TCP ports, and identifies service versions
- **B.** Scans the top 100 ports and the operating system
- **C.** Performs host discovery only
- **D.** Scans UDP ports with default scripts

**6.** What does `grep -c "ERROR" app.log` print?

- **A.** The line numbers of every match
- **B.** The lines that contain ERROR
- **C.** The number of words in the file
- **D.** The number of lines that contain ERROR

**7.** What does `enum4linux-ng -A 10.10.10.5` return?

- **A.** A DNS zone transfer attempt
- **B.** A full TCP port scan with versions
- **C.** SMB enumeration: users, groups, shares, password policy and OS information
- **D.** An SNMP walk of the device tree

**8.** Why does SSH refuse to use a private key with mode 644, and what fixes it?

- **A.** Any other user could read it, so SSH requires owner-only access: chmod 600
- **B.** SSH requires the key in /etc/ssh: move the file
- **C.** SSH requires the key to be owned by root: chown root
- **D.** SSH requires keys to be executable: chmod 755

**9.** An administrator who is leaving keeps a VPN account active and copies client data out over several weeks. Which class of attack is this?

- **A.** Distribution — data leaves through a third party
- **B.** Insider — legitimate access misused by a trusted user
- **C.** Passive — nothing is modified during the theft
- **D.** Close-in — the attacker is physically on site

**10.** What does `nmap -sn 10.0.0.0/24` do?

- **A.** A SYN scan of the top 100 ports
- **B.** A version scan of every live host
- **C.** Host discovery across the range, with no port scan
- **D.** A UDP scan of the whole range

**11.** What is the most direct defence against an attacker scanning your internet-facing estate for open services?

- **A.** Close unused services, configure the rest securely, and scan yourself before they do
- **B.** Reduce the DNS TTL on public records
- **C.** Block all inbound ICMP at the border
- **D.** Buy a bigger firewall appliance

**12.** What does `whois example.com` return?

- **A.** The open ports on the web server
- **B.** Every DNS record in the zone
- **C.** The registration record: registrar, creation and expiry dates, status and name servers
- **D.** The mailboxes that accept mail for the domain

**13.** What is `dig axfr @ns1.example.com example.com` attempting?

- **A.** A brute-force sweep of subdomain names
- **B.** A reverse lookup of one address
- **C.** A full zone transfer — every record in the zone, if the server answers anyone
- **D.** An incremental update of the zone

**14.** A scanner rates a finding 9.8, but it sits on an isolated lab host with no data and no route to production. Why might it not be the top fix?

- **A.** CVSS describes the flaw in the abstract; risk in context depends on the impact and likelihood for this business
- **B.** The scanner must be wrong, because 9.8 means critical
- **C.** Isolated hosts cannot contain vulnerabilities
- **D.** A 9.8 score always outranks every other finding

**15.** What does `sed 's/CAKE/and/g' poem > correct_poem` do?

- **A.** Renames the file poem to correct_poem
- **B.** Deletes every line containing CAKE
- **C.** Replaces only the first occurrence on each line, in place
- **D.** Replaces every occurrence of CAKE with and on each line, writing to a new file

**16.** Which piece of work proves an attacker could actually reach the customer database, and why can a scanner not do it?

- **A.** An audit, because it reviews the controls end to end
- **B.** A penetration test, because it chains weaknesses and exploits them; a scanner only lists candidates
- **C.** A configuration review, because it checks every setting
- **D.** A vulnerability assessment, because it finds the most weaknesses

**17.** In `grep -r "password" /etc 2>/dev/null`, what do `-r` and `2>/dev/null` each do?

- **A.** `-r` reverses the match; `2>/dev/null` hides the results
- **B.** `-r` reads the file backwards; `2>/dev/null` appends to a log
- **C.** `-r` restricts to root-owned files; `2>/dev/null` suppresses the exit code
- **D.** `-r` searches every file under the directory; `2>/dev/null` discards the permission-denied errors

**18.** What does an ACK scan tell you, and what can it never tell you?

- **A.** Which OS is running; never the service versions
- **B.** Which ports a firewall filters and whether it is stateful; never which ports are open
- **C.** Which ports are open; never which are filtered
- **D.** Which services are vulnerable; never the patch level

**19.** A job advert asks for experience with a specific firewall vendor. What does that give an attacker?

- **A.** Proof that the firewall is unpatched
- **B.** The firewall's administrator password
- **C.** Which defences to expect, plus vocabulary that makes a pretext sound like an insider
- **D.** A list of the organisation's customers

**20.** Ransomware finishes encrypting the file shares. Which Kill Chain link is that?

- **A.** Installation
- **B.** Exploitation
- **C.** Command and Control
- **D.** Actions on Objectives

**21.** A tester finds a second, unrelated weakness on an in-scope host and wants to exploit it. What decides whether they may?

- **A.** The client's IT team, who can approve it verbally
- **B.** Nothing — anything on an in-scope host is fair game
- **C.** The tester's own judgement, since they are authorised overall
- **D.** The rules of engagement: consent covers only access of the kind agreed, so a new exploit path may need approval

**22.** Why choose `dig` over `nslookup` on a Linux tester's machine?

- **A.** `nslookup` cannot query MX records
- **B.** `dig` lets you choose which server to query and shows the full answer, authority and additional sections
- **C.** `dig` is the only tool that supports IPv6
- **D.** `dig` works without a network connection

## SECTION B — SHORT ANSWER (2 × 7 = 14 marks)

Answer **both** questions. Write in numbered points; each point earns a mark.

---

### SAQ 1 (7 marks)

Your team lead asks you to explain the methodology to a new intern before the engagement starts.

**(a)** Name the **five phases** of an attack, in order. **[2]**

**(b)** Explain what happens in **reconnaissance** and in **scanning**, and what each phase produces. **[2]**

**(c)** Give **one common tool** for **reconnaissance**, **one** for **scanning**, and **one** for **gaining access**, and state what each tool does. **[3]**

---

### SAQ 2 (7 marks)

A tester runs the following scan and receives the output shown.

**Command**

```bash
nmap -Pn -sC -sV 10.10.10.5
```

**Output (trimmed)**

```text
PORT     STATE SERVICE     VERSION
22/tcp   open  ssh         OpenSSH 8.2p1 Ubuntu 4ubuntu0.5
80/tcp   open  http        Apache httpd 2.4.49 ((Ubuntu))
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X
3306/tcp open  mysql       MySQL 5.7.33
```

**(a)** What is **Nmap**, and what is it used for? **[1]**

**(b)** Define the option **`-Pn`**. **[1]**

**(c)** Define the option **`-sC`**. **[1]**

**(d)** Define the option **`-sV`**. **[1]**

**(e)** Name **two** services in the output that a pentester would target, with their **port numbers**. **[2]**

**(f)** What would you run **next** against the SMB service, and why? **[1]**

---

**END OF PAPER**

---

