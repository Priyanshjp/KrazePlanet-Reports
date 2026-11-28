## Title
Reflected XSS - URL Encoding Context
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://dashboard.pwnedbox.site/

The application accepts user-controlled input through the `fname` and `lname` GET parameters and reflects the submitted values in the page.

During testing, an XSS payload was supplied through these parameters. Source-code inspection revealed that the application uses PHP's `htmlspecialchars()` with `ENT_QUOTES` for the `fname` parameter, while the `lname` parameter is processed using `urldecode()`.

The tested payload did not demonstrate successful JavaScript execution. The source code confirms output encoding for the first parameter, but URL decoding alone does not establish that the second parameter is protected against XSS.

## Steps to Reproduce

1. Open the following crafted URL directly in the browser: https://dashboard.pwnedbox.site/?fname=Priyanshxop%2527%22%3C%3EScRipT%3Ea%5Cu006cert%281%29%3C%2FScRipT%3E
2. Observe how the supplied input is reflected in the First Name and Last Name fields.
3. Open the page source using `view-source:` and inspect how the submitted values are represented in the HTML.
4. Review the application's PHP source code: https://github.com/KrazePlanet/KrazePlanetLabs/blob/main/subdomains/dashboard/index.php
5. Observe the following input-processing functions:
   - `htmlspecialchars($_GET["fname"], ENT_QUOTES)`
   - `urldecode($_GET["lname"])`
6. Verify that the tested payload does not demonstrate successful JavaScript execution.

## POC (Proof of Concept)

Screenshot 1: Crafted input reflected in the First Name and Last Name fields.

<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/85443966-9267-44d8-9d9a-d0a147a4e335" />

Screenshot 2: Page source showing the reflected parameter values.

<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/8eec2be7-4ec8-4033-9630-27b32438f656" />

Screenshot 3: Application source code showing `htmlspecialchars()` for `fname` and `urldecode()` for `lname`.

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/adc31233-948e-450b-a658-968e0b021a45" />


## Impact
- No exploitable reflected XSS impact was confirmed during the test.
- The `fname` parameter uses HTML special-character encoding before reflection.
- The `lname` parameter uses URL decoding, which alone does not provide XSS protection; further validation is required.

## Remediation
- Apply context-aware output encoding to both parameters before rendering user-controlled values.
- Do not treat URL decoding or input filtering as a replacement for HTML output encoding.
- Implement a restrictive Content Security Policy (CSP) as an additional defense-in-depth measure.
