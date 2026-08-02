# Chapter 3 — The CIA Triad

The CIA Triad is the foundation every security control ultimately traces back to. When you design *any* control — a firewall rule, an encryption policy, a backup schedule — ask: "which of the three am I protecting here?" If you can't answer, the control probably isn't well justified.

```
              Confidentiality
                    ▲
                   / \
                  /   \
                 / 🔒  \
                /CIA Triad\
               /___________\
        Integrity        Availability
```

## 3.1 Confidentiality — "Only the right people can see it"

**Definition:** Only authorized individuals/systems can access sensitive information. Prevents data leaks and privacy breaches.

**How it's enforced:**
- Encryption (at rest and in transit)
- Access control lists / RBAC
- Data classification & least-privilege access

🌍 **Real-world example:** End-to-end encryption in WhatsApp/Signal means even the company running the servers can't read your messages — confidentiality enforced by design, not just policy.

🌍 **Real-world breach example (confidentiality failure):** The 2017 **Equifax breach** exposed the SSNs, birth dates, and addresses of ~147 million people via an unpatched web framework vulnerability — a textbook confidentiality failure with massive downstream fraud risk.

## 3.2 Integrity — "The data hasn't been secretly changed"

**Definition:** Data stays accurate and unaltered unless changed by an authorized process. Modified data leads to wrong decisions.

**How it's enforced:**
- Hashing (SHA-256, etc.) and checksums
- Digital signatures
- Version control and audit logs

🏠 **Analogy:** A sealed exam paper. If the seal is broken, you know someone may have tampered with the contents — even before you check what's inside.

🌍 **Real-world example:** Software downloads often publish a SHA-256 checksum alongside the file. You hash the file you downloaded and compare it to the published hash — if they don't match, the file was corrupted or tampered with in transit.

🌍 **Real-world breach example (integrity failure):** The 2020 **SolarWinds supply-chain attack** — attackers modified (injected malicious code into) legitimate software updates before they were signed and distributed, so ~18,000 organizations installed compromised-but-"trusted" software. That's an integrity failure at the source.

## 3.3 Availability — "It's there when you need it"

**Definition:** Systems and data must be accessible whenever legitimately needed. No unplanned downtime.

**How it's enforced:**
- Backup servers and redundancy
- Load balancing
- DDoS protection, failover systems

🌍 **Real-world example:** An online exam portal needs 99.9%+ uptime during exam windows — if it goes down mid-exam, that's an availability failure with real consequences for students, even if no data was stolen or altered.

🌍 **Real-world breach example (availability failure):** The 2016 **Dyn DNS DDoS attack** (via the Mirai botnet of hijacked IoT devices) took down Twitter, Netflix, Reddit, and other major sites for hours by overwhelming DNS infrastructure — nothing was "stolen," but availability was completely broken.

## 3.4 Trade-offs between the three

You rarely get to maximize all three simultaneously — security design is often a balancing act:

| Prioritizing... | Can come at the cost of... |
|---|---|
| Confidentiality (heavy encryption, strict access) | Availability (more friction, more failure points) |
| Availability (many redundant copies, wide access) | Confidentiality (more copies = more exposure surface) |
| Integrity (strict change control, approvals) | Availability (slower to deploy fixes/updates) |

⚠️ **Common mistake:** Treating "Confidentiality" as the whole of security. Many beginners equate cybersecurity purely with "keeping secrets secret," but a ransomware attack (locks you out — availability) or a supply-chain code injection (integrity) can be just as damaging as a data leak, sometimes more so.

## 3.5 Mapping the CIA Triad to attack types (preview)

| Attack | Primarily breaks |
|---|---|
| Data breach / eavesdropping | Confidentiality |
| Man-in-the-middle data tampering, malware modifying files | Integrity |
| DDoS, ransomware (locks access) | Availability |

We'll return to this mapping in [`07-attack-types.md`](07-attack-types.md).

## 3.6 Try it 🧪

For each of these, decide which leg(s) of the CIA Triad they primarily protect, and why:
1. A bank sending you an SMS OTP before a large transfer
2. A company running nightly automated database backups
3. A git commit history that can't be force-pushed over on the `main` branch
4. A hospital's redundant power generators for its servers

---
**Next:** [`04-infosec-vs-cybersecurity.md`](04-infosec-vs-cybersecurity.md) — where cybersecurity fits inside the bigger picture of information security.
