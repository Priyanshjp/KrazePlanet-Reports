## Title
Authentication Bypass Leads to Complete Account Takeover
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mtnbusiness.pwnedbox.site/

The application is vulnerable to authentication bypass due to improper handling of login responses. During testing, a login attempt using invalid credentials returned an error response. By manipulating the response in Burp Suite and supplying successful authentication data for another user, the application allowed access to that user's account without valid credentials.

The issue was demonstrated by accessing the victim's MoMAD account, exposing account details, wallet balance, campaign information, and other dashboard data.

## Steps to Reproduce

1. Open https://mtnbusiness.pwnedbox.site/ and submit login credentials.
2. Intercept the `/app/login` response using Burp Suite.
3. Manipulate the response to return successful authentication data for the victim account.
4. Forward the response and observe access to the victim's dashboard.

## POC (Proof of Concept)


**Screenshot 1:** Success response containing account information.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/0c4bf67a-29fb-4724-8d0d-866a7ac37c79" />

**Screenshot 2:** Login attempt with invalid credentials.

<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/d8fb17c4-060d-42ae-b3e9-c5ee4e7a9cf5" />

**Screenshot 3:** Response containing the victim's account details.

<img width="1915" height="1018" alt="image" src="https://github.com/user-attachments/assets/308bfb93-0131-47c5-b56d-aca5b8e9b069" />

**Screenshot 4:** Successful access to the victim's MoMAD account.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/2f8777d0-9ad9-4d0b-b384-0672f83fea6b" />

## Impact

- Allows unauthorized access to another user's account.
- Exposes sensitive business information, including wallet balance and campaign details.
- May enable unauthorized actions within the victim's account.

## Remediation

- Enforce authentication and session creation exclusively on the server side.
- Never trust client-controlled or modified response data for authentication.
- Implement server-side authorization checks on every protected endpoint.
