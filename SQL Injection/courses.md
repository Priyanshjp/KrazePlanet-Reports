## Title
SQL Injection - GET Parameter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://courses.pwnedbox.site/

The application is vulnerable to SQL Injection through the GET parameter `id`. User-controlled input is incorporated into database queries without proper validation or parameterization. Testing confirmed multiple SQL injection techniques and successful database enumeration.

## Steps to Reproduce

1. Open https://courses.pwnedbox.site/?id=1 in your browser.
2. Observe the SQL syntax error displayed by the application.
3. Run SQLmap against the affected URL:`sqlmap -r req.txt --random-agent --level 5 --risk 3 --dbs --tables --columns --time-sec=12 --batch --flush-session --dbms="MySQL"`
4. Observe that SQLmap identifies the `id` parameter as injectable.
5. Observe the retrieved database and table information.

## POC (Proof of Concept)

Screenshot 1: SQL syntax error exposing database error information.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/500c5936-53a5-49c0-9ead-345c47c4cd19" />

Screenshot 2: Burp Suite Intruder responses to SQL time based injection payloads.

x<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/32b611f6-e5e1-405f-a012-2a5abddb9f79" />

Screenshot 3: SQLmap confirms multiple injection techniques.

<img width="1918" height="1010" alt="image" src="https://github.com/user-attachments/assets/213d81a3-691f-41a3-9e2c-3e4e51185fef" />

Screenshot 3: SQLmap confirms multiple injection techniques.

<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/9a746afa-7fd3-459d-84c1-964188677574" />

Screenshot 5: Successful enumeration of 31 MySQL tables.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/aa0924ff-e6c9-4757-9afe-a84412bccad9" />

## Impact

- Unauthorized access to database information and potentially sensitive records.
- Possible exposure of confidential application and user data.
- Potential database modification or deletion depending on privileges.

## Remediation

- Use prepared statements and parameterized queries.
- Apply server-side input validation and type checking.
- Disable detailed SQL errors and enforce least-privilege database permissions.
