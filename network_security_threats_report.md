# Research Report: Common Network Security Threats

**Author:** Maria Gull
**Track:** Cyber Security
**Task:** OIBSIP Cyber Security — Task 4 (Research Report)

---

## 1. Introduction

Every organisation that connects a device to a network exposes itself to risk. As businesses move more of their operations online — banking, healthcare records, communication, e-commerce — the attack surface available to malicious actors grows in parallel. Network security threats are not abstract, theoretical risks: they cause real financial loss, reputational damage, and in some cases physical harm (for example, when hospital systems go offline). Understanding how the most common network attacks work is the first step toward defending against them. This report covers four major threat categories — Denial of Service attacks, Man-in-the-Middle attacks, IP Spoofing, and DNS Poisoning — explaining their mechanics, real-world impact, and practical mitigation strategies.

---

## 2. DoS / DDoS Attacks

**How it works:**
A Denial of Service (DoS) attack floods a target system — a server, network, or service — with excessive traffic or requests until it can no longer respond to legitimate users. A Distributed Denial of Service (DDoS) attack does the same thing but uses many compromised machines (a "botnet") spread across different networks, making the traffic harder to block because it doesn't come from a single, identifiable source. Common techniques include volumetric floods (overwhelming bandwidth), protocol attacks (exploiting weaknesses in network protocols like TCP/IP), and application-layer attacks (targeting specific web app functions with seemingly legitimate requests).

**Real-world example:**
In October 2016, the DNS provider Dyn was hit by a massive DDoS attack carried out using the Mirai botnet, which had compromised hundreds of thousands of insecure IoT devices (cameras, routers, DVRs). The attack disrupted access to major platforms including Twitter, Netflix, Reddit, and Spotify for users across the US and Europe for several hours.

**Impact:**
Service downtime, lost revenue, damaged customer trust, and — for the Dyn incident specifically — it demonstrated how poorly-secured consumer IoT devices could be weaponised at internet scale.

**Mitigation strategies:**
1. Use a DDoS protection/mitigation service (e.g., Cloudflare, AWS Shield) that can absorb and filter volumetric traffic before it reaches your infrastructure.
2. Implement rate limiting and traffic filtering at the network edge to cap requests from any single source.
3. Maintain redundant infrastructure (load balancers, multiple data centres) so no single point of failure can take the whole service down.

---

## 3. Man-in-the-Middle (MITM) Attacks

**How it works:**
In a MITM attack, an attacker secretly intercepts and potentially alters communication between two parties who believe they are communicating directly with each other. This is commonly done by intercepting traffic on unsecured public Wi-Fi, through ARP spoofing on a local network, or via fake SSL certificates that trick a browser into trusting a malicious relay point. Once positioned "in the middle," the attacker can eavesdrop on sensitive data (login credentials, card details) or actively modify the data being exchanged.

**Real-world example:**
In 2015, security researchers demonstrated that the Superfish adware pre-installed on some Lenovo laptops installed a self-signed root certificate that allowed attackers to intercept and decrypt HTTPS traffic on affected machines, effectively creating a built-in MITM vulnerability for millions of users.

**Impact:**
Theft of login credentials and financial information, session hijacking, and injection of malicious content into otherwise trusted web pages.

**Mitigation strategies:**
1. Enforce HTTPS everywhere (and HSTS) so traffic is encrypted end-to-end and cannot be easily read even if intercepted.
2. Avoid performing sensitive transactions over public/unsecured Wi-Fi, or use a trusted VPN when doing so.
3. Use certificate pinning and validate certificate chains properly in applications to prevent forged-certificate attacks.

---

## 4. IP Spoofing

**How it works:**
IP spoofing involves an attacker crafting network packets with a forged (spoofed) source IP address, making traffic appear to come from a trusted or legitimate host. This technique is frequently used to bypass IP-based authentication controls, to hide the true origin of an attack, or as a building block for DDoS attacks (reflection/amplification attacks rely on spoofed source addresses to redirect large response traffic toward a victim).

**Real-world example:**
Many large-scale DDoS amplification attacks — such as the 2018 GitHub attack, which peaked at 1.35 Tbps — rely on IP spoofing. Attackers sent small spoofed requests to memcached servers with GitHub's IP address as the "source," causing the servers to send enormous responses directly to GitHub.

**Impact:**
Bypassed access controls, attribution difficulty (making it hard to trace the real attacker), and amplification of attack traffic in DDoS scenarios.

**Mitigation strategies:**
1. Implement ingress and egress filtering (e.g., following BCP38) on routers to drop packets with obviously forged source addresses.
2. Avoid relying on IP address alone for authentication; use stronger methods like mutual TLS or token-based authentication.
3. Deploy anti-spoofing features on network hardware and monitor for anomalous traffic patterns.

---

## 5. DNS Poisoning / Spoofing

**How it works:**
DNS poisoning (or DNS cache poisoning) involves corrupting the data stored in a DNS resolver's cache, causing it to return an incorrect IP address for a given domain name. When a user tries to visit a legitimate website, they are silently redirected to a malicious server controlled by the attacker — often a convincing fake login page designed to harvest credentials.

**Real-world example:**
In 2018, attackers compromised DNS settings for several financial institutions' domains via a DNS hijacking campaign (tracked by security researchers as "Sea Turtle"), redirecting victims to attacker-controlled servers that intercepted login credentials before forwarding users to the real site, making the attack difficult to detect.

**Impact:**
Credential theft, malware distribution, and complete loss of trust in a domain since users have no visible indication they are on a fraudulent site.

**Mitigation strategies:**
1. Implement DNSSEC (DNS Security Extensions), which cryptographically signs DNS records so resolvers can verify their authenticity.
2. Use trusted, security-hardened DNS resolvers and keep DNS server software patched.
3. Enable DNS monitoring/logging to detect unexpected changes in DNS resolution patterns.

---

## 6. Comparison Table

| Threat | Attack Vector | Who is at Risk | Difficulty to Execute | Ease of Mitigation |
|---|---|---|---|---|
| DoS/DDoS | Traffic flooding / botnets | Any internet-facing service | Low–Medium (botnets for hire exist) | Medium (requires dedicated mitigation infrastructure) |
| MITM | Traffic interception | Users on unsecured/public networks | Medium | Medium (HTTPS + user awareness) |
| IP Spoofing | Forged packet headers | Networks without ingress filtering | Medium | Medium (router-level filtering) |
| DNS Poisoning | Corrupting DNS cache/records | Anyone resolving a compromised domain | Medium–High | Medium (DNSSEC adoption still incomplete) |

---

## 7. Conclusion — Key Takeaways for a Network Administrator

1. **Encryption is non-negotiable.** HTTPS, DNSSEC, and VPNs close off entire categories of interception-based attacks (MITM, DNS poisoning) at relatively low operational cost.
2. **Perimeter filtering matters more than it gets credit for.** Simple measures like ingress/egress filtering and rate limiting prevent spoofing and reduce the effectiveness of DDoS attacks before they escalate.
3. **No single defence is sufficient.** Real-world incidents (Dyn, GitHub, Sea Turtle) succeeded because attackers combined weaknesses — insecure IoT devices, unfiltered traffic, unmonitored DNS changes. Defence-in-depth, not a single tool, is what actually holds up.

---

## 8. References

1. National Institute of Standards and Technology (NIST) — https://www.nist.gov
2. Cybersecurity and Infrastructure Security Agency (CISA) — https://www.cisa.gov
3. MITRE ATT&CK Framework — https://attack.mitre.org
4. Krebs on Security — https://krebsonsecurity.com
5. Cloudflare Learning Center, "What is a DDoS Attack?" — https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/
