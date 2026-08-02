# Chapter 6 — Risk Management Basics

Cybersecurity teams can never fix *everything*. Risk management is the structured process for deciding **what to fix first, what to accept, and what to transfer** — turning an overwhelming list of vulnerabilities into a prioritized, defensible plan.

## 6.1 The 10-step lifecycle

| # | Step | What it means |
|---|---|---|
| 1 | **Asset Identification** | What do we need to protect? |
| 2 | **Threat Identification** | What are the possible dangers? |
| 3 | **Vulnerability Identification** | What weaknesses have been found? |
| 4 | **Risk Assessment** | Chance (likelihood) + Impact |
| 5 | **Risk Analysis** | Rank/quantify risks by severity |
| 6 | **Risk Treatment** | Decide the action to take |
| 7 | **Risk Mitigation** | Reduce the damage/likelihood |
| 8 | **Risk Transfer** | Shift the responsibility (e.g., insurance, vendor) |
| 9 | **Risk Acceptance** | Knowingly accept small/tolerable risks |
| 10 | **Monitoring & Review** | Continuously re-check — risk isn't a one-time exercise |

## 6.2 Walking through it with a worked example

**Scenario:** A small e-commerce company runs a customer-facing web app.

1. **Asset Identification** → The customer database (names, emails, hashed passwords, order history) is the asset.
2. **Threat Identification** → SQL injection attempts, credential-stuffing bots, and a disgruntled ex-employee with old access are all plausible threats.
3. **Vulnerability Identification** → A recent scan finds the checkout form doesn't sanitize input (SQLi-prone), and the ex-employee's account was never deactivated.
4. **Risk Assessment** → SQLi on the checkout form: **high likelihood** (automated scanners find these constantly) × **high impact** (full DB exposure) = **critical risk**. The stale ex-employee account: **low likelihood** (they may not even try) × **high impact** (if they do, full access) = **medium risk**.
5. **Risk Analysis** → Rank: SQLi vulnerability > stale account > (other lower-priority findings).
6. **Risk Treatment** → Decide: fix the SQLi immediately (mitigate); deactivate the stale account immediately (mitigate); consider cyber-insurance for residual risk (transfer).
7. **Risk Mitigation** → Developers patch the input validation / use parameterized queries; QA verifies the fix.
8. **Risk Transfer** → The company purchases a cyber-insurance policy to cover costs of a breach that still occurs despite controls.
9. **Risk Acceptance** → A minor, low-impact UI bug that leaks a non-sensitive internal error message is logged but accepted as low-priority — fixing it isn't worth the engineering time right now.
10. **Monitoring & Review** → Quarterly vulnerability scans and access reviews are scheduled going forward, so new gaps (like the next stale account) get caught early.

## 6.3 The core formula

```
Risk = Likelihood × Impact
```

Most organizations use a simple risk matrix to visualize this:

| | Low Impact | Medium Impact | High Impact |
|---|---|---|---|
| **High Likelihood** | Medium | High | Critical |
| **Medium Likelihood** | Low | Medium | High |
| **Low Likelihood** | Low | Low | Medium |

🌍 **Real-world example:** In the 2017 **Equifax breach**, a known Apache Struts vulnerability (CVE-2017-5638) had a patch available for **months** before the breach. Risk assessment would have flagged this as: high likelihood (public exploit code existed) × very high impact (access to the core customer data store) = critical risk demanding immediate mitigation. It wasn't patched in time — a textbook risk-treatment failure, not a lack of awareness.

## 6.4 The four risk treatment strategies, compared

| Strategy | What you do | When to use it |
|---|---|---|
| **Mitigate** | Reduce likelihood or impact (patch, add a control) | Default choice when a cost-effective fix exists |
| **Transfer** | Shift financial/operational responsibility (insurance, outsourcing, vendor contracts) | When the risk is real but you can't fully eliminate it yourself |
| **Accept** | Do nothing further — the cost of fixing exceeds the risk | Only for genuinely low risks, and only as a *documented, deliberate* decision — never a silent default |
| **Avoid** | Eliminate the risk entirely by not doing the risky thing (e.g., don't collect data you don't need) | When the activity's risk outweighs its business value |

⚠️ **Common mistake:** Treating "Risk Acceptance" as "we forgot about it." Real risk acceptance is a documented, sign-off decision by someone with the authority to own that risk — not silence.

## 6.5 Try it 🧪

Run steps 1–6 of this lifecycle on your own personal digital life:
1. Name one asset (e.g., your primary email account).
2. Name one realistic threat to it.
3. Name one vulnerability that currently exists (reused password? no 2FA?).
4. Estimate likelihood × impact.
5. Decide: mitigate, transfer, accept, or avoid — and what the concrete action is.

---
**Next:** [`07-attack-types.md`](07-attack-types.md) — now that you can assess risk, learn to recognize what you're actually defending against.
