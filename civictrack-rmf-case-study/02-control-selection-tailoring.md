# Step 3 & 4: Control Selection, Tailoring & Implementation Evidence

## Step 3 — Select: Baseline & Control Tailoring

Because CivicTrack Analytics was categorized as **Moderate** under FIPS 199, control selection starts with the **NIST SP 800-53B Moderate** baseline.

### Risk-to-Control Family Mapping

Core system threats were mapped to the NIST SP 800-53 control families responsible for addressing them:

| CivicTrack Risk Scenario | Control Family | Family Purpose |
| :--- | :--- | :--- |
| Someone signs in to CivicTrack with a stolen password | **IA** — Identification and Authentication | Ensures users and administrators prove their identity before gaining access |
| Security teams need to investigate suspicious activity | **AU** — Audit and Accountability | Captures security events and audit logs to support detection and investigation |
| A vulnerability requires coordinated response actions | **IR** — Incident Response | Establishes structured procedures for handling vulnerabilities and security incidents |
| Administrators must enforce secure system settings | **CM** — Configuration Management | Maintains system components in an approved, hardened baseline state |

### Baseline Review & Tailoring Decisions

Controls from the NIST SP 800-53B Moderate baseline were reviewed against CivicTrack's AWS architecture and authorization boundary. Controls that do not apply to the system's operating environment were tailored out with documented justification:

| Control ID | Control Name | Decision | Justification / Notes |
| :--- | :--- | :---: | :--- |
| **AC-2** | Account Management | Kept | Required to govern staff and administrator account provisioning, permissions, and deprovisioning |
| **AC-17** | Remote Access | Kept | Applies to staff and administrative remote connections into the AWS-hosted platform |
| **AC-18** | Wireless Access | **Tailored Out** | CivicTrack Analytics is an AWS-hosted application and operates no wireless network of its own |
| **AU-2** | Event Logging | Kept | Required to generate audit records sent to the shared centralized logging platform |
| **CM-2** | Baseline Configuration | Kept | Required to document and maintain hardened configurations across in-boundary AWS components |

### Control Selection Specification (`control-selection.yaml`)

```yaml
control_selection:
  system: CivicTrack Analytics
  baseline: SP 800-53B Moderate
  risks:
    stolen_password_sign_in: IA
    investigating_activity: AU
    vulnerability_response: IR
    settings_drift: CM
  tailoring:
    AC-18:
      decision: tailored out
      reason: >
        CivicTrack has no wireless
        network of its own
```

---

## Step 4 — Implement: Control Evidence Requirements

During implementation, Kofi Mensah's engineering team puts in-boundary controls in place while relying on inherited services (Enterprise SSO and Centralized Logging) for shared capabilities. Rather than accepting verbal confirmation, specific technical artifacts were requested as verifiable proof of implementation:

| Control Requirement | Relevant NIST 800-53 Control(s) | Ownership | Evidence Requested |
| :--- | :--- | :--- | :--- |
| Multi-factor authentication enforced | **IA-2 / IA-2(1)** | Inherited (SSO) + In-Boundary Config | Identity provider configuration export |
| System logs captured | **AU-2 / AU-3** | Inherited (Logging) + In-Boundary Forwarder | Centralized logging platform records |
| Access privileges restricted | **AC-3 / AC-6** | In-Boundary (CivicTrack Team) | Role configurations and access control lists (ACLs) |
| Stored reports and data encrypted | **SC-28** | In-Boundary (CivicTrack Team) | Object storage and database encryption configurations |