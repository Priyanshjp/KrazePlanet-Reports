## Title
String SQLi - U.S. Dept Of Defense
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://publications.pwnedbox.site/

The DoD Research Publications Management System appears vulnerable to SQL Injection through the `pub_group_id` parameter on the publications endpoint.

The application processes user-controlled input in a database query without adequate parameterization. An attacker may be able to inject SQL expressions and use time delays to infer information from the database.

## Steps to Reproduce

1. Open the application: https://publications.pwnedbox.site/
2. Navigate to the Publications section.
3. Select a publication group, such as `CS-2019`.
4. Intercept the request using Burp Suite Proxy.
5. Identify the `pub_group_id` parameter in the GET request.
6. Send the request to Burp Suite Intruder.
7. Test the following payload in the parameter:

   `'+(select*from(select(sleep(10)))a)+'`

8. Execute the Intruder attack and compare the response times.
9. Observe the approximately 10-second delay for the injected request.

## POC (Proof of Concept)

Screenshot 1: Publications Management System showing the publication group and intercepted GET request containing the `pub_group_id` parameter.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/f259a7eb-244f-4f7b-9d85-31ea9347b89d" />

Screenshot 2: Burp Suite Intruder results showing the SQL injection payload, delayed response time, and corresponding HTTP response.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/36693987-d5f1-401b-958b-edcc2cf16664" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of publication records and other database information.
- Repeated time-consuming database queries may affect application performance and availability.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user-controlled input before including it in database queries.
- Apply least-privilege database permissions and configure appropriate query execution timeouts.
