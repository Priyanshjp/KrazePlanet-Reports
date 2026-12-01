## Title
Free Trial Abuse via Request Replay and trial_days Tampering Grants Unlimited Pro Access
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://gigboard.pwnedbox.site/

The application allows authenticated users to modify the trial duration through a client-controlled request parameter.

The Pro upgrade request initially contains `trial_days=7`. By intercepting the request using Burp Suite and modifying this value to `365`, an attacker can obtain a Pro trial lasting 365 days instead of the intended 7 days.

The application accepts the modified value without properly enforcing the trial duration on the server side, granting unauthorized extended access to premium features.

## Steps to Reproduce

1. Open https://gigboard.pwnedbox.site/ and log in using a valid account.
2. Navigate to the Upgrade page.
3. Locate the Pro plan and click **Start 7-Day Free Trial**.
4. Intercept the POST request to `/upgrade/trial` using Burp Suite.
5. Observe the original request parameter:
   `plan=pro&trial_days=7`
6. Send the request to Burp Repeater or modify it directly in Burp Proxy.
7. Change the `trial_days` parameter from `7` to `365`.
8. Forward the modified request to the application.
9. Observe that the application successfully activates the Pro trial.
10. Navigate to the Dashboard and verify the trial expiration date.
11. Open the Analytics page and verify that Pro features are accessible.
    
## POC (Proof of Concept)


**Screenshot 1:** The Upgrade page displays the Pro plan with a 7-day free trial.

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/e8ca3e0a-4df2-4e47-b613-b81a1c8a41bc" />

**Screenshot 2:** Burp Suite shows the modified request with `trial_days=365`.

<img width="1915" height="1016" alt="image" src="https://github.com/user-attachments/assets/2b25adaa-e923-45f6-8deb-2e9ab916d490" />

**Screenshot 3:** The application confirms that the Pro trial has started and grants access to Seller Analytics.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/ad75d989-fb02-44bb-bbd0-9826c6d775f3" />

**Screenshot 4:** The Dashboard displays the Pro trial expiration date as 01 Dec 2027, confirming the extended trial duration.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/252eaada-7df6-4f30-b453-c2a8179d5bda" />

## Impact

- Allows users to obtain extended premium access beyond the intended free trial period.
- Can result in financial losses through unauthorized use of paid subscription features.
- Undermines subscription controls and the integrity of the application's trial and billing system.

## Remediation

- Enforce trial duration on the server side using a fixed, predefined value rather than accepting client-controlled duration parameters.
- Validate subscription eligibility and enforce one-time trial restrictions for each eligible account.
- Calculate trial expiration dates and subscription entitlements securely on the server side, independently of client-submitted values.
