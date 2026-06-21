# Basic SSRF Against Localhost Admin

## Vulnerability Name

Server-side request forgery against the local admin interface.

## Description

The stock checker accepted a user-controlled URL and fetched it server-side. By changing the stock API URL to point at `localhost`, the request reached the internal admin interface from a trusted local context and deleted the target user.

## Exploitation Steps

1. Captured the stock-check request in Burp Proxy and sent it to Repeater.
2. Replaced the `stockApi` value with the localhost admin delete URL.
3. Replayed the modified request through `/product/stock`.
4. Opened the homepage and confirmed the lab banner changed to `Solved`.

## Payloads Used

```text
POST /product/stock
stockApi=http://localhost/admin/delete?username=carlos
```

## Mitigation Techniques

- Do not allow user-controlled full URLs in server-side fetches.
- Use allowlisted service identifiers instead of arbitrary URL parameters.
- Block loopback, link-local, and private network targets at the fetch layer.
- Enforce authorization on admin actions independently of request source.

## Key Learnings

The server's network position can bypass controls that block normal users. SSRF parameters must be constrained before any server-side request is made.
