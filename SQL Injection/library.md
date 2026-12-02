## Title
CRUD SQL Injection - Book Management
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://library.pwnedbox.site/

The application's book search functionality appears vulnerable to SQL Injection through the GET parameter `q`. Testing with time-based SQL injection payloads produced a significant delay in the server response, indicating that user-controlled input may be executed within a database query without proper parameterization.

## Steps to Reproduce

1. Open https://library.pwnedbox.site/ in your browser.
2. Navigate to the book search field.
3. Enter a test search term and intercept the request using Burp Suite.
4. Send the captured request to Burp Suite Intruder.
5. Set the GET parameter `q` as the injection position.
6. Test the following payload:

   `1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`

7. Compare response times between normal and injected requests.
8. Observe the significant response delay for the injected payload.

## POC (Proof of Concept)

Screenshot 1: Book search functionality and intercepted GET request showing the `q` parameter in Burp Suite.

<img width="1916" height="1018" alt="image" src="https://github.com/user-attachments/assets/a094ea99-a501-4429-aa14-d9b5b89bbb2a" />

Screenshot 2: Intruder results showing the SQL injection payload and approximately 10-second delayed response.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/f77d3d17-cb33-4b31-a9bf-bddf1eba0085" />


## Impact

- May expose sensitive database information.
- Could compromise confidentiality and integrity of application data.
- May enable unauthorized database operations depending on privileges.

## Remediation

- Use prepared statements and parameterized queries.
- Validate and safely handle all user-controlled search input.
- Restrict database permissions and disable detailed SQL error messages.
