# Excessive Trust in Client-Side Price Controls

## Vulnerability Name

Business logic flaw through trusted hidden price field.

## Description

The cart workflow trusted a client-supplied `price` parameter when adding products. By modifying the hidden price value before submitting the cart request, the leather jacket could be purchased for a value below the user's available store credit.

## Exploitation Steps

1. Logged in as `wiener:peter` and opened the leather jacket product page in Burp's browser.
2. Captured the add-to-cart request in Burp Proxy and sent it to Repeater.
3. Changed the hidden `price` value from `133700` to `1`.
4. Replayed the request, checked out, and confirmed the low cart total was accepted.
5. Verified the lab banner changed to `Solved`.

## Payloads Used

```text
POST /cart
productId=1&redir=PRODUCT&quantity=1&price=1
```

## Mitigation Techniques

- Never trust client-side price, discount, or quantity constraints.
- Calculate product prices server-side from trusted product records.
- Validate cart totals again during checkout.
- Treat hidden form fields as attacker-controlled input.

## Key Learnings

Hidden fields are only a UI convenience. If pricing data is accepted from the browser, users can rewrite the business transaction.
