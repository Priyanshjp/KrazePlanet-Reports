## Title
X-Forwarded-For Header Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://proxy.pwnedbox.site/

The application is vulnerable to Time-Based Blind SQL Injection through the HTTP `X-Forwarded-For` header. During testing, a SQL time-delay payload inserted into this header caused the server response to take approximately 10 seconds. This indicates that untrusted header data may be included in a database query without proper parameterization.


## Steps to Reproduce

1. Open the affected URL: https://proxy.pwnedbox.site/
2. Intercept the GET request using Burp Suite Proxy.
3. Send the intercepted request to Burp Suite Intruder.
4. Configure the `X-Forwarded-For` HTTP header as the injection point.
5. Insert the following time-based SQL injection payload:

   `1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

6. Execute the Intruder attack and compare the response times.
7. Observe that the injected request takes approximately 10 seconds to receive a response.

   
## POC (Proof of Concept)

Screenshot 1: SQL Injection Lab 108 showing the X-Forwarded-For header value and intercepted GET request in Burp Suite.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/7e5665a4-25da-49dd-a84e-bada443bd243" />

Screenshot 2: Burp Suite Intruder showing the injected X-Forwarded-For payload and approximately 10-second response delay.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/220cf238-ee9c-4a5a-9890-42571f7b37d7" />

## Impact

- May allow attackers to extract sensitive database information through blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May enable further database exploitation depending on database privileges.

## Remediation

- Use prepared statements and parameterized queries for all database operations involving HTTP headers.
- Treat forwarded headers as untrusted input and implement strict server-side validation.
- Apply least-privilege database permissions and securely handle database errors.
