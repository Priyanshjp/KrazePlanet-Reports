## Title
Time-based Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://inventory.pwnedbox.site/

The student records directory search functionality is vulnerable to Time-Based Blind SQL Injection through the GET parameter `search`. Testing with a time-delay SQL injection payload caused the server response to be delayed by approximately 10 seconds. This indicates that user-controlled input may be processed directly within a database query without proper parameterization.

## Steps to Reproduce

1. Open https://inventory.pwnedbox.site/directory.php in your browser.
2. Enter a test value in the student records search field and click **Search**.
3. Intercept the GET request using Burp Suite.
4. Send the captured request to Burp Suite Intruder.
5. Configure the `search` parameter as the injection point.
6. Test the following time-based SQL injection payload:

   `'1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

7. Compare the response time with a normal search request.
8. Observe the approximately 10-second delay in the injected request.

## POC (Proof of Concept)

Screenshot 1: Student records directory search functionality and intercepted GET request containing the `search` parameter.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/36563d91-0bc2-40c9-8b1a-1dce3865d789" />

Screenshot 2: Burp Suite Intruder results showing the time-based SQL injection payload and approximately 10-second response delay.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/91f69c21-1d93-4298-94dc-3481073492ee" />


## Impact

- May allow attackers to extract sensitive database information through blind SQL injection techniques.
- Could compromise the confidentiality and integrity of student records and other database information.
- May enable unauthorized database operations depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and safely handle user input before processing database queries.
- Apply least-privilege database permissions and disable unnecessary database error disclosure.
