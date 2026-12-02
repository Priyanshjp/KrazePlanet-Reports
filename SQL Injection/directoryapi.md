## Title
UNION-based SQLi - IntenseDebate
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://directoryapi.pwnedbox.site/

The application is vulnerable to Time-Based Blind SQL Injection through the `siteId` parameter in the Comment History functionality. User-controlled input is processed in a database query without proper parameterization. An attacker can inject SQL time-delay conditions and observe response-time differences to identify the vulnerability.

## Steps to Reproduce

1. Open the affected URL directly in your browser: https://directoryapi.pwnedbox.site/index.php?siteId=1001
2. Navigate to the Comment History functionality.
3. Intercept the GET request using Burp Suite Proxy.
4. Send the intercepted request to Burp Suite Intruder.
5. Identify the `siteId` query parameter.
6. Configure the parameter as the injection point and use the following time-based SQL injection payload:

   `if(now()=sysdate(),sleep(10),0)`

7. Start the Intruder attack and observe the response times.
8. Notice that the injected request takes approximately 10 seconds to receive a response, confirming a time-based SQL injection condition.


## POC (Proof of Concept)

Screenshot 1: IntenseDebate Comment History functionality showing the site ID and intercepted GET request in Burp Suite.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/774e780b-0e0a-4594-9828-7e77238c3b06" />

Screenshot 2: Burp Suite Intruder results showing the time-delay SQL injection payload and approximately 10-second response time.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/cbbc7ff5-e229-4a6c-85f3-2fd6990f9613" />


## Impact

- May allow attackers to extract sensitive database information through time-based blind SQL injection.
- Could compromise the confidentiality and integrity of application data.
- May enable further database exploitation depending on database privileges and application configuration.

## Remediation

- Use prepared statements and parameterized queries for all database operations.
- Validate the `siteId` parameter as a strictly typed integer before processing it.
- Apply least-privilege database permissions and avoid exposing detailed database errors.
