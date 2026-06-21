# JWT Authentication Bypass via Weak Signing Key

## Vulnerability Name

JWT authentication bypass using a weak HMAC signing secret.

## Description

The application used a JWT session token signed with HS256, but the signing secret was weak enough to brute-force. Once the secret was known, the token payload could be changed from `sub=wiener` to `sub=administrator` and re-signed with a valid signature.

## Exploitation Steps

1. Logged in as `wiener:peter` and captured the JWT session cookie in Burp Proxy.
2. Decoded the JWT header and payload locally.
3. Identified the weak HS256 signing secret and changed `sub` to `administrator`.
4. Re-signed the JWT with the recovered secret.
5. Used the forged token on `/admin/delete?username=carlos` and confirmed the lab solved.

## Payloads Used

```json
{"sub":"administrator"}
```

```text
HMAC-SHA256 secret: secret1
GET /admin/delete?username=carlos
```

## Mitigation Techniques

- Use high-entropy signing secrets for HMAC JWTs.
- Rotate signing keys if a weak secret may have been exposed.
- Enforce strong key generation and storage through a secrets manager.
- Prefer asymmetric signing where key distribution requirements justify it.

## Key Learnings

JWT integrity depends on the strength of the signing key. If the key can be guessed, every claim in the token becomes attacker-controlled.
