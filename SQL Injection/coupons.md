## Title
UNION SQLi - Automattic
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://coupons.pwnedbox.site/

The WooCommerce coupon usage reporting functionality is vulnerable to Time-Based Blind SQL Injection through the `coupon_codes` parameter. User-supplied input is processed in a database query without proper parameterization, allowing SQL expressions to execute and introduce measurable delays in server responses.

## Steps to Reproduce

1. Open the WooCommerce Store: https://coupons.pwnedbox.site/
2. Log in using the authorized administrator account.
3. Navigate to WooCommerce → Reports.
4. Open the **Coupons by Date** report.
5. Enter a test value in the Coupons field and click **Update**.
6. Intercept the resulting GET request using Burp Suite.
7. Send the request to Burp Suite Intruder.
8. Identify the `coupon_codes` parameter as the injection point.
9. Test the following time-delay payload:

   `'1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

10. Run the Intruder attack and compare the response times.
11. Observe that the injected request takes approximately 10 seconds to receive a response.


## POC (Proof of Concept)

Screenshot 1: WooCommerce Coupons by Date report and the intercepted request in Burp Suite.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/fd9fea30-b621-40fc-a032-05aa58a3adc3" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and approximately 10-second response time.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/40dd854c-6112-4ed8-80f6-f4ddf7daea10" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of information stored in the application's database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict coupon input according to its expected format and data type.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
