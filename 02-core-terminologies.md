# Chapter 2 — Core Terminologies

Every cybersecurity conversation — from a boardroom risk report to a SOC analyst's ticket — uses these eight words precisely. Mixing them up (especially "threat" vs. "vulnerability" vs. "risk") is the #1 beginner tell.

## 2.1 The House Analogy (memorize this mapping)

| Term | House Analogy | 
|---|---|
| **Asset** | The house itself (what has value, what you're protecting) |
| **Threat** | The thief (someone/something that *could* cause harm) |
| **Vulnerability** | An open window (a weakness that makes harm possible) |
| **Risk** | The robbery — the *chance* of the threat exploiting the vulnerability, and what it would cost you |
| **Attack** | An actual break-in attempt (the threat acting on the vulnerability) |
| **Detection** | The alarm / camera signal (noticing it's happening) |
| **Authentication** | The key or fingerprint lock (proving you are who you say you are) |
| **Authorization** | Who's allowed to enter, and which rooms (what you're allowed to do once verified) |

🏠 **Why this order matters:** Asset → Threat → Vulnerability → Risk is the causal chain. There is no risk without *both* a threat and a vulnerability. A house with an open window (vulnerability) in a neighborhood with zero crime (no threat) has low risk. A house with no open windows in a high-crime neighborhood (threat present, vulnerability absent) also has low risk. Risk needs both.

## 2.2 Formal definitions + technical examples

### Asset
Anything of value worth protecting: a server, a customer database, source code, an API key, a brand's reputation, even an employee's trust.
🌍 *Example:* A company's customer PII database is a high-value asset — it's the crown jewel attackers go after in most breaches.

### Threat
Any potential cause of an unwanted incident — a person, group, or event that *could* exploit a vulnerability.
🌍 *Example:* A ransomware gang scanning the internet for exposed RDP ports is a threat, whether or not your specific server is vulnerable.

### Vulnerability
A weakness in a system, process, or people that a threat could exploit.
🌍 *Example:* An unpatched CVE in Apache Log4j (Log4Shell, 2021) is a textbook vulnerability — a specific, exploitable flaw with a name and a patch.

### Risk
The likelihood of a threat exploiting a vulnerability, combined with the impact if it does. Commonly expressed as:

```
Risk = Likelihood × Impact
```

🌍 *Example:* An internet-facing server with a known unpatched RCE vulnerability = **high risk** (high likelihood + high impact). The same vulnerability on an air-gapped machine with no network access = **much lower risk** (low likelihood, same impact).

### Attack
The actual, active attempt to exploit a vulnerability — the moment theory becomes action.
🌍 *Example:* A phishing email landing in an inbox is an attack attempt; someone clicking the link and entering credentials is a successful attack.

### Detection
The mechanisms and processes that notice malicious activity — alarms, camera feeds, in security terms: SIEM alerts, IDS/IPS signatures, anomaly detection, log monitoring.
🌍 *Example:* A SIEM (e.g., Splunk, Microsoft Sentinel) flagging 500 failed login attempts from one IP in 60 seconds — that's detection doing its job.

### Authentication ("Who are you?")
Proving identity — password, fingerprint, hardware key, OTP.
🌍 *Example:* Entering your password + approving a push notification on your phone (2FA) is authentication.

### Authorization ("What are you allowed to do?")
Access rights granted *after* authentication — determines which rooms/files/actions you can reach.
🌍 *Example:* A logged-in employee (authenticated) in an HR system might be authorized to view their own payslip but *not* authorized to view a coworker's — this is enforced via Role-Based Access Control (RBAC).

⚠️ **Common mistake:** Confusing authentication with authorization. "I logged in" (authentication) does not mean "I can access everything" (authorization). Most real-world breaches involving insiders or stolen accounts are actually *authorization* failures — the attacker authenticated fine (with a stolen password) but should never have been authorized to reach what they reached.

## 2.3 Try it 🧪

Take your own laptop as the "house." Write one sentence each for:
- One **asset** on it worth protecting
- One **vulnerability** it currently has (be honest — an outdated app, no screen lock, reused password)
- One **threat** that's realistic for you (not nation-state APTs — think: phishing, a stolen/lost device, a malicious USB)
- What the **risk** actually is if that threat met that vulnerability

---
**Next:** [`03-cia-triad.md`](03-cia-triad.md) — the three properties every one of these controls exists to protect.
