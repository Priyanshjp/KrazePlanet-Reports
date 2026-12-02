## Title
Blind SQLi - Zomato
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://banners.pwnedbox.site/

The restaurant banner retrieval functionality appears vulnerable to Time-Based Blind SQL Injection through the `res_id` parameter. User-controlled input is processed in a database query without proper parameterization, potentially allowing SQL expressions to execute and introduce measurable response delays.

## Steps to Reproduce

1. Open the application: https://banners.pwnedbox.site/
2. Navigate to the Pizza Palace restaurant page.
3. Open the Dining Out section and click on the available banner offers.
4. Intercept the banner retrieval request using Burp Suite Proxy.
5. Send the intercepted POST request to Burp Suite Intruder.
6. Identify the `res_id` parameter in the request body.
7. Test the following time-delay payload:

   `51-sleep(10)`

8. Run the Intruder attack and compare the response times.
9. Observe the response associated with the injected payload.


## POC (Proof of Concept)

Screenshot 1: Pizza Palace restaurant page and intercepted POST request showing the `res_id` and `city_id` parameters.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/c7a562db-1b68-457d-bea4-46e4f11988e7" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and delayed response time, along with the corresponding HTTP response.

<img width="1918" height="1003" alt="image" src="https://github.com/user-attachments/assets/8b5af4ff-e671-4783-999f-00de312ce39e" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May cause database resource exhaustion and application availability issues through repeated time-consuming queries.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user-controlled input before processing database queries.
- Apply least-privilege database permissions and configure appropriate query execution timeouts.
