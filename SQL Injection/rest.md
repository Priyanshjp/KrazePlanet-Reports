## Title
Boolean-Blind SQLi - Zomato
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://rest.pwnedbox.site/

The consumer onboarding API endpoint is vulnerable to Time-Based Blind SQL Injection. User-controlled input within the sales lead identifier is processed in a database query without proper parameterization. An attacker can inject SQL expressions that cause measurable database response delays.

## Steps to Reproduce


1. Open the affected website directly: https://rest.pwnedbox.site/
2. Navigate to the Register Your Outlet form.
3. Enter the required details and submit the form.
4. Intercept the outgoing PUT request using Burp Suite Proxy.
5. Send the intercepted request to Burp Suite Intruder.
6. Identify the sales lead identifier in the request URL as the injection point.
7. Test the following payload:

   `"XOR(if(now()=sysdate(),sleep(10),0))XOR"Z`

8. Start the Intruder attack and compare the response times.
9. Observe that the injected request takes approximately 10 seconds to receive a response.

## POC (Proof of Concept)

Screenshot 1: Outlet registration form and intercepted PUT request in Burp Suite.

<img width="1916" height="1016" alt="image" src="https://github.com/user-attachments/assets/9fea4dd0-0475-48b5-a064-6c200eebe043" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and approximately 10-second response time.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/50f78cd2-2173-4fad-a0d0-02d08e5ae2f4" />


## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of data stored in the application's database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user-controlled identifiers according to their expected format and data type.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
