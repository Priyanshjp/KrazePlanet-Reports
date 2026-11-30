## Title
CodeShack - Race Condition in OTP Resend Limit Bypass

## Description
**Affected URL:** https://counter.pwnedbox.site/

The application implements a resend limit to restrict the number of OTP verification emails a user can request.

During testing, multiple resend requests were sent simultaneously using Burp Suite Repeater's parallel request functionality. The server processed multiple requests successfully, allowing several OTP emails to be generated despite the configured resend restriction.

This indicates a potential race condition in the OTP resend rate-limiting mechanism.

## Steps to Reproduce

1. Open https://counter.pwnedbox.site/verify.php and log in using a registered email address.
2. On the OTP verification page, click **Resend Code** and intercept the POST request to `/resend.php` using Burp Suite.
3. Send the request to Repeater, create multiple copies, and group them together.
4. Configure the group to send all requests in parallel and execute them simultaneously.
5. Check the HTTP responses and email inbox to verify that multiple OTP emails are received despite the resend limit.
## POC (Proof of Concept)

Screenshot 1: Intercepted POST request to `/resend.php` through Burp Suite.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/7f1277c4-7108-4b88-aad4-b45929f7662c" />

Screenshot 2: Burp Repeater configured to send multiple requests in parallel. The server returns a successful response with `resend_count: 8` and `remaining_resends: 0`.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/681a2349-45e9-496e-a6ed-90c9a73cbd8b" />

Screenshot 3: Temporary email inbox showing multiple OTP verification emails received during testing.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/218e0108-2efe-4c8c-8a1d-cfea94e718b6" />


## Impact
- Attackers may bypass OTP resend restrictions by sending concurrent requests.
- Repeated OTP generation may result in email flooding and unnecessary resource consumption.
- Users may receive multiple verification codes, causing confusion and potentially disrupting the account verification process.

## Remediation
- Implement atomic OTP resend operations using database transactions, row-level locking, or atomic counter updates to ensure concurrent requests cannot bypass rate limits.
- Enforce server-side rate limiting with strict per-account and per-email resend limits, cooldown periods, and synchronized counters. Ensure these controls remain consistent across multiple application instances.
- Generate OTPs securely, invalidate previous codes when a new OTP is issued, enforce OTP expiration and single-use validation, and reject duplicate or excessive resend requests.
