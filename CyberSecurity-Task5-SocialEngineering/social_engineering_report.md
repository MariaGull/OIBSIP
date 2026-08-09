# Research Report: Social Engineering Attacks

**Author:** Maria Gull
**Track:** Cyber Security
**Task:** OIBSIP Cyber Security — Task 5 (Research Report)

---

## 1. Introduction

Social engineering is the psychological manipulation of people into performing actions or divulging confidential information, rather than breaking through technical defences directly. It is consistently ranked as one of the most effective attack vectors precisely because it targets human judgment instead of firewalls or encryption — a well-crafted email can bypass millions of dollars of security infrastructure in seconds if the person reading it clicks the wrong link. Industry reports have repeatedly found that the majority of successful data breaches involve a human element, whether through error, manipulation, or social engineering specifically. This report examines three core social engineering techniques — phishing, pretexting, and baiting — along with real-world case studies and prevention strategies.

---

## 2. Phishing

**Types:**
- **Spear phishing** — highly targeted phishing aimed at a specific individual or organisation, often using personal details to appear credible.
- **Whaling** — a form of spear phishing that specifically targets senior executives (the "big fish") to authorise fraudulent transactions or leak sensitive data.
- **Vishing** — voice phishing conducted over phone calls, often impersonating banks, tech support, or government agencies.
- **Smishing** — phishing conducted via SMS text messages, frequently containing malicious links disguised as delivery notifications or account alerts.

**How it works:**
Phishing relies on creating a sense of urgency, authority, or familiarity to pressure the target into acting without stopping to verify the request — clicking a malicious link, downloading an infected attachment, or directly entering credentials into a fake login page that mimics a trusted service.

**Real-world case study:**
In 2016, the chairman of Hillary Clinton's presidential campaign, John Podesta, received an email disguised as a Google security alert asking him to reset his password. The link led to a spoofed Google login page. His staff, despite initial suspicion, ultimately clicked the link, leading to the compromise of thousands of emails that were later published — one of the most consequential phishing incidents in recent political history.

**Prevention recommendations:**
1. Enable multi-factor authentication (MFA) so a stolen password alone isn't enough to compromise an account.
2. Train staff to verify unexpected requests through a separate communication channel (e.g., calling a known number) rather than replying to the email itself.
3. Use email filtering and anti-phishing tools that flag spoofed domains and suspicious links.
4. Encourage a "hover before you click" habit to inspect the actual destination URL of links before clicking.

---

## 3. Pretexting

**Definition:**
Pretexting involves an attacker inventing a fabricated scenario (a "pretext") to convince a target to hand over information or grant access they otherwise wouldn't. Unlike phishing, which often relies on a single deceptive message, pretexting typically involves building a persona and a believable narrative — such as posing as an IT technician, auditor, or new employee — sometimes over multiple interactions.

**How an attacker builds a false scenario:**
The attacker researches the target organisation (job titles, internal processes, vendor relationships) to construct a plausible identity and reason for their request, then uses confidence and familiarity with internal terminology to lower the target's guard.

**Case study:**
In the 2020 Twitter breach, attackers used a combination of pretexting and social engineering to convince Twitter employees they were contacting legitimate internal IT support, ultimately gaining access to internal administrative tools that allowed them to take over high-profile verified accounts (including those of Barack Obama, Elon Musk, and Apple) to run a Bitcoin scam.

**Prevention measures:**
1. Implement strict identity-verification protocols for any request involving account access or sensitive data, regardless of how legitimate the requester sounds.
2. Limit and audit administrative access so that even a successfully socially-engineered employee has restricted blast radius.
3. Conduct regular security awareness training specifically covering pretexting scenarios relevant to the organisation's roles.

---

## 4. Baiting

**Physical and digital baiting:**
Baiting lures victims with the promise of something enticing — physically, this often takes the form of infected USB drives left in parking lots or lobbies labelled with tempting text (e.g., "Salary Info" or "Confidential"); digitally, it can be fake software downloads, pirated media, or "free" offers bundled with malware.

**Case study:**
A widely-cited security research experiment scattered USB drives around a corporate parking lot; a significant majority were picked up and plugged into a work computer by employees, some purely out of curiosity, demonstrating how effective physical baiting can be even against otherwise security-conscious staff.

**Prevention measures:**
1. Disable auto-run functionality for removable media on all corporate devices.
2. Train employees to never plug in unknown USB devices and to report suspicious found devices to IT/security instead.
3. Restrict software installation privileges so employees cannot install unauthorised downloads without IT approval.

---

## 5. Quid Pro Quo (Bonus)

**Explanation:**
Quid pro quo attacks offer a service or benefit in exchange for information or access — for example, an attacker calling random employees claiming to be from "IT support" offering to fix a (nonexistent) problem, in exchange for the employee's login credentials.

**Prevention:**
Establish a clear, well-publicised policy that IT support will never ask for a password over the phone or via email, and provide employees with an easy way to verify support requests through an official ticketing system.

---

## 6. Comparison Table

| Attack Type | Primary Target | Psychological Lever Exploited | Best Countermeasure |
|---|---|---|---|
| Phishing | Any employee with email/phone access | Urgency, authority, fear | MFA + email filtering |
| Pretexting | Employees with access to sensitive systems | Trust, familiarity, perceived legitimacy | Strict identity verification protocols |
| Baiting | Curious or careless employees | Curiosity, greed | Disable auto-run + device policy |
| Quid Pro Quo | Employees needing technical help | Reciprocity, desire for a "quick fix" | No-password-over-phone policy |

---

## 7. Organisational Recommendations — 5-Point Employee Security Awareness Checklist

1. Conduct mandatory, recurring security awareness training (not a one-time onboarding session) covering all four attack types above.
2. Run periodic simulated phishing campaigns to measure and improve employee response without punitive consequences for those who click.
3. Establish and publicise a clear, no-blame reporting channel for suspicious emails, calls, or found devices.
4. Enforce multi-factor authentication organisation-wide as a baseline technical control.
5. Regularly review and restrict access privileges so that any single compromised account has limited reach (principle of least privilege).

---

## 8. References

1. CISA — Social Engineering Guidance — https://www.cisa.gov
2. SANS Institute Reading Room — https://www.sans.org/reading-room
3. Verizon Data Breach Investigations Report (DBIR) — https://www.verizon.com/business/resources/reports/dbir/
4. Krebs on Security, coverage of the 2020 Twitter breach — https://krebsonsecurity.com
5. Wired, coverage of the 2016 Podesta phishing incident — https://www.wired.com
