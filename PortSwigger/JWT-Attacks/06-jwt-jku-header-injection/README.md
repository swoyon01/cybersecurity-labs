# 06 JWT Authentication Bypass via `jku` Header Injection

A write-up / PoC repo for the [PortSwigger Web Security Academy](https://portswigger.net/web-security) lab:
**"JWT authentication bypass via jku header injection"**

> Status: ✅ Solved

## Overview

This lab demonstrates how a JWT (JSON Web Token) validation flow can be bypassed when the server
trusts an attacker-controlled `jku` (JWK Set URL) header without validating it against a whitelist
of trusted domains. By hosting our own JSON Web Key Set (JWKS) and pointing the token's `jku` header
to it, we can forge a token that the server will verify as legitimate — using our own key pair
instead of the server's.

## Vulnerability

The `jku` header in a JWT tells the server where to fetch the public key used to verify the
token's signature:

```json
{
  "kid": "11cc1cc6-ea1c-4a5d-a6d6-3f89e523cf44",
  "alg": "RS256",
  "jku": "https://attacker-controlled-domain/jwks.json"
}
```

If the server blindly fetches whatever URL is in `jku` instead of only trusting its own known
JWKS endpoint, an attacker can:

1. Generate their own RSA key pair.
2. Sign a forged JWT (e.g. with `"sub": "administrator"`) using the **private** key.
3. Host the matching **public** key as a JWKS on a server they control.
4. Set the token's `jku` header to point to that hosted JWKS.
5. The server fetches the attacker's public key, verifies the signature successfully, and
   trusts the forged claims.

## Steps to Reproduce

1. **Capture a valid request**
   Log in as `wiener` and send an authenticated request (e.g. `GET /my-account?id=wiener`) to
   Burp Repeater.

2. **Inspect the JWT**
   Use Burp's JWT Editor / JSON Web Token tab to view the header and payload:
   ```json
   // Header
   { "kid": "11cc1cc6-ea1c-4a5d-a6d6-3f89e523cf44", "alg": "RS256" }

   // Payload
   { "iss": "portswigger", "exp": 1797188258, "sub": "wiener" }
   ```

3. **Generate a new RSA key pair**
   In Burp's **JWT Editor Keys** tab: `New RSA Key` → `Generate` → `OK`. This creates a local
   JWK with a `kid` of its own.

4. **Host a malicious JWKS**
   On the PortSwigger exploit server, create a response at `/jwks.json` (or similar) containing
   only the **public** portion of your generated key:
   ```json
   {
     "keys": [
       {
         "kty": "RSA",
         "e": "AQAB",
         "kid": "a036ab2f-7e82-41f7-b497-2cc13ce3853c",
         "n": "t1RIjduLcMgd5Q7YEL4_9n1znnlDeueJHjKV5A7sOJ2m31BJYnK32A1PZJe0zm48pNRUAgDmdM-..."
       }
     ]
   }
   ```
   Click **Store**.

5. **Forge the token**
   Back in Repeater, edit the JWT:
   - Set `"sub": "administrator"` in the payload.
   - Set the `jku` header to your exploit server's JWKS URL:
     ```
     "jku": "https://exploit-xxxxxxxxxxxx.exploit-server.net/exploit"
     ```
   - Click **Sign**, choosing the RSA key you generated in step 3, with "Don't modify header"
     unchecked so the `jku` value is preserved.

6. **Send the forged request**
   Send the request with the new token as the session cookie to `/admin`. The server fetches
   your hosted JWKS, verifies the signature against your public key, and grants access as
   `administrator`.

7. **Exploit admin access**
   From the admin panel, delete the `carlos` user:
   ```
   GET /admin/delete?username=carlos
   ```

8. 🎉 Lab marked as **Solved**.

## Screenshots

1. Captured authenticated request with original JWT in Repeater 
 <img width="2559" height="1251" alt="Screenshot_2026-12-13_12_58_17" src="https://github.com/user-attachments/assets/203664b0-5604-4acf-9e5c-cd651982c7f7" />

2. Generating a new RSA key pair in JWT Editor Keys
<img width="2559" height="1251" alt="Screenshot_2026-12-13_13_05_05" src="https://github.com/user-attachments/assets/9028fde0-c22e-4e26-9b84-918396f20206" />

3 Hosting the forged JWKS on the exploit server |
<img width="2559" height="1251" alt="Screenshot_2026-12-13_13_06_51" src="https://github.com/user-attachments/assets/2f6e86e0-e326-4ada-9d25-b13a594e08ec" />

4. Forged JWT with `jku` pointing to attacker JWKS, `sub=administrator`
<img width="2559" height="1251" alt="Screenshot_2026-12-15_05_17_52" src="https://github.com/user-attachments/assets/1e25c633-ee3f-415f-a3ae-ca31ef4064fa" />

5. Admin panel accessed via forged token 
<img width="2559" height="1251" alt="Screenshot_2026-12-15_05_37_56" src="https://github.com/user-attachments/assets/5dc2e3d5-0e7d-4871-99a7-529940929ea9" />

6 Lab solved confirmation 
<img width="2559" height="1251" alt="Screenshot_2026-12-15_05_40_03" src="https://github.com/user-attachments/assets/ecb9f703-db19-4d06-a4dc-dad38639fc06" />


## Root Cause

The server trusted the `jku` header value without validating it against an allowlist of
trusted JWK Set URLs. Any client-supplied `jku` was fetched and used directly for signature
verification.

## Mitigation

- Never derive the signing key's location from unvalidated, attacker-controllable input.
- Maintain a strict allowlist of trusted `jku` hosts/paths and reject anything else.
- Alternatively, don't use `jku` at all — hardcode or statically configure the key(s) used to
  verify tokens on the server side.

## Tools Used

- [Burp Suite Community Edition](https://portswigger.net/burp) v2026.11.2
  - Repeater
  - JWT Editor extension (Keys / Tokens tabs)
- PortSwigger Web Security Academy exploit server

## References

- [PortSwigger: JWT attacks](https://portswigger.net/web-security/jwt)
- [Lab: JWT authentication bypass via jku header injection](https://portswigger.net/web-security/jwt/jku-header-injection)

## Disclaimer

This repository documents work performed on a legally provided, intentionally vulnerable
training environment (PortSwigger Web Security Academy). Do not use these techniques against
systems you do not own or do not have explicit authorization to test.
