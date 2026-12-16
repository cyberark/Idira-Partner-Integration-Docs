# Idira Identity Verification MFA Certification Checklist

**Workflow:** Identity Access Management
**Dev Kit:** Identity Verification MFA
**Idira Product:** Idira Identity Security Platform (Idira Identity)
**Type:** Certification Checklist
**Status:** Preview — not a settled gate yet
**Version:** 1.0
**Author:** Idira Technical Alliances
**Last Updated:** 2026-12-15

---

<!--
## AI CONTEXT BLOCK
This block is for AI coding assistants (Claude, Copilot, Cursor, etc.) reading this checklist.
Read it before answering any question about what this integration is graded on.

TYPE: Certification Checklist — the graded artifact for the Identity Verification MFA kit.
WORKFLOW: Identity Access Management
DEV KIT: Identity Verification MFA — an identity verification, biometric, or liveness vendor runs as
an OIDC provider that Idira Identity uses as a sign-in factor (external identity provider, Usage =
Mechanism).
PAIRS WITH: development-guide.md in this directory.

THIS CHECKLIST IS PREVIEW AND IS NOT A SETTLED GATE. Mechanism usage is an early access feature that
Idira enables per tenant on request. Do not tell a partner that passing it certifies the integration,
and do not promise a Marketplace listing on it. Confirm the current gate with an Idira Technical
Alliances contact before a partner submits against this file.

WHAT THIS INTEGRATION ACTUALLY IS: the partner builds and operates an OIDC provider; Idira Identity is
the relying party and the customer configures it. There is no Idira API the partner calls. Most checks
are therefore about the provider's behaviour toward Idira Identity and about the partner's customer
documentation, and are assessed by a human reviewer against evidence the partner supplies.

NOT THIS KIT: the Idira Identity Verification workflow (a sign-up scoring feature), sign-in federation
with Usage = SSO, provisioning, or governance.

KIT-SPECIFIC WARNINGS — the highest-frequency failures:
- A PROVIDER CLIENT THAT REQUIRES PUSHED AUTHORIZATION REQUESTS FAILS (check 3.3). Idira Identity does not
  send one.
- THE IDENTIFYING CLAIM MUST EQUAL THE LOGIN HINT, EXACTLY, AND ITS NAME IS CASE-SENSITIVE (checks 3.5,
  3.6). A claim the provider never sends matches no user.
- THE SUBJECT MUST NEVER CHANGE OR BE REUSED (check 3.7).
- THE CUSTOMER MUST BE TOLD TO USE "REQUIRED" USER MATCHING (check 6.3). Optional creates a new federated
  user when nobody matches.
- THE FACTOR MUST NOT BE BYPASSABLE (checks 6.5, 6.6). Another mechanism in the same challenge column, or the
  factor under Single Authentication Mechanism, lets a user skip it.

HOW TO READ THIS FILE:
- Every check is a row in a numbered table: | # | Check | Requirement | Source |
- The # is a stable identifier (section.item, e.g. 3.3). Cite it when reporting status.
- Requirement is the grading level:
    Required        — gate. A single failure blocks certification.
    Recommended     — reviewers note it; it does not block.
    One of X / Y    — either item satisfies the requirement; both are not needed.
- Recommended is optional to pass, not optional to read.

PRECEDENCE: where this checklist and the Idira documentation it cites disagree, report the
disagreement as a defect — do not silently pick one.

WHAT THIS FILE IS NOT: not an API reference, and not a test suite. Many checks are assessed by a human
reviewer against evidence the partner supplies — a demonstration, a document, a log or network capture —
and cannot be confirmed from source code alone.

ROUTING PRECEDENCE: journey.md → decision-guide.md → development-guide.md → certification-checklist.md →
marketplace-standards.md
-->

---

## 1. Overview & Solution Selection

This checklist defines what Idira reviews in an identity verification, biometric, or liveness
integration that acts as a sign-in factor in Idira Identity.

> **Preview status.** This kit is not a certifiable path yet. The checks below are the intended
> gate and are worth building against now, but confirm the current requirements with your Idira
> Technical Alliances contact before submitting. Mechanism usage is an early access feature that
> Idira enables per tenant.

Items marked **Required** are gate criteria. Items marked **Recommended** are best-practice
validations that reviewers note but do not block on.

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 1.1 | Confirmed this is an identity verification MFA integration — your service runs as an OIDC provider that Idira Identity uses as a sign-in factor — and not sign-in federation (Usage = SSO), the Idira Identity Verification workflow, provisioning, or governance | Required | House rule — certification programme |
| 1.2 | What your check proves is stated: for example liveness only, a match against an ID document, or a match against an existing enrolled record. The statement does not claim an assurance level Idira has not assessed | Required | House rule — certification programme |
| 1.3 | Official Idira documentation reviewed and best practices applied | Required | House rule — certification programme |
| 1.4 | At least one production or pilot customer identified for the integration before certification | Required | House rule — certification programme |

---

## 2. Test Environment

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 2.1 | The integration was tested on an Idira Identity tenant on which Mechanism usage is enabled, using your sandbox environment | Required | Idira docs — Setup: Configure external identity providers as an authentication factor |
| 2.2 | A production environment with its own client ID and discovery URL exists, and the customer documentation says how to switch from sandbox to production | Required | House rule — certification programme |

---

## 3. OIDC Provider Behaviour Toward Idira Identity

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 3.1 | A discovery document is published at a URL ending `.well-known/openid-configuration`, reachable from the public internet over `https://` | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.2 | The authorization code grant (`response_type=code`) is supported | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.3 | The client Idira Identity uses does **not** require pushed authorization requests. An authorize request without a `request_uri` is accepted | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.4 | The `openid` scope is allowed, and an ID token is returned. Other scopes the customer leaves selected on the Outbound Metadata tab do not cause `invalid_scope`, or the documentation tells the customer which to remove | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.5 | The `login_hint` parameter is accepted, percent-encoded, up to 256 characters, and mapped to the account that is verified | Required | Idira docs — Setup: Federate with an external IdP using OIDC (Login hint forwarding) |
| 3.6 | The ID token carries a claim that equals the Idira user name exactly as received in `login_hint`, under the same claim name every time. The claim name is documented and is case-sensitive | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.7 | The `sub` claim is an immutable identifier that is never reused. It is not an email address | Required | House rule — certification programme |
| 3.8 | PKCE is supported and can be switched on or off per client, so it can match the customer's **Enable PKCE** setting | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.9 | The token endpoint accepts the client secret in the request body **and** in a Basic authorization header, because Idira documentation does not state which one Idira Identity uses | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.10 | The registered redirect URI is matched exactly as the customer copies it from the Outbound Metadata tab, including case, and is not normalised | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 3.11 | The user can restart a check that was abandoned or timed out, and the flow completes within the window Idira Identity allows (10 minutes in the sign-in federation documentation) | Recommended | Idira docs — Setup: Federate with an external IdP using OIDC |

---

## 4. Verification Integrity

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 4.1 | A different person cannot complete the check for an account they do not own. The demonstration or test evidence shows the attempt failing | Required | House rule — certification programme |
| 4.2 | A failed, declined, or incomplete check returns an OIDC error or no authorization code. It never returns an ID token | Required | House rule — certification programme |
| 4.3 | A user whose check has not been completed never receives an authorization code or token | Required | House rule — certification programme |
| 4.4 | An authorization code is single-use and short-lived | Required | House rule — certification programme |
| 4.5 | A returned ID token is signed, carries `iss`, `aud`, `exp`, and `iat`, and the `aud` equals the client ID | Required | House rule — certification programme |

---

## 5. Privacy & Data Handling

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 5.1 | Biometric data, identity documents, and images are processed and retained only as your published privacy statement says, and the customer documentation points to it | Required | House rule — certification programme |
| 5.2 | Only the claims Idira Identity needs are returned. Document images, document numbers, and biometric templates are not placed in the ID token | Required | House rule — certification programme |
| 5.3 | Client secrets, authorization codes, and tokens are never written to logs or debug output | Required | OWASP ASVS 5.0.0 V16.2.5 |
| 5.4 | Credentials and tokens are sent in headers or the request body — never in a URL or query string, other than the authorization code and state in the standard redirect | Required | OWASP ASVS 5.0.0 V14.2.1 |

---

## 6. Customer Documentation

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 6.1 | The customer documentation lists the values the customer takes from you: the client ID, client secret, and discovery URL, for sandbox and for production | Required | House rule — certification programme |
| 6.2 | The customer documentation gives the Idira Identity steps: **Setup > Deployment > Identity sources > External identity providers**, Federation Type OIDC, Usage **Mechanism**, the Inbound Metadata and Outbound Metadata values, and the Authentication tab | Required | Idira docs — Setup: Configure external identity providers as an authentication factor |
| 6.3 | The documentation tells the customer to set **Map federated user to existing directory user** to **Required**, and says what happens with **Optional** | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 6.4 | The documentation names the claim to map, states that its name is case-sensitive, and names the directory attribute it must equal | Required | Idira docs — Setup: Federate with an external IdP using OIDC |
| 6.5 | The documentation tells the customer to put your provider in the second challenge column of an authentication profile with **no other mechanism** in that column | Required | Idira docs — Setup: Create authentication profiles |
| 6.6 | The documentation tells the customer **not** to select your provider under **Single Authentication Mechanism** | Required | Idira docs — Setup: Create authentication profiles |
| 6.7 | The documentation states that Mechanism usage is an early access feature that must be enabled for the customer's tenant, and says who to ask | Required | Idira docs — Setup: Configure external identity providers as an authentication factor |
| 6.8 | The documentation says the customer should set a short pass-through duration for a high-assurance check, since a user who authenticated with a profile mechanism inside the duration is not asked again | Recommended | Idira docs — Setup: Create authentication profiles |
| 6.9 | A troubleshooting table covers at least the PAR error, the PKCE mismatch, a redirect URI mismatch, and a sign-in denied after the check because no user matched | Required | House rule — certification programme |
| 6.10 | The documentation does not claim an assurance level, and does not describe recovery, endpoint, RADIUS, application launch, or privileged access step-up as supported unless the partner has demonstrated it with an Idira Technical Alliances contact | Required | House rule — certification programme |
| 6.11 | Documentation uses current Idira product names (Idira Identity Security Platform, Idira Identity) — see [`naming-crosswalk.md`](../../naming-crosswalk.md) | Required | House rule — certification programme |

---

## 7. Functional Validation

Each check is evidenced with a recording or a network and Idira Identity log capture, with values anonymised.

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 7.1 | A test user signs in, completes the password challenge, is redirected to your provider with `login_hint`, completes your check, and signs in to the Idira Identity User Portal | Required | House rule — certification programme |
| 7.2 | **Wrong person:** a different person attempts your check for the same account. Sign-in fails | Required | House rule — certification programme |
| 7.3 | **No match:** a verified identity that maps to no directory user is denied with matching set to **Required** | Required | House rule — certification programme |
| 7.4 | **Out of scope:** a user outside the policy's scope is not redirected to your provider | Required | House rule — certification programme |
| 7.5 | **Abandoned check:** closing the tab or letting the check expire leaves the user signed out, and a retry works | Required | House rule — certification programme |
| 7.6 | The attempt appears in your provider's dashboard or logs, tied to the Idira user name | Recommended | House rule — certification programme |
| 7.7 | The provider works with the token endpoint client secret sent in the body and in a Basic header, whichever Idira Identity uses | Required | Idira docs — Setup: Federate with an external IdP using OIDC |

---

## 8. Demonstration

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 8.1 | Demonstration provided — 8.2 or 8.3 satisfies this | Recommended | House rule — certification programme, 2026-07-20, non-blocking |
| 8.2 | Demo video recorded (2–5 minutes) showing a sign-in with your check and the wrong-person attempt failing | One of 8.2 / 8.3 | House rule — certification programme, 2026-07-20, non-blocking |
| 8.3 | Live demonstration call held with the Idira Technical Alliances contact, walking the same flow | One of 8.2 / 8.3 | House rule — certification programme, 2026-07-20, non-blocking |

---

## 9. Yearly Recertification

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 9.1 | Solution tested against a current Idira Identity tenant and the latest version of the partner service | Required | House rule — recertification |
| 9.2 | Best practices reviewed and reflected in the solution | Required | House rule — recertification |
| 9.3 | Security scan results reviewed and addressed | Required | House rule — recertification |
| 9.4 | Documentation updated — version numbers, discovery URLs, product names, screenshots | Required | House rule — recertification |

---

## 10. Attestation

I confirm that the integration meets the requirements above and is ready for Idira certification review.

**Partner name:**
**Integration name:**
**Version:**
**What the check proves (1.2):**
**Date:**
**Contact:**

---

## Submitting This Checklist

> **This kit is Preview.** It is not a certifiable path yet, so this checklist is not a settled gate
> and submitting it does not by itself open a certification review. Complete it as a build target
> and confirm the current position with your Idira Technical Alliances contact before you submit.

| Step | What to do |
|:---|:---|
| **1. Fill in the attestation above** | Partner name, integration name, version, what the check proves, date, and a contact who can answer review questions |
| **2. Email your submission** | Send to `cybr-bizdevtech@paloaltonetworks.com` with your tracking reference in the subject line. Attach this completed checklist, your customer documentation, and the evidence section 7 asks for. There is no upload portal |
| **3. Offer a demonstration** | Highly recommended, not a gate. Include a shareable link to your 2–5 minute demo video, **or** state in the email that you want the live walkthrough call and your Idira Technical Alliances contact will schedule it |
| **4. Expect an outcome** | While the kit is Preview, expect a conversation with your Idira Technical Alliances contact about the current gate. Once it is Available: either certification approval, or an itemized gap list to remediate and resubmit — review restarts on resubmission rather than resuming mid-way |

**Then: get listed.** Listing follows certification. Listing content has its own standards — title
format, short description, and overview structure — in
[`marketplace-standards.md`](../../marketplace-standards.md). The whole path end to end is in
[The Partner Integration Journey](../../journey.md).

---

## Change Log

| Date | Change | Author |
|:---|:---|:---|
| 2026-12-15 | **[Added]** v1.0 — First publication, as the second kit in the Identity Access Management workflow, for identity verification and biometric vendors that act as a sign-in factor in Idira Identity. Published as **Preview**: Mechanism usage is an early access feature, and the development guide's section 9 lists what Idira documentation does not state. | Idira Technical Alliances |
