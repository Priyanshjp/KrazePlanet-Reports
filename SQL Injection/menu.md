## Title
Time-based Blind SQLi - Zomato
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://menu.pwnedbox.site/

The application is vulnerable to Time-Based Blind SQL Injection in the menu item tagging functionality. The `item_id` parameter is not properly handled before being used in a database query. By injecting a time-delay SQL payload, an attacker can cause the database to execute a delayed operation, confirming SQL injection.

## Steps to Reproduce

1. Open the affected URL: https://menu.pwnedbox.site/index.php
2. Navigate to the **Add Tags to Menu Item** functionality.
3. Enter the required values for the restaurant ID, menu ID, and menu item ID.
4. Select any available tag and submit the request.
5. Intercept the POST request using Burp Suite and send it to Repeater.
6. Identify the `item_id` parameter in the request body.
7. Modify the `item_id` value with the following time-based SQL injection payload:

   `1 AND (select(0)from(select(sleep(15)))a)-- -`

8. Send the modified request and observe the response time.
9. Notice that the server response is delayed by approximately 15 seconds compared with a normal request.

## POC (Proof of Concept)

Screenshot 1: Add Tags to Menu Item functionality and the intercepted POST request in Burp Suite.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/a3524f9f-cc52-41a5-b20a-683ba571bc97" />

Screenshot 2: Modified POST request containing the SQL injection payload in the `item_id` parameter and the delayed server response.

<img width="952" height="1012" alt="image" src="https://github.com/user-attachments/assets/360405ad-ecf6-454b-a1d7-a33ccdbc41e0" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate the `item_id` parameter as a strictly typed integer on the server side.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
