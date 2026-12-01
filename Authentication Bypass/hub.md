## Title
JSON Response Manipulation Leads to Admin Authentication Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hub.pwnedbox.site/

The application is vulnerable to authentication bypass due to improper handling of login responses. During testing, a login request was submitted with the credentials `admin:admin`, and the server initially returned a response with `"status": "0"` and an empty user type.

Using Burp Suite, the JSON response was modified by changing the status to `"1"` and the user type to `"admin"`. After forwarding the modified response, the application granted access to the Enterprise Management Console with full administrator privileges.

This indicates that the application relies on client-side response values to determine authentication status and user privileges instead of securely validating them on the server side.

## Steps to Reproduce

1. Open `https://hub.pwnedbox.site/` and submit the login form.
2. Intercept the login response using Burp Suite.
3. Modify `"status": "0"` to `"status": "1"` and set `"user_type": "admin"`.
4. Forward the modified response and observe access to the administrator dashboard.
   
## POC (Proof of Concept)

**Screenshot 1:** Initial login request and unsuccessful authentication response.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/ec61091d-b8e5-448a-a9e8-8b0b5e929c95" />

**Screenshot 2:** Modified JSON response with admin privileges.

<img width="1910" height="1012" alt="image" src="https://github.com/user-attachments/assets/689e1f88-80db-4ae0-ac2a-7276257793ef" />

**Screenshot 3:** Successful access to the Enterprise Management Console.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/4494cfad-0ae2-4220-a4b8-0cef34478916" />

## Impact

- Allows unauthorized access to the administrator dashboard.
- May expose sensitive enterprise information and user records.
- Could allow unauthorized administrative operations and compromise application security.

## Remediation

- Enforce authentication and authorization checks exclusively on the server side.
- Never trust client-controlled response values for authentication or role assignment.
- Implement secure session management and server-side role-based access control (RBAC).
