## Title
Bypass Email Verification in Customer Portal
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mattermost.pwnedbox.site/

The application appears to allow an account's email verification process to be completed without consistently validating the submitted verification code. During testing, an incorrect code initially returned an error response (`"ok": false`), but a subsequent verification request returned `"ok": true`, allowing access to the account.

This indicates a potential weakness in the server-side email verification mechanism.

## Steps to Reproduce

1. Open https://mattermost.pwnedbox.site/ and register a new account using an email address you control.
2. Open the verification email and note the 6-digit verification code.
3. Submit an incorrect verification code and intercept the `POST /api/v1/users/verify-email-complete` request using Burp Suite.
4. Observe the response indicating that the verification code is incorrect or expired.
5. Continue testing the verification request and observe whether the application returns `"ok": true` despite the incorrect code.
6. If verification succeeds, observe that the application redirects to the account profile.
   
## POC (Proof of Concept)


Screenshot 1: Verification email displaying the 6-digit code and verification response in Burp Suite.

x<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/c5da8233-f442-4dab-bc21-32d39eed07dd" />

Screenshot 2: Incorrect verification code submission returning `"ok": false`.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/189e4a8b-8056-42f8-9fe2-fe87187c2ef9" />

Screenshot 2: Incorrect verification code submission returning `"ok": false`.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/6ae1a5c6-9693-4a75-b959-ccd9ada5eba1" />

Screenshot 4: Account profile page accessible after the verification process.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/c9ba0d33-a1ee-4658-acbe-be56d3e089a5" />


## Impact

- May allow users to verify email addresses without possessing the corresponding valid verification code.
- Can undermine email ownership verification and allow accounts to be registered with unverified email addresses.
- May enable abuse of account registration and weaken trust in email-based security controls.

## Remediation

- Validate every submitted verification code on the server against the correct account and active verification challenge.
- Enforce code expiration, single-use validation, and attempt limits; invalidate verification challenges after successful use.
- Ensure account activation and access to verified-email features are permitted only after successful server-side verification.
