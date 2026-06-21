# SQL Injection - UNION Attack Retrieving Credentials

## Vulnerability Name

SQL injection UNION attack to retrieve user credentials.

## Description

The product category filter was vulnerable to a `UNION SELECT` injection. The query returned two columns, which allowed the `username` and `password` fields from the `users` table to be appended directly into the product listing output.

## Exploitation Steps

1. Captured the category filter request in Burp Proxy and sent it to Repeater.
2. Confirmed the number of returned columns and the text-rendering column.
3. Injected a `UNION SELECT` against the `users` table.
4. Copied the administrator credentials from the response.
5. Logged in as `administrator` and confirmed the lab banner changed to `Solved`.

## Payloads Used

Credential extraction:

```text
' UNION SELECT username,password FROM users--
```

## Mitigation Techniques

1. Use prepared statements for all database queries.
2. Validate category values against a strict allow-list.
3. Store passwords using salted one-way hashes.
4. Restrict database permissions for the web application account.
5. Add monitoring for common SQL injection keywords such as `UNION SELECT`.

## Key Learnings

Once column count and text-compatible columns are known, `UNION SELECT` can turn a normal listing page into a data extraction channel.
