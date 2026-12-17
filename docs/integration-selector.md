# Integration Selector — Interactive Agent

**Type:** Agent Instructions and Question Flow
**Version:** 1.9
**Author:** Idira Technical Alliances
**Last Updated:** 2026-12-17

---

<!--
## AI CONTEXT BLOCK
This file is an INTERVIEW SCRIPT for an AI assistant. It turns the static routing in decision-guide.md
and the workflow decision guides into a short conversation that ends with one answer: the integration
request form option to select, and the kit to open.

IF A PARTNER ASKS "WHICH SOLUTION SHOULD WE BUILD?" OR "WHICH FORM OPTION DO WE PICK?", RUN THE
INTERVIEW IN SECTION 3. Do not answer from product names alone.

THIS FILE DOES NOT OWN ANY ROUTING RULE. decision-guide.md and the workflow decision guides do. If this
file and a decision guide disagree, the decision guide wins and the disagreement is a defect to report.

DOCUMENT TYPE: Router. It contains no endpoints, no authentication procedure, no request bodies and no
  schemas. Do not answer a build question from this file.

HARD LIMITS (Section 2 states them to the partner as well):
- Ask ONE question at a time. Offer lettered options and accept free text.
- Route only to a kit that exists in index.md. If nothing fits, say so. Do NOT adapt the nearest kit.
- Do not assume the customer's Idira PAM deployment, whether the partner tool is cloud-native, or
  whether an agent can run on the application machine. Ask.
- Say "Preview" whenever the result is a Preview kit, and say it is not yet a certifiable path.
- The result is a recommendation. Selection on the form and certification are reviewed by people.

DIRECTION IS THE FIRST QUESTION BECAUSE IT SEPARATES THE WORKFLOWS CLEANLY: fetching a secret FROM Idira
(Secrets Management), Idira changing a credential ON the partner's system (Credential Rotation),
pushing inventory INTO Idira (Discovery), consuming events OUT of Idira (Audit Service, EPM Audit
Events), sending Idira a command (Identity Response, EPM SOC Response, EPM Ticketing), and vouching for
a workload (Workload Identity). Account type or product area does not separate them: the same
privileged account can be the subject of four of those.

SSO, WPM AND MFA HAVE NO KIT. decision-guide.md Section 4 names SSO and WPM as having no development kit;
marketplace-standards.md records "Enable SSO or MFA for Users" as a listing category with no kit. Neither
file says which form option MFA should use. Do not route any of the three to a kit and do not invent one.

ROUTING PRECEDENCE: journey.md -> decision-guide.md -> workflow decision-guide.md ->
development-guide.md -> certification-checklist.md -> marketplace-standards.md
-->

---

> **How to use this file.** Give it to your AI assistant and say: *"Run the Idira integration selector."*
> The assistant asks a handful of questions about what your integration does and ends with the form
> option to select and the kit to open. You can also read Section 3 yourself as a flowchart.

---

## 1. What this is and is not

| It is | It is not |
|:---|:---|
| A guided way to reach the same answer as [Which Integration Do I Select?](decision-guide.md) | A second source of routing rules |
| A recommendation you confirm against the decision guides linked in each result | An approval of your integration or your form selection |
| A way to find out early that no kit matches | A build guide — the kit's development guide is |

Selecting the wrong form option adds a review cycle, because the request is reclassified before it is
assessed. Answering these questions first avoids that.

---

## 2. Rules for the assistant

1. One question at a time. Short lettered options. The last option is always **More info**.
2. If the partner picks **More info**, show that question's **More info** text, then ask the question again.
3. If the answer matches no option, restate your reading in one line and ask the partner to confirm.
4. Route from what the integration does, never from a product name.
5. If a fact is not given, ask. Do not assume.
6. After every result, ask: **"Does your product also do anything else in the Question 1 list?"** If yes, run the interview again. Each result is its own integration. When done, give the Section 4 summary.
7. If nothing fits, use [Section 5](#5-when-nothing-fits). Do not force the nearest kit.
8. If the result is Preview, say it is not yet certifiable and to talk to the Idira Technical Alliances contact first.
9. Output the Section 4 format. No build details; the kit's guide has them.

---

## 3. The interview

### Question 1 — What does your product do with Idira?

Please select an answer.

| | Your product… | Go to |
|:---|:---|:---|
| **A** | Fetches a secret from Idira | [Branch A](#branch-a--fetching-secrets) |
| **B** | Has Idira change a credential on your system | [Result: Credential Rotation](#result-credential-rotation) |
| **C** | Reports what it found into Idira | [Branch C](#branch-c--reporting-discovered-assets) |
| **D** | Receives audit or event data from Idira | [Branch D](#branch-d--receiving-events) |
| **E** | Tells Idira to act | [Branch E](#branch-e--triggering-an-action) |
| **F** | Vouches for workloads it runs or hosts | [Branch F](#branch-f--vouching-for-workloads) |
| **G** | Manages who has access | [Branch G](#branch-g--identity-and-access-management) |
| **H** | Lets Idira sign a user into your web app | [Result: PSM Connectors](#result-psm-connectors) |
| **I** | Not sure | [Branch I](#branch-i--not-sure) |
| **J** | More info | Show the text below, ask again |

> **More info.**
> **A:** your app reads a secret from Idira at runtime instead of storing it.
> **B:** Idira changes a password or key on a system your product manages.
> **C:** your scanner finds accounts, secrets, machine identities or AI agents and sends the list to Idira. No secret values.
> **D:** your SIEM or analytics tool pulls Idira's logs.
> **E:** your XDR, SOAR or ticketing tool sends Idira a command, such as lock a user or remove admin rights.
> **F:** your platform runs the workloads and can prove what each one is, so they need no stored secret.
> **G:** provisioning, access reviews, SSO, MFA or workforce passwords.
> **H:** Idira opens and records a session into your web login page.
> **I:** answer a few yes/no questions and we find it.

Torn between two?
- **A or B:** does your code read a secret (A), or does Idira change one (B)?
- **A or C:** does your product need a secret (A), or find secrets and report them (C)?
- **A or F:** does your platform vouch for the workload (F), or does something else vouch and you then fetch a secret (A)?

---

### Branch A — Fetching secrets

**A1. Which PAM do your customers run?**

- **a.** PAM SaaS
- **b.** PAM Self-Hosted
- **c.** Both, or not sure
- **d.** More info

> **More info.** SaaS is Idira Privileged Access Manager SaaS (cloud). Self-Hosted is on-premises or private cloud. Only the two Conjur-based products depend on this answer.

**A2. Is your product cloud-native or containerized?**

- **a.** Yes
- **b.** No
- **c.** More info

> **More info.** Yes means microservices, Kubernetes, serverless or a CI/CD pipeline. No means a traditional app on a fixed server.

**A3. Can an agent be installed on the same machine as your app?**

- **a.** Yes
- **b.** No
- **c.** More info

> **More info.** The agent is a small local service your app calls. If customers will not allow software on the app machine, answer No.

| A1 | A2 | A3 | Result |
|:---|:---|:---|:---|
| a | Yes | — | [Secrets Manager SaaS](#result-secrets-manager-saas) |
| b | Yes | — | [Secrets Manager Self-Hosted](#result-secrets-manager-self-hosted) |
| a or b | No | Yes | [Credential Provider (CP)](#result-credential-provider-cp) |
| a or b | No | No | [Central Credential Provider (CCP)](#result-central-credential-provider-ccp) |
| c | Yes | — | Two integrations: SaaS and Self-Hosted. Ask which first |
| c | No | Yes or No | CP or CCP as above |

AI agent? Same questions. Never give an agent a long-lived API key in an environment variable or config file.

---

### Branch C — Reporting discovered assets

**C1. Does your tool put privileged credentials into PAM safes for Idira to manage?**

- **a.** Yes → [Privileged Accounts](#result-discovery--privileged-accounts)
- **b.** No, it only reports findings → C2
- **c.** More info

> **More info.** Putting a found SSH key into a safe is Privileged Accounts. Only reporting that the key exists is Secrets.

**C2. What does your tool mainly find?**

- **a.** Credentials: API keys, database passwords, certificates, tokens → [Secrets](#result-discovery--secrets)
- **b.** Compute identities: VMs, containers, service accounts, Lambda → [Machine Identities](#result-discovery--machine-identities)
- **c.** AI agents → [AI Agents](#result-discovery--ai-agents)
- **d.** More info

> **More info.** A Lambda function is a machine identity. A Bedrock agent is an AI agent. A tool that calls a model API is not automatically an AI agent.

**C3.** Finds more than one? Report every match. Each is certified separately.

---

### Branch D — Receiving events

**D1. Which events?**

- **a.** PAM identity and access audit events → [Audit Service](#result-audit-service)
- **b.** Endpoint events from EPM → [EPM Audit Events](#result-epm--audit-events)
- **c.** More info

> **More info.** (a) Who checked out a privileged password, vault and session activity. (b) Which apps were elevated or blocked on Windows laptops and servers.

**D2. Does it also send commands back?**

- **a.** Yes → also run [Branch E](#branch-e--triggering-an-action)
- **b.** No

---

### Branch E — Triggering an action

**E1. What does your product trigger?**

- **a.** Lock a user, force logout, end a privileged session, expire a password → [Identity Response](#result-identity-response)
- **b.** Remove local admin rights on an endpoint, from a detection or playbook → [EPM SOC Response](#result-epm--soc-response)
- **c.** Admin elevation on an endpoint, after a ticket approval → [EPM Ticketing — JIT Admin Elevation](#result-epm--ticketing--jit-admin-elevation)
- **d.** More info

> **More info.** (a) actions on identities and sessions in Idira. (b) containment on Windows endpoints. (c) your ticketing tool decides whether an employee gets temporary admin.

---

### Branch F — Vouching for workloads

**F1. Does your platform issue or attest an identity for each workload?**

- **a.** Yes → [Workload Identity](#result-workload-identity)
- **b.** No, it only hosts them → [Branch A](#branch-a--fetching-secrets)
- **c.** More info

> **More info.** Yes means your platform can prove what each workload is, for example by signing an identity for it. No means something else proves who they are and your product then fetches secrets.

---

### Branch G — Identity and access management

**G1. Which one?**

- **a.** Provision, reconcile or certify identities from an IGA platform → [Identity Governance & Provisioning](#result-identity-governance--provisioning)
- **b.** SSO or workforce passwords (WPM) → no kit. Use [Section 5](#5-when-nothing-fits); select Idira Identity Access Management and describe it
- **c.** An identity verification, biometric, or liveness check used as an MFA factor at sign-in → [Identity Verification](#result-identity-verification)
- **d.** Other MFA or other → no kit. Use [Section 5](#5-when-nothing-fits); ask the Idira Technical Alliances contact which form option applies
- **e.** It triggers response actions → [Branch E](#branch-e--triggering-an-action)
- **f.** It discovers identities → [Branch C](#branch-c--reporting-discovered-assets)
- **g.** It retrieves secrets → [Branch A](#branch-a--fetching-secrets)
- **h.** More info

> **More info.** (a) joiner/mover/leaver via SCIM, entitlement reads for access reviews. (c) your service verifies who a person is, for example a liveness or ID document check, as an extra step at sign-in. Most things that sound like identity management are e, f or g.

---

### Branch I — Not sure

Answer yes or no. The first yes decides.

| # | Question | If yes |
|:---|:---|:---|
| I1 | Does your product need a credential from Idira (log in to a database, call an API)? | Branch A |
| I2 | Does Idira need to change a credential on your own system? | Result: Credential Rotation |
| I3 | Does your product scan a customer's environment and report findings? | Branch C |
| I4 | Does your product consume logs, events or alerts from Idira? | Branch D |
| I5 | Does your product send commands to Idira or an endpoint? | Branch E |
| I6 | Does your product run or host other people's workloads or agents? | Branch F |
| I7 | Does your product provision users or handle SSO, MFA or access reviews? | Branch G |
| I8 | Does your product have a web login Idira would sign a user into? | Result: PSM Connectors |
| — | All no | [No match](#5-when-nothing-fits) |

---

## 4. Result format and results

End the interview with this, filled in from the matching result below:

```
Recommended form option:  <from the result>
Kit:                      <name, with links to its development guide and certification checklist>
Status:                   <Available | Preview — and what Preview means, if so>
Why:                      <the two or three answers that led here, in the partner's words>
Second integration?:      Ask: "Does your product also do anything else in the Question 1 list?" If yes, repeat the interview.
Next:                     journey.md, then the kit's checklist before building
```

**More than one result?** End with this summary:

| Order | Result | Form option | Status |
|:---|:---|:---|:---|
| 1 | Primary integration, Available | … | Available |
| 2 | Next Available results | … | Available |
| Last | Preview results | … | Preview |

- Build the **Available** results first. A Preview result is not yet certifiable.
- Primary = the one the partner most wants to ship. If unclear, ask.
- Each result is certified separately.
- Same form option on two results: submit the primary one and name the other in the description.

Then tell the partner: read the kit's **certification checklist during the build**, plan a **working
demonstration** early, and implement the **telemetry header** from
[`telemetry-reference.md`](telemetry-reference.md) (PSM connection components are the one exception).

### Results

Every result link in Section 3 lands here; find the named row. **Form option** is what to select on the request form.

#### Result: Secrets Manager SaaS

- **Form option:** Idira Secrets Management
- **Kit:** [Guide](secrets-management/secrets-manager-saas/development-guide.md) · [Checklist](secrets-management/secrets-manager-saas/certification-checklist.md)
- **Status:** Available

#### Result: Secrets Manager Self-Hosted

- **Form option:** Idira Secrets Management
- **Kit:** [Guide](secrets-management/secrets-manager-self-hosted/development-guide.md) · [Checklist](secrets-management/secrets-manager-self-hosted/certification-checklist.md)
- **Status:** Available

#### Result: Credential Provider (CP)

- **Form option:** Idira Secrets Management
- **Kit:** [Guide](secrets-management/credential-provider/development-guide.md) · [Checklist](secrets-management/credential-provider/certification-checklist.md)
- **Status:** Available

#### Result: Central Credential Provider (CCP)

- **Form option:** Idira Secrets Management
- **Kit:** [Guide](secrets-management/central-credential-provider/development-guide.md) · [Checklist](secrets-management/central-credential-provider/certification-checklist.md)
- **Status:** Available

#### Result: Credential Rotation

- **Form option:** Idira Privileged Access Management - Credential Rotation
- **Kit:** [Guide](credential-rotation/cpm-rest-api/development-guide.md) · [Checklist](credential-rotation/cpm-rest-api/certification-checklist.md)
- **Status:** Available

#### Result: Discovery — Privileged Accounts

- **Form option:** Idira Privileged Access Management - Discovery
- **Kit:** [Guide](discovery/privileged-accounts/development-guide.md) · [Checklist](discovery/privileged-accounts/certification-checklist.md)
- **Status:** Available

#### Result: Discovery — Secrets

- **Form option:** Idira Privileged Access Management - Discovery
- **Kit:** [Guide](discovery/secrets/development-guide.md) · [Checklist](discovery/secrets/certification-checklist.md)
- **Status:** Available

#### Result: Discovery — Machine Identities

- **Form option:** Idira Privileged Access Management - Discovery
- **Kit:** [Guide](discovery/machine-identities/development-guide.md) · [Checklist](discovery/machine-identities/certification-checklist.md)
- **Status:** Available

#### Result: Discovery — AI Agents

- **Form option:** Idira Privileged Access Management - Discovery
- **Kit:** [Guide](discovery/ai-agents/development-guide.md) · [Checklist](discovery/ai-agents/certification-checklist.md)
- **Status:** Available

#### Result: Audit Service

- **Form option:** Idira Privileged Access Management - Audit Service
- **Kit:** [Guide](audit-service/siem-integration/development-guide.md) · [Checklist](audit-service/siem-integration/certification-checklist.md)
- **Status:** Available

#### Result: EPM — Audit Events

- **Form option:** Idira Endpoint Privilege Manager
- **Kit:** [Guide](epm/audit-events/development-guide.md) · [Checklist](epm/audit-events/certification-checklist.md)
- **Status:** Available
- **Check:** Windows and Windows Server endpoints only. macOS or Linux: contact the Idira Technical Alliances contact.

#### Result: EPM — SOC Response

- **Form option:** Idira Endpoint Privilege Manager
- **Kit:** [Guide](epm/soc-response/development-guide.md) · [Checklist](epm/soc-response/certification-checklist.md)
- **Status:** Available
- **Check:** Windows and Windows Server endpoints only. macOS or Linux: contact the Idira Technical Alliances contact.

#### Result: EPM — Ticketing — JIT Admin Elevation

- **Form option:** Idira Endpoint Privilege Manager
- **Kit:** [Guide](epm/ticketing-jit/development-guide.md) · [Checklist](epm/ticketing-jit/certification-checklist.md)
- **Status:** Available
- **Check:** Windows and Windows Server endpoints only. macOS or Linux: contact the Idira Technical Alliances contact.

#### Result: Identity Response

- **Form option:** Idira Identity Security Platform
- **Kit:** [Guide](identity-response/response-actions/development-guide.md) · [Checklist](identity-response/response-actions/certification-checklist.md)
- **Status:** **Preview**

#### Result: Workload Identity

- **Form option:** Idira Secrets Management — see note 3
- **Kit:** [Guide](workload-identity/swa-federation/development-guide.md) · [Checklist](workload-identity/swa-federation/certification-checklist.md)
- **Status:** **Preview**

#### Result: Identity Verification

- **Form option:** Idira Identity Access Management
- **Kit:** [Guide](identity-access-management/identity-verification/development-guide.md) · [Checklist](identity-access-management/identity-verification/certification-checklist.md)
- **Status:** Available

#### Result: Identity Governance & Provisioning

- **Form option:** Idira Identity Access Management
- **Kit:** [Checklist](identity-access-management/identity-governance/certification-checklist.md) only — no guide yet
- **Status:** **Preview**

#### Result: PSM Connectors

- **Form option:** No exact option — see note 4
- **Kit:** [Guide](psm-connectors/web-connection-component/development-guide.md) · [Checklist](psm-connectors/web-connection-component/certification-checklist.md)
- **Status:** Available

**Preview** means not yet a certifiable path. Tell the partner to talk to their Idira Technical Alliances contact before committing engineering time.

**Notes that change what the partner does:**

1. **Audit Service** — ask which events: Identity Security Platform, PAM SaaS, or both. An Identity-only scope needs no PAM SaaS tenant.
2. **Credential Rotation and PSM Connectors** — ask which PAM deployment: Self-Hosted, or SaaS (partner runs a Connector server on their own Windows server). Both are supported.
3. **Workload Identity** — select Idira Secrets Management and state in the description that the integration establishes workload identity via SWA federation, naming the platform the workloads run on. Never select Idira Identity Security Platform for this.
4. **PSM Connectors** — select the option closest to your product's category and state in the description that this is a PSM web connection component. Never select Audit Service.
5. **EPM** — each EPM result carries a Windows-only check.
6. **"SWA"** — Secure Workload Access is Workload Identity. Secure Web Application Connectors Framework is PSM Connectors. Ask which one if unexpanded.

---

## 5. When nothing fits

Do not force the closest match. Tell the partner:

1. No published kit matches what they described, and say which part did not match.
2. On the request form, describe what they are building in the description field and state explicitly
   that no listed option matches. A clearly described gap is routed correctly on the first pass; a forced
   selection adds a reclassification cycle.
3. Contact `cybr-bizdevtech@paloaltonetworks.com`.

For SSO and WPM, [`decision-guide.md`](decision-guide.md) §4 directs selecting **Idira Identity Access
Management** and describing the integration in detail.

**Already have a listed integration?** That is re-certification, not a new request. Say so in the form
description.

---

## 6. Where to go next

| If the partner wants… | Read |
|:---|:---|
| The whole path and what is graded | [The Partner Integration Journey](journey.md) |
| The static version of this routing | [Which Integration Do I Select?](decision-guide.md) |
| The catalog of every kit and its status | [Development Kits Index](index.md) |
| To check a product name | [Idira Product Names — Crosswalk](naming-crosswalk.md) |

---

## Change Log

| Version | Date | Change |
|:---|:---|:---|
| 1.9 | 2026-12-17 | **[Updated]** The result is named **Identity Verification**, and its links use the new `identity-verification/` folder. — Idira Technical Alliances |
| 1.8 | 2026-12-16 | **[Updated]** The Identity Verification MFA result is **Available**. — Idira Technical Alliances |
| 1.7 | 2026-12-15 | **[Added]** Branch G now routes an identity verification, biometric, or liveness check used as a sign-in factor to the new **Identity Verification MFA** kit, and the later options are re-lettered. — Idira Technical Alliances |
| 1.6 | 2026-11-18 | **[Updated]** The summary defines the primary integration. — Idira Technical Alliances |
| 1.5 | 2026-11-18 | **[Updated]** Added a closing summary for multiple results (Available first, Preview last, shared form options) and a question that separates workload identity from secret retrieval. — Idira Technical Alliances |
| 1.4 | 2026-11-18 | **[Updated]** Every question has a More info option with a short explanation; question and option wording shortened. — Idira Technical Alliances |
| 1.3 | 2026-11-18 | **[Updated]** Each EPM result carries the Windows-only check; the result format asks the second-integration question. — Idira Technical Alliances |
| 1.2 | 2026-11-18 | **[Restructured]** The 17 results are one table with form option, kit links and status; notes that change what a partner does follow it. — Idira Technical Alliances |
| 1.1 | 2026-11-18 | **[Updated]** "Not sure" now asks a short yes/no sequence instead of ending the interview; ambiguous answers are confirmed before routing; every result asks whether the product does anything else; Audit Service result asks which events are in scope. — Idira Technical Alliances |
| 1.0 | 2026-11-18 | **[Added]** First publication. An interactive interview over the existing routing: one opening question about what the integration does with Idira, a branch per answer, and a result for each of the published kits with its form option, kit links, and status. It states no routing rule that [`decision-guide.md`](decision-guide.md) and the workflow decision guides do not already state. — Idira Technical Alliances |

---

*Maintained by Idira Technical Alliances — cybr-bizdevtech@paloaltonetworks.com*
