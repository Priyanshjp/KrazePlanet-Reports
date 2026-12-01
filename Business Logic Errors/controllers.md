## Title
Coupon Stacking via Request Replay Allows Applying the Same Discount Multiple Times
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://controllers.pwnedbox.site/

The application allows the same discount coupon to be applied multiple times by replaying the coupon application request.

Although the application displays a restriction stating that only one coupon can be used per order, this restriction is not properly enforced on the server side. By replaying the coupon application request multiple times, an authenticated user can repeatedly apply the same coupon and increase the total discount beyond the intended limit.

## Steps to Reproduce

1. Open https://controllers.pwnedbox.site/ and log in using a valid account.
2. Add a product to the shopping cart.
3. Navigate to the cart and locate the **Coupons & Offers** section.
4. Enter the coupon code `WELCOME20` and click **Apply**.
5. Intercept the POST request to `/subdomains/controllers/cart/apply-coupon` using Burp Suite.
6. Send the intercepted request to Burp Repeater.
7. Replay the same coupon application request multiple times (7 applications in this demonstration).
8. Return to the shopping cart and observe that the same coupon has been applied repeatedly.
9. Proceed to checkout and complete the order.
10. Observe that the order is successfully placed despite the coupon stacking restriction.

## POC (Proof of Concept)

**Screenshot 1:** The cart displays the `WELCOME20` coupon and the application states that only one coupon can be used per order.
  
<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/5753ee09-ef8f-409c-93a2-2c604016d675" />

**Screenshot 2:** The coupon application request is captured and replayed using Burp Suite.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/97f14a0f-1b6d-405b-ba1d-54ebfdc119fd" />

**Screenshot 3:** The cart displays a coupon discount of ₹11,853 against the original subtotal of ₹14,999.

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/fcfa19e7-2a95-45c5-9d2b-22e959735afb" />

**Screenshot 4:** The order is successfully completed, and the application confirms that the coupon stacking vulnerability was exploited by applying `WELCOME20` seven times.

<img width="1916" height="1020" alt="image" src="https://github.com/user-attachments/assets/5fdd4d03-a18a-47c9-99cc-c06b20da41af" />

## Impact

- Allows users to obtain discounts beyond the intended promotional limit by repeatedly applying the same coupon.
- Can cause direct financial losses through unauthorized reductions in order values.
- Undermines promotional restrictions and the integrity of the application's pricing and checkout process.

## Remediation

- Enforce coupon usage restrictions on the server side and prevent the same coupon from being applied more than once per order.
- Implement atomic coupon redemption and validate coupon application state to prevent request replay and duplicate processing.
- Recalculate discounts and final order totals on the server using validated coupon rules before accepting checkout or payment.
