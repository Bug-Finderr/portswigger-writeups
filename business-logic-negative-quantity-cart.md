# High-Level Logic Flaw with Negative Quantities

## Vulnerability Name

Cart total manipulation using negative product quantities.

## Description

The cart accepted negative quantities and applied them directly to the total. By adding a negative quantity of another product, the attacker could reduce the basket total enough to purchase an expensive item within their store credit.

## Exploitation Steps

1. Logged in as `wiener:peter` and confirmed the available store credit.
2. Captured a cart add request in Burp Proxy and sent it to Repeater.
3. Added product 19 with quantity `-13` to reduce the basket total.
4. Added the leather jacket with quantity `1` and checked the final cart total.
5. Checked out and confirmed the lab banner changed to `Solved`.

## Payloads Used

```text
POST /cart
productId=19&redir=PRODUCT&quantity=-13
```

```text
POST /cart
productId=1&redir=PRODUCT&quantity=1
```

## Mitigation Techniques

- Enforce positive quantity ranges server-side.
- Reject cart states with negative line totals or negative quantities.
- Recalculate totals from normalized cart data before checkout.
- Add workflow tests for unusual but syntactically valid input values.

## Key Learnings

Valid-looking numeric fields still need business validation. A cart should not accept quantities that make no real-world sense.
