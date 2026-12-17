# Idira Identity Verification Certification Checklist

**Workflow:** Identity Access Management
**Dev Kit:** Identity Verification
**Idira Product:** Idira Identity Security Platform (Idira Identity)
**Type:** Certification Checklist
**Status:** Available
**Version:** 2.1
**Author:** Idira Technical Alliances
**Last Updated:** 2026-12-17

---

<!--
## AI CONTEXT BLOCK
This block is for AI coding assistants (Claude, Copilot, Cursor, etc.) reading this checklist.
Read it before answering any question about what this integration is graded on.

TYPE: Certification Checklist — the graded artifact for the Identity Verification kit.
WORKFLOW: Identity Access Management
DEV KIT: Identity Verification — an identity verification, biometric, or liveness vendor runs as an OIDC
provider that Idira Identity uses as a sign-in factor (external identity provider, Usage = Mechanism).
PAIRS WITH: development-guide.md in this directory. The customer documentation the partner writes starts
from documentation-template.md in this directory.

THIS CHECKLIST IS AVAILABLE. Mechanism usage is an early access feature that Idira enables per tenant
on request, so a partner must have it enabled on their test tenant before they can build or be tested.

WHAT THIS INTEGRATION ACTUALLY IS: the partner builds and operates an OIDC provider; Idira Identity is
the relying party and the customer configures it. There is no Idira API the partner calls. Most checks
are therefore about the provider's behaviour toward Idira Identity and about the partner's customer
documentation, and are assessed by a human reviewer against evidence the partner supplies.

NOT THIS KIT: the Idira Identity Verification workflow (a sign-up scoring feature), sign-in federation
with Usage = SSO, provisioning, or governance.

KIT-SPECIFIC WARNINGS — the highest-frequency failures:
- A PROVIDER CLIENT THAT REQUIRES PUSHED AUTHORIZATION REQUESTS FAILS (check 2.2). Idira Identity does not
  send one.
- THE IDENTIFYING CLAIM MUST EQUAL THE LOGIN HINT, EXACTLY, AND ITS NAME IS CASE-SENSITIVE (checks 2.4, 2.5).
  A claim the provider never sends matches no user.
- THE SUBJECT MUST NEVER CHANGE OR BE REUSED (check 2.5).
- THE CUSTOMER MUST BE TOLD TO USE "REQUIRED" USER MATCHING (check 5.3). Optional creates a new federated
  user when nobody matches.
- THE FACTOR MUST NOT BE BYPASSABLE (check 5.4). Another mechanism in the same challenge column, or the
  factor under Single Authentication Mechanism, lets a user skip it.

HOW TO READ THIS FILE:
- Every check is a row in a numbered table: | # | Check | Requirement | Source |
- The # is a stable identifier (section.item, e.g. 2.2). Cite it when reporting status.
- Requirement is the grading level:
    Required        — gate. A single failure blocks certification.
    Recommended     — reviewers note it; it does not block.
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

> **The short version.** A reviewer checks six things:
> 1. Your provider works with Idira Identity as it is: no pushed authorization requests, `login_hint` in, a matching claim out (section 2).
> 2. A different person cannot pass your check for someone else's account (3.1, 6.2).
> 3. A user who fails or abandons your check never receives a code or token (3.2).
> 4. Your customer documentation tells the customer to use **Required** matching and to keep your provider out of any bypass (5.3, 5.4). The [documentation template](documentation-template.md) already does.
> 5. You supply evidence for the five tests in section 6.
> 6. You state what your check proves, and nothing more (1.1, 5.7).

> **Prerequisite.** Mechanism usage for external identity providers is an early access feature that
> Idira enables per tenant on request. Ask your Idira Technical Alliances contact to enable it on your
> test tenant before you build.

Items marked **Required** are gate criteria. Items marked **Recommended** are best-practice
validations that reviewers note but do not block on.

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 1.1 | This is an identity verification MFA integration: your service runs as an OIDC provider that Idira Identity uses as a sign-in factor. It is not sign-in federation (Usage = SSO), the Idira Identity Verification workflow, provisioning, or governance. You state what your check proves (liveness only, a match against an ID document, or a match against an enrolled record) without claiming an assurance level Idira has not assessed | Required | House rule — certification programme |
| 1.2 | Tested on an Idira Identity tenant with Mechanism usage enabled, against your sandbox. A production environment with its own client ID and discovery URL exists | Required | [docs: Configure external identity providers as an authentication factor](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/enable-ext-idp/) |
| 1.3 | At least one production or pilot customer identified before certification | Required | House rule — certification programme |

---

## 2. OIDC Provider Behaviour Toward Idira Identity

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 2.1 | A discovery document is published at a URL ending `.well-known/openid-configuration`, reachable from the public internet over `https://` | Required | [docs: Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/); [docs: Troubleshoot external identity provider federation](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/troubleshoot-external-idp-federation/) |
| 2.2 | The authorization code grant (`response_type=code`) is supported. The client Idira Identity uses does **not** require pushed authorization requests, so an authorize request without a `request_uri` is accepted. PKCE is supported and can be switched on or off per client to match the customer's **Enable PKCE** setting | Required | [docs: Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/); House rule — certification programme, pushed authorization requests: Idira documentation does not describe them, and a client that required them rejected the request in a sandbox test |
| 2.3 | The `openid` scope is allowed and an ID token is returned. Other scopes the customer leaves selected on the Outbound Metadata tab do not cause `invalid_scope`, or your documentation tells the customer which to remove | Required | [docs: Troubleshoot external identity provider federation](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/troubleshoot-external-idp-federation/) |
| 2.4 | The `login_hint` parameter is accepted, percent-encoded, up to 256 characters, and mapped to the account that is verified | Required | [docs: Federate with an external IdP using OIDC, Login hint forwarding](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/#Loginhintforwarding) |
| 2.5 | The ID token carries a claim that equals the Idira user name exactly as received in `login_hint`, under the same claim name every time. The claim name is documented and is case-sensitive. The `sub` claim is an immutable identifier that is never reused and is not an email address | Required | [docs: Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/); [docs: Troubleshoot external identity provider federation](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/troubleshoot-external-idp-federation/) |
| 2.6 | The token endpoint accepts the client secret in the request body **and** in a Basic authorization header, because Idira documentation does not state which one Idira Identity uses | Required | House rule — certification programme, because Idira documentation does not state which one Idira Identity uses |
| 2.7 | The registered redirect URI is matched exactly as the customer copies it from the Outbound Metadata tab, including case. It is not normalised | Required | [docs: Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/) |

---

## 3. Verification Integrity

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 3.1 | A different person cannot complete the check for an account they do not own | Required | House rule — certification programme |
| 3.2 | A failed, declined, abandoned, or incomplete check returns an OIDC error or no authorization code. It never returns an ID token | Required | House rule — certification programme |
| 3.3 | An authorization code is single-use and short-lived | Required | House rule — certification programme |
| 3.4 | A returned ID token is signed and carries `iss`, `aud`, `exp`, and `iat`. The `aud` equals the client ID | Required | House rule — certification programme |

---

## 4. Privacy & Data Handling

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 4.1 | Biometric data, identity documents, and images are processed and retained only as your published privacy statement says, and the customer documentation points to it. Document images, document numbers, and biometric templates are not placed in the ID token | Required | House rule — certification programme |
| 4.2 | Client secrets, authorization codes, and tokens are never written to logs or debug output, and credentials and tokens are never sent in a URL or query string (the authorization code and state in the standard redirect excepted) | Required | OWASP ASVS 5.0.0 V16.2.5; OWASP ASVS 5.0.0 V14.2.1 |

---

## 5. Customer Documentation

Start from the [documentation template](documentation-template.md). It covers every row in this section.

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 5.1 | The documentation lists the values the customer takes from you (client ID, client secret, discovery URL) for sandbox and for production, and says how to switch from one to the other | Required | House rule — certification programme |
| 5.2 | The documentation gives the Idira Identity steps: **Setup > Deployment > Identity sources > External identity providers**, Federation Type OIDC, Usage **Mechanism**, the Inbound Metadata and Outbound Metadata values, and the Authentication tab | Required | [docs: Configure external identity providers as an authentication factor](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/enable-ext-idp/) |
| 5.3 | The documentation tells the customer to set **Map federated user to existing directory user** to **Required** and says what happens with **Optional**. It names the claim to map, states that its name is case-sensitive, and names the directory attribute it must equal | Required | [docs: Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/) |
| 5.4 | The documentation tells the customer to put your provider in the second challenge column of an authentication profile with **no other mechanism** in that column, and **not** to select it under **Single Authentication Mechanism** | Required | [docs: Create authentication profiles](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/authprofilescreate/) |
| 5.5 | The documentation states that Mechanism usage is an early access feature that must be enabled for the customer's tenant, and says who to ask | Required | [docs: Configure external identity providers as an authentication factor](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/enable-ext-idp/) |
| 5.6 | A troubleshooting table covers at least the PAR error, the PKCE mismatch, a redirect URI mismatch, and a sign-in denied after the check because no user matched | Required | House rule — certification programme |
| 5.7 | The documentation uses current Idira product names (see [`naming-crosswalk.md`](../../naming-crosswalk.md)). It does not claim an assurance level, and does not describe recovery, endpoint, RADIUS, application launch, or privileged access step-up as supported unless you have demonstrated it with an Idira Technical Alliances contact | Required | House rule — certification programme |
| 5.8 | The documentation says the customer should set a short pass-through duration for a high-assurance check, since a user who authenticated with a profile mechanism inside the duration is not asked again | Recommended | [docs: Create authentication profiles](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/authprofilescreate/) |

---

## 6. Functional Validation

Evidence each test with a recording, or a network and Idira Identity log capture, with values anonymised.

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 6.1 | **Sign-in works:** a test user signs in, completes the password challenge, is redirected to your provider with `login_hint`, completes your check, and reaches the Idira Identity User Portal | Required | House rule — certification programme |
| 6.2 | **Wrong person:** a different person attempts your check for the same account. Sign-in fails | Required | House rule — certification programme |
| 6.3 | **No match:** a verified identity that maps to no directory user is denied, with matching set to **Required** | Required | House rule — certification programme |
| 6.4 | **Out of scope:** a user outside the policy's scope is not redirected to your provider | Required | House rule — certification programme |
| 6.5 | **Abandoned check:** closing the tab or letting the check expire leaves the user signed out, and a retry works | Required | House rule — certification programme |

---

## 7. Demonstration

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 7.1 | A demonstration is provided: either a 2–5 minute video, or a live call with your Idira Technical Alliances contact. It shows a sign-in with your check and the wrong-person attempt failing | Recommended | House rule — certification programme, 2026-07-20, non-blocking |

---

## 8. Yearly Recertification

| # | Check | Requirement | Source |
|:--|:------|:------------|:-------|
| 8.1 | The solution is tested against a current Idira Identity tenant and the latest version of your service, and the documentation is updated: version numbers, discovery URLs, product names, screenshots | Required | House rule — recertification |
| 8.2 | Security scan results are reviewed and addressed | Required | House rule — recertification |

---

## 9. Attestation

I confirm that the integration meets the requirements above and is ready for Idira certification review.

**Partner name:**
**Integration name:**
**Version:**
**What the check proves (1.1):**
**Date:**
**Contact:**

---

## Submitting This Checklist

| Step | What to do |
|:---|:---|
| **1. Fill in the attestation above** | Partner name, integration name, version, what the check proves, date, and a contact who can answer review questions |
| **2. Email your submission** | Send to `cybr-bizdevtech@paloaltonetworks.com` with your tracking reference in the subject line. Attach this completed checklist, your customer documentation, and the evidence section 6 asks for. There is no upload portal |
| **3. Offer a demonstration** | Highly recommended, not a gate. Include a shareable link to your 2–5 minute demo video, **or** state in the email that you want the live walkthrough call and your Idira Technical Alliances contact will schedule it |
| **4. Expect an outcome** | Either certification approval, or an itemized gap list to remediate and resubmit — review restarts on resubmission rather than resuming mid-way |

**Then: get listed.** Listing follows certification. Listing content has its own standards — title
format, short description, and overview structure — in
[`marketplace-standards.md`](../../marketplace-standards.md). The whole path end to end is in
[The Partner Integration Journey](../../journey.md).

---

## Change Log

| Date | Change | Author |
|:---|:---|:---|
| 2026-12-17 | **[Fixed]** v2.1 — Source cells now link the Idira documentation page behind each check. Three rows are re-sourced to say what backs them: 2.2 (pushed authorization requests) and 2.6 (token endpoint authentication) rest on a house rule and a sandbox observation, because the documentation does not state either, and 2.3 and 2.5 cite the troubleshooting page that states the `openid` scope, the login-name claim order and the mandatory `sub`. No check was added, removed or renumbered. | Idira Technical Alliances |
| 2026-12-17 | **[Restructured]** v2.0 — The checklist is shorter: 51 checks became 32. Related checks are merged, the duplicated token-endpoint test and logging rows are folded into one each, and four low-signal checks are dropped (a generic documentation-review check, a generic best-practice recertification check, and two Recommended checks on timing and provider logs). It opens with a six-point summary and points to the new [documentation template](documentation-template.md). Check numbers changed, so cite checks by their v2.0 number. The kit is named **Identity Verification**. No requirement was added. | Idira Technical Alliances |
| 2026-12-16 | **[Updated]** v1.1 — The checklist is **Available** and is a certification gate. Mechanism usage remains an early access feature enabled per tenant on request. | Idira Technical Alliances |
| 2026-12-15 | **[Added]** v1.0 — First publication, as the second kit in the Identity Access Management workflow, for identity verification and biometric vendors that act as a sign-in factor in Idira Identity. Published as **Preview**: Mechanism usage is an early access feature, and the development guide's section 9 lists what Idira documentation does not state. | Idira Technical Alliances |
