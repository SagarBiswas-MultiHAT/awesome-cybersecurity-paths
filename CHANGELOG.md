# Changelog

All notable changes to *Choose Your Cybersecurity Path Wisely!* are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html):

- **Major** versions correspond to handbook editions (e.g., Third Edition = `3.0.0`).
- **Minor** versions cover new roles, tracks, architecture diagrams, or major sections.
- **Patch** versions cover tool, certification, link, formatting, or copy updates.

## [Unreleased]

- Nothing yet. Submit additions under this section in pull requests.

## [3.0.0] - 2026-12-19

*Third Edition - 2027 Elite Standard*

### Added

- **6 new technical specializations (expanding coverage from 36 to 42 roles):**
  - `2.2.6` [Active Directory and Identity Offensive Security](chapters/04-chapter-2.md#226-active-directory-and-identity-offensive-security)
  - `2.3.4` [Purple Teaming and Adversary Emulation](chapters/04-chapter-2.md#234-purple-teaming-and-adversary-emulation)
  - `3.2.12` [Identity Security and ITDR](chapters/05-chapter-3.md#3212-identity-security-and-itdr)
  - `3.2.13` [Software Supply Chain Security](chapters/05-chapter-3.md#3213-software-supply-chain-security)
  - `3.2.14` [AI and Agentic Security Engineering](chapters/05-chapter-3.md#3214-ai-and-agentic-security-engineering)
  - `3.3.8` [Enterprise Security Architecture](chapters/05-chapter-3.md#338-enterprise-security-architecture)
- **New GRC track (expanding Chapter 4 from 7 to 8 tracks):**
  - `4.7` [AI Governance and Regulatory Risk](chapters/06-chapter-4.md#47-ai-governance-and-regulatory-risk), covering the phased EU AI Act compliance timeline (2025-2028), ISO/IEC 42001 (AIMS), and NIST AI RMF 1.0 + GenAI Profile.
- **Top 0.0001% Elite Mastery framework:**
  - Added a `Top 0.0001% Elite Benchmark` to every specialization in Chapters 2, 3, and 4, and added the `Elite (Top 0.0001%)` tier to [How to Use This Handbook](chapters/02-how-to-use.md#how-to-use-this-handbook).
  - Added [Section 1.7: What Separates the Top 0.0001% by 2027](chapters/03-chapter-1.md#17-what-separates-the-top-00001-by-2027) and [Section 5.6: The Top 0.0001% Operating System](chapters/07-chapter-5.md#56-the-top-00001-operating-system).
  - Added **Phase 4: Top 0.0001% Elite Capstone (2027 Standard)** to [TRACKER.md](TRACKER.md).
- **16 architecture diagrams in `media/`:**
  - Added PNG versions of `11. AI and Agentic Security Architecture`, `12. Hybrid Identity Attack Paths and ITDR Defense`, `13. Detection-as-Code and Threat Hunting Pipeline`, `14. Software Supply Chain Security Architecture`, `15. Post-Quantum Cryptography Migration Roadmap`, and `16. Zero to Top 0.0001 Percent Mastery Roadmap`.
  - Added PNG versions of original diagrams 1 through 10.
- **Expanded reference appendices ([chapters/08-appendices.md](chapters/08-appendices.md)):**
  - [Appendix A](chapters/08-appendices.md#appendix-a-certification-roadmap-by-domain): 60+ active 2026-2027 certifications (66 rows across 4 domain tables), adding credentials such as OSCP+, HTB CPTS/CWES/CDSA/CAPE/COAE, OffSec OSDA/OSAI, CRTP/CRTE/CARTP, IAPP AIGP, ISO/IEC 42001 Lead Implementer, Open FAIR Foundation, and ISACA AAISM.
  - [Appendix B](chapters/08-appendices.md#appendix-b-consolidated-tools-reference): 150+ active curated tools (159 rows across 10 categorized tables), adding modern tooling across AD/Identity (`NetExec`, `Certipy`, `BloodHound CE`, `ROADtools`, `PingCastle`, `Purple Knight`), AI/Agentic (`PyRIT`, `Garak`, `Promptfoo`, `NeMo Guardrails`, `Llama Guard`, `Ollama`), Supply Chain (`Sigstore`, `Syft/Grype`, `OSV-Scanner`, `Socket.dev`, `GUAC`, `OpenSSF Scorecard`), Detection/Runtime (`YARA-X`, `pySigma`, `Falco/Tetragon`, `Velociraptor`), and PQC (`OpenSSL 3.5+`, `liboqs`, `CycloneDX CBOM`).
  - [Appendix C](chapters/08-appendices.md#appendix-c-recommended-learning-resources) and [Appendix D](chapters/08-appendices.md#appendix-d-glossary-of-key-terms): refreshed practice platforms (`pwn.college`, `PwnedLabs / CloudGoat`, `GOAD`, `OffSec Proving Grounds`, `LetsDefend`), 9 enduring books, 10 primary threat/research feeds (`MITRE ATLAS`, `OWASP GenAI Project`, `Google Project Zero`, `SpecterOps Blog`, `The DFIR Report`, `CISA KEV & FIRST EPSS`), and 47 glossary terms (including ADCS, Agentic AI, AiTM, ASPM, CBOM, CNAPP, CTEM, Defense Impairment `TA0112`, Detection-as-Code, eBPF, EPSS, HNDL, ITDR, KEV, MCP, MITRE ATLAS, NHI, PQC, Prompt Injection, SBOM, SLSA, Stealth `TA0005`, and VEX).
- **MultiHAT sponsorship and community support** (committed `2026-11-12` after `v2.0.0`):
  - Added [.github/FUNDING.yml](.github/FUNDING.yml) with Polar.sh sponsorship, portfolio (`sagarbiswas.multihat.dev`), and agency (`multihat.dev`) links.
  - Added the Polar.sh sponsor badge, Support navigation link, and "Support MultiHAT Open-Source" section in `README.md`.

### Changed

- Aligned all chapters, scenarios, and diagrams with verified 2026-2027 standards: MITRE ATT&CK Enterprise v19/v20 (15 tactics including Stealth `TA0005` and Defense Impairment `TA0112`), MITRE ATLAS, OWASP Top 10:2025, OWASP LLM (2025-2026) and Agentic AI (ASI) Top 10 (2026), NIST SP 800-61 Rev. 3 (CSF 2.0 Profile), NIST SP 800-207, NIST PQC FIPS 203/204/205 + HQC + NIST IR 8547 (2030/2035 deadlines), PCI DSS v4.0.1, DORA, NIS2, ISO/IEC 27001:2022, ISO/IEC 42001:2023, and the EU AI Act.
- Rebuilt all 10 original PNG architecture diagrams (`media/1` through `media/10`) using one shared high-contrast light-notebook theme.
- Updated evolved role titles and scopes (`2.3.1 Exploit Development and Vulnerability Research`, `2.3.2 Malware and C2 Development`, `3.1.4 Vulnerability Assessment and Exposure Management`, `3.2.11 Cryptography and Post-Quantum Transition`) while keeping all 36 Second Edition anchor IDs backward-compatible (including retaining `#47-choosing-a-career-in-grc` alongside `#48-choosing-a-career-in-grc`).
- Refreshed Chapter 1.2 industry data (IBM Cost of a Data Breach Report 2026, ISC2 workforce/skills deficit, NIST IR 8547 and EU AI Act milestones) and rebuilt Chapter 5 (7-question self-assessment, 2027 path comparison table, 4-stage mastery roadmaps, and modern home lab stack with Proxmox VE, GOAD, Wazuh/Velociraptor, `kind`/k3s, and local Ollama + RAG/MCP sandbox).
- Upgraded [TRACKER.md](TRACKER.md) to a 5-phase progression log (Phase 0 through Phase 4) and updated [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) with the 9-element role blueprint, diagram workflow, and style/punctuation rules.
- Rebuilt `README.md` badges, "What's New in the Third Edition", "Find Your Path in 60 Seconds", Table of Contents, Architecture Diagrams index, and FAQ so all counts match actual chapter and appendix rows.

### Fixed

- Audited all internal links and section anchors across `README.md`, `TRACKER.md`, and `chapters/*.md` to eliminate broken references while maintaining backward compatibility for prior anchor links.
- Verified [.github/workflows/lint.yml](.github/workflows/lint.yml) uses the tracked `readme.md` path and added `CHANGELOG.md` to CI link checking.

### Removed

- Removed abandoned or superseded tools across chapters and appendices (such as CrackMapExec in favor of NetExec, Cuckoo Sandbox in favor of CAPEv2/ANY.RUN, legacy YARA-only guidance in favor of YARA-X, and legacy VulnHub/SANS Cyber Aces listings).
- Removed or updated retired and rebranded certification names (migrating OSCP to OSCP+, HTB CBBH to HTB CWES, and eLearnSecurity branding to INE Security).

## [2.0.0] - 2026-10-06

*Second Edition - Modular Chapter Architecture & Discoverability Overhaul*

### Added

- Restructured the monolithic handbook into 8 dedicated chapter files under `chapters/` (`01-foreword.md` through `08-appendices.md`).
- Added the 36th specialization: `2.1.4 AI and ML Penetration Testing` in Chapter 2.
- Added community health files: [.github/SECURITY.md](.github/SECURITY.md) (responsible disclosure policy and scope) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (Contributor Covenant v2.1).
- Overhauled `README.md` for discoverability with social-proof badges (Stars, Forks, Last Commit, Open Issues), Quick Navigation table, "Find Your Path in 60 Seconds", "What Every Role Includes", "What's New in the Second Edition", 10-diagram index table, Career Tracker overview, 8-question FAQ, Related Projects table, "Spread the Word" share buttons, and dark/light Star History chart.

### Changed

- Moved `CONTRIBUTING.md` from repository root into [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md).
- Expanded the tools reference from 100+ to 150+ entries and organized 50+ certifications into three-tier domain roadmaps.
- Updated [.github/workflows/lint.yml](.github/workflows/lint.yml) to scan `chapters/*.md`, `.github/SECURITY.md`, and `CODE_OF_CONDUCT.md`.
- Updated all internal links in `README.md` and `TRACKER.md` to point to modular chapter anchors.

### Fixed

- Fixed the GitHub Discussions URL in `.github/ISSUE_TEMPLATE/config.yml` to point to `awesome-cybersecurity-paths`.
- Removed a UTF-8 BOM character from `TRACKER.md`.

## [1.0.0] - 2026-09-04

*Initial Public Release*

### Added

- Published the complete handbook in `readme.md` covering 35 cybersecurity roles across Offensive Security, Defensive Security, and GRC, with 100+ curated tools, real-world scenarios, certification roadmaps, and Appendices A-D.
- Added 10 PNG architecture diagrams under `media/` covering career paths, offense/defense collaboration, attacker lifecycle, network pentesting, red team lifecycle, incident response, defense-in-depth, DevSecOps CI/CD, CTI lifecycle, and GRC strategy-to-control flow.
- Added a clickable hierarchical Table of Contents with embedded anchor tags across all sections and integrated the interactive Vault Reader web/PDF edition link.
- Added [LICENSE](LICENSE) (Creative Commons Attribution 4.0 International), initial 3-phase [TRACKER.md](TRACKER.md), `CONTRIBUTING.md`, GitHub issue forms (`resource_update.yml`, `role_suggestion.yml`, `config.yml`), [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md), and [.github/workflows/lint.yml](.github/workflows/lint.yml) (weekly and PR Lychee link integrity checks).

[Unreleased]: https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths/compare/e690a79e33c6d8ee8ecaeb9480f938b378675982...v2.0.0
[1.0.0]: https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths/tree/e690a79e33c6d8ee8ecaeb9480f938b378675982
