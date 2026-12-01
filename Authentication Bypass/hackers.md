## Title
Email Verification code bypass in account registration process
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hackers.pwnedbox.site/

The application is vulnerable to an email verification bypass during account registration. The verification endpoint does not securely enforce the verification result on the server side. By modifying the response in Burp Suite, an invalid verification attempt can be treated as successful, allowing the registration process to continue without verifying ownership of the email address.

## Steps to Reproduce

1. Open https://hackers.pwnedbox.site/ and register a new account.
2. Enter an incorrect OTP and intercept the verification response using Burp Suite.
3. Change `"success": false` to `"success": true` and forward the response.
4. Observe that the account becomes verified without a valid OTP.

## POC (Proof of Concept)

**Screenshot 1:** Verification fails with an incorrect OTP.

<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/c7e7400b-f8c5-47c3-8954-70142dd00890" />

**Screenshot 2:** Response modified to indicate successful verification.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/7cabb6da-15eb-4b1f-b8b5-85d9156e8194" />

**Screenshot 3:** Account successfully registered and email marked as verified.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/e4ab4e42-cdb2-455e-bce4-ef211bda23db" />


## Impact

- Allows users to bypass email ownership verification.
- Enables account registration using email addresses without proving ownership.
- May facilitate fake account creation and abuse of application features.

## Remediation

- Validate OTPs exclusively on the server side.
- Never trust client-side response modifications to determine verification status.
- Implement OTP expiration, attempt limits, and secure verification-state management.
