## Title
Time-Based Blind SQLi - Rocket.Chat
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://events.pwnedbox.site/

The Rocket.Chat event statistics endpoint is vulnerable to Time-Based Blind SQL Injection. The `new` query parameter accepts SQL injection payloads that are processed by the backend without proper parameterization. An attacker can trigger database delays and potentially extract information through time-based SQL injection techniques.

## Steps to Reproduce

1. Open the affected URL directly in your browser: https://events.pwnedbox.site/index.php
2. Navigate to the Rocket.Chat website and intercept the event statistics request using Burp Suite Proxy.
3. Send the intercepted GET request to Burp Suite Intruder.
4. Identify the `new` query parameter as the injection point.
5. Replace its value with the following payload:

   `01 and (select(0)from(select(sleep(10)))a)-- -wxyw`

6. Start the Intruder attack and observe the response times.
7. The injected request takes approximately 10 seconds to receive a response, demonstrating time-based SQL injection.
   
## POC (Proof of Concept)

Screenshot 1: Rocket.Chat website and intercepted event statistics request in Burp Suite.

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/099b88cf-7885-4107-b5eb-6880d9f332e1" />

Screenshot 2: Burp Suite Intruder results showing the injected payload and approximately 10-second response time.

<img width="1916" height="1026" alt="image" src="https://github.com/user-attachments/assets/8898f2fb-d782-4777-a612-0d06a81eb0f3" />

## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of data stored in the application's database.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate and strictly restrict user-controlled input according to expected data types and formats.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
