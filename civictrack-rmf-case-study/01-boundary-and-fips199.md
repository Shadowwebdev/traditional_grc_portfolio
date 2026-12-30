# Step 1 & 2: System Preparation, Boundary & FIPS 199 Categorization

## System Overview

| Field | Details |
| :--- | :--- |
| **System Name** | CivicTrack Analytics |
| **Purpose** | Internal incident analytics platform for internal staff |
| **Hosting Environment** | Amazon Web Services (AWS) |
| **System Owner** | Kofi Mensah |
| **Authorizing Official (AO)** | Marcus Hale |
`| **Enterprise Security (Shared Logging)** | Priya Raman |`[cite: 10].
| **Overall Impact Level** | **Moderate** (FIPS 199 High-Water Mark) |

---

## Step 1 — Prepare: Authorization Boundary

Defining the authorization boundary separates components the system owner must directly secure and assess from enterprise services inherited from other teams and external systems managed outside the boundary.

| Component | Boundary Classification | Security & Control Responsibility |
| :--- | :--- | :--- |
| CivicTrack Web Application | In-Boundary (System) | Managed and secured directly by the CivicTrack team |
| Application Server | In-Boundary (System) | Managed and secured directly by the CivicTrack team |
| Database | In-Boundary (System) | Managed and secured directly by the CivicTrack team |
| Object Storage | In-Boundary (System) | Managed and secured directly by the CivicTrack team |
| Admin Access Node | In-Boundary (System) | Managed and secured directly by the CivicTrack team |
| Identity Provider (SSO) | Inherited | Shared enterprise service; baseline controls inherited, system-side integration configured by CivicTrack |
| Logging Platform | Inherited | Shared enterprise service; log ingestion and retention inherited, forwarding configured by CivicTrack |
| External Reporting Tool | External | Outside authorization boundary; data exchange governed at the boundary interface |

---

## Step 2 — Categorize: FIPS 199 Security Categorization

CivicTrack Analytics was categorized by evaluating each of its five information types across Confidentiality, Integrity, and Availability (CIA), then applying the FIPS 199 high-water mark to determine the system's overall impact level.

### Information Type Impact Breakdown

| Information Type | Confidentiality | Integrity | Availability |
| :--- | :---: | :---: | :---: |
| **Case notes** | Moderate | Moderate | Moderate |
| **Ops reports** | Low | Moderate | Moderate |
| **Auth logs** | Moderate | Moderate | Low |
| **Uploads** | Low | Moderate | Low |
| **Exports** | Moderate | Low | Low |
| **System High-Water Mark** | **Moderate** | **Moderate** | **Moderate** |

### Adverse Event Impact Scenarios

| Security Objective | Example Scenario | High-Water Mark | Rationale |
| :--- | :--- | :---: | :--- |
| **Confidentiality** | Unauthorized disclosure (leak) of internal case notes | **Moderate** | Exposing sensitive incident records, auth logs, or exports could have a serious adverse effect on operations and stakeholder trust. |
| **Integrity** | Unauthorized, silent modification of weekly operational reports | **Moderate** | Undetected tampering with reports, case notes, uploads, or auth logs corrupts operational decisions and audit reliability. |
| **Availability** | System outage during an active incident response | **Moderate** | Losing access to case notes and operational reports mid-response degrades coordination and delays incident handling. |

### Overall Categorization

* **Security Categorization Tuple:** `SC CivicTrack = {(confidentiality, Moderate), (integrity, Moderate), (availability, Moderate)}`
* **Overall System Impact:** **Moderate**

Under FIPS 199, the highest impact rating across Confidentiality, Integrity, and Availability sets the system's overall categorization. Because all three objectives reach **Moderate** (and none reach **High**), CivicTrack Analytics requires the **NIST SP 800-53B Moderate** control baseline in Step 3.