## Title
Time-based Blind SQLi - GSA Bounty
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://collector.pwnedbox.site/

The application is vulnerable to Time-Based Blind SQL Injection through the User-Agent HTTP request header. User-controlled header data is processed in a database query without proper parameterization. An attacker can inject SQL time-delay payloads and observe the response time to confirm SQL injection.

## Steps to Reproduce

1. Open the affected URL: https://collector.pwnedbox.site/index.php?url=aa
2. Enter a test value in the CSV Dataset URL field and click **Convert** to generate a request.
3. Intercept the request using Burp Suite Proxy.
4. Send the intercepted GET request to Burp Suite Repeater.
5. Locate the `User-Agent` header in the HTTP request.
6. Append the following time-based SQL injection payload to the existing User-Agent value:

   `'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

7. Send the modified request and observe the server response time.
8. Notice that the response takes approximately 10 seconds, indicating a time-based SQL injection condition.


## POC (Proof of Concept)

Screenshot 1: CSV to JSON Converter functionality and the intercepted GET request in Burp Suite.

<img width="1916" height="1021" alt="image" src="https://github.com/user-attachments/assets/9c268821-53cb-4820-8382-c3de1983ca24" />

Screenshot 2: Burp Suite Intruder results showing the time-delay payload, approximately 10-second response time, and the injected User-Agent header.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/7493e877-a3be-4658-8ea8-e79cb82d0fcf" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations involving HTTP headers.
- Treat HTTP headers as untrusted input and validate or normalize them before processing.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
