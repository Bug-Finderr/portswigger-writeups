# 2FA Broken Logic

## Vulnerability Name

Two-factor authentication bypass through a trusted `verify` cookie.

## Description

The 2FA flow used a client-controlled `verify` cookie to decide which user's MFA code should be generated and checked. By logging in as `wiener`, changing `verify` to `carlos`, and requesting the 2FA page, a code was generated for Carlos. The code could then be brute-forced against the same endpoint while keeping `verify=carlos`.

## Exploitation Steps

1. Logged in as `wiener:peter` in Burp's browser and captured the `/login2` flow.
2. Changed the `verify` cookie from `wiener` to `carlos` and requested `/login2` in Burp Repeater.
3. Sent the 2FA POST request to Burp Intruder and used the four-digit `mfa-code` as the payload position.
4. Kept `verify=carlos` while testing codes until a successful redirect appeared.
5. Loaded Carlos's account page and confirmed the lab banner changed to `Solved`.

## Payloads Used

```text
Cookie change: verify=carlos

POST /login2
mfa-code=1777
```

## Mitigation Techniques

- Store the pending 2FA user identity server-side.
- Do not trust client-controlled cookies or parameters for account selection.
- Rate-limit and lock out repeated MFA attempts.
- Use short-lived MFA challenges bound to a single authenticated pre-2FA session.

## Key Learnings

MFA protects the wrong account if the server lets the client choose which account the code belongs to. Account identity during 2FA must be tied to server-side session state.
