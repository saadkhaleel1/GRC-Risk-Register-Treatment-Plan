# Executive Summary — Risk Register (Fictional Healthcare Clinic)

**Organization:** Riverbend Family Clinic (Fictional)  
**Purpose:** Summarize the most material cybersecurity and compliance risks and recommended treatments.

## Key Risks Identified
- **Identity compromise** (phishing, password spraying, password reuse) leading to account takeover.
- **Ransomware impact** enabled by endpoint patch/coverage gaps and insufficient recovery validation.
- **Limited monitoring** from fragmented logs and lack of correlation/triage workflow.
- **Third‑party exposure** due to limited vendor assurance and inconsistent security requirements.

## Priority Recommendations (60–90 days)
1. **Strengthen identity controls:** enforce MFA + Conditional Access; measure awareness with training and phishing simulations.
2. **Centralize monitoring:** implement a SIEM (Microsoft Sentinel) with prioritized connectors, baseline detections, and triage runbook.
3. **Improve resilience:** define patch SLAs and perform regular backup restore testing with documented RTO/RPO targets.
4. **Increase vendor assurance:** implement vendor risk assessments and require evidence (e.g., SOC 2) and incident-notification SLAs.

## Expected Outcomes
These actions reduce the likelihood of account takeover, improve detection and response speed, strengthen recovery capabilities, and improve audit readiness for healthcare compliance expectations.
