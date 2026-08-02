# Chapter 1 — Introduction to Cybersecurity

## 1.1 Definition

> **Cybersecurity is the practice of protecting digital systems, networks, applications, and data from unauthorized access and attacks.**

That's the one-line definition — but every word in it matters, so let's unpack it.

### What is being protected

| Category | Examples |
|---|---|
| **Digital systems** | Servers, laptops, phones, IoT devices, industrial control systems |
| **Networks** | LANs, Wi-Fi, VPNs, the internet backbone, cloud VPCs |
| **Applications** | Web apps, mobile apps, APIs, SaaS platforms |
| **Data** | Customer records, financial data, source code, credentials, government/classified information |

### What it's being protected from

| Category | Examples |
|---|---|
| **Unauthorized access** | Stolen credentials, privilege escalation, insider snooping |
| **Attacks** | Malware, phishing, DDoS, ransomware, SQL injection, brute force |

🏠 **Analogy:** Think of a bank. Cybersecurity is the vault, the guards, the cameras, and the ID checks — all built to keep the money (data) safe from people who shouldn't have it, while still letting legitimate customers (authorized users) withdraw their own funds whenever they need to.

## 1.2 Why cybersecurity exists — what happens without it

If cybersecurity controls didn't exist or failed completely, the practical consequences cascade across every layer of digital life:

- **Massive data breaches** — millions of records (emails, passwords, medical records, card numbers) exposed at once.
- **Loss of online privacy** — browsing habits, location, and private messages become tradeable data.
- **Payment fraud** — stolen card/bank data used for unauthorized transactions.
- **Emergency services disrupted** — hospitals, 911/112 systems, and utilities taken offline or attacked.
- **Classified information leaked** — government and defense secrets exposed to adversaries.
- **No secure communication** — messaging, email, and calls could be intercepted or spoofed at will.
- **Autonomous vehicles & IoT devices become dangerous** — a compromised self-driving car or smart medical device isn't just a data problem, it's a physical safety problem.
- **Voting systems compromised** — undermines the integrity of democratic elections.

🌍 **Real-world example:** The 2017 **WannaCry ransomware** outbreak exploited an unpatched Windows vulnerability (EternalBlue) and shut down parts of the UK's National Health Service — appointments cancelled, ambulances diverted, surgeries postponed. That's the "emergency services shut down" bullet above, not a hypothetical.

🌍 **Real-world example:** The 2013 **Target breach** — attackers got in through a third-party HVAC vendor's stolen credentials, then moved laterally to point-of-sale systems, stealing ~40 million card numbers. This is why "unauthorized access" and vendor/third-party risk are treated as first-class cybersecurity concerns, not edge cases.

## 1.3 The 6 pillars practitioners actually work on day to day

Beyond the textbook definition, cybersecurity as a *discipline* breaks into six ongoing responsibilities:

1. **Protect Systems** — hardening servers, devices, and software (patching, secure configs).
2. **Secure Networks** — firewalls, VPNs, monitoring traffic flow.
3. **Guard Data** — encryption, access controls, privacy compliance.
4. **Detect Threats** — spotting malware, hacker activity, and breaches as they happen (not after).
5. **Respond Fast** — incident response and recovery when something does go wrong.
6. **Stay Compliant** — policies, audits, and legal/regulatory requirements (GDPR, HIPAA, PCI-DSS, etc.).

⚠️ **Common mistake:** Treating cybersecurity as only "Protect" (firewalls + antivirus) and ignoring "Detect" and "Respond." Prevention *will* eventually fail against a determined attacker — mature security programs invest just as heavily in detection and incident response as they do in prevention.

## 1.4 Try it 🧪

Pick any app or device you use daily (your phone, your email, your bank's app). For each of the six pillars above, name one concrete thing that product does to satisfy it (e.g., "Protect Systems → auto-updates my OS"; "Guard Data → encrypts messages end-to-end"). If you can't name one for a pillar, that's worth investigating — it's a real gap, not just a note-taking gap.

---
**Next:** [`02-core-terminologies.md`](02-core-terminologies.md) — the vocabulary you need before anything else makes sense.
