# Application Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Application attacks target vulnerabilities in web applications and software. This video covers a broad range of application-layer attack types beyond SQL injection and XSS — including CSRF, SSRF, injection attacks, privilege escalation, directory traversal, and API vulnerabilities.

## Key Topics Covered

### Cross-Site Request Forgery (CSRF / XSRF)

#### What Is CSRF?
- Tricks an **authenticated user's browser** into sending unauthorized requests to a web application on the attacker's behalf.
- Exploits the fact that browsers automatically include cookies (including session cookies) with requests to the associated domain.
- **Analogy:** The website trusts the user's browser → attacker hijacks that trust.

#### How CSRF Works
1. Victim logs into `bank.com`; session cookie is stored in browser.
2. Victim visits attacker-controlled page (via phishing or malicious link).
3. The attacker's page contains hidden code (e.g., an auto-submitting form or an `<img>` tag) that makes a request to `bank.com`:
   ```html
   <img src="https://bank.com/transfer?to=attacker&amount=10000">
   ```
4. The victim's browser automatically includes the bank.com session cookie with this request.
5. The bank processes the transfer as if the victim initiated it.

#### CSRF Defenses
- **CSRF tokens (Synchronizer Token):** Server generates a unique, unpredictable token for each session/form. Form submissions must include the token. The attacker can't know or forge the token.
- **SameSite cookie attribute:** `SameSite=Strict` or `SameSite=Lax` prevents the browser from sending cookies with cross-site requests. Very effective defense.
- **Double Submit Cookie:** Send the CSRF token as both a cookie and a request parameter.
- **Referer header checking:** Verify the request came from the same origin (less reliable).

### Server-Side Request Forgery (SSRF)

#### What Is SSRF?
- Attacker tricks the **server** into making HTTP requests to an unintended destination.
- The server is tricked into fetching a URL supplied by the attacker.
- Can reach internal services not accessible from the internet.

#### What Attackers Do with SSRF
- Access internal services (Redis, databases, Kubernetes API).
- Access cloud metadata service (`http://169.254.169.254/`) to steal instance credentials.
- Scan internal networks (port scan from inside the network).
- Exfiltrate data from internal services.
- **Capital One breach (2019):** SSRF used to access AWS metadata service → temporary credentials stolen → 100 million records accessed.

#### SSRF Defenses
- Block outbound requests to internal IP ranges (RFC1918, loopback, metadata IPs).
- Allowlist valid external URLs.
- Disable or restrict metadata service access (AWS IMDSv2 requirement).
- Network segmentation — limit what the application server can access internally.

### Injection Attacks (Beyond SQL)

#### Command Injection
- User input is passed directly to a system shell command.
- Attacker injects shell commands into the input.
- Example: A web app runs `ping [user-input]`; attacker enters `8.8.8.8; rm -rf /`
- **Defense:** Never pass unsanitized user input to shell commands; use safe APIs that don't invoke a shell.

#### LDAP Injection
- Similar to SQL injection but targeting LDAP directory queries.
- Manipulates LDAP filter syntax to bypass authentication or retrieve unauthorized data.
- **Defense:** Input validation; parameterized LDAP queries.

#### XML Injection / XXE (XML External Entity)
- **XXE:** Exploiting XML parsers that process external entities in XML documents.
- Attacker includes a reference to an external entity in XML input:
  ```xml
  <?xml version="1.0"?>
  <!DOCTYPE test [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
  <test>&xxe;</test>
  ```
- The parser fetches `/etc/passwd` and includes it in the response.
- Can read local files, SSRF, or DoS.
- **Defense:** Disable external entity processing in XML parsers.

#### Header Injection / CRLF Injection
- Injecting `\r\n` (CRLF — Carriage Return Line Feed) characters into HTTP headers.
- Can split HTTP responses, inject additional headers, or perform HTTP response splitting.
- **Defense:** Validate and encode user input used in headers.

### Directory Traversal (Path Traversal)

#### What Is Directory Traversal?
- Attacker manipulates file path parameters to access files outside the intended directory.
- Uses `../` sequences to navigate up the directory tree.
- Example: Application serves files from `/var/www/files/`. Attacker requests `/var/www/files/../../../../etc/passwd` → reads the system password file.

#### Defense
- Validate and sanitize file paths — remove `../` sequences.
- Use allowlists for valid paths/filenames.
- Run the application with minimal filesystem privileges.
- Jail/chroot the web application to restrict accessible directories.

### Privilege Escalation
- Gaining higher privileges than initially granted.
- **Vertical escalation:** Low-privilege user → admin/root.
- **Horizontal escalation:** User accesses another user's resources at the same privilege level.
- **Application-level:** Exploiting flaws in the application's authorization logic (missing access controls, IDOR).

#### IDOR (Insecure Direct Object Reference)
- Application exposes internal identifiers (database IDs) and doesn't verify the user is authorized to access that object.
- Example: `https://app.com/invoice?id=12345` → change to `id=12346` and access another user's invoice.
- **Defense:** Check authorization for every resource access; don't expose internal IDs — use indirect references.

### API Attacks

#### API Abuse
- APIs are increasingly the primary interface for web and mobile applications.
- Attacks: Brute-force API keys, parameter tampering, accessing endpoints without proper authentication.

#### Broken Object Level Authorization (BOLA / IDOR in APIs)
- API doesn't verify that the requesting user is authorized to access the requested object.
- Most common API vulnerability (OWASP API Security Top 10 #1).

#### Excessive Data Exposure
- API returns more data than the client needs; client-side filtering instead of server-side.
- Mobile app may display only some fields, but the raw API response contains sensitive fields.

### Mass Assignment / Parameter Binding
- Frameworks that automatically bind request parameters to object properties.
- Attacker sends parameters that shouldn't be modifiable (e.g., `role=admin`, `is_admin=true`).
- If the framework binds these, attacker escalates privileges.
- **Defense:** Explicitly define which fields can be bound; use allowlists.

### Clickjacking
- Attacker overlays a transparent iframe containing a legitimate site on top of a malicious page.
- Victim clicks what they think is an innocent button but is actually clicking a button on the legitimate site (e.g., "Confirm Transfer").
- **Defense:** `X-Frame-Options: DENY` or `SAMEORIGIN` header; CSP `frame-ancestors` directive.

## Why This Topic Matters
Application attacks cover a wide range of the OWASP Top 10 and are heavily tested on Security+. Key exam topics: CSRF vs. XSS (CSRF exploits the website's trust of the browser; XSS exploits the user's trust of the website), SSRF, directory traversal, command injection, IDOR, and clickjacking. Know the primary defense for each — CSRF tokens, input validation, output encoding, allowlists, and proper authorization checks.
