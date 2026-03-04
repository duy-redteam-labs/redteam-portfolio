# Red Team Portfolio (Lab / CTF Only)

This organization contains a structured 2-month learning portfolio across red teaming fundamentals, OSINT automation, web security tooling, AD labs, detection engineering, and professional reporting.

## Scope & Ethics
- All work is **lab/CTF/demo only**.
- No real-world targets.
- No credential harvesting; all evidence/logs are sanitized.

## Projects

- **[redteam-lab-foundation](https://github.com/duy-redteam-labs/redteam-lab-foundation)** — Mini-corp lab (VMs, segmentation, snapshots) + centralized logging + runbook
- **[osint-exposure-pipeline](https://github.com/duy-redteam-labs/osint-exposure-pipeline)** — OSINT automation pipeline (collect → normalize → score) + exposure report template
- **[mini-vuln-scanner](https://github.com/duy-redteam-labs/mini-vuln-scanner)** — Lab-safe web scanner CLI (headers, CSRF heuristics, basic XSS/SQLi) + HTML/JSON report + tests
- **[password-security-lab](https://github.com/duy-redteam-labs/password-security-lab)** — Password hashing benchmark (MD5 vs BCrypt vs Argon2) + secure storage demo + policy recommendations
- **[ad-lab-build-guide](https://github.com/duy-redteam-labs/ad-lab-build-guide)** — Active Directory lab build guide (DC, domain-joined clients, users/groups, GPO baseline, shares) + misconfigs & fixes
- **[ad-attack-path-mapping](https://github.com/duy-redteam-labs/ad-attack-path-mapping)** — Privilege/permission graph + attack-path mapping (safe, logic-based) + prioritized hardening checklist
- **[phishing-sim-training](https://github.com/duy-redteam-labs/phishing-sim-training)** — Benign phishing-awareness simulation (no credential capture) + landing page + metrics dashboard + tabletop flow
- **[detection-engineering-lab](https://github.com/duy-redteam-labs/detection-engineering-lab)** — Detection engineering in lab (Sysmon/Event logs) + rules (Sigma/KQL/SPL) + test cases + tuning report
- **[e2e-engagement-report](https://github.com/duy-redteam-labs/e2e-engagement-report)** — End-to-end lab/CTF engagement + professional pentest-style report + evidence appendix + engagement diary
- **[redteam-infra-iac](https://github.com/duy-redteam-labs/redteam-infra-iac)** — Reusable lab infrastructure (IaC) + automation + CI checks + internal threat model & risk register

## How to navigate
- Each repo includes: README, SCOPE.md, docs/ (reports/diagrams), and scripts/ or iac/.
- Key artifacts will be placed under docs/reports/ and docs/diagrams/.

