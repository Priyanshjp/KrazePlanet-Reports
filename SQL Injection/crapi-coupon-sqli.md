## Title
crAPI - SQL Injection: UNION/Error-Based via apply_coupon coupon_code
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://crapi-coupon-sqli.pwnedbox.site/

The coupon application API appears vulnerable to SQL Injection through the `coupon_code` field. User-controlled input is processed in a database query without adequate parameterization.

An attacker may be able to inject SQL expressions and use time delays to infer information from the underlying database.

## Steps to Reproduce

1. Open the application: https://crapi-coupon-sqli.pwnedbox.site/
2. Navigate to the Apply Coupon section.
3. Enter a valid coupon code, such as `TRAC075`.
4. Click **Apply Coupon** and intercept the request using Burp Suite Proxy.
5. Send the intercepted request to Burp Suite Intruder.
6. Identify the `coupon_code` field in the JSON request body.
7. Test the following time-delay payload:

   `'1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

8. Execute the Intruder attack and compare the response times.
9. Observe the delayed responses for the injected payload.

## POC (Proof of Concept)

Screenshot 1: Apply Coupon functionality and intercepted POST request showing the API endpoint and request body.

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/038714c1-c938-457f-8eb0-0e0cecfd4e7c" />

Screenshot 2: Burp Suite Intruder results showing the injected SQL payload, delayed response times, and corresponding HTTP response.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/188d8f3f-49dc-4d18-9f33-ae911b15b120" />


## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could expose or compromise coupon-related records and other application data.
- Repeated time-consuming database queries may degrade application performance and availability.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict coupon-code input before processing it in database queries.
- Apply least-privilege database permissions and configure appropriate query execution timeouts.
