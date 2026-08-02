# Chapter 5 — Security Principles (Design Fundamentals)

These nine principles are the "load-bearing walls" of secure system design. They originate from classic security engineering (Saltzer & Schroeder, 1975) and are still the backbone of every modern security architecture review, cloud IAM policy, and secure-coding checklist.

Each one is paired with the lock/house analogy from the original notes, plus a concrete technical example.

## 5.1 Least Privilege
**Principle:** Give every user/process the *minimum* access needed to do its job — nothing more.
🏠 *Analogy:* Limited room keys — the cleaning staff gets a key to the rooms they clean, not a master key to the whole building.
🌍 *Real-world example:* AWS IAM roles scoped to only the specific S3 bucket and actions a Lambda function needs, rather than granting `AdministratorAccess`.

## 5.2 Defense in Depth
**Principle:** Layer multiple, independent security controls so that if one fails, others still stand between the attacker and the asset.
🏠 *Analogy:* Multiple security layers — a fence, a locked door, an alarm, and a guard dog, not just one of them.
🌍 *Real-world example:* A corporate network with a perimeter firewall, endpoint antivirus, network segmentation, and MFA on top of passwords — a single bypassed control (e.g., a phished password) doesn't grant full access because MFA and segmentation are still in the way.

## 5.3 Fail-Safe Defaults
**Principle:** When something fails or is unconfigured, it should default to the *secure* state (deny/locked), not the open one.
🏠 *Analogy:* Locked by default — a door that fails "locked" during a power outage, not "unlocked."
🌍 *Real-world example:* A firewall configured with a default-deny rule — traffic is blocked unless explicitly allowed, rather than allowed unless explicitly blocked.

## 5.4 Economy of Mechanism
**Principle:** Keep security designs as simple as possible. Complexity is the enemy of security because it's harder to audit and more likely to hide bugs.
🏠 *Analogy:* A simple, strong lock beats an elaborate, over-engineered one nobody fully understands (including the locksmith).
🌍 *Real-world example:* A minimal, well-audited authentication library used across an organization instead of every team writing its own custom login logic — fewer moving parts, fewer places for flaws to hide.

## 5.5 Complete Mediation
**Principle:** Check *every* access request, every time — don't cache a "yes" and assume it still applies later.
🏠 *Analogy:* Checking ID at every entry, not just the first time someone walks in.
🌍 *Real-world example:* Re-validating a user's session and permissions on every API call rather than trusting a token indefinitely — so a revoked/expired permission takes effect immediately, not after some stale cache expires.

## 5.6 Open Design
**Principle:** A system's security should not depend on the secrecy of its design — only on the secrecy of specific keys/credentials. ("Security through obscurity" is not real security.)
🏠 *Analogy:* A publicly known, well-tested lock design (the mechanism is public; only your specific key is secret).
🌍 *Real-world example:* Modern encryption algorithms like AES are fully public and peer-reviewed by the entire cryptography community — their strength comes from mathematics and secret keys, not from hiding how they work.

## 5.7 Separation of Duties
**Principle:** Split critical tasks across multiple people/roles so no single individual can complete a sensitive action alone.
🏠 *Analogy:* Splitting responsibilities — one person holds the vault combination, another holds the key; neither can open it alone.
🌍 *Real-world example:* A production code deployment that requires one engineer to write the code and a *different* engineer to review and approve it before it merges — prevents a single compromised or malicious account from shipping backdoored code.

## 5.8 Least Common Mechanism
**Principle:** Minimize shared resources/mechanisms between users or processes — shared components become shared attack surface.
🏠 *Analogy:* No master key — each tenant's lock is genuinely independent, so compromising one doesn't compromise all.
🌍 *Real-world example:* Multi-tenant cloud architecture where each customer's data is isolated in separate database instances or with strict tenant-ID scoping, rather than one shared database where a single query bug could leak everyone's data.

## 5.9 Zero Trust
**Principle:** Never trust, always verify — no user or device is automatically trusted, even if it's already "inside" the network perimeter.
🏠 *Analogy:* Always verify entry — even someone already inside the building has to prove who they are at every door.
🌍 *Real-world example:* Google's **BeyondCorp** model — employees authenticate and get authorized per-request, per-resource, regardless of whether they're on the corporate Wi-Fi or a coffee-shop network. Being "on the VPN" no longer implies trust.

## 5.10 Quick reference table

| # | Principle | One-line memory hook |
|---|---|---|
| 1 | Least Privilege | Minimum access needed |
| 2 | Defense in Depth | Multiple layers |
| 3 | Fail-Safe Defaults | Fails locked, not open |
| 4 | Economy of Mechanism | Keep it simple |
| 5 | Complete Mediation | Check every single time |
| 6 | Open Design | No security by obscurity |
| 7 | Separation of Duties | Split critical powers |
| 8 | Least Common Mechanism | Minimize shared resources |
| 9 | Zero Trust | Never trust, always verify |

⚠️ **Common mistake:** Confusing Least Privilege (about *how much* access someone gets) with Zero Trust (about *how often/rigorously* that access is re-verified). They're complementary, not the same thing — a system can enforce least privilege but still trust a session forever once granted (not zero trust), or verify constantly (zero trust) while over-granting permissions (not least privilege).

## 5.11 Try it 🧪

Pick a system you administer or use often (a shared Google Drive, a Wi-Fi router, a GitHub repo). Identify one principle from this list it's currently **violating**, and describe the concrete config change that would fix it.

---
**Next:** [`06-risk-management.md`](06-risk-management.md) — how organizations decide what to fix first.
