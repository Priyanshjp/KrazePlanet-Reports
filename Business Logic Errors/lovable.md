## Title
Business Logic Bypass Allows Setting “Read Access" Role Without Pro Plan Subscription
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://lovable.pwnedbox.site/

The application restricts the View Access option for project invitation links to users with a Pro subscription. However, the access-level value can be modified in the intercepted request using Burp Suite.

By changing the `access_level` value from `write` to `read`, the application updates the invitation link permission to View Access despite displaying a message that a Pro plan is required. This indicates insufficient server-side validation of subscription-based access restrictions.

## Steps to Reproduce

1. Open the following URL in your browser: https://lovable.pwnedbox.site/index.php?action=project&id=3
2. Log in to the application and open the project.
3. Navigate to the **Share Project** section.
4. Open the **Invite link** access-level dropdown and attempt to select **View access**.
5. Observe that the application displays a message stating that a Pro subscription is required.
6. Enable Burp Suite interception and capture the request generated when changing the invitation link access level.
7. Locate the `access_level` field in the JSON request body and change its value from `write` to `read`.
8. Forward the modified request to the server.
9. Observe that the invitation link permission changes to **View access** despite the account not having a Pro subscription.

## POC (Proof of Concept)

Screenshot 1: View Access option is restricted in the project-sharing settings.
 
<img width="1915" height="1027" alt="image" src="https://github.com/user-attachments/assets/197d5949-205f-4bb0-9863-4a037c8d5930" />

Screenshot 2: Application displays a message stating that a Pro plan is required to enable View Access.

<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/eb4f0cea-2310-4da2-9f3b-4a7c14bb392e" />

Screenshot 3: Original request intercepted in Burp Suite with `access_level` set to `write`.

<img width="1918" height="1026" alt="image" src="https://github.com/user-attachments/assets/b659a451-32a6-4b2f-836c-3ac2685fa39a" />

Screenshot 4: Modified request showing `access_level` changed to `read`.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/262b716c-ed5e-4210-b84e-71b4367845b8" />

Screenshot 5: Invitation link successfully displays **View access** after the modified request is processed.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/0b9a240c-ac97-47a6-abca-ba1898209501" />

## Impact

- Allows users without a Pro subscription to bypass subscription-based feature restrictions.
- Enables unauthorized access to premium project-sharing functionality.
- May cause revenue loss and undermine the application's subscription enforcement mechanism.

## Remediation

- Enforce subscription-based authorization checks on the server for every project-sharing request.
- Reject requests attempting to enable premium features when the authenticated account does not have the required subscription.
- Never rely on client-side restrictions or user-controlled request values to enforce subscription-based permissions.
