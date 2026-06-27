# Application Security
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.1**

## Overview
Application security encompasses the practices, tools, and techniques used to find and fix security vulnerabilities in software throughout its development lifecycle. This video covers secure software development practices, code analysis, application hardening, and the security controls that protect applications in production.

## Key Topics Covered

### Secure Software Development Lifecycle (SSDLC)

#### Integrating Security into Development
- Security must be considered at every phase of software development — not bolted on after the fact.
- **SSDLC phases:**
  1. **Requirements:** Define security requirements alongside functional requirements.
  2. **Design:** Threat modeling; identify security risks in the architecture.
  3. **Development:** Secure coding practices; code reviews.
  4. **Testing:** Security testing (SAST, DAST, penetration testing).
  5. **Deployment:** Secure configuration; hardening.
  6. **Maintenance:** Patch vulnerabilities; monitor for new threats.

#### Shift Left Security
- Move security activities earlier ("left") in the development process.
- Cheaper and easier to fix vulnerabilities in design/development than in production.
- Cost of fixing a bug increases dramatically at each later phase.

### Threat Modeling
- A structured approach to identifying potential threats to an application **during the design phase**.
- **Common methods:**
  - **STRIDE:** Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege.
  - **PASTA (Process for Attack Simulation and Threat Analysis):** Risk-centric methodology.
  - **DREAD:** Damage, Reproducibility, Exploitability, Affected Users, Discoverability (scoring model).
- **Output:** List of identified threats; risk ratings; recommended mitigations.

### Code Analysis Tools

#### SAST (Static Application Security Testing)
- Analyzes **source code** or compiled binaries **without executing** the application.
- "White box testing" — has access to code.
- Finds vulnerabilities early in development (before the app is running).
- Can be integrated into CI/CD pipelines to automatically scan code on every commit.
- **Types of findings:** SQL injection, XSS, buffer overflows, insecure function usage, hardcoded credentials, weak crypto.
- **Tools:** Checkmarx, Veracode, Snyk Code, SonarQube, Semgrep.
- **Limitations:** High false positive rate; may not catch logic errors or runtime-only vulnerabilities.

#### DAST (Dynamic Application Security Testing)
- Tests the application **while it's running** by sending malicious/unexpected input and observing responses.
- "Black box testing" — doesn't need source code access.
- Simulates what an attacker would do from the outside.
- **Finds:** Input validation failures, authentication issues, misconfigurations, injection vulnerabilities.
- **Tools:** OWASP ZAP (free), Burp Suite, Acunetix, HCL AppScan.
- **Limitation:** Only tests what's exposed through the running interface; may miss issues deep in code.

#### IAST (Interactive Application Security Testing)
- Combines elements of SAST and DAST.
- Instruments the running application (inserts monitoring code).
- Observes application behavior from within while it's being exercised by normal tests or users.
- More accurate than SAST or DAST alone.

#### SCA (Software Composition Analysis)
- Scans an application's dependencies (open-source libraries) for known vulnerabilities.
- Checks against CVE databases.
- **Critical because** most applications include many third-party libraries.
- **Tools:** Snyk, OWASP Dependency-Check, Black Duck, GitHub Dependabot.

### Secure Coding Practices

#### Input Validation
- Validate ALL user input before processing.
- Check: Type, length, format, range.
- **Server-side validation is mandatory** — client-side validation alone is insufficient (can be bypassed).
- **Allowlist validation** (only accept known-good input) preferred over blocklist.

#### Parameterized Queries / Prepared Statements
- Prevent SQL injection by separating SQL code from user data.
- The database receives the SQL structure and user input separately — user input is never interpreted as SQL code.

#### Output Encoding
- Encode output before inserting user data into HTML, JavaScript, CSS, or URLs.
- Prevents XSS.
- Context-sensitive encoding (HTML encoding, JavaScript encoding, URL encoding).

#### Error Handling
- Never expose detailed error messages to users.
- Log errors server-side with full detail.
- Show users generic error messages.
- Detailed errors reveal: database structure, code paths, server software versions.

#### Cryptographic Practices
- Use strong, current algorithms (AES-256, SHA-256, RSA-2048+, bcrypt).
- Never implement custom cryptography.
- Store passwords using key-stretching algorithms (bcrypt, Argon2, PBKDF2).
- Never hardcode keys or credentials in source code.

#### Secrets Management
- API keys, credentials, connection strings — never in source code.
- Use environment variables, secrets managers (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault).
- Rotate secrets regularly.

### Application Hardening in Production

#### Remove Debug Code
- Debug features, backdoors, and test credentials must not exist in production.

#### Disable Unnecessary Features
- Only expose endpoints, features, and services that are needed for production operation.

#### HTTP Security Headers
- **HSTS:** Force HTTPS.
- **CSP:** Prevent XSS.
- **X-Frame-Options:** Prevent clickjacking.
- **X-Content-Type-Options:** Prevent MIME sniffing.
- **Referrer-Policy:** Control referrer information.

#### WAF (Web Application Firewall)
- Protects web applications from common attacks (SQLi, XSS, CSRF).
- First line of defense while underlying vulnerabilities are patched.

#### Rate Limiting and Throttling
- Limit how many requests a user/IP can make in a time period.
- Prevents brute force, credential stuffing, and scraping.

### Application Sandboxing
- Run applications in an isolated environment (sandbox) that limits what they can access.
- Modern browsers sandbox web content.
- Mobile OS sandbox apps from each other and from the OS.
- Can sandbox suspicious code for analysis.

### Code Signing
- Software developers sign their code with a digital signature.
- Verifies the code: came from the publisher, has not been modified since signing.
- OS validates signatures before execution.
- Users should not run unsigned code from untrusted sources.

## Why This Topic Matters
Application security spans multiple Security+ objectives. Key exam concepts: SAST (static, without executing), DAST (dynamic, requires running application), SCA (dependency/library scanning), parameterized queries (primary SQLi defense), output encoding (primary XSS defense), threat modeling (STRIDE), input validation, error handling, and WAF as a production application protection layer. The OWASP Top 10 is the foundational reference for web application vulnerabilities.
