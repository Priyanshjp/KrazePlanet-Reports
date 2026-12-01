## Title
An attacker can buy marketplace articles for lower prices as it allows for negative quantity values leading to business loss
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://marketplace.pwnedbox.site/

The application does not properly validate product quantities during bulk purchases. By modifying an item's quantity to a negative value in the intercepted request, an attacker can reduce the total purchase amount and complete an order at a lower price, resulting in financial loss to the marketplace.

## Steps to Reproduce

1. Open https://marketplace.pwnedbox.site/ and log in using a valid account.
2. Add the **3000 Words ($180)** and **500 Words ($40)** articles to the order builder and proceed to the order review page.
3. Intercept the purchase request using Burp Suite.
4. Change the `article_500` quantity from `1` to `-1` in the JSON request body.
5. Forward the modified request and observe that the order is successfully placed for **$140 instead of $220**.

## POC (Proof of Concept)

Screenshot 1: Original order total of $220 and intercepted purchase request.

<img width="1918" height="1031" alt="image" src="https://github.com/user-attachments/assets/55915946-5b88-4ac8-a7bf-75d2d87c5a5f" />

Screenshot 2: Modified `article_500` quantity set to `-1` in Burp Suite.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/3f9fd063-9256-41bd-b5ff-b70a8ce9e01c" />

Screenshot 3: Successful order receipt showing `-1 × 500 Words`, total charged of $140, and remaining wallet balance of $160.
  
<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/6fd5ac73-2115-4b8d-8ae4-94c12eb05ae1" />

## Impact

- Allows attackers to manipulate purchase quantities and obtain marketplace services at reduced prices.
- Can cause financial losses through unauthorized order amount manipulation.
- Can compromise purchase records, wallet balance calculations, and transaction integrity.

## Remediation

- Implement strict server-side validation to accept only positive integer quantities greater than zero.
- Calculate item prices and final purchase totals on the server using trusted product pricing data.
- Reject requests containing negative or invalid quantities before processing payments or creating 
