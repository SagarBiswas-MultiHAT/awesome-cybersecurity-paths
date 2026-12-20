# Cybersecurity Career Readiness & Elite 2027 Tracker

> **Tip:** Fork this repository and check off items directly on GitHub to keep a public, verifiable log of your progression from Day 1 to Top 0.0001% mastery.

---

## Phase 0: Core First-Principles Foundations

Before specializing, build real fluency across these universal fundamentals:

- [ ] **OS & Systems Internals**
  - [ ] Processes, threads, virtual memory, syscalls, permissions, kernel vs. user space
  - [ ] Linux CLI proficiency (Bash, systemd, cgroups/namespaces, journalctl, permissions)
  - [ ] Windows internals core (Active Directory, PowerShell, Registry, Event Viewer, Sysmon)
- [ ] **Networking & Protocols**
  - [ ] TCP/IP stack, CIDR subnetting, routing, NAT, and VLAN segmentation
  - [ ] Wire-level literacy: DNS, HTTP/1.1-3, TLS 1.3, SSH, SMB, LDAP, Kerberos, OAuth/OIDC
  - [ ] Packet capture and inspection using Wireshark / `tshark` / `tcpdump`
- [ ] **Programming & Engineering Hygiene**
  - [ ] Python scripting for API automation, parsing, and log analysis
  - [ ] SQL/KQL or SPL fundamentals for querying structured telemetry
  - [ ] Git version control (branches, PRs, commits, signed tags)

---

## Phase 1: Modern Home Lab (2026-2027 Stack)

Hands-on proof replaces passive video watching:

- [ ] **Core Virtualization & Isolation**
  - [ ] Install **Proxmox VE**, **VMware Workstation Pro** (free personal), or VirtualBox
  - [ ] Configure strictly isolated host-only / internal VLAN networking (no accidental internet leak)
  - [ ] Deploy **Kali Linux / Parrot OS** attacker VM + **Windows 11** & Ubuntu target VMs
- [ ] **Enterprise & Defensive Telemetry Lab**
  - [ ] Deploy **Windows Server 2022/2025 Evaluation** AD lab (or **GOAD - Game of Active Directory**)
  - [ ] Deploy **Wazuh / Elastic SIEM**, Sysmon, **Velociraptor**, and Zeek/Suricata sensor
- [ ] **Cloud, K8s & AI Security Sandbox**
  - [ ] Run local `kind`/k3s cluster with Trivy, Kyverno, and Falco
  - [ ] Complete cloud labs on **PwnedLabs / CloudGoat** (strict billing alarms enabled)
  - [ ] Stand up a local **Ollama + RAG/MCP test app** probed with **Garak / PyRIT / Promptfoo**
- [ ] **Structured Practice Platforms**
  - [ ] TryHackMe foundational rooms / Hack The Box Academy beginner modules
  - [ ] PortSwigger Web Security Academy core labs (OWASP Top 10:2025)
  - [ ] CyberDefenders / LetsDefend blue-team investigation challenges

---

## Phase 2: Pillar Selection & Specialization

Choose one primary track and execute deeply:

### Path A: Offensive Security (Chapter 2)
- [ ] Map **MITRE ATT&CK Enterprise v19/v20 (15 tactics)** including Stealth (`TA0005`) and Defense Impairment (`TA0112`)
- [ ] Master Network Pentesting (`Nmap`, `NetExec`, `Impacket`, `Ligolo-ng`) ([2.1.1](chapters/04-chapter-2.md#211-network-penetration-testing))
- [ ] Master Web/API exploitation under **OWASP Top 10:2025** ([2.1.3](chapters/04-chapter-2.md#213-web-application-penetration-testing))
- [ ] Practice AD & Identity attacks: Kerberoasting, ADCS (`Certipy`), ACLs, Hybrid Entra ID ([2.2.6](chapters/04-chapter-2.md#226-active-directory-and-identity-offensive-security))
- [ ] Run reproducible AI/LLM red-team evaluations (`PyRIT`/`Garak`/`Promptfoo`) ([2.1.4](chapters/04-chapter-2.md#214-ai-and-ml-penetration-testing))
- [ ] Target Credential: **eJPT / PNPT / HTB CPTS / BSCP / OSCP+** (advanced: **CRTO / OSEP / OSWE / CAPE / OSAI**)

### Path B: Defensive Security (Chapter 3)
- [ ] Operate SOC triage using SPL/KQL across SIEM, XDR, and ITDR ([3.1.5](chapters/05-chapter-3.md#315-security-operations-soc))
- [ ] Apply **NIST SP 800-61 Rev. 3 (CSF 2.0 Profile)** during tabletop and IR drills ([3.2.2](chapters/05-chapter-3.md#322-incident-response))
- [ ] Practice host & cloud DFIR (`KAPE`, `Velociraptor`, `Volatility 3`, CloudTrail Athena) ([3.2.1](chapters/05-chapter-3.md#321-digital-forensics), [3.2.8](chapters/05-chapter-3.md#328-cloud-digital-forensics-and-incident-response))
- [ ] Build a **Detection-as-Code** repo with Git-tested Sigma/YARA-X rules validated via Atomic Red Team ([3.3.1](chapters/05-chapter-3.md#331-detection-engineering))
- [ ] Implement Identity/ITDR, Supply Chain (`SBOM`/`SLSA`/`Sigstore`), or AI guardrails ([3.2.12](chapters/05-chapter-3.md#3212-identity-security-and-itdr), [3.2.13](chapters/05-chapter-3.md#3213-software-supply-chain-security), [3.2.14](chapters/05-chapter-3.md#3214-ai-and-agentic-security-engineering))
- [ ] Target Credential: **Security+ / BTL1 / SC-200 / HTB CDSA / OSDA** (advanced: **GCFA / GCIA / CCSP / CKS / CISSP**)

### Path C: GRC & AI Governance (Chapter 4)
- [ ] Master **NIST CSF 2.0**, **ISO/IEC 27001:2022**, **PCI DSS v4.0.1**, **DORA**, and **NIS2**
- [ ] Quantify cyber risk in dollars using **FAIR** methodology ([4.2](chapters/06-chapter-4.md#42-risk-management))
- [ ] Build an **EU AI Act** + **ISO/IEC 42001** + **NIST AI RMF** readiness checklist for Dec 2, 2027 ([4.7](chapters/06-chapter-4.md#47-ai-governance-and-regulatory-risk))
- [ ] Automate evidence checks via APIs/Compliance-as-Code rather than spreadsheets ([4.5](chapters/06-chapter-4.md#45-grc-tools-and-technology))
- [ ] Target Credential: **Security+ / CISA / CRISC / IAPP AIGP / ISO 42001 LI** (advanced: **CISM / CISSP / ISACA AAISM**)

---

## Phase 3: Portfolio & Proof of Work

- [ ] Publish at least three reproducible technical write-ups (lab, incident, exploit chain, or architecture)
- [ ] Document your home lab and target architecture with diagrams
- [ ] Contribute an open-source PR (Sigma/YARA-X rule, Nuclei template, tool fix, or docs)
- [ ] Build relationships in local/online infosec communities (BSides, OWASP, DEF CON groups)
- [ ] Rewrite resume around measurable outcomes, real artifacts, and methodologies

---

## Phase 4: Top 0.0001% Elite Capstone (2027 Standard)

- [ ] **First-Principles Depth:** Read 3+ primary RFCs, OS internals chapters, or full production source repos in your chosen niche
- [ ] **Original Research / Artifact:** Ship one high-signal original output (responsible CVE disclosure, custom C2/defense tool, novel ATT&CK detection pack, or quantitative risk model)
- [ ] **Cross-Pillar Bridge:** Pair your primary specialization with fluency in one adjacent pillar (e.g., Red + Detection Eng, Cloud + Identity, AppSec + AI Sec, or GRC + Architecture)
- [ ] **AI-Native With Manual Proof:** Integrate AI workflows into code review, fuzzing, hunting, or policy analysis while enforcing 100% manual verification
- [ ] **Post-Quantum Readiness Check:** Inventory and understand migration paths for **FIPS 203 (ML-KEM)**, **FIPS 204 (ML-DSA)**, **FIPS 205 (SLH-DSA)**, and **NIST IR 8547 (2030/2035)**
- [ ] **Teach Publicly:** Present a talk, workshop, or authoritative deep-dive guide that measurably elevates others
