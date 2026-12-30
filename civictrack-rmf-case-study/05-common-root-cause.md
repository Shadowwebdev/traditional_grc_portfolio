# Step 7: Continuous Monitoring & Logging Outage Root-Cause Analysis

## Overview (Week 5 Post-Authorization)

An Authority to Operate is only valid while controls continue functioning as authorized. By Week 5, **F-001** had been remediated (`skip_mfa_on_trusted_network` set to `false` on Wednesday at 15:30) and passed assessor retest. However, ongoing monitoring revealed that CivicTrack's audit event volume on the shared centralized logging platform (operated by Priya Raman's Enterprise Security team) had dropped from approximately **4,700 events/day to zero**, leaving **four days of missing audit trail**.

---

## Investigation & Root-Cause Analysis (Finding F-003)

| Attribute | Details |
| :--- | :--- |
| **Finding ID** | `F-003` |
| **Relevant NIST SP 800-53 Controls** | **AU-2** (Event Logging), **AU-5** (Response to Audit Logging Process Failures) |
| **Severity** | **Moderate** |
| **Last Audit Event Received** | Wednesday, 11:04 (38 events recorded during the 11:00 hour) |
| **Root Cause** | Shared logging ingestion token rotated at Wednesday 11:05; CivicTrack's log forwarder was not updated |
| **Accountable Owner** | Kofi Mensah (System Owner) |
| **Data Impact** | Four days of audit events permanently lost |

### Week 5 Change Correlation Timeline

Hourly event ingestion counts were correlated against all four recorded system and infrastructure changes from that week to isolate the exact trigger:

| # | Timestamp | Change Description | Team | Correlation to Outage |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Tue 16:40 | Released version 2.14 with new dashboard filters | CivicTrack Team | **Ruled out** — audit events continued normally for 18+ hours afterward |
| 2 | **Wed 11:05** | **Rotated the ingestion token for the shared logging platform** | **Enterprise Security Team** | **Root Cause** — occurred 1 minute after the last received log event (Wed 11:04) |
| 3 | Wed 15:30 | Set `skip_mfa_on_trusted_network` to `false`, closing `F-001` | CivicTrack Team | **Ruled out** — occurred more than 4 hours after logging had already stopped |
| 4 | Thu 09:00 | Resized the CivicTrack database storage | Cloud Operations | **Ruled out** — occurred nearly 22 hours after logging stopped |

---

## Control Ownership Lesson (Inherited vs. Hybrid Controls)

This incident illustrates a common real-world failure mode in cloud GRC: **inherited controls still carry system-level responsibilities**.

* **What Enterprise Security (Priya Raman's team) owns:** Operating the centralized logging platform, enforcing token hygiene (rotating ingestion credentials), and retaining ingested logs.
* **What the System Owner (Kofi Mensah's team) owns:** Maintaining CivicTrack's in-boundary log forwarder and ensuring application events reliably reach the platform.

Because sending CivicTrack's audit events into the platform is CivicTrack's control responsibility, **F-003** and its remediation were assigned to Kofi Mensah's team.

---

## Remediation & Prevention Recommendations

### Immediate Fix
* Updated CivicTrack's log forwarder to authenticate with the rotated ingestion token and verified audit events resumed flowing into the centralized logging platform.
* Documented the four-day audit gap honestly in the monitoring record—the unforwarded events cannot be recovered.

### Preventive Controls (Preventing Recurrence)
1. **Automated Ingestion Alerting (`AU-5`):** Configure a dead-man's switch alert in the centralized logging platform/SIEM to notify both Enterprise Security and CivicTrack Ops whenever event volume drops to zero for more than 15–30 minutes.
2. **Coordinated Secret Rotation:** Integrate shared logging ingestion tokens with a secrets manager (e.g., HashiCorp Vault or AWS Secrets Manager) or require a change-management overlap window (dual-token grace period) so client forwarders rotate before old tokens expire.

### Monitoring Record (`monitoring-week-5.yaml`)

```yaml
monitoring:
  week: 5 after authorization
  audit_events:
    last_received: Wed 11:04
    since: nothing
  cause: >
    Wed 11:05, rotated the ingestion
    token for the shared logging
    platform
  finding: F-003, moderate
  owner: Kofi Mensah
  fix: >
    Put CivicTrack's forwarder on the
    new token. The four days of events
    are lost.
```