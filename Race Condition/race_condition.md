## Title
Slack - Race Condition in Account Creation Survey (Unlimited Credits)

## Description
**Affected URL:** https://race-condition.pwnedbox.site/

The application allows users to complete an account setup survey and receive $100 in credits.

During testing, multiple identical survey submission requests were sent simultaneously using Burp Suite Repeater's parallel request functionality. The application processed multiple submissions successfully and credited $100 for each submission instead of restricting the reward to a single completed survey.

This indicates a race condition in the survey submission and credit allocation process.

## Steps to Reproduce

1. Access https://race-condition.pwnedbox.site/ and log in to the application.
2. Navigate to the account setup survey.
3. Complete the survey and intercept the POST request to `/survey.php` using Burp Suite.
4. Send the intercepted request to Burp Suite Repeater.
5. Create multiple copies of the same request and group them together.
6. Configure the Repeater group to send requests in parallel.
7. Send all requests simultaneously.
8. Observe the server responses and check the application's Billing History.
9. Verify that multiple survey completion entries appear, each granting $100 in credits.
    
## POC (Proof of Concept)

Screenshot 1: Completed survey and intercepted POST request to `/survey.php` using Burp Suite.

<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/fdd4fd78-5f99-445a-9055-a8510e77846f" />

Screenshot 2: Multiple identical survey requests sent simultaneously through Burp Suite Repeater. The server successfully processes the requests.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/e63dc397-3932-42f2-bbbc-adaf1d729112" />

Screenshot 3: Billing History showing multiple `Survey completed` entries, each displaying `Credited $100`.

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/59bcf08e-4297-434f-acfd-e1662bd00db3" />

## Impact
- Allows users to claim multiple unauthorized credits by exploiting concurrent survey submissions.
- Can cause financial loss through duplicate reward allocation.
- Compromises the integrity of the application's billing and reward system.

## Remediation
- Use atomic database transactions and locking to prevent simultaneous duplicate reward processing.
- Enforce one-time survey completion using unique database constraints and server-side validation.
- Maintain an idempotent credit allocation system to ensure each eligible survey grants credits only once.
