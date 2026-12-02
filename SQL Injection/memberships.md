## Title
Time-Based Blind SQLi - Acronis
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://memberships.pwnedbox.site/

The login functionality is vulnerable to Time-Based Blind SQL Injection through the `log` parameter. User-controlled input is processed in a database query without proper parameterization, allowing SQL expressions to execute and introduce measurable delays in server responses.

## Steps to Reproduce

1. Open the Acronis Membership Portal: https://memberships.pwnedbox.site/
2. Enter a test username or email address and password in the login form.
3. Intercept the login request using Burp Suite Proxy.
4. Send the intercepted POST request to Burp Suite Intruder.
5. Identify the `log` parameter as the injection point.
6. Test the following time-delay payload:

   `'1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

7. Run the Intruder attack and compare the response times.
8. Observe that the injected request takes approximately 10 seconds to receive a response.

## POC (Proof of Concept)

Screenshot 1: Acronis login page and intercepted POST request showing the login parameters in Burp Suite.

<img width="1918" height="1010" alt="image" src="https://github.com/user-attachments/assets/6ce817c1-f8bd-44eb-a085-8b1c504a9f37" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and approximately 10-second response time.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/2c8d7452-0ae6-4614-b65c-f2de1af0f608" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of information stored in the application's database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict username and email input according to expected formats.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
