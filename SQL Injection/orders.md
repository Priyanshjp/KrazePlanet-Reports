## Title
Integer-based SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://orders.pwnedbox.site/

The place search functionality is vulnerable to SQL Injection through the GET parameter `name_to_find`. The application appears to process user-controlled input without proper SQL query parameterization. Testing with a time-delay SQL injection payload caused the server response to take approximately 10 seconds, indicating that SQL injection may be possible.

## Steps to Reproduce

1. Open https://orders.pwnedbox.site/ in your browser.
2. Navigate to the **Find Place With Your Name** functionality.
3. Enter `new york` in the search field and submit the request.
4. Capture the GET request using Burp Suite.
5. Send the request to Burp Suite Intruder and configure the `name_to_find` parameter as the injection point.
6. Test the following SQL injection payload:

   `'1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

7. Compare the response time with a normal search request.
8. Observe that the injected request takes approximately 10 seconds to receive a response.
   
## POC (Proof of Concept)

Screenshot 1: Place search functionality showing the `name_to_find` parameter and the intercepted GET request in Burp Suite.

<img width="1916" height="1017" alt="image" src="https://github.com/user-attachments/assets/ec77990a-d36c-461b-8427-c3f7c5906af1" />

Screenshot 2: Burp Suite Intruder results showing the injected SQL payload and approximately 10-second response delay.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/6e851c1b-6c4d-47dd-85a6-215c9aa962b2" />

## Impact

- May allow attackers to extract sensitive database information using SQL injection techniques.
- Could expose confidential application data and compromise database confidentiality and integrity.
- Depending on database privileges, may enable unauthorized database operations and further compromise of the application.

## Remediation

- Replace dynamically constructed SQL queries with prepared statements and parameterized queries.
- Apply strict server-side input validation and safely handle all user-controlled search values.
- Restrict database account privileges, disable unnecessary database functionality, and prevent database errors from being exposed to users.
