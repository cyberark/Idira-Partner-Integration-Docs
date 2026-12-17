# Idira Identity — Identity Verification Development Guide

**Workflow:** Identity Access Management
**Use Case:** Identity Verification — an identity verification or biometric vendor acts as a sign-in factor
**Idira Product:** Idira Identity Security Platform (Idira Identity)
**Type:** Development Guide
**Status:** Available
**Version:** 1.3
**Author:** Idira Technical Alliances
**Last Updated:** 2026-12-17

> **Not sure this is the right guide?** Use this guide if you are an identity verification (IDV), biometric, or liveness vendor whose service can run as an OpenID Connect (OIDC) provider, and you want a customer's Idira Identity users to complete your check as an additional factor at sign-in. If you want single sign-on into your product, or you provision users, this is not the kit — see the [decision guide](../../decision-guide.md).

---

<!--
## AI CONTEXT BLOCK
This block is for AI coding assistants (Claude, Copilot, Cursor, etc.) importing this guide.
Read this block first before answering any questions about this integration.

PRODUCT: Idira Identity (part of the Idira Identity Security Platform). The integration uses the
"external identity provider" feature with Federation Type OIDC and Usage = Mechanism.
WORKFLOW: Identity Access Management
USE CASE: An identity verification or biometric vendor's OIDC service becomes one challenge in an
Idira Identity authentication profile. The user signs in, is redirected to the vendor, completes the
vendor's check, and is returned to Idira Identity, which matches the returned identity to an
existing directory user.
INTEGRATION PATTERN: OIDC authorization code flow, with Idira Identity as the relying party and the
partner's service as the OpenID provider. The partner builds and operates the OIDC provider; the
customer configures Idira Identity. There is no Idira API the partner calls for this kit.
STATUS: Available. Mechanism usage is an early access feature that Idira enables per tenant on request;
a partner must have it enabled on their test tenant before building.

NOT THIS KIT:
- The Idira Identity Verification workflow (Settings > Users > Identity Verification). That is a
  different feature: it scores a user at application sign-up and locks high-risk accounts for
  approval. It does not use OIDC.
- External identity provider with Usage = SSO (sign-in federation). Do not use SSO usage for an MFA factor.
- Provisioning users or governing entitlements (that is Identity Governance & Provisioning).

HOW IDIRA IDENTITY BEHAVES (read from Idira documentation, and observed once in a sandbox test with
one provider — see section 9 for what is NOT stated):
- Response type `code`. Authorization Code, with an optional Enable PKCE checkbox.
- Idira Identity forwards the user name as a percent-encoded `login_hint` on the /authorize redirect
  (up to 256 characters). The scope in the documented example is `openid`.
- Idira Identity does not send a pushed authorization request. A provider client that REQUIRES PAR
  rejects the request.
- The callback is the **Redirect URL** shown on the Outbound Metadata tab. The match against the
  registered redirect URI is exact and case-sensitive. Idira documentation writes the path as
  `<tenant URL>/OIDCFederation/callback`, and one sandbox test showed `CallBack`, so copy the value
  from the tab and never type it.
- User matching: with "Map federated user to existing directory user" = Required, sign-in is denied
  when no directory user matches. A claim name is case-sensitive.
- A Mechanism provider has no Group Mappings and no Routing Rules tabs.

CONTACT: cybr-bizdevtech@paloaltonetworks.com

STOP RULE: Anything not in section 9 or stated verbatim in this guide is not established. Do not
invent a claim name, an algorithm, or a token endpoint authentication method on Idira Identity's
behalf. Ask the partner to confirm with their Idira Technical Alliances contact.
-->

---

## 1. Why This Integration Matters

Idira Identity checks something a user knows, has, or is. An identity verification vendor adds proof
that a genuine, live, or document-verified person is present at a high-risk moment. A customer who
adopts your service as a factor can require it for the users, roles, or conditions that need it
without changing how everyone else signs in.

You build and operate an OIDC provider. The customer adds it to Idira Identity as an external
identity provider with Usage set to **Mechanism**, puts it in an authentication profile, and applies
that profile through a policy.

---

## 2. Use Cases at a Glance

| Use case | What the user does | Status in this kit |
|:---|:---|:---|
| Additional factor at sign-in | Signs in to the Idira Identity User Portal, completes the password challenge, then completes your check | **Supported.** Graded by the [certification checklist](certification-checklist.md) |
| Step-up for a subset of users | The same flow, applied only to the roles a policy set is assigned to, or only when a condition in an authentication rule matches, such as the user's risk level | **Supported.** Graded by the same checks, with check 6.4 covering users outside the policy's scope |
| Account recovery, such as password or MFA reset | Completes your check before a reset | **Not covered.** Idira documentation does not say whether this works, so this kit neither certifies it nor lets you claim it (section 9) |
| Privileged session or credential retrieval step-up | Completes your check before privileged access | **Not covered**, for the same reason (section 9) |
| Endpoint, RADIUS, or application launch | Completes your check at those entry points | **Not covered**, for the same reason (section 9) |

Build for the two supported use cases. If you want a use case that is not covered, demonstrate it with
your Idira Technical Alliances contact first. Do not describe it as supported in your documentation
until then (checklist 5.7).

---

## 3. What the Customer Sees

1. The customer signs in to Idira Identity. A policy selects an authentication profile that includes
   your provider.
2. The browser is redirected to your authorization endpoint with the user name in `login_hint`.
3. The user completes your check.
4. Your service redirects back to the Idira Identity callback with an authorization code. Idira
   Identity exchanges the code for an ID token and matches a claim in it to a directory user.
5. If a user matches, sign-in completes. If none matches and matching is **Required**, sign-in is denied.

The customer's administrator configures all of this in Idira Identity Administration. Your product
documentation is what makes that possible (checklist section 5). Start from the
[documentation template](documentation-template.md).

---

## 4. Prerequisites

### Idira environment

- An Idira Identity test tenant on which your Idira Technical Alliances contact has **enabled Mechanism
  usage for external identity providers**. Mechanism usage is an early access feature and is enabled
  per tenant on request. You cannot enable it yourself. Request it on the test tenant first, and again
  for each production tenant before go-live.
- To check that it is enabled: in Idira Identity Administration, go to **Setup > Deployment > Identity
  sources > External identity providers**, select **Add**, and open the **Settings** tab. **Usage**
  must offer **Mechanism**.
- Administrator access to Idira Identity Administration.
- A test user that exists in Idira Identity, with a user name you can use as the login hint.

### Partner environment

- An OIDC provider reachable over `https://` from the public internet, with a discovery document at a
  URL ending `.well-known/openid-configuration`.
- A sandbox and a production environment with different client IDs and discovery URLs. Idira Identity
  accepts one discovery URL per provider, so a customer configures one provider per environment.
- Whatever your check needs from the user, for example a camera or a mobile phone.

---

## 5. Requirements on Your OIDC Provider

Idira Identity is the relying party. These are the points where a provider that is otherwise
standards-conformant has to line up with it.

| Area | What Idira Identity does | What your provider must do |
|:---|:---|:---|
| Discovery | Reads the metadata URL entered on the **Inbound Metadata** tab. The URL must use `https://`; an `http://` URL is not saved | Publish a discovery document and an authorization, token, and JWKS endpoint over TLS |
| Grant | Authorization Code, with an optional **Enable PKCE** checkbox | Support `response_type=code`. Support PKCE, and let it be switched on or off per client so it can match the customer's setting |
| Pushed authorization requests | Does not send a pushed authorization request | The client Idira Identity uses must **not require** PAR. A provider that requires it rejects the request (see section 8) |
| Scope | Sends `openid` (the documented example). In one sandbox test the **Outbound Metadata** tab also listed `profile`, `email` and `phone` and let the customer change them. Idira documentation does not describe that field | Allow `openid`, or no ID token is returned. Reject nothing else the customer leaves on the list, or the customer must remove it (`invalid_scope`) |
| Login hint | Sends the Idira user name, percent-encoded, in `login_hint` on the authorize redirect, up to 256 characters | Accept `login_hint`, and map it to the account you verify. The value must be stable and unique per user |
| ID token | Reads the ID token returned from the token endpoint | Sign it, and include `iss`, `aud` (equal to the client ID), `exp`, `iat` and `sub`, as OpenID Connect requires. Include the claim you want the customer to match on. The claim name is case-sensitive in Idira Identity |
| Identifying claim | Matches a claim to a directory attribute. Idira documentation states the sign-in federation order `preferred_username`, then `email`, then `phone_number` | Return the Idira user name exactly as received in `login_hint`, in the same claim every time. `preferred_username` was the claim used in the one sandbox test |
| Subject | Reads `sub` | Use an identifier that never changes and is never reused. Do not use an email address. If `sub` changes for a user, that user's federation binding fails until the customer resets it |
| Redirect URI | Redirects to the **Redirect URL** on the **Outbound Metadata** tab. Case-sensitive, exact match | Register the exact redirect URI the customer copies from **Outbound Metadata**. Do not normalise its case |
| Token endpoint | Exchanges the authorization code with the client ID and client secret | Accept the client secret as the customer enters it. Support **both** `client_secret_post` and `client_secret_basic`. Idira documentation does not state which one Idira Identity uses |
| Timing | Allows a limited window to finish the sign-in at the provider (Idira documentation gives 10 minutes for sign-in federation) | Keep the user flow inside that window, and let a user restart |

### What the checklist also grades about your provider

These are not specific to Idira Identity. They are what makes your check worth using as a factor, and
the [certification checklist](certification-checklist.md) grades them (sections 3 and 4).

| Area | What your provider must do |
|:---|:---|
| Wrong person | A different person cannot complete your check for an account they do not own (3.1) |
| Failed or abandoned check | A failed, declined, abandoned, or incomplete check returns an OIDC error or no authorization code, and never an ID token (3.2) |
| Authorization code | Single-use and short-lived (3.3) |
| ID token | Signed, with `iss`, `aud` (equal to the client ID), `exp` and `iat` (3.4) |
| Privacy | Process and retain biometric data, identity documents, and images only as your published privacy statement says, and keep document images, document numbers, and biometric templates out of the ID token (4.1) |
| Secrets in logs and URLs | Never write client secrets, authorization codes, or tokens to logs or debug output. Never send credentials or tokens in a URL or query string, except the authorization code and state in the standard redirect (4.2) |

---

## 6. Configure the Provider in Idira Identity

The customer does this. Write your documentation (checklist section 5) so it can be followed with
only your product page and this guide. The [documentation template](documentation-template.md) carries
these steps already; keep them and fill in your own values.

1. Go to **Setup > Deployment > Identity sources > External identity providers**. On the **External
   Identity Providers** tab, select **Add**.
2. On the **Settings** tab, enter a unique name, select **Active**, select **OIDC** as the Federation
   Type, and select **Mechanism** as Usage.
3. On the **Inbound Metadata** tab, select **Authorization Code**. Select **Enable PKCE** only if the
   provider client requires or allows it, and make the two sides agree. Enter the **Client ID**, the
   **Client Secret**, and the **Metadata URL**.
4. On the **Outbound Metadata** tab, copy the **Redirect URL** and register it with your provider.
5. On the **Authentication** tab, set the following.

| Field | Value |
|:---|:---|
| **Map federated user to existing directory user** | **Required** |
| **Federated user attribute to be mapped** | The claim your provider returns the user name in, for example `preferred_username`. Case-sensitive |
| **Mapped directory service** (optional) | The directory service to search first for existing users, for example the one that holds the customer's users |
| **Directory user attribute to be mapped** | The attribute that holds the same value as the claim, for example **Name** for a login name. Do not select the UUID attribute unless your provider returns the user's Idira UUID |
| **Update cloud users with federated user attributes** | Cleared |
| **Update federated users with attributes from external IdP** | Cleared |

6. Select **Save**.

**Why Required.** Idira documentation states that with **Required**, sign-in is denied when no match
is found, and that with **Optional** a new federated user is created when no match is found. For a
factor that must prove who the user is, only **Required** fails closed. If **Create cloud user if
unable to map** is also selected, a matched Idira Cloud Directory user is created and sign-in is
permitted, so leave it cleared.

A Mechanism provider has no **Group Mappings** or **Routing Rules** tabs.

---

## 7. Authentication Profile and Policy

The customer adds your provider to a profile, and a policy decides who gets the profile.

1. Go to **Setup > Security > Authentication > Profiles** and select **Add Profile**. Enter a unique name.
2. Under **Multiple Authentication Mechanisms**, select **Password** as the first challenge.
3. In the second challenge column, select **External Identity Provider (IdP)** and then the provider
   created in section 6. Select nothing else in that column.
4. Select **OK**.
5. Go to **Manage > Policies** and select **Add Policy Set**, or select an existing one. Leave **Set
   policy to active** selected. Under the policy assignment, select **Specified roles** and add a role
   that contains only your test users.
6. Go to **Authentication Policies > Idira Identity > Idira Identity Security Platform**. Set
   **Enable authentication policy controls** to **Yes**. Select **Use Authentication Rules**, then
   either select the profile in the **Default Profile** drop-down or select **Add Rule** to apply it
   with filters. Save.

Three behaviours decide whether your check is actually enforced. Say so in your customer
documentation:

- **One mechanism per challenge column.** If the customer selects another mechanism in the same
  column, such as an email code, the user can choose that instead and skip your check.
- **Never under Single Authentication Mechanism.** A mechanism selected there is enough to sign in on
  its own and bypasses the password and your check.
- **Pass-through duration.** If a user authenticated with one of the profile's mechanisms inside the
  duration, Idira Identity does not ask again. The default is 30 minutes. For a high-assurance check
  the customer sets a short duration.

For adaptive branching that authentication rules cannot express, Idira Identity also offers the
**Access Orchestrator**. The User Portal option is an early access feature that Technical Support
enables on request.

---

## 8. Verify and Troubleshoot

### Verify

1. Open a private browser window with developer tools open, **Network** selected, **Preserve log** on.
2. Sign in as the test user and complete the password challenge.
3. Confirm the browser is redirected to your authorization endpoint and the request carries `login_hint`.
4. Complete your check. Confirm the redirect back to Idira Identity carries `code=` and `state=`, and
   that sign-in completes.
5. **Negative test, wrong person.** Have a different person try to complete your check for the same
   account. Sign-in must fail.
6. **Negative test, out of scope.** Sign in as a user who is not in the policy's scope. No redirect to
   your service must occur.
7. **Negative test, no match.** Complete your check with an identity that maps to no directory user. With
   **Required**, sign-in must be denied.
8. **Negative test, abandoned check.** Close the tab, or let the check expire. The user must stay signed
   out, and a retry must work.

### Troubleshoot

| Symptom | Cause and fix |
|:---|:---|
| Your provider reports a missing or invalid `request_uri`, for example `request_uri is required when PAR is enabled for this client` | PAR is required on the client Idira Identity uses. Set PAR to not required on the client whose ID matches the `client_id` in the authorize request. Save, reload, and confirm the setting kept |
| Idira Identity logs **Failed login** with `Auth session was abandoned or expired` | Idira Identity did not receive a valid callback. Check the authorize request for `error` and `error_description`, and check for a closed tab or an unfinished check |
| Your provider rejects `/authorize` and names `code_challenge` | PKCE settings disagree. Make **Enable PKCE** in Idira Identity match your client |
| Redirect URI error | The URI does not match. Copy the **Redirect URL** again from **Outbound Metadata**, and check that every character, including case, matches what you registered |
| Sign-in is denied after your check | No directory user matched. Check the federated attribute name (case-sensitive), the value in a decoded ID token, and the directory attribute. A claim your provider never sends, such as `UserPrincipalName`, matches nothing |
| `invalid_scope` | A requested scope is not supported. Remove scopes one at a time on the **Outbound Metadata** tab |
| No ID token comes back | The client must be OIDC and the `openid` scope must be allowed |
| The configuration does not save | The **Metadata URL** must use `https://` |
| No request to your service appears | Mechanism usage is not enabled on the tenant, the provider is not **Active**, the profile does not include it, or the policy is not active for the user |

---

## 9. What Idira Documentation Does Not State

These points are not established. Do not build on an assumption about them, and do not tell a
customer something about them. Ask your Idira Technical Alliances contact.

1. **Token endpoint authentication method.** Idira documentation does not state whether Idira Identity
   sends the client secret in the body or in a Basic header. Support both (section 5).
2. **ID token signing algorithm.** Idira documentation does not list the algorithms Idira Identity
   accepts.
3. **Claim resolution for a Mechanism provider.** The `preferred_username`, `email`, `phone_number`
   order is documented for sign-in federation. Whether a Mechanism provider uses it, or only the claim
   named in **Federated user attribute to be mapped**, is not documented.
4. **Account recovery.** The default password reset profile lists a mobile authenticator, SMS, email
   confirmation, and an OATH OTP client. Whether an external identity provider can be added to a
   password reset profile is not documented.
5. **Other entry points.** Whether the mechanism applies to endpoints, RADIUS, applications, or
   privileged-session and credential-retrieval step-up is not documented.
6. **Authenticator Assurance Level.** The AAL scoring table in Idira documentation does not list an
   external identity provider. Do not claim your check meets an assurance level.
7. **Custom attribute mapping and the extra user options.** Whether custom attribute mapping,
   **Add mapped users to federated groups**, and **Allow mapping to users in other federations** have
   any effect on a Mechanism provider is not documented.
8. **First use.** Whether a user's first check enrolls them or compares against an existing record
   depends on your service and your claim mapping. Describe it in your own documentation.

---

## 10. Pre-Development Checklist

- [ ] You have read the [certification checklist](certification-checklist.md).
- [ ] Mechanism usage is enabled on your Idira test tenant.
- [ ] You can state what your check proves, for example liveness only or a match against an ID document, without claiming an assurance level (checklist 1.1).
- [ ] You have at least one production or pilot customer in mind before you submit (checklist 1.3).
- [ ] You have planned a demonstration, a 2–5 minute video or a live call. It is recommended, not a gate (checklist 7.1).
- [ ] Your provider meets every row of section 5.
- [ ] You can run the four negative tests in section 8 and capture the result.
- [ ] You have started your customer documentation from the [documentation template](documentation-template.md), and it covers section 6, section 7, and the bypass behaviours in section 7.
- [ ] You know your answer for each point in section 9 that touches your product.

---

## 11. Resources

- [Configure external identity providers as an authentication factor](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/enable-ext-idp/)
- [Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/)
- [Documentation template](documentation-template.md)
- [The Partner Integration Journey](../../journey.md)
- [Marketplace content standards](../../marketplace-standards.md)
- [Naming crosswalk](../../naming-crosswalk.md)
- Contact: `cybr-bizdevtech@paloaltonetworks.com`

---

## Change Log

| Version | Date | Change |
|:---|:---|:---|
| 1.3 | 2026-12-17 | **[Fixed]** Checked against the Idira documentation and walked row by row against the certification checklist. The redirect URL is no longer written with a fixed letter case, because the documentation and one sandbox test differ: the customer copies it from Outbound Metadata. The policy steps use the documented path, **Authentication Policies > Idira Identity > Idira Identity Security Platform**. The mapped directory service is optional, as documented. The ID token row lists `iss`, `aud`, `exp` and `iat`, which checklist 3.4 grades. The Access Orchestrator description follows the documentation. The Scope row says the scope list was seen in one sandbox test. Section 5 now states the provider behaviours that checklist sections 3 and 4 grade, which the guide had left out. The step-up use case is scoped by the roles a policy set is assigned to, or by a matching authentication rule condition such as risk level. The policy steps say to assign the policy set to specified roles. Verify has a fourth negative test, the abandoned check (checklist 6.5), and the pre-development list covers checklist 1.1, 1.3 and 7.1. No requirement changed. — Idira Technical Alliances |
| 1.2 | 2026-12-17 | **[Updated]** The use cases in section 2 are final: two are supported, and three are marked not covered rather than not established. The customer-documentation references point to checklist section 5, and the new [documentation template](documentation-template.md) is linked. The kit is named **Identity Verification**. No requirement changed. — Idira Technical Alliances |
| 1.1 | 2026-12-16 | **[Updated]** The kit is **Available**, and is open for development and certification. Mechanism usage remains an early access feature that your Idira Technical Alliances contact enables per tenant on request. — Idira Technical Alliances |
| 1.0 | 2026-12-15 | **[Added]** First publication, as the second kit in the Identity Access Management workflow, for identity verification and biometric vendors that act as a sign-in factor in Idira Identity. Published as **Preview**: Mechanism usage is an early access feature, and section 9 lists the points Idira documentation does not state. — Idira Technical Alliances |
