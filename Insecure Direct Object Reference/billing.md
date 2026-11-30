## Title
SwiftCart - Insecure Order Invoice Disclosure
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://billing.pwnedbox.site/

The application is vulnerable to IDOR due to missing ownership-based authorization in the order invoice functionality.

An authenticated user can access their invoice using `id=6`. By changing the ID to `1`, the application displays another user's invoice without verifying ownership.

The exposed information includes the customer's name, email address, shipping address, masked payment details, tracking number, and purchased products.

## Steps to Reproduce

1. Log in to the application using a normal test account.
2. Navigate to the My Orders section.
3. Select an order and click on View Invoice.
4. Observe the order details URL, for example: https://billing.pwnedbox.site/index.php?action=order&id=6
5. Modify the order ID from `6` to `1` in the URL.
6. Press Enter to access the modified URL.
7. Observe that the application displays another user's order details without proper authorization.

## POC (Proof of Concept)

### Screenshot 1: My Orders Page

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/e4cf68d9-e0b5-4aff-8dea-590ed823f19d" />

### Screenshot 2: Original Order Invoice (Order ID: 6)

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/ac10642b-aa6e-4fa8-81b5-51a7edac08ef" />

### Screenshot 3: Unauthorized Access to Another User's Invoice (Order ID: 1)

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/3c4b1504-06ab-4626-aab6-65c99f52464d" />

## Impact
- Allows authenticated users to access other customers' invoices and order details without authorization.
- Exposes sensitive customer information, including names, email addresses, shipping addresses, and order history.
- May expose payment-related metadata and tracking information, leading to privacy violations and potential targeted attacks.

## Remediation
- Enforce server-side authorization checks to verify that every requested order belongs to the currently authenticated user.
- Retrieve order records using both the order identifier and the authenticated user's ID instead of relying solely on user-controlled identifiers.
- Apply centralized access-control checks to all invoice, order-detail, and related endpoints, and return HTTP 403 or 404 for unauthorized requests.
