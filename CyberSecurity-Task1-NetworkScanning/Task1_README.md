# Task 1 — Basic Network Scanning with Nmap

**Author:** Maria Gull
**Track:** Cyber Security
**Task:** OIBSIP Cyber Security — Task 1

---

## What is Nmap?
Nmap (Network Mapper) is a free, open-source tool used to discover hosts and services on a computer network. It works by sending specially crafted packets to a target and analysing the responses to determine which ports are open, what services are running on them, and even what operating system the target is likely running. It is one of the most widely used tools in network administration and cybersecurity for both defensive purposes (auditing your own network) and, when misused without authorization, offensive reconnaissance.

## Why does network scanning matter?
Before you can secure a system, you need to know what's actually exposed on it. Every open port is a potential entry point — if a service is running that you don't recognise, or an old/vulnerable version of a service is exposed, that's exactly the kind of gap attackers look for during reconnaissance. Regularly scanning your own systems lets you catch unnecessary open ports, outdated services, and misconfigurations before someone else finds them first.

## What I did
I installed Nmap directly on Windows (no virtual machine was used, since VirtualBox does not support Windows 7 as a host OS) and ran three scans against my own machine at `127.0.0.1` (localhost):

1. **Basic scan** (`nmap 127.0.0.1`) — identified all open TCP ports.
2. **Service version scan** (`nmap -sV 127.0.0.1`) — identified the specific service and version running behind each open port.
3. **OS detection scan** (`nmap -O 127.0.0.1`) — fingerprinted the operating system, correctly identifying it as Windows 7/8.1.

Full results, outputs, and a port-by-port security analysis are documented in `nmap_scan_results.txt`.

## Installation notes
- Nmap was downloaded from the official site: https://nmap.org/download.html
- The bundled Npcap driver (required for raw packet capture) showed a warning on Windows 7 SP1 about needing update KB4474419 for SHA-2 signature verification — installation was completed anyway and worked without issue.
- Zenmap (the graphical interface bundled with Nmap) is not fully compatible with Windows 7 due to a missing Windows API (`CopyFile2`), so all scans were run via the command line instead.

## Ethics Note
⚠️ This task was performed **only** against my own local machine (`127.0.0.1`). I did not scan any external network, third-party system, or device I do not own. Scanning systems without explicit authorization is illegal under computer misuse laws in most jurisdictions and is strictly against the guidelines of this internship task.
