## Title
Blind SQLi - MTN Group
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://customers.pwnedbox.site/

The login functionality is vulnerable to Time-Based Blind SQL Injection through the `pin` parameter. User-controlled input is processed in a database query without proper parameterization, allowing SQL injection payloads to introduce conditional time delays.

## Steps to Reproduce

1. Open the affected URL directly in your browser: https://customers.pwnedbox.site/index.php
2. Navigate to the MTN customer login form.
3. Enter any test phone number and PIN, then click the Continue button.
4. Intercept the login POST request using Burp Suite Proxy.
5. Send the intercepted request to Burp Suite Intruder.
6. Identify the `pin` parameter as the injection point.
7. Test the following time-based SQL injection payload in the `pin` parameter:

   `1'XOR(94102#if(now()=sysdate(),sleep(10),0))XOR'Z`

8. Start the Intruder attack and compare the response times.
9. Observe that the injected request takes approximately 10 seconds to receive a response, indicating a time-based SQL injection condition.


## POC (Proof of Concept)

Screenshot 1: MTN customer login form and intercepted POST request in Burp Suite.

<img width="1912" height="1017" alt="image" src="https://github.com/user-attachments/assets/cd7c05eb-7007-4759-bb2d-655cb1d4c8d7" />

Screenshot 2: Intruder results showing the SQL injection payload and approximately 10-second response time.

<img width="1918" height="1007" alt="image" src="https://github.com/user-attachments/assets/a481d9b2-c208-47b8-9025-4c141267573b" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of customer information stored in the database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate the PIN input against the expected format and reject unexpected characters or malformed input.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
