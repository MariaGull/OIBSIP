# Research Report: The Importance of Patch Management

**Author:** Maria Gull
**Track:** Cyber Security
**Task:** OIBSIP Cyber Security — Task 6 (Research Report)

---

## 1. Introduction

Patch management is the process of identifying, acquiring, testing, and deploying software updates ("patches") that fix security vulnerabilities, bugs, and performance issues in operating systems and applications. It sits at the centre of the vulnerability lifecycle: a flaw is discovered, a fix is released by the vendor, and until that fix is actually applied across every affected system, the vulnerability remains exploitable. Patch management is often described as one of the simplest, most cost-effective security controls available — yet unpatched systems remain one of the largest and most consistently exploited attack surfaces in cybersecurity, largely because the gap between "patch available" and "patch applied" is where real-world breaches happen.

---

## 2. Why Patches Matter

When security researchers or attackers discover a flaw in software, it is typically catalogued as a CVE (Common Vulnerabilities and Exposures) entry, given a unique identifier and a severity score (via the CVSS — Common Vulnerability Scoring System). Vendors then release a patch to fix the flaw. The danger window opens the moment a CVE and its patch are publicly disclosed: attackers can reverse-engineer the patch to understand exactly what vulnerability it fixes, then scan the internet for systems that haven't applied it yet.

**Real-world breaches caused by unpatched systems:**

1. **WannaCry / EternalBlue (2017):** Microsoft released a patch (MS17-010) for a Windows SMB vulnerability in March 2017. In May 2017, the WannaCry ransomware worm exploited that exact vulnerability — via the leaked NSA tool EternalBlue — on systems that had not applied the patch. It spread to over 200,000 computers across 150 countries within days, crippling parts of the UK's National Health Service (NHS), forcing hospitals to cancel appointments and divert emergency care, and causing an estimated $4 billion in global damages.
2. **Equifax breach (2017):** Attackers exploited a known vulnerability in Apache Struts (CVE-2017-5638) for which a patch had been available for over two months before the breach. The unpatched vulnerability allowed attackers to access the personal data — including Social Security numbers — of approximately 147 million people, resulting in a settlement of over $700 million.

---

## 3. Consequences of Not Patching

- **Data breaches:** As seen with Equifax, unpatched vulnerabilities are a direct and well-documented entry point for attackers.
- **Ransomware attacks:** WannaCry and later ransomware families (NotPetya, and successive variants) specifically scan for known, unpatched vulnerabilities to spread automatically without any user interaction.
- **Compliance violations:** Regulatory frameworks (GDPR, HIPAA, PCI-DSS) often require timely patching as part of baseline security controls; failure to patch can result in audit failures and regulatory fines independent of whether a breach actually occurs.
- **Financial penalties:** Beyond regulatory fines, breaches caused by unpatched systems routinely cost organisations millions in incident response, legal fees, customer notification, and reputational damage — the Equifax breach alone resulted in over $700 million in settlements and related costs.

---

## 4. Patch Management Lifecycle

1. **Discovery:** Continuously scan and inventory all systems, software, and dependencies to know exactly what is running in the environment — you cannot patch what you don't know exists.
2. **Assessment:** Evaluate newly disclosed vulnerabilities and available patches against the organisation's actual exposure, prioritising by severity (CVSS score) and whether the vulnerability is being actively exploited in the wild.
3. **Testing:** Apply patches in a staging/test environment first to confirm they don't break existing functionality or introduce new issues before wide deployment.
4. **Deployment:** Roll out the tested patch across production systems, ideally in a staged/phased manner (e.g., a small subset first, then the rest) to catch any unexpected issues early.
5. **Verification:** Confirm the patch was successfully applied across all intended systems and that the vulnerability is actually closed — unverified patch deployments are a common reason organisations believe they are protected when they are not.

---

## 5. Best Practices — 7-Step Patch Management Checklist

1. Maintain a complete, up-to-date asset inventory of all hardware, operating systems, and software in use.
2. Subscribe to vendor security bulletins and CVE feeds relevant to your technology stack.
3. Classify and prioritise patches by severity and exploitability, not just release date.
4. Establish a defined patching cadence (e.g., critical patches within 72 hours, routine patches monthly) rather than ad-hoc patching.
5. Always test patches in a non-production environment before full deployment.
6. Automate patch deployment where possible to reduce delays caused by manual processes.
7. Verify and audit patch compliance regularly, and maintain rollback plans in case a patch causes unexpected issues.

---

## 6. Challenges

- **Legacy systems:** Older systems may no longer receive vendor patches at all, or patching them may break compatibility with equally outdated dependent software. *Mitigation:* isolate legacy systems on segmented networks and apply compensating controls (firewalls, restricted access) where patches aren't possible.
- **Downtime concerns:** Applying patches — especially to critical production systems — often requires restarts or maintenance windows that can disrupt business operations. *Mitigation:* use staged rollouts and redundant infrastructure (failover systems) so patching one node doesn't take the whole service down.
- **Testing requirements:** Thorough testing takes time, which can create pressure to skip it under urgent security advisories. *Mitigation:* maintain a fast-tracked emergency patching process specifically for critical, actively-exploited vulnerabilities, separate from the standard testing cycle.

---

## 7. References

1. NIST Special Publication 800-40, "Guide to Enterprise Patch Management Planning" — https://nvlpubs.nist.gov
2. CISA — https://www.cisa.gov
3. MITRE CVE Database — https://cve.mitre.org
4. National Audit Office (UK) report on the WannaCry attack on the NHS — https://www.nao.org.uk
5. Equifax breach settlement details, Federal Trade Commission — https://www.ftc.gov
