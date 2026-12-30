# CivicTrack Analytics — NIST RMF Authorization Package

An end-to-end walkthrough of the seven-step **NIST Risk Management Framework (RMF)** for **CivicTrack Analytics**, an internal incident analytics platform hosted in AWS. Completed on 28 December 2026 in a simulated lab environment (GRC Playground) working toward a 21-day authorization decision window.

## Executive Summary

CivicTrack Analytics processes internal incident case notes, operational reports, authentication logs, file uploads, and data exports for internal incident staff. This case study documents the full authorization lifecycle—from defining the system boundary and FIPS 199 **Moderate** impact categorization to selecting and tailoring the **NIST SP 800-53B Moderate** baseline, validating an MFA bypass finding (`F-001`), issuing a conditional **Authority to Operate (ATO)**, diagnosing a four-day continuous monitoring logging outage, and managing a post-launch critical vulnerability (`F-004`) through a POA&M, interim mitigation, and formal risk acceptance.

## Key Stakeholders

| Name | Role | Responsibility |
| :--- | :--- | :--- |
| **Kofi Mensah** | System Owner | Leads the incident analytics team; owns system delivery, control implementation, and POA&M remediation |
| **Marcus Hale** | Authorizing Official (Deputy CIO) | Reviews residual risk and holds formal authority to sign the ATO and approve risk acceptance |
| **Priya Raman** | Enterprise Security | Leads the team operating the shared centralized logging platform inherited by CivicTrack |

## System Architecture & Authorization Boundary

Everything inside the authorization boundary is Kofi's team's responsibility to secure, document, and prove. Shared enterprise services are inherited, and external interconnections are documented and protected at the boundary interface.

```mermaid
flowchart LR
    Staff["Staff Browser<br/>(Incident Team)"] --> WebApp

    subgraph InBoundary ["In-Boundary (CivicTrack Team — AWS)"]
        WebApp["CivicTrack Web Application<br/>(case notes, dashboards)"]
        AppServer["Application Server"]
        DB["Database<br/>(case notes)"]
        Storage["Object Storage<br/>(uploaded files)"]
        Admin["Admin Access Node"]

        WebApp --> AppServer
        AppServer --> DB
        AppServer --> Storage
        Admin --> AppServer
    end

    subgraph Inherited ["Inherited (Shared Enterprise Services)"]
        SSO["Enterprise SSO<br/>(Identity Provider)"]
        Logs["Centralized Logging<br/>(Priya Raman's Team)"]
    end

    subgraph External ["External Systems"]
        ExtReport["External Reporting Tool"]
    end

WebApp -.->|Authentication| SSO
    AppServer -.->|Audit Logs| Logs
    AppServer -.->|Data Exchange| ExtReport
```

### Boundary Specification (`civictrack-boundary.yaml`)

```yaml
system_boundary:
  system_name: CivicTrack Analytics
  in_boundary:
    - web_app
    - application_server
    - database
    - object_storage
    - admin_access_node
  inherited:
    - enterprise_sso
    - centralized_logging
  external:
    - external_reporting_tool
```

## Package Contents (7-Step RMF Lifecycle)

| RMF Step | Package Artifact | Key Outcome |
| :--- | :--- | :--- |
| **1. Prepare & 2. Categorize** | [01-boundary-and-fips199.md](./01-boundary-and-fips199.md) | Scoped 8 components (5 in-boundary, 2 inherited, 1 external) and categorized system as **Moderate** (C: Moderate, I: Moderate, A: Moderate) |
| **3. Select & 4. Implement** | [02-control-selection-tailoring.md](./02-control-selection-tailoring.md) | Selected NIST SP 800-53B Moderate baseline, tailored out `AC-18` (Wireless Access), and defined verifiable control evidence |
| **5. Assess** | [03-security-assessment-report.md](./03-security-assessment-report.md) | Identified and live-tested an admin MFA bypass (`skip_mfa_on_trusted_network: true`) documented as **F-001** |
| **6. Authorize** | [04-poam-and-ato-decision.md](./04-poam-and-ato-decision.md) | Recommended and documented conditional ATO signed on the 21st, POA&M tracking, and **F-004** risk acceptance package |
| **7. Monitor** | [05-conmon-root-cause.md](05-common-root-cause.md) | Root-cause analysis of a 4-day audit log outage caused by an unpropagated logging token rotation |

## Bridging to GRC Engineering (How I Would Automate This)

Traditional RMF establishes governance and accountability, while GRC Engineering prevents control drift before an assessment catches it:

* **Preventing F-001 pre-deployment:** A Policy-as-Code rule (Rego/Conftest) running in CI/CD against `identity-config.yaml` would fail any pull request setting `skip_mfa_on_trusted_network: true`, blocking the MFA bypass before merge.
* **Catching the logging outage in minutes, not days:** Automated log-ingestion heartbeat alerts (dead-man's switch) in the centralized logging platform/SIEM would trigger immediately after the 11:05 token rotation stopped log delivery.
* **Continuous boundary validation:** Tracking infrastructure-as-code definitions against `civictrack-boundary.yaml` helps catch shadow resources deployed outside Marcus's signed authorization boundary.

---

*Disclaimer: CivicTrack Analytics, its stakeholders, and its findings are part of a simulated GRC Playground exercise and do not represent a live agency or production AWS environment.*

