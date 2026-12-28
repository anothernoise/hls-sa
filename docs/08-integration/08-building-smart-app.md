# Building a SMART on FHIR app: end-to-end

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Take a SMART on FHIR app from registration to a deployed build, with every request parameter correct against the specification.
- Choose the client type (public, confidential, backend) and the matching client-authentication method.
- Read the token response properly: granted scopes, launch context, expiry and refresh.
- Diagnose the failures that break real SMART launches.

## From "what SMART is" to "ship one"

[SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) explains the standard. This chapter
is the build walkthrough against **SMART App Launch 2.2.0**, the current published version as of
December 2026. US certified EHRs are tested against the 2.0.0 release (see the SMART chapter for
the certification baseline); everything below applies to both, because the PKCE requirement and
the v2 scope syntax arrived in 2.0.0.

```mermaid
flowchart TB
  Reg["1. Register the app<br/>client id, redirect URIs, scopes"] --> Client["2. Pick the client type<br/>public, confidential or backend"]
  Client --> Launch["3. Handle the launch<br/>check iss, run discovery"]
  Launch --> Auth["4. Authorization code with PKCE<br/>then token exchange"]
  Auth --> Call["5. Call the FHIR API<br/>Bearer token, granted scopes"]
  Call --> Refresh["6. Refresh without re-launching"]
  Refresh --> Deploy["7. Deploy<br/>TLS, production registration"]
```

## 1. Register the app

Every EHR vendor runs a developer programme ([Epic on FHIR](https://fhir.epic.com/),
[Oracle Health Millennium Platform APIs](https://docs.oracle.com/en/industries/health/millennium-platform-apis/))
where you register before anything can launch. Registration fixes:

- **Client ID** — the app's identity at that EHR. Expect a different one per vendor and often
  per environment.
- **Redirect URIs** — fixed and fully specified. The value sent at run time must match a
  registered one exactly, including a trailing slash. Register each environment's URI.
- **Scopes** — declared up front and reviewed by the vendor and usually by each health system.
  Ask for the minimum: `patient/Observation.rs`, not `patient/*.cruds`.
- **Launch type and client type** — EHR launch, standalone or backend; public or confidential.
  For asymmetric client authentication you also register a JWKS URL (preferred, because you
  can rotate keys by updating the hosted set) or a JWK Set.

Production access is granted per health system, not per vendor. It is a lead-time item on the
plan, not a coding task (see [EHR integration](./00-ehr-integration.md)).

## 2. Pick the client type

| Client type | Can it keep a secret? | Use for | How it authenticates at the token endpoint |
| --- | --- | --- | --- |
| **Public** | No | Browser single-page apps, native mobile apps | It does not; it sends `client_id` and the PKCE `code_verifier` |
| **Confidential, asymmetric** | Yes (private key) | Server-side web apps | Signed JWT in `client_assertion` (`private_key_jwt`), plus the `code_verifier` |
| **Confidential, symmetric** | Yes (shared secret) | Server-side web apps where the EHR lacks asymmetric support | HTTP Basic with client id and secret, plus the `code_verifier` |
| **Backend service** | Yes (private key) | Server-to-server, no user | Client-credentials grant with a signed JWT, `system/` scopes |

Two rules trip people up.

**PKCE is required for every SMART app, public and confidential.** The specification says all
SMART apps SHALL support Proof Key for Code Exchange ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)),
and servers SHALL support the `S256` challenge method and SHALL NOT support `plain`. A
confidential client sends the verifier **and** authenticates; one does not replace the other.
OAuth 2.1, which makes the same rule general, is still an IETF Internet-Draft as of December
2026, so cite SMART and RFC 7636 as your authority, not OAuth 2.1.

**A secret shipped to a device is not a secret.** Anything embedded in a mobile binary or a
JavaScript bundle can be extracted. Such an app is a public client whatever the registration
form says. For confidential clients the specification prefers asymmetric authentication:
clients must support both RS384 and ES384 signatures, and the authentication JWT must expire
no more than five minutes after it is issued.

## 3. Handle the launch

- **EHR launch.** The EHR opens your registered launch URL with two query parameters: `iss`
  (the EHR's FHIR base URL) and `launch` (an opaque handle for this launch and its context).
  Check `iss` against an allow-list of FHIR endpoints you have registered with before doing
  anything else; otherwise a forged link can point your app, and a user's credentials flow, at
  a server you do not know. Compare the whole normalized URL for exact equality (code below),
  never by string prefix. Keep the `launch` value: you must send it back unchanged in the
  authorization request, together with the `launch` scope.
- **Standalone launch.** There is no `launch` value. The user starts in your app and picks
  their provider; you request `launch/patient` so the EHR asks them to choose (or confirms) a
  patient.
- **Discovery.** Fetch `{iss}/.well-known/smart-configuration` and read
  `authorization_endpoint` and `token_endpoint` from it. Never hard-code them. The same
  document lists `capabilities` (for example `launch-ehr`, `client-public`, `permission-v2`)
  and `code_challenge_methods_supported`, which tells you what this server can actually do.

The issuer check, run before discovery:

```python
from urllib.parse import urlsplit

def normalize(url):
    p = urlsplit(url)
    return (p.scheme.lower(), p.netloc.lower(), p.path.rstrip("/"))

TRUSTED = {normalize("https://ehr.example.org/fhir")}   # one entry per registered FHIR base

def is_trusted_iss(iss):
    p = urlsplit(iss)
    if p.scheme.lower() != "https" or p.query or p.fragment:
        return False
    return normalize(iss) in TRUSTED
```

A prefix test such as `iss.startswith("https://ehr.example.org")` also accepts
`https://ehr.example.org.attacker.example/fhir`. Your app would then run discovery against the
attacker and send the authorization code, the PKCE verifier and any client secret to the
attacker's token endpoint.

## 4. Authorization, then token

Generate a PKCE pair per authorization request:

```python
import base64, hashlib, secrets

verifier = secrets.token_urlsafe(64)   # 86 characters; RFC 7636 allows 43 to 128
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(verifier.encode("ascii")).digest()
).rstrip(b"=").decode("ascii")
```

Redirect the browser to the authorization endpoint. Every parameter below is required by the
specification, except `launch`, which is required for EHR launch and omitted for standalone:

```
GET {authorization_endpoint}?
  response_type=code&
  client_id=my-app&
  redirect_uri=https%3A%2F%2Fapp.example.org%2Fcallback&
  launch=xyz123&
  scope=launch+openid+fhirUser+patient%2FObservation.rs+online_access&
  state=98wrghuwuogerg97&
  aud=https%3A%2F%2Fehr.example.org%2Ffhir&
  code_challenge={challenge}&
  code_challenge_method=S256
```

- `state` is an unpredictable value tied to the user's session. Validate it when the browser
  returns; it is the defence against cross-site request forgery.
- `aud` is the FHIR base URL the token will be used against (the same value as `iss` in an EHR
  launch). It stops a genuine token being leaked to a counterfeit resource server.
- A refresh token is issued only if you ask: `online_access` (usable while the user stays
  online) or `offline_access` (long-lived). The server decides whether to grant it.

The EHR redirects back with `code` and `state`. Exchange the code with a form-encoded POST:

```
POST {token_endpoint}
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=123abc&
redirect_uri=https%3A%2F%2Fapp.example.org%2Fcallback&
code_verifier={verifier}&
client_id=my-app
```

`client_id` in the body is for public apps only. A confidential app omits it and authenticates
instead: with `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`
and a signed `client_assertion`, or with an HTTP Basic header.

The `client_assertion` is a JWT signed with your private key. Its header and claims:

```json
{ "alg": "RS384", "kid": "app-key-1", "typ": "JWT" }
```

```json
{
  "iss": "my-app",
  "sub": "my-app",
  "aud": "https://ehr.example.org/oauth2/token",
  "jti": "9f1c2b7e-4a8d-4f0e-9a51-2f6d3c1b8e44",
  "exp": 1798380300
}
```

`iss` and `sub` are both your `client_id`, `aud` is the token endpoint URL from discovery,
`exp` is at most five minutes ahead, and `jti` is new for every JWT so the server can reject
replays. `kid` selects the public key in your registered key set. A backend service sends the
same kind of assertion with no user, code or redirect:

```
POST {token_endpoint}
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&
scope=system%2FObservation.rs&
client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer&
client_assertion={signed_jwt}
```

For the launched app, the response to the code exchange carries the launch context next to the
token:

```json
{
  "access_token": "eyJhbG...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "launch openid fhirUser patient/Observation.rs online_access",
  "patient": "r4-123-id",
  "refresh_token": "a47txjiipgxkvohibvsm",
  "id_token": "eyJ0eXAi..."
}
```

Read `scope` every time. It is what was **granted**, and it can be narrower than what you
requested. `patient` (and `encounter`, when granted) is your context; do not take a patient id
from a URL or from user input.

**Validate the `id_token` before you use it.** You asked for `openid fhirUser`, so the response
identifies the user. Take the expected issuer from the `issuer` field of the SMART
configuration, not from the token alone, and fetch `{issuer}/.well-known/openid-configuration`
for its `jwks_uri`. Verify the signature, then check that `iss` equals that issuer, `aud`
contains your `client_id` and `exp` is in the future. Only then read the `fhirUser` claim: the
URL of the FHIR resource for the signed-in person (for example a `Practitioner`), absolute or
relative to the FHIR base URL. `fhirUser` is who is using the app; `patient` is whose record is
in context.

## 5. Call the FHIR API

```
GET {iss}/Observation?patient=r4-123-id&category=vital-signs
Authorization: Bearer {access_token}
Accept: application/fhir+json
```

A `patient/Observation.rs` scope allows read and search of that patient's Observations and
nothing else. The token goes in the `Authorization` header only. Never put a token or PHI in a
URL, where it lands in browser history and proxy logs. Expect paging (`Bundle.link` with
relation `next`) and `OperationOutcome` bodies on errors, and code against the
[US Core](../02-interoperability/06-fhir-profiles-us-ca.md) profiles the EHR declares, not
against what the sandbox happens to return.

## 6. Refresh, don't re-launch

Token lifetime is set by the EHR and returned in `expires_in`; read it, do not assume it. When
the access token expires, POST `grant_type=refresh_token` to the token endpoint (with client
authentication for confidential apps) and carry on. If no refresh token was issued, which is a
policy choice some organizations make for public clients, save the user's unsaved work locally
and send them back through authorization with a clear message instead of failing on the next
click.

## 7. Deploy

- **TLS everywhere.** The specification requires sensitive values to travel only over TLS to
  authenticated servers. Plain `http://` is for localhost development only.
- **Keep tokens server-side where you can.** A backend-for-frontend holding tokens in a server
  session, with only a session cookie in the browser, removes the largest class of token theft.
- **Register production redirect URIs and keys** at each health system before go-live, and
  publish keys through a JWKS URL so rotation needs no re-registration.
- **Log for audit.** Record who accessed which patient's data and when, inside your compliance
  boundary, without writing tokens or clinical payloads to the log (see
  [HIPAA](../03-compliance/00-hipaa.md) and the [security review](../10-sa-craft/02-security-review.md)).

## What breaks, and where to look

| Symptom | Usual cause | Check |
| --- | --- | --- |
| Error page before the login screen | `redirect_uri` or `client_id` not registered for this environment | Character-for-character match of the redirect URI |
| `invalid_grant` at the token endpoint | Verifier does not match the challenge, code reused or expired, or a different `redirect_uri` than in step 4 | Store the verifier with the `state`; exchange the code once, immediately |
| Token response has no `patient` | `launch` scope or `launch` parameter missing (EHR launch), or `launch/patient` not requested (standalone) | The authorization request |
| 403 from the FHIR API | Scope not granted, or not approved by this health system | The `scope` value in the token response |
| Works in the sandbox, fails at a hospital | Server supports only v1 scopes, or omits optional data the sandbox returned | `capabilities` in `.well-known/smart-configuration`; test in the vendor sandbox |
| Users sent to log in repeatedly | No `online_access` or `offline_access` requested, or refresh not implemented | Step 6 |

## Lab

[`hls-fhir-interop/smart-app`](https://github.com/anothernoise/hls-fhir-interop/tree/main/smart-app)
is a runnable server-side SMART client (FastAPI, with unit tests and a Dockerfile). It checks
`iss` against an allow-list, runs discovery, performs the authorization-code flow with PKCE
(S256), keeps tokens in a server-side session and refreshes on expiry. It runs against the
public [SMART App Launcher](https://launch.smarthealthit.org/) sandbox with synthetic patients,
with no registration and no cloud account. The rest of that repository (the HL7v2 converter and
sample data) is not built yet.

The sandbox encodes launch options in the URL path, so the lab cannot list one exact `iss`; it
needs an exact scheme and host with the path matched on a segment boundary. A production app
should use the exact comparison from step 3. If your copy of `is_trusted_iss` is a plain
`startswith` test, fix it before reusing any of the code.

1. Run it (`uv run uvicorn app.main:app --port 8000`) and complete a standalone launch.
2. In the launcher, set the app's launch URL to `http://localhost:8000/launch` and do an EHR
   launch. Compare the two authorization requests in your browser's network tab.
3. Break it on purpose: change one character of the redirect URI, then drop the `launch`
   scope, and match each failure to the table above.
4. Add a unit test that passes `https://launch.smarthealthit.org.attacker.example/fhir` to
   `is_trusted_iss` and expects refusal. Make it pass.

## Design guidance

1. Treat PKCE with S256 as non-negotiable for every client type.
2. Prefer a server-side confidential client with asymmetric authentication when the app has a backend; choose a public client only when it truly has none.
3. Drive everything from discovery and the token response. Hard-code no endpoints, scopes or lifetimes.
4. Request the narrowest v2 scopes that do the job; broad scopes delay every security review.
5. Test in each target vendor's sandbox, then in one real customer's non-production environment, before promising a date.

## Check yourself

1. Which SMART apps must use PKCE, and which challenge method must servers support?
2. In an EHR launch, what do you do with the `launch` value, and which scope goes with it?
3. How does the token request of a confidential app differ from that of a public app?
4. Your app asked for `patient/Observation.rs` and `patient/Condition.rs` but gets a 403 on Condition. Where do you look first?
5. Which two scopes ask for a refresh token, and how do they differ?

## Further reading

- [SMART App Launch 2.2.0: launch and authorization](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [scopes and launch context](https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html)
- [RFC 7636 (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636) · [RFC 9700 (OAuth 2.0 security best current practice)](https://datatracker.ietf.org/doc/html/rfc9700) · [OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [SMART App Launcher sandbox](https://launch.smarthealthit.org/) · [Epic on FHIR](https://fhir.epic.com/) · [Oracle Health Millennium Platform APIs](https://docs.oracle.com/en/industries/health/millennium-platform-apis/)
- [SMART on FHIR](../02-interoperability/05-smart-on-fhir.md) · [FHIR](../02-interoperability/01-fhir.md)
