# EarthID Enterprise — Email / NRIC Account Matching and Subject Compatibility

**Read this before implementing SSO for a new application, mapping existing users, assigning application roles or building the Linked EarthID Account profile.**

This guide reflects the **current EarthID Enterprise OIDC implementation reviewed on 7 December 2026**. It distinguishes **what the code actually emits** from **what the OpenID Connect standard expects** and from **what the relying application must implement**.

## 1. Important correction: EarthID subject is not necessarily a GUID

The current EarthID OIDC provider sets its token subject from its internal `user.openId`:

```typescript
// Relevant provider behavior, simplified
claims.sub = user.openId;
// ID token: .setSubject(user.openId)
```

For accounts registered using EarthID's **native** login, the implementation creates:

```text
openId = "native:" + registeredEmail
```

Example **fictional** claims (not a live token):

```json
{
  "iss": "https://earthid.organization-domain.com/api/earthid",
  "sub": "native:person@example.org",
  "email": "person@example.org",
  "email_verified": true
}
```

Therefore:
- `sub` is an OIDC **string**, not guaranteed to be a UUID or GUID.
- The `native:<email>` subject **contains an email-derived value**. For a native account, matching `sub` can indirectly become matching a historical email-shaped string.
- **Do not parse the email from `sub`.** Use the actual `email` claim and its `email_verified` flag.
- Do not assume **every** EarthID subject starts with `native:`; federated/connector identities may use other formats.
- Do not lowercase or alter `sub` when checking an OIDC token. Treat its value as an exact, case-sensitive protocol claim.
- Do not assume changing the user's contact email will always change `sub`, or vice versa. The current native-registration format alone does **not** establish a tested change/rename lifecycle.

### Standard versus actual implementation

**OpenID Connect Core** expects the pair **`(iss, sub)`** to be a locally unique, never-reassigned identifier, and explicitly warns that email addresses can change or be reassigned. The present native-account format is **not an opaque subject independent of email**. This is a **provider design / subject-lifecycle risk**, not a reason for clients to skip signature or protocol validation.

**Short-term client rule:** Always use the *validated* `sub` to process the authentication response, **but do not use `sub` alone to discover, claim or pair an existing application account**. Establish the application's identity relationship using a **verified email and/or verified NRIC**, plus additional proof/approval appropriate to the account's risk.

**Longer-term platform recommendation:** EarthID should adopt an immutable, non-reassigned subject identifier for new accounts, with a controlled migration strategy for existing `native:...` subjects. **Do not independently rewrite users' `sub` values in clients**; migration must be coordinated with the organization and verified for compatibility.

Reference: [OpenID Connect Core 1.0 — Claim Stability and Uniqueness](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability).

## 2. Relevant EarthID OIDC claims

These reflect actual server-side claim-generation conditions, **not a promise that every token contains them**:

| Claim | Example / type | When and how EarthID emits it | How your app should use it |
| --- | --- | --- | --- |
| `iss` | URL | OIDC issuer | Verify exactly against configured issuer |
| `aud` | Client ID | Token audience | Verify against the registered client |
| `sub` | `native:person@example.org`, or other provider-specific subject | User's `openId` | Validate and retain as **observed OIDC subject/reference**, not a GUID or sole local-account match key |
| `email` | `person@example.org` | Only when `email` scope is granted; email from profile or user | Normalize for **candidate account lookup** |
| `email_verified` | `true` / `false` | Based on whether EarthID recorded email verification; when `email` scope is granted | **Require true for email-based automatic candidate matching**; otherwise request proof/review |
| `ic_no` / `nric` | `900101-12-1234` | With approved `nric` scope, **only** for an EarthID profile whose MyKad is verified | Normalize to 12 digits for approved identity matching; protect as sensitive PII |
| `mydigital_verified` | `verified` / `pending` / `failed` / `unverified` | With approved `mydigital.verification` scope | Assess identity assurance; do not treat non-`verified` as successful proof |
| `name` | Display name | From approved profile | **Display only**, never unique pairing |
| `roles` / `portal_role` | Provider roles | EarthID-level role metadata | **Not your application's business roles** without explicit approved mapping |

**Scopes:** request `openid profile email` for verified-email onboarding where appropriate. Request `nric` (and optionally `mydigital.verification`) **only when justified, authorized and supported by the implementing organization**. The mere presence of a claim name in discovery's `claims_supported` is **not** evidence it will be returned to your client.

### Identity verification matters

- **Email:** `email_verified === true` confirms the IdP recorded email verification. It does **not**, by itself, prove ownership of an existing privileged application account or make email a permanent non-reassignable identifier.
- **NRIC:** the inspected EarthID provider emits `ic_no` / `nric` only when MyKad is verified. Treat the returned values as sensitive personal information; do not use a self-typed NRIC as equivalent proof.
- **MyDigital ID:** when additional assurance is required, obtain the relevant approved proof or conduct the [separate MyKad Verification API](../verification/mykad/README.md) flow. That one-time result must itself be verified and bound to its transaction.
- **Subject:** still validate `sub` according to OIDC; it is *not* a substitute for matching policy or proof of local-account ownership.

## 3. Recommended matching policy

**For any account pairing, first check an eligible, verified email or NRIC claim — never rely on an exact `sub` match alone.**

### Candidate search priority

1. **Validated login first.** Use Authorization Code + PKCE and verify JWT signature, issuer, audience, nonce, state and expiry. All data below comes from the validated IdP response / verified UserInfo response, **not the browser**.
2. **Verified NRIC available and lawful?** Normalize `ic_no` or `nric` to 12 digits and search the app's approved identity index. Prefer this for identity-sensitive cases, subject to the organization's authorization and data-governance policy.
3. **Verified email available?** Normalize with **trim + lowercase** and look for an existing local account or preapproved assignment by normalized email. Only use it when `email_verified === true`, **not** merely because `sub` includes the same email text.
4. **Both supplied?** Check whether they identify **the same local person/account**. If NRIC and email select different local users, **stop and flag a conflict**.
5. **Neither is verified/available?** No automatic account pairing. Offer approved verification, onboarding or administrator review.
6. **Candidate found?** Check account status, existing bindings and conflicts. **Auto-associate a unique verified match when the application's approved policy permits** (e.g. ordinary accounts or previously authorized email-keyed roles). Additional account-control proof/admin review is reserved for privileged or disputed associations, not required for every user.
7. **Commit atomically**, with audit and uniqueness enforcement. Store current `sub` as **last observed protocol subject / subject binding reference** for SSO session and diagnostics. Do not overwrite an earlier subject on an unexpected change without the approved binding policy.

### Decision matrix

| Verified NRIC | Verified email | Existing app records | Recommended action |
| --- | --- | --- | --- |
| Present | Present | Both identify same user | **Auto-associate when application policy permits**, otherwise apply its approved safeguards |
| Present | Present | Resolve to **different** users | **Conflict — stop**, no auto-merge |
| Present | Absent / unverified | Exactly one matching person | **Auto-associate when policy permits** based on verified NRIC |
| Absent | Present | Exactly one matching email | **Auto-associate normal accounts when policy permits**; sensitive privileged changes may require stronger verification |
| Absent | Present | Multiple matching accounts | **Conflict — stop** |
| Absent | Absent / unverified | Any | **No automatic pairing** |
| Present or email verified | Present | Existing mapped user **disabled** | **Deny access** |
| Previously mapped account | Verified email changed | Changed identity evidence | Reconcile/verify under policy; **do not silently transfer roles** |

A policy may allow **JIT creation of a new least-privilege public applicant** when no existing account is found, but it must never allow silent staff/admin enrollment. For persistent user data, explicitly decide how the user recovers access if their email changes.

## 4. Example: application roles assigned by email

A vendor may preassign application roles to known staff email addresses. For this workflow, **the application role lookup may be keyed by normalized verified email**, not by a raw `native:<email>` subject:

```typescript
// PSEUDOCODE: claims have already passed OIDC verification.
const email = claims.email?.trim().toLowerCase();
if (claims.email_verified !== true || !email) deny("verified_email_required");

const assignment = db.queryOne(
  "SELECT local_user_id, roles, last_seen_sub FROM app_role_assignments WHERE lower(email)=?",
  [email]
);
if (!assignment || assignment.roles.length === 0) deny("no_role_assignment");

const user = db.getLocalUser(assignment.local_user_id);
if (!user || !user.active) deny("inactive_or_missing_user");

if (assignment.last_seen_sub !== claims.sub) {
  // Refresh subject metadata ONLY after binding/identity conflict checks.
  requireApprovedSubjectChangePolicy(assignment, claims);
  db.auditSubjectChange(user.id, assignment.last_seen_sub, claims.sub);
  db.updateLastSeenSub(user.id, claims.sub);
}
issueAppSessionFor(user.id, assignment.roles);
```

**Required safeguards:** `email_verified`, unique verified-email assignment, local active status, immutable app roles controlled by the app, collision check across accounts, authorized subject rebind process, and audit. For high-risk privileged account association or replacement, use additional local-account proof or administrator approval under policy. **Routine verified-email lookups of previously approved roles do not automatically require a second password**.

**Do not** implement unconditional “if normalized email matches, silently overwrite `sub` and grant privileged roles.” That can be exploited when an email address is reassigned, unverified, or linked to a different local person. A verified email match may support **approved automatic association** or lookup of a role **previously assigned by the application administrator**, but it does not grant new organizational authority by itself.

If the product supports **NRIC-based** matching, use the approved verified NRIC comparison as an additional check and resolve conflicting identity attributes before assigning privileges.

## 5. App data model — durable local ID, trusted lookup, observed subject

Conceptual model (schema/SQL vary by DB and privacy obligations):

```text
application_users
  local_user_id             stable internal primary key
  status                    active / pending / suspended
  business_roles            approved application permissions
  email_normalized          optional, verified when used to match
  nric_lookup_reference     optional, protected/HMAC index when lawful
  created_at

external_identity_observations
  local_user_id
  issuer                    exact OIDC issuer
  last_seen_sub             exact subject, do not lowercase/parse
  verified_email_at         optional
  verified_nric_at          optional
  link_method               approved-email / verified-nric / admin / existing-account-proof
  linked_by / linked_at
  last_checked_at
  audit_history_reference

UNIQUE(app_authorized_identity_key) according to policy and schema
UNIQUE(issuer, last_seen_sub) as a collision guard, not the only matching rule
```

Design **separate uniqueness and conflict checks** for the selected canonical identity key (normalized email and/or protected NRIC lookup) and preserve local user IDs. NRIC is sensitive: use limited access, encryption and (if searchable) an approved keyed HMAC or equivalent lookup mechanism. Avoid publishing full NRIC, or placing it into log messages, JWTs meant for unrelated clients, analytics or screenshots.

An authenticated EarthID identity can have a new observed `sub` after an issuer migration or identity lifecycle change; **rebind only after verified email/NRIC matches, conflict checks and the approved policy**, not simply on a client-supplied identifier.

## 6. Test scenarios developers must cover

| Case | Expected |
| --- | --- |
| `sub = native:person@example.org`, verified email matches app user | Candidate found by **verified normalized email** |
| Same email in mixed case / whitespace | Normalize **email only**, exact `sub` left unchanged |
| `sub` changes but verified email remains same | Recheck link policy, conflicts, audit before rebind; don't silently upgrade roles |
| `email_verified = false` and `sub` looks like email | **No automatic email association** |
| Verified NRIC matches, email absent | NRIC candidate path under approved scope/policy |
| NRIC and email resolve to different local accounts | **Conflict**, do not merge |
| Same verified email appears in multiple application users | **Conflict**, no arbitrary first-row choice |
| Email reassigned to another human | Prevent silent privileged account takeover with proof/approval |
| Previously assigned staff account disabled | Deny despite successful EarthID login |
| Authenticated public applicant not preapproved as staff | Applicant only (if JIT allowed), **never admin/staff** |
| No email and no NRIC identity evidence | Pending verification or explicit policy; no automatic pairing |
| Browser sends email/NRIC not present in validated IdP result | Ignore for identity pairing |
| Provider later adopts immutable non-email subject | Do not break local IDs; follow coordinated migration plan |

## 7. What should EarthID itself improve?

The current subject format creates a **standards-alignment and lifecycle risk**. An **immutable opaque subject** would better honor OpenID Connect's non-reassignment guarantee and avoid relying on email-shaped values.

Any provider-side fix must include:
- Stable subject assignment for new users, including native and external IdP identities.
- Preservation of existing users across email changes, external-provider relinking and identity mergers.
- Migration aliases or a controlled conversion for already-linked relying applications.
- A backwards-compatibility plan covering logout, refresh tokens, userinfo, session lookup, API audit and application account mappings.
- Explicit regression tests for duplicate email, verified NRIC conflict, subject change, and account reassignment.

**This guide is a client-side integration safeguard, not a claim that the subject identifier defect has been fixed in EarthID Enterprise.**

## Further reading

- [New Application SSO-first design](new-application-sso.md)
- [Existing application account linking](existing-app-sso.md)
- [Linked EarthID Account UI](linked-account-profile.md)
- [Best Practices](best-practices.md)
- [FAQ](FAQ.md)
- [OIDC Core — Claim Stability and Uniqueness](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability)

**All sample identifiers are fictional.** The implementing organization provides the actual Issuer URL, Client ID, approved scopes, claims and identity-governance rules. Do not embed real deployment or user details in this public guide.
