# Building a New Application with EarthID Enterprise (SSO-First)

**Audience:** developers building an application from scratch for an organization that operates EarthID Enterprise. There is **no legacy password database or existing local account to associate**.

**Recommendation:** Design authentication around EarthID Enterprise from day one. Implement **application-owned authorization and business data** from day one, too. **For account matching and JIT provisioning, check a verified email or verified NRIC instead of assuming the OIDC `sub` is an immutable GUID.** Read the [EarthID-specific Account Matching Policy](identity-matching-and-account-pairing.md) before implementing a user lookup. Not having a legacy user table does **not** mean that the application should have no user identity, no role policy, or no access checks.

> **Division of responsibility:** EarthID Enterprise authenticates the person; the application validates OIDC, establishes an application session (or handles tokens in an approved public-client SPA), manages any local profile/permissions required, and **enforces authorization in its APIs**.

## Architecture at a glance

![New EarthID Enterprise application integration flow](../assets/earthid-new-application-integration.svg)

[Open architecture infographic](../assets/earthid-new-application-integration.svg).

## 1. Start by choosing your application model

| New application | Identity/account design | On first valid EarthID login | Authorization |
| --- | --- | --- | --- |
| **Public applicant portal** with persistent applications, bookings or records | App-owned minimal user record; candidate matching by **verified email or verified NRIC**, with `sub` retained as OIDC metadata | **Just-in-time (JIT) create** a least-privilege applicant profile, *if the organization explicitly approves this policy* | App checks that each record belongs to the user or their authorized representative |
| **Staff-only operational system** | App users and roles are **pre-approved / invited** by an administrator | Resolve an already-approved external identity; **deny or show Pending Access** if not provisioned | App checks staff role, assigned scope and business workflow |
| **Mixed public/staff portal** | Separate public applicant provisioning from staff approval | Public can receive applicant role under policy; **staff privileges must never be self-assigned** | API enforces both role and record-level policy |
| **Lightweight display app with no private records or persistent per-person state** | May not require its own user table | Validate OIDC and maintain approved application session / identity context | Still check access to any protected content; no implicit admin access |
| **One-time MyKad check only, no ongoing app account** | **Different EarthID capability** | Use the [MyKad Verification API](../verification/mykad/README.md), not a normal OIDC login | Transaction-specific authorization only |

**Key decision:** Choose whether users can **self-provision**, are **invited/pre-provisioned**, or are **blocked until approved**. Do this **before** building the login callback. A successful EarthID authentication is not permission to automatically create a privileged application account.

## 2. Registration and credentials

The **organization implementing EarthID Enterprise** provides and approves your actual configuration:

| Item | Confidential server-side app | Browser-only SPA |
| --- | --- | --- |
| **Issuer URL** | Organization provides | Organization provides |
| **Client ID** | Organization provides | Organization provides |
| **Client Secret** | Organization supplies **privately** | **None — do not request or embed one** |
| Client registration | Confidential OIDC web app | Public OIDC browser client |
| Flow | Authorization Code + **PKCE S256** | Authorization Code + **PKCE S256** |
| Callback URI | Exact registered HTTPS URI | Exact registered HTTPS URI |
| Token exchange | Backend to IdP | Browser to IdP (requires operator-approved CORS) |
| Session | Server-managed session / protected HttpOnly cookie | Browser client context; resource API validates bearer access token |

**Fictional hostname only:**

```dotenv
EARTHID_ISSUER=https://earthid.organization-domain.com
EARTHID_CLIENT_ID=organization-approved-client-id
# Confidential backend clients only:
EARTHID_CLIENT_SECRET=stored-privately-on-server
```

The actual Issuer URL **may include a path** and must match the OIDC discovery document's `issuer`. The example host is **not** a guaranteed live service. The implementing organization registers the exact callback URL and approves scopes and login methods.

Choose the relevant runnable example: [Next.js](../nextjs/README.md), [ASP.NET Core](../aspnet/README.md), [PHP/Laravel](../php/README.md) or [browser-only SPA](../spa/README.md). An existing application's [account-linking guide](existing-app-sso.md) is **not** the default starting point for a new application.

## 3. Recommended new-application architecture

```mermaid
flowchart LR
  U["User / Browser"] --> APP["New Application"]
  APP -->|"OIDC Authorization Code + PKCE"| IDP["EarthID Enterprise"]
  IDP -->|"Validated OIDC claims: iss, sub, verified email / NRIC where granted"| APP
  APP --> PR["Local Profile / User Registry (if needed)"]
  PR --> AZ["Roles + Business Authorization"]
  AZ --> API["Protected API / Business Data"]
  APP --> SES["Secure App Session"]
```

**EarthID authenticates; your app owns permissions and business resources.** You may not need an old-style username/password login or `password_hash` column at all.

For a new app, a small local users table is often still valuable for **audit trails, record ownership, status, workflow assignments, notification preferences and business roles**. This table is **not** a second identity-provider login database.

### Suggested responsibility model

| Responsibility | Default owner |
| --- | --- |
| User authentication / SSO | EarthID Enterprise operated by the organization |
| OIDC registration / issuer / scopes / IdP login methods | Organization's EarthID administrator |
| OIDC callback validation | Vendor application, using a maintained OIDC library |
| User enrolment policy: public JIT or invite-only | Application owner / organization policy |
| Local user ID, business profile and role | Vendor application by default |
| Business record access, ownership and transactions | Vendor application **backend/API** |
| Central app eligibility/groups | May be centrally configured by organization **only under an explicit contract** |
| Application session, audit and access revocation | Vendor application |

## 4. First-time sign-in: validate, check verified identity, then authorize

The real EarthID Enterprise implementation issues `sub` from its internal `openId`; native accounts are currently created with an email-derived value such as `native:person@example.org`. **Do not assume this is an immutable GUID.** A token's `sub` is still mandatory OIDC information and must be validated, but it is **not** the sole key used to pair or discover local business accounts.

The organization's approved `email` scope can provide `email` and `email_verified`. With approved `nric` scope, EarthID emits `ic_no`/`nric` only for verified MyKad profiles. When pairing, always check **verified email or verified NRIC**, as available and authorized.

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant A as New Application
  participant E as EarthID Enterprise
  participant DB as App User DB
  U->>A: Open Sign In
  A-->>U: Redirect with OIDC code + PKCE
  U->>E: Authenticate
  E-->>A: Authorization code
  A->>E: Exchange code and validate ID token
  A->>A: Check email_verified / approved verified NRIC
  A->>DB: Search by approved verified email / NRIC
  alt Existing unique user and policy permits
    DB-->>A: Local user ID + status/role
  else No match and public JIT explicitly allowed
    A->>DB: Create least-privilege applicant atomically
    DB-->>A: New local user ID
  else Conflict or missing proof or staff not invited
    A-->>U: Access pending / review / denied
  end
  Note over A,DB: Only approved active-user paths create app session
  A-->>U: Create secure session for approved account
```

**Implementation constraint:** the denial branch **must terminate** without issuing a session. A diagram should not be mistaken for code that continues to session creation after denial.

### Decision matrix

| Result from validated token | Existing app match | Correct outcome |
| --- | --- | --- |
| Verified NRIC; optionally verified email | One matching applicant; all attributes consistent | Candidate approved under application policy |
| Only verified email | One matching low-privilege account | Candidate, subject to approved account-owner proof and anti-takeover policy |
| Verified email and NRIC point to different local users | Conflicting matches | **Stop**, no automatic account merge |
| `email_verified = false` but `sub = native:<email>` | Matching local email | **Do not auto-pair** based on the subject-shaped email |
| No verified email or NRIC | No existing account | Do not silently bind business records; offer approved verification/onboarding |
| Valid user but staff/admin not approved | Any | **No staff privileges**; pending access or deny |
| Known local account disabled | Any | **Deny** even though EarthID authentication succeeded |

**Public self-registration:** A JIT-created *new* applicant is distinct from **claiming an existing account with records**. The latter is a more sensitive operation and requires stronger proof. The exact onboarding policy is defined by the implementing organization.

## 5. What gets stored locally?

For apps that own persistent records, use an immutable **application-local user ID** and an explicit verified-identity matching policy.

```text
application_users
  id                    stable internal app user ID
  email_normalized      optional, from verified email (trim + lowercase)
  nric_lookup_key       optional, protected/HMAC reference for lawful matching
  status                active / pending / disabled
  business_role         app-controlled least-privilege role
  created_at

oidc_identity_observations
  local_user_id          references application_users.id
  issuer                 exact IdP issuer
  last_seen_sub          observed OIDC sub (exact string; may be native:<email>)
  link_assurance         verified email / verified NRIC / admin approval
  linked_at / reviewed_at
  audit_reference

business_records
  id
  owner_user_id          references application_users.id
  workflow_status

audit_events
  actor_user_id
  action / resource / timestamp
```

**Important changes from a generic OIDC guide:**

- **Do not rely on `UNIQUE(issuer, sub)` alone** as your application's only durable business-identity key; the current EarthID native subject is email-derived.
- **Match candidate local accounts** with **verified normalized email or approved verified NRIC**, and check for collisions. If both are available but disagree, **stop**.
- You can retain a uniqueness guard on `(issuer, last_seen_sub)` to prevent simultaneous conflicting bindings. It does **not** replace verified-attribute checks or ownership proof.
- Persist `sub` as **last observed subject** for protocol/session reference. Never lowercase or parse it into an email, and do not unconditionally overwrite an old subject just because a different one signed in.
- Keep any searchable NRIC encrypted/protected and use a keyed lookup strategy when justified; do not log or expose NRIC or tokens.
- For staff/admin account association, require invitation, preapproval or strong independent account proof. A matching email is **not** sufficient by itself.
- Implement uniqueness in the database and atomic transactions for concurrency. Role assignment always belongs to the application's business authorization policy.

Refer to the [Email / NRIC Account Matching Policy](identity-matching-and-account-pairing.md) for exact claim emission rules, sample matching logic and subject-change handling.

## 6. JIT provisioning — create new applicants, not privileged accounts

**JIT** means **your application** creates a minimal user profile after a successful OIDC login **and** a successful approved identity-onboarding decision. It does not mean EarthID creates your application accounts.

For a public applicant portal, JIT may be allowed under an explicit organization-approved policy. The app should determine its identity requirements (for example, verified email, verified NRIC or a separate verification step). When someone appears to match an **existing** user, follow the account-claim policy rather than automatically creating a duplicate or transferring the account.

```text
claims = oidcLibrary.validateCallback(code, state, nonce, pkce)
email = lower(trim(claims.email)) IF claims.email_verified === true
nric = normalize12(claims.nric OR claims.ic_no) IF approved verified-NRIC claim exists
subject = claims.sub                    # validated exact OIDC subject

if neither verified email nor verified NRIC exists:
    return pendingIdentityVerification()

db.transaction:
    emailMatches = lookupByVerifiedEmail(email) IF email present
    nricMatches = lookupByProtectedNric(nric) IF nric present
    if duplicate matches OR email/nric matches conflict:
        return restrictedIdentityReview()

    existing = agreedUniqueCandidate(emailMatches, nricMatches)
    if existing:
        if account ownership binding not yet approved:
            return approvedAccountClaimOrAdminReview()
        if existing.status != active:
            deny()
        user = existing
    else:
        if not approvedPublicApplicantJitPolicy:
            return pendingInvitationOrDeny()
        user = createLeastPrivilegeApplicantAtomically(email, nric)

    checkSubjectChangeAndBindingConflicts(subject, user)
    saveOrRefreshObservedSubjectUnderApprovedPolicy(user, claims.iss, subject)
    issueSecureSessionForLocalUser(user.id)
```

**Never** auto-create or upgrade someone to a staff, reviewer, approver or administrator role merely because they have an authenticated EarthID session or a matching mailbox. For high-value business records, email-based candidate matching must include stronger account ownership checks or administrator review.

## 7. Authorization — required even for an entirely new app

Don't ship an app that grants full access merely because the OIDC callback succeeded.

### Define role and resource rules first

| Example action | Applicant | Reviewer | Admin | Additional rule |
| --- | --- | --- | --- | --- |
| Submit own application | Yes | As allowed | As allowed | Must own the draft |
| View own application | Yes | As assigned | As policy allows | Record ownership / assignment |
| Review submitted applications | No | Yes | As policy allows | Assigned jurisdiction / workflow state |
| Approve final decision | No | Only if granted | Only if granted | Separation of duties and approval threshold |
| Manage local user roles | No | No | Restricted | Administrator authorization and audit |

This is an **example**, not a default EarthID role list. Role names, approval rules, business objects and central delegation must be defined by the application owner.

### Example API authorization

```text
GET /api/applications/456
  requireValidAppSessionOrApiAccessToken()
  user = getActiveLocalUser()
  record = findApplication(456)
  require(user.canRead(record))      # role + ownership / assignment
  return permittedFields(record)
```

A hidden “Approve” button or client-side route guard **does not** secure the backend. An API/resource server validates its expected access token (not an OIDC ID token), the correct issuer/audience/expiry, and enforces resource-specific policies.

## 8. New application: what should the User Profile show?

**Avoid reproducing a legacy “Associate / Re-associate / Unlink” panel automatically.** A new app with EarthID as its **primary, exclusive login method** may not have an alternative account it is safe to associate or detach.

A better default:

```text
My Profile
----------------------------------------------------
Sign-in provider       EarthID Enterprise
Signed-in identity     e***@organization-domain.com
Account status         Active
Application role       Applicant
Last sign-in           (only if recorded)
----------------------------------------------------
Manage profile details     [if app allows]
Sign out                     [app logout]
----------------------------------------------------
Your login is managed by your organization's EarthID.
Your application role and records are managed here.
```

If your new app genuinely supports multiple login providers or later needs identity recovery, add protected linking/replacement controls under an approved policy. **Do not expose Unlink when it would orphan the only login method.**

## 9. Sign-out, SSO and account lifecycle

- **Sign out from your app** ends the local session. It may **not** end EarthID's central SSO browser session.
- Global SSO logout is a separate, registered and tested feature if offered by the deployment.
- Token expiry is **not** equivalent to deleting the local user record.
- A disabled app user must lose access according to app session/authorization revocation policy, **even if EarthID login remains active**.
- User deletion, unlinking and local profile recovery are **application governance** matters; do not make destructive changes implicitly from an SSO login callback.

## 10. Use cases

| Scenario | Recommended onboarding | Why |
| --- | --- | --- |
| Public online services / permit requests | JIT applicant user with least privilege **if policy permits** | No second sign-up form required; app retains record history |
| Employee/internal operations portal | Approved staff user mapping/invitation before granting access | EarthID-authenticated public user ≠ authorized employee |
| Contractor/vendor portal | Explicit onboarding and organization/representative verification | Identity does not prove acting authority for a company |
| Public dashboard with no user-specific data | No persistent app user needed if no business identity required | Avoid unnecessary personal-data collection |
| One-time identity-gated appointment | [MyKad Verification API](../verification/mykad/README.md) | Transaction proof without ongoing app sign-in |

## 11. Minimum UAT before production

| ID | Test | Expected |
| --- | --- | --- |
| NEW-01 | First valid public applicant login | If approved, create exactly one active least-privilege applicant |
| NEW-02 | Returning user has the same verified email/NRIC but a different observed `sub` | Reconcile under approved binding policy; do not silently create duplicate or transfer privileged role |
| NEW-03 | Two concurrent first logins | Atomic uniqueness on approved canonical identity key; at most one local user |
| NEW-04 | Unknown person attempts staff portal | Denied / pending; no staff role created |
| NEW-05 | Disabled app account authenticates successfully | App still denies access |
| NEW-06 | Tampered state, nonce, signature, issuer, audience, expired token | No app session |
| NEW-07 | Applicant tries another person's record ID | API denies access |
| NEW-08 | Applicant calls a reviewer/admin endpoint | API denies access |
| NEW-09 | App session expires | Fresh approved auth flow; local user record preserved |
| NEW-10 | App logout | Local session revoked; central SSO effects separately documented |
| NEW-11 | Email absent/unverified and NRIC unavailable | No automatic account association to an existing local user; approved verification or pending path |
| NEW-12 | Browser-only SPA | No Client Secret; API validates proper access token |
| NEW-13 | Staff/user removal | Privileged access revoked according to app policy |
| NEW-14 | Logs, errors and client bundle | No bearer tokens, secrets, NRIC or unintended personal data exposed |
| NEW-15 | `sub = native:person@example.org` with `email_verified=false` | Do not use email text embedded in `sub` for auto-pairing |
| NEW-16 | Verified email and NRIC match different local users | Conflict, denied until reviewed |
| NEW-17 | Same email with different capitalization | Normalize email; keep exact `sub` case-sensitive |
| NEW-18 | Staff member with a matched email but no approved role | No staff privileges; explicit authorization required |

## 12. FAQ for new projects

**Q: Must users register a new username and password?**  
**A:** Not if EarthID is your chosen sign-in method. Your app may create a small user profile to manage business data, without a second password. For public applicants, decide if JIT creation is allowed; staff access requires an explicit approval model.

**Q: Must every new app have a local user table?**  
**A:** No, but applications with persistent personal records, workflow roles, audit obligations or record ownership usually need a stable app-owned user/profile record or equivalent authoritative mapping.

**Q: Can we trust EarthID groups as application permissions?**  
**A:** Only when the implementing organization has agreed an explicit, reliable mapping/authorization contract. Even then, the API enforces record-level rules and revocation.

**Q: Does EarthID create local applicant/employee records automatically?**  
**A:** A normal OIDC login proves identity. **Your application implements any JIT provisioning, invitations or local account approval**. This guide does not claim a built-in EarthID endpoint creates your application's business users.

**Q: Can the public-client SPA skip authorization backend work?**  
**A:** No. A SPA can authenticate without an authentication backend, but APIs serving protected records still need real authorization and proper access-token checks.

**Q: Should we add Associate/Re-associate/Unlink buttons on day one?**  
**A:** Usually not for an EarthID-only new app with no legacy account. Show the identity provider and application role. Add protected linking controls only if multiple identities and a safe recovery policy exist.

**Q: What's different from the legacy-app guide?**  
**A:** Legacy systems **map to existing local users**. New systems **define an identity/provisioning policy from day one** and may create a minimal user **after** validated sign-in, without any old-password linking.

## Related documentation

- [New Public Service Portal case study](../case-studies/new-public-service-portal.md)
- [EarthID-specific Email / NRIC Account Matching Policy](identity-matching-and-account-pairing.md)
- [Authentication vs Authorization](authentication-vs-authorization.md)
- [Security Best Practices](best-practices.md)
- [Existing Application Integration](existing-app-sso.md)
- [Framework starters](../README.md)
- [MyKad Verification API](../verification/mykad/README.md)
- [Vendor readiness and deployment](vendor-readiness.md)

**All names/domains and roles in this document are fictional.** Deployment-specific capabilities, callback registration, user attributes and security settings must be confirmed with the organization running EarthID Enterprise. No live integration UAT is claimed here.
