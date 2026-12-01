## Title
OLO Total price manipulation using negative quantities
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://upserve.pwnedbox.site/

The application does not properly validate product quantities during the checkout process. By intercepting the order placement request using Burp Suite and modifying an item's quantity from `1` to `-1`, an attacker can manipulate the order calculation.

The application accepts the negative quantity and uses it to reduce the total payable amount. This allows an attacker to place an order while paying less than the legitimate order amount.

## Steps to Reproduce

1. Open [https://upserve.pwnedbox.site/](https://upserve.pwnedbox.site/) and log in using a valid account.
2. Add BreadPudding and Chocolate Brownie to the cart and navigate to checkout.
3. Intercept the **Place Order** request using Burp Suite.
4. Change the Chocolate Brownie `quantity` from `1` to `-1` in the JSON request body.
5. Forward the modified request and observe that the order is successfully placed for **$3.32 instead of $17.32**.

## POC (Proof of Concept)

**Screenshot 1:** Original checkout total of $17.32 and intercepted request.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/488147a3-0340-45e9-8d32-37a4584b1d63" />

**Screenshot 2:** Modified quantity set to -1 in Burp Suite.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/f1ea0365-8b32-49d8-bb3f-ba3f6c5ab2a7" />

**Screenshot 3:** Successful order receipt showing a negative item quantity and total charged of $3.32.

<img width="1916" height="1018" alt="image" src="https://github.com/user-attachments/assets/640c70a1-2e1b-46c5-9cbb-310bd78e5d04" />


## Impact

- Allows attackers to manipulate order quantities and reduce the final payable amount.
- Can cause financial losses through unauthorized price manipulation.
- Can compromise order records, inventory calculations, and checkout integrity.

## Remediation

- Enforce server-side validation to accept only positive integer quantities greater than zero.
- Calculate product prices, subtotals, taxes, and final totals exclusively on the server.
- Reject manipulated checkout requests before creating orders or processing payments.
