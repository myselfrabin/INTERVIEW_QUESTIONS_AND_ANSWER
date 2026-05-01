# Junior Penetration Tester Roadmap — Germany & Beyond
### Mentored by a Senior Offensive Security Engineer (10+ Years)

> **This is not a topic list. This is a blueprint. Read it like a mentor is sitting across from you.**

---

## Part 1 — The Reality Check Before You Start

Before anything else, understand what a Junior Pentester role *actually* means in the German market.

German companies — especially MSSPs, consulting firms like SRC, usd AG, TÜV Rheinland, and Telekom Security — do not expect juniors to be elite hackers. They expect you to be **methodical, documentable, and teachable**. They want someone who:

- Understands *why* vulnerabilities exist, not just how to run a tool
- Can write a clear, professional finding report in English (sometimes German)
- Follows engagement rules and scope without needing babysitting
- Has hands-on proof of skill — labs, certs, writeups — not just a degree

The market is competitive at junior level precisely because there are many self-taught people and few structured ways to prove skill. Your job over the next months is to **build undeniable evidence of competence**.

---

## Part 2 — What German Companies Actually Expect

### Technical Baseline (Non-Negotiable)

| Domain | What They Expect at Junior Level |
|---|---|
| Web Application | OWASP Top 10 deeply understood, not memorized. Manual testing ability. Burp Suite proficiency. |
| Networking | TCP/IP, DNS, HTTP/S, common ports, how proxies work, basic packet analysis |
| Linux | Comfortable in CLI. File permissions, process management, bash scripting basics |
| Windows | Basic AD concepts, user/group structure, common misconfigs |
| Reporting | Clear written English. Can describe a finding, its impact, and remediation |
| Tools | Burp Suite, Nmap, Metasploit basics, Gobuster/ffuf, Nikto awareness |

### What Separates Hired from Rejected Juniors

- **Hired:** Has PortSwigger labs completed. Has writeups. Has a cert (eJPT or better). Can discuss a real vulnerability they found or replicated with technical depth.
- **Rejected:** Lists tools on CV. Says "I know web hacking." Cannot explain *why* a SQL injection happens in terms of query construction.

---

## Part 3 — What to Prioritize vs Deprioritize Right Now

### Prioritize Hard

- **Web application security** — This is where 80% of junior pentest work lives. Master it first.
- **Manual testing skill** — Tools fail. Manual thinking never does. Companies test this.
- **Burp Suite** — Learn it deeply. Repeater, Intruder, Decoder, extensions. Know it like a pianist knows their instrument.
- **Report writing** — Practice writing findings weekly. One real pentest report sample > ten certifications.
- **PortSwigger Web Academy** — Complete every lab. This is the single best free resource in existence for web security.

### Deprioritize for Now (Come Back Later)

- **Active Directory** — Important eventually, but junior web pentester roles rarely test AD deeply. Get web solid first.
- **Exploit development / buffer overflows** — Not relevant for most junior roles today.
- **Advanced malware / reverse engineering** — Senior-level territory.
- **Cloud security** — Add after 6 months once web fundamentals are locked.
- **Too many certifications** — One solid cert beats three weak ones.

---

## Part 4 — The Learning Roadmap

### Phase 0 — Right Now (Weeks 1–2): Lock the Foundation

You're already working on DOM XSS. That's good. But before going wide, go deep on **how web applications work mechanically**.

**This week's non-negotiable understanding:**
- How an HTTP request/response cycle works — every header, every method
- How sessions and cookies work — why `HttpOnly` and `Secure` flags matter
- How the browser processes JavaScript — why the DOM is a security boundary
- How a backend processes user input — where trust is wrongly assumed

Do not move to the next vulnerability class until you can explain the current one to someone else out loud without notes.

**Action:** Open Burp Suite. Pick any login page on a practice app (DVWA, Juice Shop). Manually intercept every request. Name every header. Understand every parameter. This is your daily warm-up from now on.

---

### Phase 1 — Months 1–2: Web Application Mastery

Work through these vulnerability classes **in order**. One per week minimum. Do not rush.

#### 1. XSS (You're Here Now)

You're studying DOM-based XSS. Here's how deep to go:

- **Reflected XSS:** Understand how user input gets reflected into the HTML response without sanitization. Know the difference between HTML context, attribute context, JavaScript context, and URL context — because your payload changes entirely based on context.
- **Stored XSS:** Understand persistence. Know why stored XSS is higher severity (affects all users, not just one).
- **DOM-based XSS:** You're already here. Focus on sources (`location.href`, `document.referrer`, `window.name`) and sinks (`innerHTML`, `eval()`, `document.write()`). Understand that the server never sees the payload — it's purely client-side.
- **CSP bypass basics:** Know what Content Security Policy is and why a misconfigured one can be bypassed.

**How deep:** You should be able to manually craft payloads for at least 5 different HTML contexts without googling. You should be able to identify a sink in JavaScript code by reading it.

#### 2. SQL Injection

The most misunderstood vulnerability by beginners. Most people know `' OR 1=1--`. That's not enough.

- Understand **how the query is constructed** in the backend. The injection works because your input becomes part of the SQL string — draw this out literally.
- Know the difference between **error-based, blind boolean-based, time-based blind, and UNION-based** SQLi. Know when to use each.
- **Manual first, sqlmap second.** Practice extracting data manually before using any automation. If you can't do it manually, you don't understand it.
- Know how to identify SQLi in **non-obvious places** — HTTP headers, JSON parameters, order-by clauses, second-order injection.

**How deep:** You should be able to manually enumerate a database, extract tables and columns, and dump data without sqlmap. Then use sqlmap to confirm — not to discover.

#### 3. IDOR (Insecure Direct Object Reference)

This is arguably the most common bug in real bug bounty and pentests. It's also the most undertested because it looks "simple."

- Understand that IDOR is a **broken access control** problem. The application exposes an object reference (ID, filename, UUID) and fails to verify the requesting user has permission.
- Practice **horizontal vs vertical** privilege escalation via IDOR. Horizontal = same privilege level accessing another user's data. Vertical = accessing higher-privilege data.
- Learn to look for IDOR in **non-obvious places** — API endpoints, PDF exports, hidden parameters, encoded IDs (base64, hashed).
- **Mass assignment** is a cousin of IDOR — understand it too.

**How deep:** You should be able to map an application's object references during recon and systematically test each one with a second test account.

#### 4. Authentication & Session Flaws

This is where your thinking shifts from "finding one bug" to "understanding a system."

- **Weak password policies, account enumeration** (timing attacks, different error messages)
- **Broken authentication flows** — What happens if you skip step 2 of a multi-step process? What if you replay a password reset token?
- **JWT vulnerabilities** — Algorithm confusion (`none` algorithm attack, RS256 to HS256 confusion), weak secrets, missing signature validation
- **Session fixation vs session hijacking** — Understand both
- **OAuth misconfigurations** — Open redirect in redirect_uri, state parameter not validated, token leakage via Referer header

**How deep:** You should be able to look at an auth flow in Burp and identify what assumptions the developer made, then test each assumption deliberately.

#### 5. SSRF (Server-Side Request Forgery)

This vulnerability is increasingly common with modern architectures. It's also one of the highest-impact bugs when found.

- Understand that SSRF forces the **server** to make a request on your behalf — this lets you reach internal infrastructure.
- Know the basic payloads: `http://127.0.0.1`, `http://169.254.169.254` (AWS metadata)
- Know blind SSRF — when you don't see the response but can use DNS callbacks (Burp Collaborator, interactsh) to confirm the request happened
- Understand **SSRF filter bypass techniques** — alternative IP representations, DNS rebinding, redirect chains

**How deep:** Enough to identify SSRF-prone functionality (file fetchers, webhooks, URL preview features) and test them manually. Know the AWS/GCP metadata endpoint paths cold.

#### 6. File Upload Vulnerabilities

Underestimated. Devastating when found.

- What makes a file upload dangerous? When the uploaded file can be executed server-side or served back to other users.
- Bypass techniques: double extension (`.php.jpg`), null byte injection, content-type spoofing, polyglot files
- Know the difference between server-side execution vs client-side (stored XSS via SVG)

---

### Phase 2 — Months 3–4: Expand to Network & Infrastructure

Once web is solid, add these:

#### Networking Fundamentals (For Real This Time)

- **Nmap** — Understand what each scan type does mechanically (`-sS`, `-sV`, `-sC`, `-A`). Know why a SYN scan is stealthier than a full connect scan.
- **Service enumeration** — SMB (enum4linux, smbclient), FTP anonymous login, SMTP user enumeration, SNMP community strings
- **Common vulnerabilities** — EternalBlue conceptually, default credentials, unpatched services
- **Packet analysis** — Wireshark basics. Identify a port scan in a packet capture. Identify cleartext credentials in HTTP or FTP traffic.

#### Active Directory — Concepts Only at This Stage

You don't need to be an AD expert as a junior. But you need to know:

- What AD is and why it's a target
- Kerberos authentication flow — tickets, TGT, TGS (conceptual)
- Common attack names and what they mean: Pass-the-Hash, Kerberoasting, AS-REP Roasting, BloodHound recon
- Tools: BloodHound, CrackMapExec, Impacket suite (know what they do even if you haven't used them deeply)

**For HTB machines with AD:** Do the "Active", "Forest", and "Sauna" machines. These are classics that cover the fundamentals.

---

### Phase 3 — Months 5–6: Consolidation, Tools, and Job Readiness

#### Deepen Your Tooling

| Tool | What to Know |
|---|---|
| Burp Suite Pro | Repeater, Intruder, Decoder, Scanner basics, extensions (Logger++, ActiveScan++) |
| Nmap | All major scan types, NSE scripts, output formats |
| Metasploit | Module structure, search, use, set, run. Post-exploitation basics. |
| ffuf / Gobuster | Directory and parameter fuzzing. Custom wordlists. |
| SQLmap | Know flags but understand it's a confirmation tool |
| Nikto | Web server scanning |
| Hydra | Credential brute forcing (understand rate limiting implications) |
| Netcat | Your swiss army knife. Reverse shells, port listening, data transfer. |

#### Scripting — You Need This

You do not need to be a developer. But you need to be able to:

- Write a Python script that sends HTTP requests and parses responses (use `requests` library)
- Write a bash one-liner to loop through a list of URLs and test each one
- Modify existing exploit scripts to fit your target

This is where the coding gap you mentioned becomes real. Spend 20 minutes daily just reading Python — not writing tutorials, reading code on GitHub.

---

## Part 5 — How to Think Like an Attacker

This is the section most roadmaps skip. It's the most important one.

**Checklist thinking kills hunters.** The OWASP Top 10 is a framework for auditors. Attackers don't follow checklists — they look for **trust assumptions that the developer got wrong**.

### The Attacker Mental Model

Every time you test a feature, ask:

1. **What is this feature supposed to do?** (The developer's intent)
2. **What assumptions did the developer make about input?** (Where trust is placed)
3. **What happens if I violate every one of those assumptions?** (Your attack surface)
4. **What is the worst-case impact if this breaks?** (Your severity reasoning)

### Practical Thinking Habits

- **Follow the data.** When you submit a form, where does that data go? Is it stored? Reflected? Processed? Passed to another system? Each step is a potential injection point.
- **Think in states.** Web apps have state — logged in vs out, admin vs user, verified vs unverified. What happens when you reach a "logged in" state resource while being "logged out"? What if you're in a partially authenticated state?
- **Think about the second user.** Stored XSS, IDOR, and CSRF all require thinking about how your input affects another user's session. Most beginners only think about their own session.
- **Distrust every client-side control.** If validation happens in JavaScript, it can be bypassed in Burp. Always test server-side behavior independently.
- **Look at what's not there.** Missing security headers, missing rate limiting, missing auth checks on API endpoints — the absence of something is often the vulnerability.

### The "Weird Input" Habit

Every day, when you test something, try at least one piece of genuinely weird input:
- A 10,000-character string
- Null bytes (`%00`)
- Unicode variations of expected characters
- Negative numbers where positive is expected
- Arrays where scalars are expected (in JSON APIs: `{"id": [1,2,3]}` instead of `{"id": 1}`)

Bugs live in the edge cases that developers didn't think to test.

---

## Part 6 — Labs and Practice Methodology

### The Platform Stack (In Priority Order)

**1. PortSwigger Web Academy** — Do this first. Complete every lab in every topic. No skipping. When you finish a topic, write a one-paragraph summary of what you learned from memory.

**2. PentesterLab** — Especially the "From SQL Injection to Shell" and "PCAP analysis" exercises. The Pro subscription is worth it.

**3. HackTheBox** — Start with "Easy" retired machines. Always attempt first, then look at the official writeup after you're stuck for 2+ hours. Never look at someone else's walkthrough while still actively trying.

**4. TryHackMe** — Good for structured learning paths. The "Jr Penetration Tester" path is well-constructed.

**5. DVWA + Juice Shop locally** — Run these in Docker. Test the same vulnerability at every difficulty level. Read the source code after exploiting — this builds the developer-to-attacker thinking bridge.

### The Right Practice Methodology

**Every session should have a goal.** Not "practice web hacking." But "understand how blind SQLi boolean logic works and exploit the PortSwigger lab manually."

**The 3-step lab method:**
1. Attempt the lab with zero hints for at least 45 minutes
2. If stuck, read only the "hint" or topic description — not the solution
3. After solving OR after 90 minutes of genuine effort, read the full solution and understand every step

**The writeup habit:**
After every lab, write 5–10 sentences answering: What was the vulnerability? Why did it exist? How did I find it? What was the payload and why did it work? How would a developer fix it?

This is not optional. This is what separates people who do labs from people who learn from labs.

---

## Part 7 — Certifications

### The Right Cert at the Right Time

**Start here:**
- **eJPT (eLearnSecurity Junior Penetration Tester)** — Achievable in 1–2 months of focused study. Respected by German employers as a baseline. Practical exam. Do this first.

**Next:**
- **CompTIA Security+** — Widely recognized, especially for German corporate environments. More theory-heavy but doors it opens are real.
- **CompTIA PenTest+** — If you want another stamp before OSCP.

**The goal cert:**
- **OSCP (Offensive Security Certified Professional)** — This is the industry gold standard for penetration testing. German companies know this cert. Having it almost guarantees interviews. It takes 3–6 months of serious preparation after your basics are solid. Do not rush toward it — build the foundation first, then go for it.

**Avoid for now:**
- CEH — Overpriced, theory-heavy, not respected by technical hiring managers
- Too many cloud certs before you're solid on fundamentals

---

## Part 8 — CV, Portfolio, and Job Hunting Strategy for Germany

### Building Your CV

**Structure for a Junior Pentester CV:**

```
Name | Location | Email | LinkedIn | GitHub | TryHackMe/HTB Profile

PROFESSIONAL SUMMARY
2–3 sentences. "Offensive security practitioner focused on web application 
penetration testing. Completed [X] labs on PortSwigger. Holder of eJPT."

SKILLS
Web: Burp Suite, manual SQLi/XSS/IDOR/SSRF testing, OWASP Top 10
Network: Nmap, Wireshark, Metasploit, enumeration
Tools: Python scripting, ffuf, Gobuster, Netcat
Platforms: Kali Linux, Windows, Active Directory fundamentals

CERTIFICATIONS
eJPT — INE/eLearnSecurity (Month Year)
PortSwigger Web Academy — All topics completed (Month Year)

PRACTICAL EXPERIENCE
[Even if no professional experience, list labs as projects]
- HackTheBox: Completed 20+ machines including [list names]
- PortSwigger: Completed all 200+ labs across all vulnerability classes
- CTF Participation: [List any competitions]

EDUCATION
[Whatever you have]
```

### Your Portfolio — More Important Than Your CV

Create a **public GitHub** with:
- Lab writeups (PortSwigger, HTB machines)
- Any scripts you wrote during practice
- A simple personal site if possible

Create a **blog** (Medium, GitHub Pages, or your own site):
- Write one technical post per week about something you learned
- Even basic writeups like "How I exploited DOM XSS in a PortSwigger lab and what I learned" demonstrate depth

This blog becomes your proof of skill. When a German hiring manager sees 20 technical writeups, they stop questioning whether you know your stuff.

### Job Hunting in Germany

**Where to Look:**
- **LinkedIn** — Search "Junior Penetration Tester Germany", "Junior Pentester", "Security Analyst Germany"
- **StepStone.de** — Germany's main job portal
- **XING** — Germany-specific professional network, very active for tech
- **Indeed.de**
- **Company career pages directly** — SRC Security, usd AG, TÜV Rheinland, Telekom Security, Securelink, Nixu, DXC Technology Germany

**Types of Companies to Target:**
- **MSSPs (Managed Security Service Providers)** — They hire juniors to train. Best entry point.
- **Big 4 consulting firms** — KPMG, Deloitte, PwC all have cybersecurity divisions in Germany. Structured training programs.
- **Boutique pentest firms** — Smaller, more technical, steeper learning curve but faster growth.
- **In-house security teams** — Large German corporations (automotive, banking, manufacturing) sometimes hire junior pentesters.

**The Language Question:**
You don't need German to get hired, especially in MSSPs and consulting firms with international clients. But learning A2/B1 German significantly expands your options and signals commitment to living in Germany. Start Duolingo or a structured course — 20 minutes daily — in parallel with your technical studies.

**The Application Approach:**
Do not spray applications. Pick 10 companies per month, research each one, tailor your cover letter to their specific work (look at their blog, their services, their clients). A tailored application to 10 companies beats generic applications to 100.

**What to Say in Interviews:**
- "I completed all PortSwigger labs and here are three things I found genuinely interesting" — shows depth
- "Here is a writeup I wrote about [specific vulnerability]" — shows communication skill
- "I don't know X yet, but here's how I would approach learning it" — shows intellectual honesty, which German employers respect

---

## Part 9 — Daily Growth System

This is the hardest part. Not the knowledge — the consistency.

### The Daily Minimum (Non-Negotiable)

| Activity | Time | What It Builds |
|---|---|---|
| 1 PortSwigger lab or HTB challenge | 60–90 min | Technical skill |
| 1 disclosed bug report or writeup read | 20–30 min | Pattern recognition |
| Write 5 sentences about what you learned | 10 min | Articulation and retention |
| Read 20 mins of technical content (docs, RFC, blog) | 20 min | Deep understanding |

**Total: ~2.5 hours per day.** Non-negotiable. Every day. Even 45-minute days on bad days are better than zero.

### Weekly Goals

- Monday: Set one specific technical goal for the week
- Friday: Review — did you achieve it? What blocked you? Be honest.
- Weekend: One longer session (3–4 hours) on a full HTB machine or multi-step lab

### Monthly Milestones

**Month 1:** All XSS and SQLi PortSwigger labs complete. Can explain both vulnerabilities mechanically.

**Month 2:** Authentication, IDOR, SSRF labs complete. eJPT exam attempted.

**Month 3:** First 5 HTB machines complete. First blog post published.

**Month 4:** Network fundamentals solid. AD concepts understood. 10 HTB machines.

**Month 5:** Begin OSCP prep or CompTIA PenTest+ depending on your pace.

**Month 6:** Actively applying to jobs. Portfolio visible. CV strong.

---

## Part 10 — The Mindset That Will Carry You

The people you admire in this field — Louis, Jensec, the top hunters — share one trait that has nothing to do with intelligence:

**They stayed in the discomfort longer than everyone else.**

When they hit a wall, they sat with it. When they didn't understand something, they went to the source documentation, not a tutorial. When they failed, they wrote down why and tried again differently.

You already have the most important thing: you know you've been doing it wrong (tutorials, passive consumption) and you're ready to change. That self-awareness is rarer than you think.

From tomorrow:

- One lab, fully understood, beats three labs skimmed
- One writeup written beats ten writeups read
- One hour of genuine confusion you pushed through beats five hours of comfortable tutorial watching

The gap between you and a Junior Pentester role is not talent. It is approximately 500–700 hours of the right kind of work.

**Start counting.**

---

*Last updated for the German market 2025–2026. Roadmap assumes web application as primary focus with network/AD as secondary. Adjust based on specific job descriptions you're targeting.*
