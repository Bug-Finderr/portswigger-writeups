# XXE - External Entity File Read

## Vulnerability Name

XXE file disclosure through the XML stock-check request.

## Description

The stock-check endpoint parsed XML input and returned unexpected `productId` values in the response. By defining an external entity that referenced `file:///etc/passwd` and using that entity as the `productId`, the XML parser read a local server file and reflected its contents in the error response.

## Exploitation Steps

1. Captured the XML stock-check request in Burp Proxy and sent it to Repeater.
2. Added a `DOCTYPE` declaration defining an external entity for `file:///etc/passwd`.
3. Placed `&xxe;` inside the `productId` field.
4. Replayed the modified XML request.
5. Confirmed `/etc/passwd` content appeared in the response and the lab banner changed to `Solved`.

## Payloads Used

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE test [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck>
  <productId>&xxe;</productId>
  <storeId>1</storeId>
</stockCheck>
```

Observed response started with:

```text
Invalid product ID: root:x:0:0:root:/root:/bin/bash
```

## Mitigation Techniques

1. Disable external entity resolution in XML parsers.
2. Disable DTD processing unless it is strictly required.
3. Use safer data formats for simple request bodies.
4. Validate XML input against a strict schema.
5. Run services with least-privilege file-system access.

## Key Learnings

The most useful sink may be the field that is reflected in an error. In this lab, placing the entity in `productId` exposed the file contents, while `storeId` only returned a normal stock value.
