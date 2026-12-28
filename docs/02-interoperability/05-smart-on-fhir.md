# SMART on FHIR

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain how SMART on FHIR lets an app discover an EHR's authorization server, launch, and obtain scoped access to FHIR data.
- Distinguish the EHR launch and standalone launch, and say what each request parameter (`launch`, `aud`, `state`, PKCE) defends against.
- Read and design SMART scopes: resource, launch-context, identity and refresh scopes, including v2 granular scopes.
- Describe how Backend Services authorizes a system with no user present.

## What SMART on FHIR is

SMART (Substitutable Medical Applications, Reusable Technologies) App Launch is the HL7 implementation guide that profiles OAuth 2.0 and OpenID Connect for FHIR. It lets a third-party app launch from inside an EHR or on its own, obtain the user's authorization, and call the EHR's [FHIR API](./01-fhir.md) with a token limited to named resources and operations. Write the app once and it runs against any conformant server.

**Version baseline, as of December 2026.** The latest published release is SMART App Launch **2.2.0** (April 2024). US certification under 45 CFR 170.315(g)(10) requires **2.0.0** (release 1.0.0 expired on 1 January 2026), and 2.2.0 is available to developers voluntarily through SVAP. The launch, PKCE and scope rules in this chapter are the same in 2.0.0 and 2.2.0. See [FHIR profiles and regulation](./06-fhir-profiles-us-ca.md) for the full mandate table.

## Step 0: discovery

An app should not hard-code endpoints. Every FHIR server that supports SMART must publish a JSON document at `[base]/.well-known/smart-configuration`:

```json
{
  "issuer": "https://ehr.example.com",
  "jwks_uri": "https://ehr.example.com/.well-known/jwks.json",
  "authorization_endpoint": "https://ehr.example.com/auth/authorize",
  "token_endpoint": "https://ehr.example.com/auth/token",
  "grant_types_supported": ["authorization_code", "client_credentials"],
  "code_challenge_methods_supported": ["S256"],
  "capabilities": ["launch-ehr", "launch-standalone", "client-public",
                   "client-confidential-symmetric", "sso-openid-connect",
                   "context-ehr-patient", "permission-patient",
                   "permission-user", "permission-v2"],
  "scopes_supported": ["openid", "fhirUser", "launch", "launch/patient",
                       "offline_access", "patient/*.rs"]
}
```

`capabilities` tells the client which launch modes, client types and scope syntax the server supports (`issuer` and `jwks_uri` are required once `sso-openid-connect` is listed); `code_challenge_methods_supported` must contain `S256` and must not contain `plain`. Older servers advertised these endpoints in the CapabilityStatement; that mechanism is deprecated.

## The two launch flows

- **EHR launch.** The clinician opens the app from inside the EHR. The EHR calls the app's registered launch URL with two parameters: `iss` (the FHIR base URL) and `launch` (an opaque handle for the session context). The app echoes `launch` in its authorization request and asks for the `launch` scope, so the token response already carries the patient and encounter in context.
- **Standalone launch.** The user opens the app directly (a patient app on a phone, for example) and chooses a provider. There is no `launch` parameter. The app asks for context with a scope such as `launch/patient`, and the authorization server has the user pick or confirm the patient.

After that the two flows are identical: an OAuth 2.0 authorization-code grant with PKCE.

```mermaid
sequenceDiagram
  participant User as User
  participant EHR as EHR and authorization server
  participant App as SMART app
  participant FHIR as FHIR API

  Note over User,App: EHR launch only
  User->>EHR: Opens app from the patient chart
  EHR->>App: GET launch URL with iss and launch
  Note over User,App: Standalone launch starts here
  App->>FHIR: GET .well-known/smart-configuration
  FHIR-->>App: Authorization and token endpoints
  App->>EHR: Authorization request with scope, state, aud, code_challenge
  EHR->>User: Sign in if needed and approve scopes
  EHR-->>App: Redirect with code and state
  App->>EHR: Token request with code and code_verifier
  EHR-->>App: Access token, granted scope, patient context
  App->>FHIR: GET Observation for the patient with Bearer token
  FHIR-->>App: Resources within the granted scope
```

### Worked example: the three messages

**1. Authorization request** (browser redirect; line breaks added):

```http
GET https://ehr.example.com/auth/authorize
  ?response_type=code
  &client_id=my-app
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &launch=xyz123
  &scope=launch+openid+fhirUser+patient%2FObservation.rs+offline_access
  &state=5f1c0d8e-7a3b-4c57-9e0a-2d6f4b1c8a90
  &aud=https%3A%2F%2Fehr.example.com%2Ffhir
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
```

**2. Token request** (back channel):

```http
POST https://ehr.example.com/auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=AUTH_CODE_FROM_REDIRECT
&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
&client_id=my-app
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

A public client sends `client_id` as shown. A confidential client authenticates instead: with HTTP Basic and a client secret (symmetric), or with a signed JWT assertion (asymmetric).

**3. Token response:**

```json
{
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "launch openid fhirUser patient/Observation.rs offline_access",
  "patient": "123",
  "id_token": "eyJ...",
  "refresh_token": "..."
}
```

Read `scope` in the response: the server may grant less than you asked for.

What each parameter is for:

| Parameter | Required by SMART v2 | Defends against |
| --- | --- | --- |
| `code_challenge`, `code_challenge_method=S256`, later `code_verifier` | Yes, for **every** app, public or confidential | Authorization-code interception and injection. The server must reject a token request whose verifier is missing or wrong. |
| `state` | Yes; unpredictable, at least 122 bits of entropy | Cross-site request forgery and session fixation. The app must compare it on return. |
| `aud` | Yes; the FHIR base URL (equal to `iss` in an EHR launch) | Leaking a genuine token to a counterfeit resource server. |
| `launch` | Only in an EHR launch | Binds the request to the EHR session that started it. |
| `redirect_uri` | Yes; must match a pre-registered value exactly | Redirecting the code to an attacker's URL. |

## Scopes: the permission language

SMART uses scopes for three kinds of data.

**Resource scopes** follow `<context>/<resource>.<permissions>`:

- **context**: `patient` (the one patient in context), `user` (whatever the signed-in user may see), `system` (backend, no user).
- **resource**: a FHIR resource type or `*`.
- **permissions** (v2): any of `c` create, `r` read, `u` update, `d` delete, `s` search, always in that order.

```
patient/Observation.rs        read and search Observations for the patient in context
patient/Condition.r           read Conditions by id only
user/MedicationRequest.cruds  full access within the user's own permissions
```

SMART v1 used `.read`, `.write` and `.*`. A v2 server that advertises `permission-v1` treats them as `.rs`, `.cud` and `.cruds`.

**Granular scopes** add a search-parameter suffix. An app that needs laboratory results only asks for:

```
patient/Observation.rs?category=http://terminology.hl7.org/CodeSystem/observation-category|laboratory
```

That scope excludes vital signs, social history and every other Observation category. Certified US EHRs have a floor: [(g)(10)](https://onc-healthit.github.io/api-resource-guide/g10-criterion/) requires category-based granular scopes for `Condition` (encounter diagnosis, problem list, health concern) and `Observation` (laboratory, vital signs, social history, SDOH, survey, clinical test). Support for any other resource or parameter is server-specific; check its documentation.

**Launch-context scopes** ask for context: `launch` (EHR launch), `launch/patient` and `launch/encounter` (standalone, or hints in an EHR launch).

**Identity and session scopes**: `openid` and `fhirUser` return an `id_token` whose `fhirUser` claim is the URL of the Practitioner, Patient or RelatedPerson who signed in. `offline_access` requests a refresh token that outlives the user's session; `online_access` requests one that lasts only while the user stays online.

A scope never grants more than the user or client already has. `user/*.cruds` granted by a nurse still returns only what the nurse's EHR role allows.

## Backend Services: no user present

For server-to-server access (nightly [Bulk Data](./01-fhir.md) export, pipelines) SMART Backend Services uses the OAuth 2.0 client-credentials grant with asymmetric authentication:

1. Register a public key (a JWKS URL, or the JWK Set itself) with the server.
2. For each token request, sign a short-lived JWT (`RS384` or `ES384`) whose `iss` and `sub` are the client ID, whose `aud` is the token endpoint, with an `exp` no more than five minutes ahead and a unique `jti`.
3. POST it to the token endpoint:

```http
POST /auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=system%2FPatient.rs+system%2FObservation.rs
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion=eyJ...
```

There is no refresh token: access tokens are short-lived (the guide recommends five minutes) and the client simply signs a new assertion. What `system/` scopes can reach is whatever the server pre-authorized for that client, so the registration is the access-control decision.

## Choosing a client type

| App | Client type | Authentication at the token endpoint |
| --- | --- | --- |
| Single-page or native app that cannot keep a secret | Public | None; PKCE is the protection |
| Server-side web app | Confidential, symmetric | Client secret |
| Server-side app or backend service that can hold a private key | Confidential, asymmetric | Signed JWT; nothing secret leaves your side |

Prefer asymmetric where the server supports it: a leaked JWKS URL is harmless, a leaked secret is not. [Building a SMART on FHIR app](../08-integration/08-building-smart-app.md) walks through registration, deployment and vendor onboarding.

## Failure modes

- **Hard-coded endpoints** break when a site moves its authorization server. Use discovery.
- **Unvalidated `iss`.** A forged launch link makes the app run discovery against an attacker's server and send it an authorization request. Keep an allow-list of FHIR base URLs.
- **Assuming the requested scope was granted.** Users can deselect scopes, and servers can narrow them. Handle a 403 for a resource you asked for.
- **No refresh token.** Servers decide which clients may have `offline_access`, but certified US EHRs must issue a refresh token valid for at least three months to confidential apps, and to native apps able to keep one secure (45 CFR 170.315(g)(10)). A patient-facing app without one forces a new sign-in whenever the access token expires.
- **Tokens in the browser.** A token in local storage is exposed to any script injected into the page. Keep tokens server-side where you can.
- **Mixed scope versions.** Sending v1 scopes to a v2-only server, or the reverse, can yield a rejected or empty grant; read `capabilities` first.
- **Per-vendor differences.** Supported scopes, context parameters and token lifetimes differ by EHR and by site. Test against each target, not only the public sandbox.

## Lab

[`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop) contains a runnable SMART app in `smart-app/` (FastAPI, tests, Dockerfile). It performs discovery, an authorization-code flow with PKCE, `state` and `aud`, and reads patient data with v2 scopes against the public [SMART App Launcher](https://launch.smarthealthit.org/) sandbox; no registration or cloud account is needed.

```bash
cd smart-app
uv run uvicorn app.main:app --port 8000
```

1. Run a standalone launch, then an EHR launch from the launcher (launch URL `http://localhost:8000/launch`). Note which request carries `launch`.
2. Fetch the sandbox's `.well-known/smart-configuration` and list its `capabilities`.
3. Narrow the Observation scope to laboratory results with a granular scope. Record whether the sandbox honours it and what the summary page then shows.
4. Run the repository's tests (`uv run pytest`), then remove the `state` comparison in a local copy and write the test that catches it.

## Design guidance

- **Request the narrowest scopes that work**, and prefer `patient/` to `user/` when one patient is enough. This is least privilege, which the [HIPAA](../03-compliance/00-hipaa.md) minimum-necessary standard expects, expressed at the API layer.
- **Always send PKCE (S256), `state` and `aud`.** They are required, and each closes a different attack.
- **Discover, do not configure.** Read `.well-known/smart-configuration` per `iss` and cache it briefly.
- **Validate `iss` against an allow-list** before starting authorization.
- **Refresh, do not re-launch.** Use `expires_in`, and treat a failed refresh as a normal event.
- **For backend clients, use asymmetric keys and rotate them**; publish a JWKS URL so rotation needs no re-registration.
- **Log grants, not tokens**: who authorized which scopes for which patient, never the token value.

## Check yourself

1. A clinician opens your app from a patient's chart. Which flow is this, what two parameters does the EHR send, and what does the app get that a standalone launch would have to ask for?
2. Your app needs to read and search laboratory results only. Write the v2 scope, and explain why `patient/*.cruds` is wrong.
3. Which apps must use PKCE under SMART v2, and which challenge method is allowed?
4. What does the `aud` parameter protect against? What does `state` protect against?
5. Where does an app find the authorization and token endpoints, and which field tells it whether the server supports v2 scopes?
6. A nightly job exports data with no user signed in. Which grant, which authentication method and which scope context apply?

## Further reading

- [SMART App Launch 2.2.0](https://hl7.org/fhir/smart-app-launch/) · [App launch and authorization](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [Scopes and launch context](https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html)
- [Conformance and discovery](https://hl7.org/fhir/smart-app-launch/conformance.html)
- [Backend Services](https://hl7.org/fhir/smart-app-launch/backend-services.html) · [Asymmetric client authentication](https://hl7.org/fhir/smart-app-launch/client-confidential-asymmetric.html)
- [RFC 7636: Proof Key for Code Exchange](https://datatracker.ietf.org/doc/html/rfc7636)
- [45 CFR 170.215: API standards adopted for certification](https://www.ecfr.gov/current/title-45/section-170.215)
- [SMART App Launcher sandbox](https://launch.smarthealthit.org/)
