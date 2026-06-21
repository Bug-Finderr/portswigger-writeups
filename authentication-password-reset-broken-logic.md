# Password Reset Broken Logic

## Vulnerability Name

Password reset poisoning through trusted hidden form fields.

## Description

The password reset flow accepted the `username` and `temp-forgot-password-token` values submitted by the reset form without properly binding them to the reset link. After requesting a reset for `wiener`, the reset form could be submitted with an empty token and `username=carlos`, allowing Carlos's password to be changed.

## Exploitation Steps

1. Requested a password reset for `wiener` and opened the reset link from the email client.
2. Captured the reset form submission in Burp Proxy and sent it to Repeater.
3. Blanked `temp-forgot-password-token` and changed `username` to `carlos`.
4. Submitted the modified reset request with a new password.
5. Logged in as Carlos and confirmed the lab banner changed to `Solved`.

## Payloads Used

```text
POST /forgot-password?temp-forgot-password-token=
temp-forgot-password-token=&username=carlos&new-password-1=pwned123&new-password-2=pwned123
```

## Mitigation Techniques

- Bind reset tokens server-side to a single account and expiry time.
- Ignore client-submitted account identifiers during token redemption.
- Reject missing, reused, or malformed reset tokens.
- Invalidate reset tokens immediately after successful use.

## Key Learnings

Hidden fields are still client-controlled input. Password reset ownership must come from the server-side token record, not from values submitted by the browser.
