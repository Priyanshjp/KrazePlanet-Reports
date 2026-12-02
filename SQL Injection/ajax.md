## Title
UNION SQLi - U.S. Dept Of Defense
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://ajax.pwnedbox.site/

The online application submission functionality appears vulnerable to Time-Based Blind SQL Injection through the `entryid` parameter. User-controlled input is processed in a database query without proper parameterization, potentially allowing SQL expressions to execute and cause measurable response delays.

## Steps to Reproduce


1. Open the DoD IT Personnel Portal: https://ajax.pwnedbox.site/
2. Navigate to the Apply Online section.
3. Fill in the required application form fields with test data and submit the form.
4. Intercept the submission request using Burp Suite Proxy.
5. Send the intercepted POST request to Burp Suite Intruder.
6. Identify the `entryid` parameter in the request body.
7. Test the following time-delay payload:

   `-sleep(10)`

8. Run the Intruder attack and compare the response times.
9. Observe the unusually delayed response associated with the injected payload.


## POC (Proof of Concept)

Screenshot 1: Application submission form and intercepted POST request showing the submitted parameters in Burp Suite.

<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/c11d9c24-4f76-4109-8ba2-0b5611b992a4" />

Screenshot 2: Burp Suite Intruder results showing the injected payload, delayed response time, and HTTP 504 status.

<img width="1918" height="1010" alt="image" src="https://github.com/user-attachments/assets/e46b8cc7-2ecd-47cc-9478-9999e6ebf18f" />


## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May cause database resource exhaustion and application availability issues through repeated time-consuming queries.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user-controlled input before processing database queries.
- Apply least-privilege database permissions and configure appropriate query execution timeouts.
