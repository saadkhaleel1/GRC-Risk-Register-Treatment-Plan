# Risk Treatment Plan (Accept / Mitigate / Transfer / Avoid)

This document summarizes treatment decisions for Riverbend Family Clinic (fictional).

## Treatment Options
- **Accept:** Monitor the risk; no immediate changes (often due to constraints).  
- **Mitigate:** Reduce likelihood and/or impact with controls.  
- **Transfer:** Shift risk via contract/insurance/outsourcing (risk remains but responsibility shifts).  
- **Avoid:** Stop the activity creating the risk (often not feasible for core clinic functions).  

## Treatment Plan — Priority Risks
### RB-R001 — Phishing-driven credential compromise (High/Critical)
**Option:** Mitigate  
**Plan:** Enforce MFA + Conditional Access, implement phishing simulation and training, monitor risky sign-ins and lockouts.

### RB-R003 — Centralized logging and monitoring gap (High)
**Option:** Mitigate  
**Plan:** Implement Microsoft Sentinel SIEM, onboard prioritized log sources, deploy baseline detections, publish triage runbook, track SIEM outcome metrics.

### RB-R002 — Ransomware via endpoints (High)
**Option:** Mitigate  
**Plan:** Standardize patch SLAs, ensure EDR coverage, validate backups with restore testing, conduct incident response tabletop exercise.

### RB-R004 — Vendor oversight gaps (Medium/High)
**Option:** Mitigate/Transfer  
**Plan:** Establish vendor risk questionnaire and annual reassessment, require SOC 2 evidence, add incident-notification SLAs and access controls in contracts.

## Governance
Owners will report progress monthly and re-score risks after major controls are implemented.
