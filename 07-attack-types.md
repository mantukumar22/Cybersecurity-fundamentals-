# Chapter 7 — Attack Types: Passive vs. Active (and the wider landscape)

## 7.1 Passive vs. Active Attacks

This is one of the most commonly tested distinctions in security fundamentals — and it maps directly back to the CIA Triad from Chapter 3.

| | **Passive Attacks** | **Active Attacks** |
|---|---|---|
| Behavior | Monitoring only | Direct modification |
| Goal | Information gathering | System disruption / data alteration |
| Effect on data | No data change | Data altered |
| Detectability | Hard to detect (silent) | Easy to detect (visible impact) |
| CIA focus | **Confidentiality** | **Integrity / Availability** |
| Attacker posture | Silent observer | Active intruder |
| Examples | Eavesdropping, traffic sniffing, packet capture | Malware, DDoS, man-in-the-middle tampering, defacement |

🏠 **Analogy:** A passive attacker is someone listening at your door with a glass cup — you'd never know. An active attacker is someone kicking the door down — you know immediately, even if you don't know who it is.

### Passive attack, in detail
**Definition:** The attacker observes/collects data without altering it — pure reconnaissance.
🌍 *Real-world example:* Wi-Fi packet sniffing on an unencrypted public network (e.g., using Wireshark to passively capture unencrypted HTTP traffic in a coffee shop). No packets are modified; the attacker just reads what flows past.
🌍 *Real-world example:* Traffic analysis — even without decrypting content, an attacker watching *when* and *how much* encrypted traffic flows between two parties can infer meaningful patterns (e.g., timing of financial transactions).

### Active attack, in detail
**Definition:** The attacker actively interferes with data or systems — injecting, altering, blocking, or destroying.
🌍 *Real-world example:* A DDoS attack (e.g., the 2016 Mirai/Dyn attack from Chapter 3) actively floods a target with traffic to break availability.
🌍 *Real-world example:* A man-in-the-middle attack that intercepts *and modifies* a bank transfer request (changing the destination account number) is active — it doesn't just observe, it changes the outcome.

⚠️ **Common mistake:** Assuming passive attacks are "less serious" because nothing is broken. A passive attacker silently harvesting credentials for months (undetected, by design) can cause far more long-term damage than a loud, quickly-detected active attack.

## 7.2 A broader map of attack categories (for context)

These are commonly referenced across CEH/Security+ style material and are worth being able to name and briefly define:

| Category | What it is | Example |
|---|---|---|
| **Phishing** | Deceptive messages tricking users into revealing credentials or clicking malicious links | Fake "your account is locked" email with a spoofed login page |
| **Malware** | Malicious software (viruses, worms, trojans, ransomware, spyware) | WannaCry ransomware encrypting files for payment |
| **DDoS** | Overwhelming a system with traffic to deny service to legitimate users | 2016 Dyn/Mirai attack |
| **SQL Injection** | Injecting malicious SQL through unsanitized input fields | Entering `' OR '1'='1` into a login form to bypass authentication |
| **Brute Force** | Systematically guessing credentials until one works | Automated tools trying thousands of password combinations against a login page |
| **Social Engineering** | Manipulating people (not systems) into breaking security procedure | A caller impersonating IT support to get an employee's password |
| **Man-in-the-Middle (MITM)** | Intercepting communication between two parties, often to alter it | Intercepting unencrypted Wi-Fi traffic to inject malicious content |
| **Insider Threat** | Harm caused by someone with legitimate access (malicious or negligent) | An employee exfiltrating customer data before resigning |

## 7.3 Connecting back to the CIA Triad

| Attack | Primarily breaks |
|---|---|
| Eavesdropping / packet sniffing (passive) | Confidentiality |
| SQL injection reading data | Confidentiality |
| MITM tampering with a transaction (active) | Integrity |
| Ransomware / malware corrupting files (active) | Integrity |
| DDoS (active) | Availability |

## 7.4 Try it 🧪

For each attack type in the table in 7.2, classify it as passive or active, and name which leg(s) of the CIA Triad it primarily threatens. (Some, like SQL injection, can threaten more than one depending on whether the attacker is reading data vs. modifying/deleting it — justify your answer.)

---
**Next:** [`08-lab-setup-and-roadmap.md`](08-lab-setup-and-roadmap.md) — time to stop reading definitions and start practicing in a safe, legal lab.
