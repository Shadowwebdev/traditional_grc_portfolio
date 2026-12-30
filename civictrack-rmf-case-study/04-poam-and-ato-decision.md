# Step 6: Plan of Action & Milestones (POA&M), Conditional ATO & Risk Acceptance

## Master POA&M Tracker (NIST SP 800-53 CA-5)

This Plan of Action and Milestones tracks all weaknesses identified across CivicTrack Analytics' pre-launch assessment and post-launch continuous monitoring phases, assigning a single accountable owner and target remediation window to each finding.

| Finding ID | Control ID | Weakness Description | Severity | Interim Mitigation | Owner | Remediation Due | Status (End of Week 6) |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **F-001** | **IA-2(1)** | `skip_mfa_on_trusted_network: true` allowed admins on the office network to sign in with password alone | Moderate | Restricted to agency office network; valid password still required | Kofi Mensah | Within 30 days of ATO | **Closed** (fixed Wed 15:30, Week 5; retest passed) |
| **F-002** | **CM-2** | Baseline configurations not yet documented for every in-boundary component | Moderate | Existing hardened configs in place pending formal documentation | Kofi Mensah | Within 90 days of ATO | **Open** (tracked under ATO conditions) |
| **F-003** | **AU-2 / AU-5** | CivicTrack log forwarder stopped sending audit events after shared logging token rotation (4 days of logs lost) | Moderate | N/A — outage diagnosed and forwarder token updated | Kofi Mensah | Immediate (Week 5) | **Remediated** (forwarder updated to new token) |
| **F-004** | **SI-2 / RA-5** | Critical vulnerability detected in CivicTrack's reporting framework (exceeds 15-day critical SLA) | **Critical** | Export feature disabled until framework upgrade is deployed | Kofi Mensah | 3 weeks (Week 6 POA&M) | **Open** (pending AO temporary risk acceptance) |

---

## Step 6 — Authorize: Conditional ATO Decision

Four days before the target authorization date (the 21st), the Security Assessment Report (SAR) and initial POA&M (`F-001` and `F-002`) were presented to Authorizing Official **Marcus Hale** (Deputy CIO).

### Executive Briefing Q&A (Evidence-Backed)

| AO Question (Marcus Hale) | Evidence Referenced | Assessor Response |
| :--- | :--- | :--- |
| *"Before I read the detail: is anything open that's critical?"* | Initial POA&M (`F-001`, `F-002`) | Nothing critical. Both open findings are Moderate, and both have a named owner (Kofi Mensah) and firm due dates (30 days and 90 days). |
| *"The MFA bypass is the one that worries me. How exposed are we until it's closed?"* | SAR Finding `F-001` | Exposure is limited to sign-ins originating inside the agency office network, and accounts still require a valid password—supporting the Moderate severity rating. |
| *"So what do you recommend, and why?"* | Full Authorization Package | Recommend **Authority to Operate (ATO) with conditions** requiring both findings to close on their POA&M dates, as residual risk is Moderate with near-term remediation commitments. |

### Signed Authorization Decision

* **Decision:** **Authority to Operate (ATO) with Conditions**
* **Authorizing Official:** Marcus Hale, Deputy CIO
* **Signed:** The 21st
* **Binding Conditions:**
  1. Close **F-001** (MFA trusted-network bypass) within **30 days** and pass assessor retest.
  2. Close **F-002** (undocumented baseline configurations) within **90 days**.
  3. Escalate immediately to the Authorizing Official if either POA&M date slips.

### Authorization Record (`authorization-decision.yaml`)

```yaml
authorization_decision:
  system: CivicTrack Analytics
  recommendation: >
    Authorize to operate, with
    conditions to close the two
    findings on their POA&M dates
  rationale: >
    The risks are moderate and would
    be closed soon
  residual_risk: Moderate
  open_findings:
    - F-001 MFA trusted-network bypass, due in 30 days
    - F-002 baseline config not documented, due in 90 days
  reviewer: Marcus Hale, Authorizing Official
  decision: ATO with conditions, signed the 21st
```

---

## Week 6 Escalation: Critical Vulnerability F-004 & Risk Acceptance Memo

Six weeks post-authorization, a vulnerability scan detected a **Critical** vulnerability (`F-004`) inside CivicTrack's reporting framework.

* **Policy Conflict:** Agency policy mandates remediation of Critical vulnerabilities within **15 days**, but the patched framework requires an upgrade that Kofi Mensah's team estimates will take **three weeks (21 days)**.
* **Governance Principle:** Because remediation exceeds agency SLA, neither the engineering team nor the assessor can unilaterally accept the policy exception. A structured risk package was escalated to Marcus Hale.

### Three-Part Escalation Package

1. **Formal POA&M Entry:** Open `F-004` under Kofi Mensah with a three-week remediation deadline.
2. **Compensating Control (Interim Mitigation):** Switch off the vulnerable export feature immediately until the framework upgrade is deployed.
3. **Temporary Risk Acceptance Request:** Ask Marcus Hale, as Authorizing Official, to formally accept the reduced residual risk for the three-week upgrade window.

### Options Explicitly Rejected

* **Doing nothing until the upgrade is ready:** Violates agency SLA and leaves a Critical vulnerability untracked and unmitigated.
* **Withdrawing the ATO immediately:** Disproportionate operational disruption when disabling the export feature neutralizes the vulnerable code path.
* **Marking F-004 as a false positive until exploited:** Unacceptable risk practice; confirmed vulnerability findings cannot be dismissed without technical proof that the system is not affected.

### Decision Memo (`memo-F-004.txt`)

```text
to: Marcus Hale, Authorizing Official
re: F-004, critical, reporting framework
facts:
  - policy fixes criticals in 15 days
  - the upgrade takes three weeks
  - the export feature can be switched off
recommend:
  - poam_entry: F-004, owner Kofi Mensah, due in three weeks
  - meanwhile: export feature switched off
  - ask: Marcus accepts the risk until the upgrade
```