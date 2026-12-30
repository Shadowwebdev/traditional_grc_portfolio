# Step 5: Security Assessment Report (SAR)

## Assessment Overview

Following control implementation and evidence collection from Kofi Mensah's team, an independent security assessment was performed using **NIST SP 800-53A** assessment methods—combining **Examine** (reviewing configuration exports and artifacts), **Interview** (clarifying operational context with the system owner), and **Test** (validating live system behavior).

A key assessment principle applied here is that UI screenshots alone are insufficient evidence: a settings page showing `Multi-factor authentication: On` confirms a feature is enabled, but cannot reveal conditional exceptions hidden underneath.

---

## Finding F-001: Privileged MFA Bypass on Trusted Office Network

| Attribute | Details |
| :--- | :--- |
| **Finding ID** | `F-001` |
| **NIST SP 800-53 Control** | **IA-2(1)** — Multi-Factor Authentication to Privileged Accounts |
| **Severity** | **Moderate** |
| **Status** | Open |
| **System Owner** | Kofi Mensah |
| **Remediation Commitment** | Close within 30 days, followed by assessor retest |

### Observation & Evidence

#### 1. Examine — Configuration Export (`identity-config.yaml`)

Although `mfa_required` is set to `true` for both `civictrack-users` and `civictrack-admins`, line 14 defines a conditional access bypass that skips MFA for logins originating from `agency-office-network`:

```yaml
authentication:
  provider: enterprise-sso
  mfa_required: true
  allowed_methods:
    - push
    - otp
  session_timeout_minutes: 30
  applies_to:
    - civictrack-users
    - civictrack-admins
  conditional_access:
    trusted_networks:
      - agency-office-network
    skip_mfa_on_trusted_network: true
```

#### 2. Test — Live Sign-In Verification

To confirm the configuration was actively enforced in runtime behavior, a test sign-in was executed against the identity provider using a privileged account from the trusted office network:

```text
> sign in as civictrack-admin, from agency-office-network
password         accepted
network          agency-office-network, trusted
second factor    skipped
result           signed in with a password alone
```

### Severity Rationale (Why Moderate)

* **Risk:** Any compromised administrator password—or unauthorized actor already inside the agency office network—can access privileged CivicTrack functions without a second authentication factor, violating **IA-2(1)**.
* **Mitigating Context:** Exploitation is limited to sessions originating from inside the agency office network, and sign-in still requires a valid password. This narrows the attack surface compared to an internet-facing bypass, justifying a **Moderate** rather than **High** rating.

### Recommended Remediation

1. Set `skip_mfa_on_trusted_network` to `false` in `identity-config.yaml` (or exclude `civictrack-admins` from trusted-network exemptions).
2. Submit the updated configuration export and allow the assessor to retest privileged sign-in from `agency-office-network` to verify MFA is prompted.

### Assessor Review & Independence Note

During draft review, System Owner Kofi Mensah requested removing `F-001` from the Security Assessment Report on the grounds that the bypass was restricted to the office network and planned for removal in the next sprint.

* **Assessor Decision:** **Kept open in the SAR.** An assessor's role is to report objective findings alongside accurate context that sizes the risk. Deciding whether CivicTrack can operate with an open finding belongs exclusively to the Authorizing Official (Marcus Hale), who requires full visibility in the authorization package.
* **Outcome:** The office-network constraint was documented in the severity rationale, and Kofi committed to remediating the setting within 30 days for formal retesting.

### Structured Finding Specification (`sar-finding-F-001.yaml`)

```yaml
finding:
  id: F-001
  control: IA-2(1)
  severity: Moderate
  status: open
  observed: >
    skip_mfa_on_trusted_network is
    true, so administrators signing in
    from the agency office network use
    a password alone.
  how_found:
    - examine: identity provider configuration export
    - test: admin sign-in from the office network, password only
  why_moderate: >
    The bypass only works from inside
    the office network, and those
    sign-ins still need a valid
    password.
  owner: Kofi Mensah, system owner
  recommended_fix: >
    Set skip_mfa_on_trusted_network to
    false, then retest.
  review: >
    Kept open after the owner asked to
    remove it. Retest once the setting
    is changed.
```