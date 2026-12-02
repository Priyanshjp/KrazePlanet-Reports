## Title
SQL Injection - Login Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://login.pwnedbox.site/

The application appears to have an authentication bypass vulnerability involving the `view` parameter. By modifying the parameter value, the application displays an authenticated dashboard without showing a normal login process. The dashboard identifies the session as Guest Operator with the Partner role.

## Steps to Reproduce

1. Open https://login.pwnedbox.site/?view=forgot in your browser.
2. Observe the Forgot Password page.
3. Modify the URL to https://login.pwnedbox.site/?view=' and visit it.
4. Observe that the application displays the MovieXchange Film Operations dashboard.
5. Verify that the page identifies the session as Guest Operator (`admin@movieexchange.com`) with the Partner role.
6. Observe the available DCP Catalog and POS Terminals options.

## POC (Proof of Concept)

Screenshot 1: Forgot Password page displayed with the `view=forgot` parameter.

<img width="1917" height="1015" alt="image" src="https://github.com/user-attachments/assets/e134c80d-b572-4858-97a3-80e7940c645f" />

Screenshot 2: Authenticated MovieXchange dashboard displayed after modifying the `view` parameter, showing the Guest Operator account and Partner role.

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/ff7d1cc4-c68f-452c-9f6e-734b227fcbaa" />

## Impact

- May allow unauthorized access to authenticated application functionality.
- Could expose restricted business information and operational features.
- May enable unauthorized actions depending on the permissions available to the exposed account.

## Remediation

- Enforce server-side authentication and authorization checks on every protected request.
- Validate URL parameters and never use them to determine authentication status or user identity.
- Apply role-based access control and secure session management across protected functionality.
