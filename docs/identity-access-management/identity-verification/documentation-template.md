# Idira Identity Verification Documentation Template

**Workflow:** Identity Access Management
**Dev Kit:** Identity Verification
**Idira Product:** Idira Identity Security Platform (Idira Identity)
**Type:** Documentation Template
**Status:** Available
**Version:** 1.1
**Author:** Idira Technical Alliances
**Last Updated:** 2026-12-17

---

<!--
## AI CONTEXT BLOCK
This block is for AI coding assistants (Claude, Copilot, Cursor, etc.) reading this template.

TYPE: Documentation Template. Everything below the second horizontal rule is the template itself.
Copy that part into your own documentation, replace every {placeholder}, and delete the instructions
in blockquotes that start with "Template:".
PAIRS WITH: development-guide.md and certification-checklist.md in this directory.
WHO READS THE RESULT: the customer's Idira Identity administrator, who configures your provider with
only your page and Idira Identity Administration.

WHAT THE TEMPLATE IS FOR: it covers every row of section 5 of the certification checklist. A page that
keeps every section below and fills every placeholder meets checks 5.1 to 5.8.

HARD RULES FOR THE TEXT YOU WRITE:
- Never include a real client ID, client secret, API key, or tenant name. Use placeholders.
- Do not remove the sections on Required matching, the second challenge column, or Single
  Authentication Mechanism. They are what keeps your factor from being bypassed.
- Do not claim an assurance level. Do not describe recovery, endpoint, RADIUS, application launch, or
  privileged access step-up as supported unless you have demonstrated it with your Idira Technical
  Alliances contact.
- Every value in the Idira Identity steps is exact. Copy menu paths and field names as written.
- State only what you saw work. Name the tenant type and date of your test, never the tenant.

STOP RULE: where the template says a point is not documented by Idira, do not fill it in on Idira
Identity's behalf. Ask your Idira Technical Alliances contact.
-->

---

## How to use this template

1. Copy everything below this section into your own documentation system.
2. Replace every `{placeholder}`. A placeholder in braces is yours to fill. Text outside braces is
   the wording the checklist expects, and you can keep it as written.
3. Delete each instruction that starts with **Template:**.
4. Check the finished page against section 5 of the [certification checklist](certification-checklist.md).
5. Attach the page to your certification submission.

Marketplace listing content is separate. The listing carries a link to this page as its
`Configuration guide`. See [`marketplace-standards.md`](../../marketplace-standards.md).

---

# Integrate with {Vendor} for identity verification

This topic describes how to configure {Vendor} as an OpenID Connect (OIDC) external identity provider
in Palo Alto Networks Idira® Identity, so a user completes {one-line description of your check, for
example "a government ID and selfie verification" or "a face liveness scan"} as an additional
authentication factor at sign-in.

## What {Vendor} verifies

{Say what your check proves, and nothing more. Choose one and state it plainly: liveness only, a match
against an ID document, or a match against an enrolled record. Say whether a user's first check enrolls
them or compares against an existing record.}

> **Template:** Do not claim an assurance level. Idira has not assessed one for this integration.
> Checklist 1.1 and 5.7.

{Vendor} processes and retains biometric data, identity documents, and images as described in
{link to your privacy statement}.

## How it works

1. A user signs in to Idira Identity and completes the password challenge. An authentication rule
   selects an authentication profile that includes {Vendor}.
2. Idira Identity redirects the user to {Vendor} with the user name in `login_hint`.
3. {What the user does at {Vendor}, and what {Vendor} records.}
4. {Vendor} redirects back to the Idira Identity callback with an authorization code. Idira Identity
   exchanges it for an ID token.
5. Idira Identity matches the `{claim}` claim in the ID token to a directory user and completes the
   sign-in. If no user matches, sign-in is denied.

## Before you begin

- A {Vendor} account with {the object that issues OIDC credentials, for example an application or an
  authentication template}. Use {Vendor}'s sandbox first, then production.
- Administrator access to Idira Identity Administration.
- Mechanism usage for external identity providers is enabled on your Idira Identity tenant. This is an
  early access feature. {Say who the customer asks, for example "Ask Idira Technical Support."}
- A test user in Idira Identity. {Anything {Vendor} needs from the user, for example a camera or a
  mobile phone.}

To check that Mechanism usage is enabled, go to **Setup > Deployment > Identity sources > External
identity providers**, select **Add**, and open the **Settings** tab. **Usage** must offer **Mechanism**.

## Values you take from {Vendor}

| Value | Sandbox | Production |
|:---|:---|:---|
| Client ID | {Where to find it} | {Where to find it} |
| Client secret | {Where to find it. Store it securely} | {Where to find it. Store it securely} |
| Discovery URL | {URL ending `.well-known/openid-configuration`} | {URL ending `.well-known/openid-configuration`} |

Idira Identity accepts one discovery URL per provider. To move from sandbox to production, {say how:
for example "add a second provider in Idira Identity with the production values, and move the
authentication profile to it"}.

## Configure {Vendor}

1. {Steps to create the client or application in {Vendor}.}
2. Set the following values.

| {Vendor} setting | Value | Why |
|:---|:---|:---|
| {Response type} | `code` | Idira Identity uses the authorization code grant. |
| {PKCE} | {Match the Idira Identity **Enable PKCE** setting} | Both sides must agree. |
| {Pushed authorization requests} | Not required | Idira Identity does not send a pushed authorization request. |
| {Token endpoint authentication} | {`client_secret_post` or `client_secret_basic`} | {Vendor} accepts both. Use the method that worked in your test. |
| {Login hint mapping} | The Idira Identity user name | Must be stable and unique per user. |
| {Redirect URI} | The **Redirect URL** from Idira Identity **Outbound Metadata**, copied exactly | Exact match. Case-sensitive. |
| {Scopes} | `openid`, plus {the scopes {Vendor} requires} | An unsupported scope returns `invalid_scope`. |
| {Claims in the ID token} | `{claim}`, equal to the Idira Identity user name | Idira Identity reads the ID token. |

3. Save the settings. Reload the page and confirm the values kept.

## Configure Idira Identity

1. Go to **Setup > Deployment > Identity sources > External identity providers**. On the **External
   Identity Providers** tab, select **Add**.
2. On the **Settings** tab, enter a unique name, select **Active**, set **Federation Type** to
   **OIDC**, and set **Usage** to **Mechanism**.
3. On the **Inbound Metadata** tab, enter the following.

| Field | Value |
|:---|:---|
| **Grant type** | Authorization Code |
| **Enable PKCE** | {Selected or cleared, to match {Vendor}} |
| **Client ID** | From {Vendor} |
| **Client Secret** | From {Vendor} |
| **Metadata URL** | The {Vendor} discovery URL for the same environment that issued the Client ID. It must start with `https://` |

4. On the **Outbound Metadata** tab, copy the **Redirect URL** and add it to {Vendor}. Add scopes here
   only if {Vendor} requires them.
5. On the **Authentication** tab, configure user matching.

| Field | Value |
|:---|:---|
| **Map federated user to existing directory user** | **Required** |
| **Federated user attribute to be mapped** | `{claim}`. The name is case-sensitive |
| **Mapped directory service** (optional) | The directory service to search first for existing users, for example the one that holds your users |
| **Directory user attribute to be mapped** | {The attribute that holds the same value as the claim, for example **Name** for a login name. Do not select the UUID attribute unless your service returns the user's Idira UUID} |
| **Update cloud users with federated user attributes** | Cleared |
| **Update federated users with attributes from external IdP** | Cleared |

6. Select **Save**.

**Use Required.** With **Required**, sign-in is denied when no directory user matches. With
**Optional**, Idira Identity creates a new federated user when no user matches, so the check no longer
proves who the user is. Leave **Create cloud user if unable to map** cleared.

A Mechanism provider has no **Group Mappings** or **Routing Rules** tabs.

## Add {Vendor} to an authentication profile

1. Go to **Setup > Security > Authentication > Profiles** and select **Add Profile**. Enter a unique name.
2. Under **Multiple Authentication Mechanisms**, select **Password** as the first challenge.
3. In the second challenge column, select **External Identity Provider (IdP)** and then the
   provider you created. Select **nothing else** in that column.
4. Select **OK**.
5. Go to **Manage > Policies** and select **Add Policy Set**, or select an existing one. Leave **Set
   policy to active** selected. Under the policy assignment, select **Specified roles** and add a role
   that contains only your test users.
6. Go to **Authentication Policies > Idira Identity > Idira Identity Security Platform**. Set
   **Enable authentication policy controls** to **Yes**. Select **Use Authentication Rules**, then
   either select the profile in the **Default Profile** drop-down or select **Add Rule** to apply it
   with filters. Save.

Three settings decide whether {Vendor} is actually enforced.

- **One mechanism in the second column.** If you select another mechanism in the same column, such as
  an email code, the user can choose it and skip {Vendor}.
- **Never under Single Authentication Mechanism.** A mechanism selected there is enough to sign in on
  its own and bypasses both the password and {Vendor}.
- **Pass-through duration.** If a user authenticated with one of the profile's mechanisms inside the
  duration, Idira Identity does not ask again. The default is 30 minutes. For a high-assurance check,
  set a short duration.

## Verify the integration

1. Open a private browser window with developer tools open, **Network** selected, and **Preserve
   log** on.
2. Sign in as the test user and complete the password challenge.
3. Confirm the browser is redirected to {Vendor} and the request carries `login_hint`.
4. Complete the {Vendor} check. Confirm the redirect back to Idira Identity carries `code=` and
   `state=`, and that sign-in completes.
5. **Wrong person.** Have a different person try the check for the same account. Sign-in must fail.
6. **Out of scope.** Sign in as a user who is not in the policy's scope. No redirect to {Vendor} must
   occur.
7. **No match.** Complete the check with an identity that maps to no directory user. With **Required**,
   sign-in must be denied.
8. **Abandoned check.** Close the tab, or let the check expire. The user must stay signed out, and a
   retry must work.

## Troubleshoot

| Symptom | Cause and fix |
|:---|:---|
| {Vendor} reports a missing or invalid `request_uri` | Pushed authorization requests are required on the client. {Steps to turn that off in {Vendor}.} Save, reload, and confirm the setting kept. |
| {Vendor} rejects `/authorize` and names `code_challenge` | PKCE settings disagree. Make **Enable PKCE** in Idira Identity match {Vendor}. |
| Redirect URI error | The URI does not match. Copy the **Redirect URL** again from **Outbound Metadata**, and check that every character, including case, matches what you registered. |
| Sign-in is denied after the {Vendor} check | No directory user matched. Check the federated attribute name (case-sensitive), the claim value in a decoded ID token, and the directory attribute. |
| **Failed login** with `Auth session was abandoned or expired` | Idira Identity did not receive a valid callback. Check the authorize request in the browser Network tab for `error` and `error_description`. Check for a closed tab or an unfinished check. |
| `invalid_scope` | A requested scope is not supported. Remove scopes one at a time on the **Outbound Metadata** tab. |
| The configuration does not save | The **Metadata URL** must start with `https://`. |
| No request to {Vendor} appears | Mechanism usage is not enabled on the tenant, the provider is not **Active**, the profile does not include it, or the policy is not active for the user. |
| {Error text from {Vendor}} | {Cause and fix} |

## Limitations

- Mechanism usage is an early access feature that must be enabled for the tenant.
- {What {Vendor} proves and does not prove.}
- This integration covers the Idira Identity sign-in. {Vendor} does not describe account recovery,
  endpoint, RADIUS, application launch, or privileged access step-up as supported.
- Tested on {sandbox or production}, {tenant type}, {date}.

> **Template:** Add a recovery, endpoint, RADIUS, application launch, or privileged access use case
> only after you have demonstrated it with your Idira Technical Alliances contact. Checklist 5.7.

## Related topics

- [Configure external identity providers as an authentication factor](https://docs.cyberark.com/setup/latest/en/identity/coreservices/authenticate/enable-ext-idp/)
- [Federate with an external IdP using OIDC](https://docs.cyberark.com/setup/latest/en/identity/coreservices/usersroles/oidcexternalidp/)
- {Link to {Vendor}'s OIDC documentation}
- {Link to {Vendor}'s privacy statement}

---

## Change Log

| Version | Date | Change |
|:---|:---|:---|
| 1.1 | 2026-12-17 | **[Fixed]** Checked against the Idira documentation. The policy steps use the documented path, **Authentication Policies > Idira Identity > Idira Identity Security Platform**. The mapped directory service is optional, as documented, and the UUID attribute warning is restored. The redirect URL is no longer written with a fixed letter case. The policy steps assign the policy set to specified roles, and Verify has the abandoned-check test that checklist 6.5 grades. — Idira Technical Alliances |
| 1.0 | 2026-12-17 | **[Added]** First publication. A starting point for the customer documentation that section 5 of the certification checklist grades. — Idira Technical Alliances |
