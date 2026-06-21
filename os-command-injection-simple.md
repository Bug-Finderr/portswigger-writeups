# OS Command Injection - Simple Case

## Vulnerability Name

OS command injection in the stock-check request.

## Description

The product stock checker passed request parameters into an operating-system command. By appending a shell metacharacter and a new command to the `storeId` parameter, the application executed `whoami` and returned the command output in the response.

## Exploitation Steps

1. Opened a product page in Burp's browser and captured the stock-check request in Burp Proxy.
2. Sent the request to Burp Repeater.
3. Appended `;whoami` to the `storeId` parameter.
4. Replayed the modified stock-check request.
5. Confirmed the OS user appeared in the response and the lab banner changed to `Solved`.

## Payloads Used

```text
storeId=1|whoami
```

Observed command output:

```text
peter-akDRtr
```

## Mitigation Techniques

1. Avoid calling shell commands with user-controlled input.
2. Use safe platform APIs instead of shelling out.
3. If command execution is unavoidable, pass arguments as a fixed array and validate against an allowlist.
4. Run the application with least-privilege OS permissions.
5. Log and alert on unexpected command execution patterns.

## Key Learnings

Shell metacharacters can turn a data parameter into command syntax when input is concatenated into an OS command.
