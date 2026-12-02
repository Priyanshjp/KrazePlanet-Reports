## Title
Boolean-blind SQLi - inDrive
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://api.pwnedbox.site/

The API endpoint used by the inDrive campaign winner-generation functionality is vulnerable to Time-Based Blind SQL Injection. User-controlled input within the URL path is processed in a database query without proper parameterization, allowing SQL injection payloads to trigger conditional time delays.


## Steps to Reproduce

1. Open the affected URL directly in your browser: https://api.pwnedbox.site/
2. Navigate to the inDrive campaign page and locate the Random Winner Generator functionality.
3. Trigger the winner-generation functionality and intercept the API request using Burp Suite Proxy.
4. Send the intercepted GET request to Burp Suite Intruder.
5. Identify the user-controlled path segment after `/number_trips/1/` and before `/phone` as the injection point.
6. Test the following payload:

   `5 and (select(0)from(select(sleep(10)))a)-- -wxyw`

7. Start the Intruder attack and compare the response times.
8. Observe that the injected request takes approximately 10 seconds to receive a response, indicating a time-based SQL injection condition.

## POC (Proof of Concept)

Screenshot 1: inDrive campaign page and intercepted API request in Burp Suite.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/026ba15c-bb14-4f49-a37c-651c1b64e35f" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and approximately 10-second response time.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/481991b9-8efe-440f-8898-e8941f1a8a18" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of information stored in the application's database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user-controlled path parameters according to their expected data types and formats.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
