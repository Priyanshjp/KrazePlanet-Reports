## Title
Time-Based Blind SQLi - U.S. Dept Of Defense
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://knowledge.pwnedbox.site/

The publication search functionality is vulnerable to Time-Based Blind SQL Injection through the `authors` POST parameter. The application appears to process user-supplied input without properly parameterizing the database query. During testing, a SQL time-delay payload caused the server response to take approximately 10 seconds, indicating that the input is being interpreted as part of a SQL query.

## Steps to Reproduce

1. Open the application and navigate to the Publications section.
2. Locate the Search Publications form.
3. Enter a test value in the Author(s) field and submit the search request.
4. Intercept the POST request using Burp Suite.
5. Send the intercepted request to Burp Suite Intruder and configure the `authors` parameter as the injection point.
6. Test the following time-based SQL injection payload:

   `aa1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`

7. Execute the Intruder attack and compare the response times.
8. Observe that the injected request takes approximately 10 seconds to receive a response.

## POC (Proof of Concept)

Screenshot 1: Publications search form showing the Author(s) input, intercepted POST request, and search response.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/41248a78-f310-48e9-aa35-382983ff064f" />

Screenshot 2: Burp Suite Intruder showing the SQL injection payload, approximately 10-second response delay, and returned publication data.

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/f41a48fd-5039-4397-9baa-93f746b34068" />

## Impact

- May allow attackers to extract sensitive database information through blind SQL injection.
- Could compromise the confidentiality and integrity of publication records and other database information.
- Depending on database privileges, may enable unauthorized database operations and further application compromise.

## Remediation

- Use prepared statements and parameterized queries for all database operations involving user input.
- Implement strict server-side validation and allow only expected input formats for search fields.
- Apply least-privilege database permissions, restrict unnecessary database functionality, and securely handle database errors.
