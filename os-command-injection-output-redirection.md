# Blind OS Command Injection - Output Redirection

## Vulnerability Name

Blind OS command injection with output redirected to a web-accessible file.

## Description

The feedback form executed a shell command containing user-supplied data, but command output was not returned directly. The application served product images from `/var/www/images/`, so the injected command redirected `whoami` output into a file inside that directory. The file was then retrieved through the image endpoint.

## Exploitation Steps

1. Captured the feedback form request in Burp Proxy and sent it to Repeater.
2. Confirmed the command output was not returned directly in the response.
3. Injected a shell command that redirected `whoami` output into `/var/www/images/output.txt`.
4. Requested `/image?filename=output.txt` to read the generated file.
5. Confirmed the OS user appeared and the lab banner changed to `Solved`.

## Payloads Used

Injected email value:

```text
x||whoami>/var/www/images/output.txt||
```

Retrieval URL path:

```text
/image?filename=output.txt
```

Observed command output:

```text
peter-4KADWO
```

## Mitigation Techniques

1. Do not concatenate feedback fields into shell commands.
2. Use fixed command arguments or safe APIs when server-side processing is needed.
3. Validate email and text fields with strict allowlists before downstream processing.
4. Prevent application write access to public static directories unless required.
5. Run the web service with least-privilege file-system permissions.

## Key Learnings

Blind command injection is still exploitable when command output can be redirected to a location the attacker can later retrieve.
