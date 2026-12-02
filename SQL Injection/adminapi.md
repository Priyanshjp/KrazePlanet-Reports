## Title
UNION-Based SQLi - Acronis
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://adminapi.pwnedbox.site/

The Pages API endpoint is vulnerable to Time-Based Blind SQL Injection through the `search` parameter. User-controlled input is incorporated into a database query without proper parameterization, allowing SQL expressions to execute and cause measurable delays in the server response.

## Steps to Reproduce


1. Open the Acronis Admin Panel: https://adminapi.pwnedbox.site/
2. Log in using an authorized administrator account.
3. Navigate to the Pages section.
4. Enter a search value and click the Search button.
5. Intercept the resulting GET request using Burp Suite Proxy.
6. Send the request to Burp Suite Intruder.
7. Identify the `search` parameter as the injection point.
8. Test the following time-delay payload:

   `'1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

9. Run the Intruder attack and compare the response times.
10. Observe that the injected request takes approximately 10 seconds to receive a response.


## POC (Proof of Concept)

Screenshot 1: Acronis Admin Panel Pages section and the intercepted GET request in Burp Suite.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/b3cd2b80-8216-4e3f-afb3-984fde09f2b8" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and approximately 10-second response time.

<img width="1916" height="1021" alt="image" src="https://github.com/user-attachments/assets/a10159d7-daa2-484a-a6f1-b841783a5bfc" />


## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of data stored in the application's database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict search input according to its expected format and data type.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
