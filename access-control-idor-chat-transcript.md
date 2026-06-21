# Insecure Direct Object Reference in Chat Transcripts

## Vulnerability Name

IDOR through predictable static transcript filenames.

## Description

The application stored live chat transcripts as text files and allowed direct retrieval by filename. The transcript names used sequential numbers, so changing the requested filename exposed another user's chat history containing credentials.

## Exploitation Steps

1. Opened live chat in Burp's browser and watched the transcript download request in Burp Proxy HTTP history.
2. Sent the transcript request to Burp Repeater.
3. Changed the filename to `/download-transcript/1.txt` and resent the request.
4. Read Carlos's password from the exposed transcript.
5. Logged in as `carlos` and confirmed the lab banner changed to `Solved`.

## Payloads Used

```text
GET /download-transcript/1.txt
```

```text
username=carlos
password=1eyrwb9oz2v42vs63qra
```

## Mitigation Techniques

- Do not expose sensitive records through predictable object references.
- Enforce authorization checks before serving each transcript file.
- Use opaque identifiers that are bound to the requesting user.
- Avoid storing passwords or secrets in support transcripts.

## Key Learnings

Sequential object names are not access control. Every object lookup must verify that the current user is allowed to access that exact object.
