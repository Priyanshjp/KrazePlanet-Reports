## Title
Admin Authentication Bypass Lead to Admin Account Takeover
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://adminpanel.pwnedbox.site/

The application is vulnerable to an authentication bypass due to improper handling of login responses. During testing, the login request returned an unsuccessful authentication response. By modifying the response in Burp Suite and changing the authentication status to `true` with a success message, the application granted access to the administrator dashboard without valid authentication.

This allowed access to the UPS Shipment Administration Portal, including shipment reports, customer information, and administrative features.

## Steps to Reproduce

1. Open https://adminpanel.pwnedbox.site/ and submit the login form.
2. Intercept the login response using Burp Suite.
3. Modify the response authentication status to `true` and forward it.
4. Observe successful access to the administrator dashboard.

## POC (Proof of Concept)

**Screenshot 1:**  Login response showing authentication failure.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/db216f44-eb9a-4344-89ab-9c6fc71584f6" />

**Screenshot 2:** Modified response showing successful authentication.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/659683db-cca9-4bc8-9589-b5a4f2176e4b" />

**Screenshot 3:**  Unauthorized access to the UPS administration dashboard and shipment reports.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/c3084bf6-7119-4875-9dca-c9da556d9b86" />


## Impact

- Allows unauthorized access to the administrator dashboard.
- Exposes customer information, including shipment and tracking details.
- May allow unauthorized access to administrative functions and sensitive business operations.

## Remediation

- Perform authentication and authorization checks exclusively on the server side.
- Never trust client-side response values to establish authenticated sessions or assign privileges.
- Implement secure session validation and role-based access control for all administrative endpoints.
