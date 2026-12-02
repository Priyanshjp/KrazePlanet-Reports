## Title
Referer Header Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://affiliate.pwnedbox.site/

The application is vulnerable to Time-Based Blind SQL Injection through the HTTP `Referer` header. During testing, a SQL time-delay payload supplied through this header caused the server response to take approximately 10 seconds. This indicates that the application may be processing untrusted header data in a database query without proper parameterization.

## Steps to Reproduce

1. Open the affected URL: https://affiliate.pwnedbox.site/
2. Intercept the incoming GET request using Burp Suite Proxy.
3. Send the intercepted request to Burp Suite Intruder.
4. Configure the `Referer` HTTP header as the injection point.
5. Insert the following time-based SQL injection payload into the Referer header:

   `'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

6. Execute the Intruder attack and compare the response times.
7. Observe that the injected request takes approximately 10 seconds to receive a response.
   
## POC (Proof of Concept)

Screenshot 1: SQL Injection Lab 107 showing the Referer header value and the intercepted GET request in Burp Suite.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/63def648-4b5a-4149-a65e-77132ed899cd" />

Screenshot 2: Burp Suite Intruder showing the injected Referer payload and approximately 10-second response delay.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/b62d251e-3202-480d-8b36-891804c70cbc" />

## Impact

- May allow attackers to extract sensitive database information through blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May enable further database exploitation depending on database privileges.

## Remediation

- Use prepared statements and parameterized queries for all database operations involving HTTP headers.
- Treat HTTP headers as untrusted input and implement strict server-side validation.
- Apply least-privilege database permissions and securely handle database errors.
