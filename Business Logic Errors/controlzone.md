## Title
Product Price Parameter Tampering Allows Purchasing Items Below Listed Price
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://controlzone.pwnedbox.site/

The application does not properly validate product quantities during cart updates. An authenticated user can intercept the cart update request using Burp Suite and modify the quantity to a negative value.

By submitting `quantity=-1`, the application accepts the negative quantity and calculates a negative subtotal for the product. This also affects the overall cart total when multiple products are present.

## Steps to Reproduce

1. Open https://controlzone.pwnedbox.site/ and log in with a valid account.
2. Add a product to the shopping cart.
3. Navigate to the cart and click the **Update** button.
4. Intercept the POST request to `/cart/update` using Burp Suite.
5. Locate the `quantity` parameter and change its value from `1` to `-1`.
6. Forward the modified request.
7. Observe that the application accepts the negative quantity and displays a negative subtotal.
8. Add another product to the cart and observe that the negative subtotal affects the overall cart total.

**Modified Request Parameter:**
`product_id=1&quantity=-1`

## POC (Proof of Concept)

**Screenshot 1:** Original cart showing the NiTHO V80 Bluetooth Gamepad with quantity 1 and subtotal ₹2,299.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/e6c817b3-9d06-4397-a351-2fbaec721a4d" />

**Screenshot 2:** Intercepted cart update request with the quantity modified to `-1`.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/4ff8cab4-a308-4921-a2e6-9b01774b3e4e" />

**Screenshot 3:** Application accepts the negative quantity and displays a subtotal of -₹2,299 and a negative cart total.

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/28c50f9e-46a2-4791-ba36-c1734aea13df" />

**Screenshot 4:** After adding another product worth ₹2,795, the cart displays a manipulated total of ₹496.

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/a9ff4eb8-9c89-4baf-aed7-33268e193f45" />

## Impact

- Allows users to manipulate cart calculations by submitting negative product quantities.
- May result in incorrect order totals and potential financial losses if the manipulated cart is accepted during checkout.
- Can undermine the integrity of the shopping cart and payment calculation process.

## Remediation

- Enforce server-side quantity validation and reject zero, negative, or otherwise invalid quantities.
- Recalculate subtotals and order totals exclusively on the server using trusted product prices and validated quantities.
- Perform strict validation of cart contents and final order totals before allowing checkout or payment processing.
