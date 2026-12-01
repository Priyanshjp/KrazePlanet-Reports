## Title
Client-Side Price Manipulation Allows Purchasing Any Product for $1
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://stitchly.pwnedbox.site/

The application is vulnerable to price manipulation because the product price is accepted from client-controlled request data. By intercepting the Add to Cart request in Burp Suite and changing the unit price from 5800 cents to 1 cent, the product was added to the cart at $0.01 instead of its original price of $58.00. The manipulated price was also accepted during checkout.

## Steps to Reproduce

1. Open https://stitchly.pwnedbox.site/ and log in.
2. Select a product and click **Add to Cart**.
3. Intercept the POST request in Burp Suite and change `unit_price_cents=5800` to `unit_price_cents=1`.
4. Forward the request and proceed to checkout.
5. Observe that the product is purchased at the manipulated price.
   
## POC (Proof of Concept)

**Screenshot 1:** Original product price is $58.00 and the intercepted request contains `unit_price_cents=5800`.

<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/1b866c15-1561-49e0-8ee3-fc7affde6504" />

**Screenshot 2:** Modified request with `unit_price_cents=1`.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/22e407f9-d75b-4ea8-91ea-027c1e7e8f5c" />

**Screenshot 3:** Cart displays the product price as $0.01.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/369da8ef-cfba-4113-9462-0e98f9aa0025" />

**Screenshot 4:** Order confirmation shows the product charged at $0.01, with a total charge of $8.01 including shipping.

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/7d813855-93f9-42ae-8999-7eab886cbd82" />

## Impact

- Allows customers to purchase products at unauthorized, manipulated prices.
- Can cause direct financial losses to the business.
- May be exploited repeatedly to abuse the purchasing and checkout process.

## Remediation

- Calculate product prices exclusively on the server using trusted product records.
- Ignore client-supplied prices and validate product IDs, quantities, and applicable discounts.
- Recalculate and verify the complete order total on the server before payment processing.
