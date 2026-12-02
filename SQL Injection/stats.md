## Title
User-Agent Header Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://stats.pwnedbox.site/

The contact form functionality is vulnerable to Time-Based Blind SQL Injection through the HTTP `User-Agent` header. During testing, a SQL time-delay payload inserted into the header caused the server response to take approximately 10 seconds. This indicates that the application may be processing HTTP header input in a database query without proper parameterization.

## Steps to Reproduce

1. Open the affected URL: https://stats.pwnedbox.site/
2. Navigate to the Contact Us form.
3. Fill in the required fields and submit the form while intercepting the request using Burp Suite.
4. Send the intercepted POST request to Burp Suite Intruder.
5. Configure the `User-Agent` header as the injection point.
6. Test the following time-based SQL injection payload in the header:

   ` 'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

7. Execute the Intruder attack and compare the response times.
8. Observe that the injected request takes approximately 10 seconds to receive a response.
   
## POC (Proof of Concept)

Screenshot 1: Contact Us form submission intercepted in Burp Suite Proxy.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/372acb5f-381f-4b0f-9101-6ba0bf8a3b99" />

Screenshot 2: Burp Suite Intruder showing the injected User-Agent payload and approximately 10-second response delay.

<img width="1916" height="1018" alt="image" src="https://github.com/user-attachments/assets/8a8f4479-2288-4ae2-85d8-f9ab4d0063a6" />

## Impact

- May allow attackers to extract sensitive database information through blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May enable further database exploitation depending on database privileges.

## Remediation

- Use parameterized queries and prepared statements for all database operations, including those involving HTTP headers.
- Treat HTTP headers as untrusted input and implement strict server-side validation.
- Apply least-privilege database permissions and securely handle database errors.
