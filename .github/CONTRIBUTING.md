# Contributing to the Cybersecurity Career Roadmap & Handbook

Thank you for helping keep this handbook accurate, up-to-date, and genuinely useful for learners aiming from Day 1 to top 0.0001% mastery. Contributions from practitioners, researchers, educators, hiring managers, and students are welcome.

---

## How You Can Contribute

1. **Propose a New Specialization:** Submit emerging roles using the role format below (open an issue with the Role Proposal template first to avoid duplicate effort).
2. **Update Tools, Certifications, or Standards:** Flag deprecated tools, retired exams, or updated frameworks (MITRE ATT&CK, OWASP, NIST, ISO, EU AI Act).
3. **Sharpen Explanations & Scenarios:** Replace vague prose with tighter technical precision or real, anonymized operational scenarios.
4. **Architecture Diagrams:** Contributions must follow the repository's unified light-notebook diagram theme and include the freshly rendered `.png`.
5. **Translations (i18n):** Translate chapters while preserving all section anchor IDs.

---

## Standard Role Contribution Format

Every role in Chapters 2 and 3 follows this exact 8-element structure plus the Elite Benchmark:

1. **Role Header & Tagline:** Section number, title, backward-compatible `<a id="...">` anchor, and a one-line operational tagline.
2. **Definition:** Plain-language explanation of day-to-day work and exact boundaries vs. adjacent roles.
3. **Why This Role Matters:** Real-world threat exposure and business impact.
4. **Core Skills Table:** Skill, Proficiency Level (Foundational / Intermediate / Advanced / Elite), and why it matters.
5. **Essential Tools Table:** Active, verified tools, primary purpose, and required skill level (zero dead/abandoned tools).
6. **Real-World Scenario:** Realistic incident, assessment, or engineering scenario grounded in recognized standards (MITRE ATT&CK v19/v20, OWASP 2025 / LLM / ASI, NIST SP 800-61 Rev. 3, NIST CSF 2.0, IEC 62443).
7. **Certification Roadmap:** Active Beginner, Intermediate, and Advanced certifications with accurate issuing bodies.
8. **Career Progression & Top 0.0001% Elite Benchmark:** Realistic career arc plus concrete mastery signals separating top practitioners from generalists.
9. **Key Takeaway:** One concise, memorable insight.

---

## Submission Workflow

1. Fork the repository.
2. Create a focused branch (e.g., `update/add-pqc-tooling`).
3. Edit the relevant files in `chapters/`, `media/`, `TRACKER.md`, `CHANGELOG.md`, or `README.md`. Record any notable additions, changes, removals, or fixes under `[Unreleased]` in `CHANGELOG.md`.
4. Verify zero broken internal links, zero missing anchors, clean Markdown tables, and zero em-dashes.
5. Open a Pull Request clearly describing what changed and citing authoritative sources for any factual/standard updates.

---

## Quality & Style Ground Rules

- **Ethical Integrity:** Offensive techniques must stay strictly framed around authorized, written-scope testing and defense validation.
- **Accuracy First:** Cite current standards and active tools/certifications. Verify retired credentials and superseded frameworks before referencing them.
- **Human, Zero-Fluff Tone:** Write cleanly and directly. Avoid robotic phrasing, filler buzzwords, or marketing hype.
- **Punctuation Rule:** Do not use em-dashes anywhere in markdown, diagrams, or code. Use hyphens, commas, colons, or parentheses instead.
