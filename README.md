# Cybersecurity Fundamentals — Study Notes

A structured, chapter-wise knowledge base built from your handwritten notes and slide screenshots, expanded with definitions, real-world examples, and hands-on practice. Written the way I'd want it if I were prepping for a SOC analyst / security-fundamentals interview or a CEH-style course.

## How this is organized

Each chapter is a standalone `.md` file. Read them in order the first time through — later chapters (Risk Management, Attack Types) assume you already know the CIA Triad and core terminology.

| # | File | What it covers |
|---|------|-----------------|
| 1 | [`01-introduction.md`](01-introduction.md) | What cybersecurity actually is, what it protects, what happens without it |
| 2 | [`02-core-terminologies.md`](02-core-terminologies.md) | Asset, Threat, Vulnerability, Risk, Attack, Detection, Authentication, Authorization |
| 3 | [`03-cia-triad.md`](03-cia-triad.md) | Confidentiality, Integrity, Availability — the foundation of every control you'll ever design |
| 4 | [`04-infosec-vs-cybersecurity.md`](04-infosec-vs-cybersecurity.md) | How Information Security, Cybersecurity, Data Security, and Network Security nest inside each other |
| 5 | [`05-security-principles.md`](05-security-principles.md) | The 9 design principles behind every secure system (Least Privilege, Defense in Depth, Zero Trust, etc.) |
| 6 | [`06-risk-management.md`](06-risk-management.md) | The 10-step risk management lifecycle, with a worked example |
| 7 | [`07-attack-types.md`](07-attack-types.md) | Passive vs. Active attacks, and a broader map of attack categories |
| 8 | [`08-lab-setup-and-roadmap.md`](08-lab-setup-and-roadmap.md) | Building your own practice lab (Kali + Metasploitable/DVWA) and a suggested learning path forward |
| 9 | [`09-glossary.md`](09-glossary.md) | Quick-reference glossary of every term used across the notes |

## Suggested study rhythm

- **Day 1–2:** Chapters 1–3 (concepts). Do the "sanity-check" exercises at the end of each.
- **Day 3:** Chapter 4–5 (scope + principles). Try to map 3 tools/products you already use to each principle.
- **Day 4:** Chapter 6 (risk). Run the worked risk-assessment example yourself on a device you own.
- **Day 5:** Chapter 7 (attacks). For each attack type, name one real breach that used it.
- **Day 6+:** Chapter 8 — stop reading, start building the lab. Cybersecurity is a hands-on discipline; notes only get you to "I recognize the term," the lab gets you to "I can find the vulnerability."

## Conventions used throughout

- 🏠 **Analogy** — a plain-English, non-technical way to hold the concept in your head.
- 🌍 **Real-world example** — an actual incident, product, or practice that illustrates the idea.
- 🧪 **Try it** — a small hands-on exercise you can do right now, often with free/built-in tools.
- ⚠️ **Common mistake** — where beginners (and sometimes professionals) get this wrong.

## A note on how to use these notes safely

Several later chapters mention offensive tools (Nmap, Metasploit, Burp Suite, DVWA). These are legitimate, widely used professional tools — but they are only legal to run against systems you **own** or have **explicit written authorization** to test. All lab exercises in Chapter 8 use intentionally vulnerable practice targets (Metasploitable2, DVWA) designed for this purpose. Never point scanning or exploitation tools at systems, networks, or accounts that aren't yours.
