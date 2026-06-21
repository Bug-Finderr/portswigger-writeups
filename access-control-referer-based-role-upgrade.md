# Referer-Based Access Control Bypass

## Vulnerability Name

Privilege escalation through trust in the `Referer` header.

## Description

The application protected the role-upgrade endpoint by checking whether the request appeared to come from the admin panel. Because this decision relied on the client-controlled `Referer` header, a normal user could forge the header and submit the admin role-change request.

## Exploitation Steps

1. Logged in as `wiener:peter`.
2. Captured the role-upgrade request in Burp Proxy and sent it to Repeater.
3. Added a `Referer` header pointing to `/admin`.
4. Replayed the request and followed the redirect to `/admin`.
5. Opened the account page and confirmed the lab banner changed to `Solved`.

## Payloads Used

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
Referer: https://0aee00f10332503582207e52006c007b.web-security-academy.net/admin
```

## Mitigation Techniques

- Do not use `Referer` as an authorization control.
- Enforce role checks server-side on every privileged endpoint.
- Require authenticated administrator sessions for role changes.
- Use CSRF defenses separately from authorization checks.

## Key Learnings

Headers sent by the browser can be edited by an attacker. Authorization must come from trusted server-side session and role state, not request metadata.
