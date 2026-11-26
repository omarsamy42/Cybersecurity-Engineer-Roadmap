# Cybersecurity Engineer Roadmap (2026 to 2029)

A step-by-step plan for a CS student to become a **security engineer**: someone who builds and maintains defenses (secure systems, pipelines, detection, cloud controls) rather than only finding flaws. It runs from late 2026 to graduation in 2029 and combines security knowledge with solid engineering skills.

> Timings are a guide. Adjust them to your semester schedule and keep the order.

## Contents

- [How to use this roadmap](#how-to-use-this-roadmap)
- [Phase 0: Foundations](#phase-0-foundations-dec-2026-to-mar-2027)
- [Phase 1: Core security skills](#phase-1-core-security-skills-apr-to-dec-2027)
- [Phase 2: Engineering skills](#phase-2-engineering-skills-jan-to-aug-2028)
- [Phase 3: Specialize and prove it](#phase-3-specialize-and-prove-it-sep-2028-to-mar-2029)
- [Phase 4: Job hunt](#phase-4-job-hunt-jan-to-jun-2029)
- [Portfolio projects](#portfolio-projects-worth-building)
- [Certification path](#certification-path-summary)
- [Rules to keep](#rules-to-keep)
- [Legal and ethical note](#legal-and-ethical-note)

## How to use this roadmap

1. Fork or clone the repo, then tick the checkboxes in your copy as you finish items.
2. Write a short **writeup for every lab or project** and commit it to your repo. Your public record of work is your best CV.
3. Move to the next phase only when you reach the checkpoint.

```bash
git clone https://github.com/<your-username>/cybersecurity-engineer-roadmap.git
cd cybersecurity-engineer-roadmap
```

---

## Phase 0: Foundations (Dec 2026 to Mar 2027)

**Goal:** stop being a beginner at the basics.

### Skills
- [ ] Networking: OSI/TCP-IP, DNS, HTTP/HTTPS, TLS, firewalls, NAT, VPNs, plus Wireshark practice
- [ ] Linux: terminal, permissions, processes, systemd, bash scripting
- [ ] Python: automation, API calls, log parsing, small tools
- [ ] Git and GitHub
- [ ] Security basics: CIA triad, authn vs authz, hashing, symmetric and asymmetric crypto, PKI, OWASP Top 10

### Courses and resources
- [ ] TryHackMe: Pre-Security path, Introduction to Cyber Security, Linux Fundamentals 1 to 3, Network Fundamentals
- [ ] Harvard CS50's Introduction to Cybersecurity (free to audit)
- [ ] Google Cybersecurity Professional Certificate (Coursera)
- [ ] Jeremy's IT Lab CCNA playlist (YouTube, free)
- [ ] Professor Messer's Network+ and Security+ videos (YouTube, free)
- [ ] OverTheWire Bandit wargame (free)
- [ ] Python: *Automate the Boring Stuff with Python* or Harvard CS50P
- [ ] Pro Git book and GitHub Skills
- [ ] Khan Academy Cryptography, MDN HTTP documentation

### Certifications
- [ ] ISC2 Certified in Cybersecurity (CC)
- [ ] CompTIA Network+ (optional)
- [ ] Cisco CCNA (optional, study the material first)
- [ ] CompTIA Linux+ (optional)

**Checkpoint:** you can explain what happens when you type a URL, write a Python script that parses logs, and work comfortably in Linux.

---

## Phase 1: Core security skills (Apr to Dec 2027)

**Goal:** understand attacks and defenses.

### Skills
- [ ] Web security: SQLi, XSS, CSRF, authentication, access control, SSRF
- [ ] Offensive basics: recon, Nmap, Metasploit, Burp Suite, privilege escalation
- [ ] Defensive basics: log analysis, SIEM concepts, MITRE ATT&CK, incident response lifecycle
- [ ] Windows and Active Directory basics
- [ ] Practice: HTB Easy machines, TryHackMe paths, beginner CTFs
- [ ] A writeup for every lab, published on GitHub or a blog

### Courses and resources
- [ ] PortSwigger Web Security Academy, all learning paths (free)
- [ ] TryHackMe: Jr Penetration Tester, Web Fundamentals, SOC Level 1, Windows and Active Directory rooms
- [ ] Hack The Box: Starting Point, HTB Academy beginner modules, Easy machines
- [ ] TCM Security: Practical Ethical Hacking, Windows and Linux Privilege Escalation
- [ ] INE Penetration Testing Student path (for eJPT)
- [ ] Professor Messer's Security+ course (YouTube, free)
- [ ] OverTheWire Natas, picoCTF, CTFtime events (free)
- [ ] MITRE ATT&CK Defender training and Splunk free training
- [ ] Blue Team Labs Online and LetsDefend
- [ ] Hacker101 by HackerOne (free)

### Certifications
- [ ] CompTIA Security+
- [ ] INE eJPT
- [ ] ISC2 CC, if skipped in Phase 0
- [ ] TryHackMe PT1 or SAL1 (optional)

**Checkpoint:** about 15 writeups, one or two certs, and a few CTFs played.

---

## Phase 2: Engineering skills (Jan to Aug 2028)

**Goal:** become an engineer, not just an analyst. This is what separates a security *engineer* from other security roles.

### Skills
- [ ] Cloud: pick AWS or Azure; IAM, networking, logging, storage security
- [ ] Containers: Docker, then Kubernetes security basics
- [ ] Infrastructure as Code: Terraform and IaC misconfiguration scanning
- [ ] CI/CD and DevSecOps: GitHub Actions or GitLab CI with Semgrep, dependency, secret and container scanning
- [ ] Secure coding and code review in Python and JavaScript
- [ ] Detection engineering: Sigma rules, Splunk or Elastic, alerts mapped to MITRE ATT&CK
- [ ] Automation: Python that connects tools and enriches alerts
- [ ] AI/ML in security: log anomaly detection, phishing classification

### Courses and resources
- [ ] AWS Skill Builder: Cloud Practitioner Essentials, Security learning plan
- [ ] Microsoft Learn: AZ-900, SC-900, AZ-500 paths (free)
- [ ] Docker Get Started guide, Kubernetes documentation tutorials
- [ ] Kubernetes Goat
- [ ] HashiCorp Terraform tutorials
- [ ] GitHub Actions documentation, Semgrep Academy
- [ ] OWASP DevSecOps Guideline, WebGoat, Juice Shop
- [ ] flAWS.cloud, flAWS2, Rapid7 CloudGoat
- [ ] SigmaHQ documentation, Splunk Fundamentals or Elastic training
- [ ] Wazuh documentation and labs
- [ ] TryHackMe: SOC Level 2 and DevSecOps paths
- [ ] Andrew Ng's Machine Learning Specialization (Coursera)

### Certifications
- [ ] AWS Certified Cloud Practitioner
- [ ] Microsoft AZ-900 and SC-900
- [ ] HashiCorp Terraform Associate
- [ ] GitHub Foundations (optional)
- [ ] Splunk Core Certified User
- [ ] Start preparing for AZ-500 or AWS Security Specialty

**Checkpoint:** you can build a pipeline that automatically scans code and infrastructure and reports findings.

---

## Phase 3: Specialize and prove it (Sep 2028 to Mar 2029)

**Goal:** pick **one** track and show the work. Also build 2 or 3 capstone projects, complete at least one internship, make your graduation project security-related, and join local security groups or contribute to open-source tools.

| Track | Focus | Courses | Certifications |
|---|---|---|---|
| **Application Security** | Code review, threat modeling, secure SDLC | PortSwigger advanced topics, HTB Academy web paths, OffSec WEB-300, OWASP ASVS and SAMM, Secure Code Warrior | BSCP, eWPT, HTB CWEE, OSWE |
| **Cloud Security** | Cloud architecture, IAM, posture management | AWS and Microsoft security paths, Pwned Labs, CNCF training, CSA material | AWS Security Specialty, AZ-500, CKS, CCSK |
| **Detection and Response** | SIEM, threat hunting, IR automation | TryHackMe SOC 1 and 2, BTL1 course, HTB SOC Analyst path, LetsDefend, Splunk Power User training | BTL1, CySA+, HTB CDSA, Splunk Power User, SC-200, GIAC GCIH or GCFA |
| **Offensive / Red team** | Pentesting, Active Directory attacks | TCM Practical Network Penetration Tester, HTB Pen Tester path and Pro Labs, Altered Security AD courses, Zero-Point Red Team Ops, OffSec PEN-200 | PNPT, CPTS, CRTP, OSCP, PenTest+ |

---

## Phase 4: Job hunt (Jan to Jun 2029)

- [ ] Start applying **six months before graduation**
- [ ] Target titles: Junior Security Engineer, Security Analyst, DevSecOps Engineer, SOC Analyst, AppSec Engineer, Cloud Security Associate
- [ ] Prepare an English CV, a LinkedIn profile with your writeups, and a documented GitHub
- [ ] Practice interviews: fundamentals, scenario questions, live technical tasks
- [ ] Practice coding screens on HackerRank or LeetCode
- [ ] Look at remote, Gulf and Europe roles, where strong English matters (IELTS or TOEFL is optional)
- [ ] Finish any cert you have started; consider OSCP, OSWE or GIAC after graduation
- [ ] Fallback: a developer or IT role, then pivot after 1 to 2 years

---

## Portfolio projects worth building

1. **Home lab:** a virtual network with a SIEM (Wazuh or Elastic), vulnerable machines, and attack simulations with detections you wrote.
2. **DevSecOps pipeline:** a sample app with automated SAST, dependency, secrets and container scanning.
3. **Cloud security project:** deploy infrastructure with Terraform, then find and fix misconfigurations.
4. **Security tool:** a log analyzer, a recon automation tool, or an AI-based anomaly detector.
5. **Public writeups and teaching content:** write guides in your own language; good content is scarce in many languages.

## Certification path (summary)

1. ISC2 CC or Security+
2. eJPT
3. Cloud fundamentals (AWS Cloud Practitioner or AZ-900, plus SC-900)
4. Your track's cert (BSCP, BTL1, or AWS Security Specialty)
5. A hands-on advanced cert (PNPT, CPTS, or OSCP) after graduation

Prices, exam names, formats and student discounts change often. Check each official site before you commit.

## Rules to keep

- **Consistency beats intensity.** An hour a day beats a weekend binge.
- **Document everything.** Your public record of work is your best CV.
- **Depth over breadth.** Know one track well rather than ten tools shallowly.
- **Don't collect certs for their own sake.** Back each one with real practice.

## Legal and ethical note

Only test systems you own or have **written permission** to test. Use authorized platforms (TryHackMe, Hack The Box, PortSwigger Academy, CTFs) and official bug bounty programs, and follow each program's scope and rules.

## Contributing

Suggestions are welcome. Open an issue or pull request to add a resource, fix an outdated link or cert name, or share what worked for you.

## License

Released under the [MIT License](LICENSE). The courses and certifications listed belong to their respective owners.
