# Server-Side Parameter Pollution in REST URL

## Vulnerability Name

Server-side parameter pollution through REST path injection.

## Description

The password reset flow inserted the supplied username into a backend REST API path. By injecting encoded path traversal and a fragment marker, the request could be redirected to an older API version that exposed the administrator `passwordResetToken` field.

## Exploitation Steps

1. Triggered a password reset for `administrator` and captured the request in Burp Proxy.
2. Sent the request to Burp Repeater and tested path manipulation in the `username` parameter.
3. Injected the encoded path to the older `v1` user field endpoint.
4. Read the administrator `passwordResetToken` from the response.
5. Reset the administrator password, logged in, deleted Carlos, and confirmed the lab solved.

## Payloads Used

```text
username=..%2f..%2fv1%2fusers%2fadministrator%2ffield%2fpasswordResetToken%23
```

```text
GET /forgot-password?passwordResetToken=6kkzrv2ori2c1brrwznwp0dpcvarhok0
```

## Mitigation Techniques

- Do not concatenate user input into backend URL paths.
- Canonicalize and validate path parameters before backend requests.
- Reject encoded path separators and fragment/query control characters.
- Avoid exposing sensitive fields through internal API versions.

## Key Learnings

Server-side requests are still attacker-influenced if user input controls path segments. REST paths need the same defensive parsing as query strings.
