# Chapter 4 — Information Security vs. Cybersecurity (and where Data/Network Security fit)

These four terms get used interchangeably in casual conversation, but in a professional context they describe **nested scopes**, not synonyms.

## 4.1 The nesting model

```
┌───────────────────────────────────────────┐
│         Information Security (IS)          │   ← broadest: digital + paper + verbal
│   ┌───────────────────────────────────┐    │
│   │          Cybersecurity (CS)         │    │   ← digital-only subset of IS
│   │   ┌─────────────────────────┐      │    │
│   │   │      Data Security       │      │    │
│   │   │   ┌─────────────────┐   │      │    │
│   │   │   │ Network Security │   │      │    │
│   │   │   └─────────────────┘   │      │    │
│   │   └─────────────────────────┘      │    │
│   └───────────────────────────────────┘    │
└───────────────────────────────────────────┘
```

- **Information Security (IS)** is the broadest scope — it protects information in *any* form: digital, paper, verbal, physical.
- **Cybersecurity (CS)** is the subset of IS that deals *only* with the digital/online world.
- **Data Security** sits inside Cybersecurity — it protects data specifically (stored and in transit).
- **Network Security** is the innermost layer — it guards the traffic, ports, and devices data travels across.

## 4.2 Side-by-side comparison: IS vs. CS

| # | Information Security (IS) | Cybersecurity (CS) |
|---|---|---|
| 1 | Info = digital, paper, verbal, or physical | Info & systems in the digital/online world only |
| 2 | More focus on CIA principles broadly | Focus on preventing cyberattacks, hacking & unauthorized access |
| 3 | Physical security: locked rooms, access cards, document control | Technical security: firewalls, antivirus, encryption, network defense |
| 4 | It is a **broader concept** | It is a **subset of IS** |
| 5 | Example: protecting a physical file cabinet | Example: protecting an online database |

🏠 **Analogy:** Information Security is "protect all the company's secrets, however they're stored." Cybersecurity is the IT department's slice of that job — the part that happens on screens and wires. A shredded printed report and a locked HR filing cabinet are Information Security wins that have nothing to do with Cybersecurity at all.

## 4.3 Data Security and Network Security, explained

**Data Security** protects data itself — whether it's sitting in a database (at rest) or moving between systems (in transit).
- 🌍 *Example:* Encryption and automated backups (protects data even if the underlying system is compromised).

**Network Security** guards the *pathways* data travels on — the innermost, most technical layer.
- 🌍 *Example:* Firewalls and VPNs (protects the pipes, not the water flowing through them).

## 4.4 Why the distinction actually matters

- **Compliance/legal scope:** GDPR, HIPAA, and most privacy laws are written in terms of *Information Security* obligations — they cover paper records and verbal disclosures, not just hacking. A company can be fully "cybersecurity compliant" (great firewalls, encrypted databases) and still violate the law by leaving printed patient files on an unlocked desk.
- **Job titles/scope:** A "Cybersecurity Analyst" role usually won't include physical security duties (badge systems, visitor logs) — those often sit with a separate physical/corporate security or a broader "Information Security" function.
- **Risk assessments:** A thorough security audit has to ask both "is our network encrypted?" (CS) *and* "are our printed contracts locked up?" (IS) — missing either leaves a real gap.

⚠️ **Common mistake:** Assuming "cybersecurity" covers everything security-related. In interviews and certifications (like CISSP), examiners specifically test whether you know IS is the umbrella term and CS is one (large, important) branch under it.

## 4.5 Try it 🧪

Classify each of these as primarily **IS**, **CS**, **Data Security**, or **Network Security** (some may fit more than one — justify your pick):
1. Shredding old printed invoices
2. A firewall rule blocking inbound traffic on port 23 (Telnet)
3. Encrypting a customer database
4. An NDA an employee signs before a verbal briefing
5. A VPN required for remote employees to connect

---
**Next:** [`05-security-principles.md`](05-security-principles.md) — the design rules that make secure systems secure in the first place.
