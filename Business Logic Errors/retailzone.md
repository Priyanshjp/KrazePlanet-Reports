## Title
Client-Side Price Tampering in Add-to-Cart Lets You Buy Items at Any Price
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://retailzone.pwnedbox.site/

The application allows users to manipulate product prices by modifying the price parameter in the add-to-cart request.

The original price of the Sunscreen SPF 50+ PA++++ product is ₹699. However, by intercepting the add-to-cart request using Burp Suite and changing the `price` parameter from `699` to `6`, the application accepts the modified price.

The manipulated price is reflected in the shopping bag and is also used during order placement, indicating that the application does not properly validate product prices on the server side.

## Steps to Reproduce

1. Open https://retailzone.pwnedbox.site/ and log in using a valid account.
2. Navigate to the Sunscreen SPF 50+ PA++++ product.
3. Observe that the original product price is ₹699.
4. Click **Add to Bag** while Burp Suite interception is enabled.
5. Intercept the POST request to `/subdomains/retailzone/cart/add`.
6. Observe the original request parameter:

   `product_id=19&price=699&size=One+Size`

7. Modify the `price` parameter from `699` to `6`.
8. Forward the modified request to the application.
9. Navigate to the shopping bag and observe that the product price is now displayed as ₹6.
10. Proceed to checkout and complete the order.
11. Open the order confirmation page and verify that the product is listed at ₹6 instead of its original price of ₹699.

## POC (Proof of Concept)



**Screenshot 1:** Original product listing showing the price of ₹699 and the intercepted add-to-cart request.

<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/0eb155f7-7991-43be-a884-7265947ca1dc" />

**Screenshot 2:** Burp Suite showing the modified price parameter set to `6`.

<img width="1915" height="1015" alt="image" src="https://github.com/user-attachments/assets/73449627-9f51-4a46-8ec6-944c28d6ecdf" />

**Screenshot 3:** Shopping bag displaying the manipulated product price of ₹6 and a total of ₹105, including ₹99 delivery charges.

<img width="1918" height="1008" alt="image" src="https://github.com/user-attachments/assets/a0b2fc6c-f3b3-4497-9810-4ed8cae4c12b" />

**Screenshot 4:** Order confirmation showing the product purchased at ₹6 instead of ₹699.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/f375e402-6daf-486a-8ac5-8538a8d627f9" />

## Impact

- Allows attackers to purchase products at arbitrarily manipulated prices, resulting in direct financial losses.
- Can be exploited to bypass intended product pricing and payment validation controls.
- May undermine the integrity of shopping carts, order records, and the application's revenue system.

## Remediation

- Always retrieve product prices from trusted server-side records using the product ID instead of accepting prices submitted by clients.
- Recalculate cart subtotals, discounts, delivery charges, and final order amounts on the server before processing checkout.
- Implement server-side validation to reject modified or inconsistent pricing values and ensure payment amounts match the verified order total.
