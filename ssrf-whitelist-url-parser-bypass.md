# SSRF Whitelist Bypass via URL Parser Confusion

## Vulnerability Name

Whitelist-based SSRF filter bypass using embedded credentials and double-encoded fragment.

## Description

The stock checker attempted to allow only URLs containing the trusted stock host. The validation and request libraries parsed the URL differently, allowing a payload that appeared to reference `stock.weliketoshop.net` while the backend request was sent to `localhost`.

## Exploitation Steps

1. Captured the stock-check request in Burp Proxy and sent it to Repeater.
2. Confirmed the endpoint only accepted URLs that appeared to contain the trusted stock host.
3. Built a URL with embedded credentials syntax and a double-encoded fragment marker.
4. Pointed the parsed backend request at the localhost admin delete endpoint.
5. Replayed the request and confirmed the lab banner changed to `Solved`.

## Payloads Used

```text
POST /product/stock
stockApi=http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

## Mitigation Techniques

- Parse and normalize URLs once using the same URL parser used for the outbound request.
- Validate the final resolved hostname and IP address immediately before the request.
- Reject embedded credentials, fragments, double encoding, and redirects for server-side fetches.
- Deny loopback and internal network ranges after DNS resolution.

## Key Learnings

String-based URL whitelists are brittle. URL components must be canonicalized and checked against the actual destination used by the HTTP client.
