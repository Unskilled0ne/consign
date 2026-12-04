# consign

**JWT audience (`aud`) verified — token-audience confusion between services proven blocked both ways in CI.**

Services often share one signing key or one identity provider. If each verifies
only the signature and expiry but **not** the `aud` claim, a token minted for
service A — a low-privilege analytics API — is accepted by service B — the admin
API — because the signature is valid everywhere. `consign` shows service B
accepting service A's token with `aud` unchecked, then rejecting it once `aud` is
verified — on every push, against real PyJWT.

```
token_for_a = JWT with aud="service-a"
verify_unsafe(token_for_a, key)                        ─► decodes at service-b   → CONFUSION (the risk)
verify_safe(  token_for_a, key, audience="service-b")   ─► InvalidAudienceError   → REJECTED
verify_safe(  token_for_a, key, audience="service-a")   ─► accepted               → OK (own service)
verify_safe(  token with no aud, …)                     ─► rejected (aud required) → BLOCKED
verify_safe(  aud=["service-b","service-c"], "service-b")─► accepted               → OK (multi-audience)
```

## How it works

[`consign.py`](consign.py):

- **`verify_safe(token, key, audience)`** — `jwt.decode(..., audience=audience,
  options={"require": ["aud", "exp"]})`. PyJWT raises `InvalidAudienceError` when
  the token's `aud` doesn't include this service, and requires the claim to be
  present. A token whose `aud` is a *list* including this service is accepted.
- **`verify_unsafe`** — decodes with `verify_aud` off, included only to
  demonstrate the cross-service acceptance.

## Run it

Requires Docker. The suite installs the pinned `PyJWT` and runs against the real
engine; no host ports are published.

```bash
bash tests/run_aud.sh
```

Expected tail:

```
 consign jwt audience: 5 passed, 0 failed
```

## Layout

```
consign.py            verify_safe (require + check aud) + verify_unsafe (the demo)
requirements.txt      PyJWT pinned
tests/test_consign.py the two-way proof (service-a token accepted by service-b, then rejected; own-service + multi-aud work)
tests/run_aud.sh      runs it in a pinned Python image against real PyJWT
.github/workflows/    CI: the audience proof + shellcheck
```

## Limits (what this does and does not prove)

- **Give every service a distinct audience and verify it.** The control only works
  if tokens are minted with a specific `aud` and each service checks for its own
  value — don't issue one `aud` for the whole fleet.
- **Verify the issuer too.** Also check `iss` (and, with a provider, the key via
  `kid`/JWKS) so a token from an unexpected issuer is refused; `aud` scopes *who
  it's for*, `iss` scopes *who made it*.
- **This complements signature, expiry and algorithm checks.** Audience is one of
  several claims to validate — pair with the companion `pinion` (algorithm),
  `keystone` (secret strength) and `lapse` (expiry) repos.
- **`verify_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
