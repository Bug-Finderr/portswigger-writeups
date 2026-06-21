# Blind SQL Injection - Conditional Responses

## Vulnerability Name

Blind SQL injection using boolean response differences.

## Description

The application used a `TrackingId` cookie in a backend SQL query. The query results were not displayed, but the page showed a `Welcome back` message when the injected condition evaluated to true. This boolean difference allowed extraction of the administrator password one character at a time.

## Exploitation Steps

1. Captured a request containing the `TrackingId` cookie in Burp Proxy and sent it to Repeater.
2. Tested true and false SQL conditions and watched for the `Welcome back` response difference.
3. Used Burp Intruder positions to enumerate the administrator password one character at a time.
4. Logged in as `administrator` with the extracted password.
5. Confirmed the lab banner changed to `Solved`.

## Payloads Used

True-condition test, appended to the captured `TrackingId` cookie:

```text
' AND '1'='1
```

False-condition test, appended to the captured `TrackingId` cookie:

```text
' AND '1'='2
```

Password length test, appended to the captured `TrackingId` cookie:

```text
' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)=20)='a
```

First-character extraction test, appended to the captured `TrackingId` cookie:

```text
' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a
```

## Mitigation Techniques

1. Use parameterized queries for cookie-derived values.
2. Treat cookies as untrusted input.
3. Return consistent responses for failed backend conditions.
4. Avoid exposing behavior differences that reveal query truth values.
5. Add detection for suspicious SQL syntax in cookie values.

## Key Learnings

Blind SQL injection does not require visible query output. A reliable one-bit signal, such as the presence or absence of a message, is enough to extract sensitive values.
