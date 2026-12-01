## Title
2FA disabled External user can participate in 2FA enabled program's report
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://participate.pwnedbox.site/

The application allows a researcher account with 2FA disabled to be added as a collaborator to a report that requires two-factor authentication. After accepting the collaboration invitation, the non-2FA account can access the report details even though the report explicitly states that only 2FA-protected researchers should be able to read them.

This indicates that the 2FA requirement is not consistently enforced when granting collaborator access.

## Steps to Reproduce

1. Open https://participate.pwnedbox.site/ and sign in using the Alice Carter test account, which has 2FA enabled.
2. Open an existing report marked **2FA required to submit**.
3. Add the Mallory Reed account as a collaborator.
4. Sign in using the Mallory Reed account, which has 2FA disabled.
5. Open the **Invitations** section and accept the collaboration invitation.
6. Navigate to the shared report and observe that the non-2FA account can access its details.

## POC (Proof of Concept)

Screenshot 1: Login page showing the two available test accounts and their 2FA status.
  
<img width="921" height="921" alt="image" src="https://github.com/user-attachments/assets/62244c20-9207-48a9-a8bb-908cb757485b" />

Screenshot 2: Report displaying the 2FA requirement.

<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/531c5a57-bfdd-4422-be41-f1568dd39339" />

Screenshot 3: Mallory's account showing 2FA disabled and the restriction message on the report submission page.

<img width="1917" height="1027" alt="image" src="https://github.com/user-attachments/assets/09b30897-90ad-4178-b902-a8e054721627" />

Screenshot 4: Alice adding Mallory as a collaborator.

<img width="1918" height="1031" alt="image" src="https://github.com/user-attachments/assets/2a37ca06-5fe8-48a4-811b-4bd2ceb28b22" />

Screenshot 5: Collaboration invitation appearing in Mallory's account.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/ccd4b9b5-3214-45ca-923b-10f1a174f962" />

Screenshot 6: Mallory accepting the collaboration invitation while 2FA is disabled.

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/693f6f00-96be-4bc8-90a1-2e9d9a954c9d" />

Screenshot 7: Mallory appearing as an accepted collaborator while the account still has 2FA disabled.

<img width="1918" height="1023" alt="image" src="https://github.com/user-attachments/assets/7ffe5598-5d29-46f2-8068-7913bd715d55" />

## Impact

- Allows researchers without 2FA to access reports intended to be restricted to 2FA-protected users.
- May expose sensitive vulnerability details and proof-of-concept information to accounts that do not meet the security requirement.
- Weakens the platform's 2FA-based access-control policy and increases the risk of unauthorized disclosure.

## Remediation

- Enforce 2FA verification on the server side before granting access to reports that require 2FA.
- Validate the collaborator's current 2FA status when an invitation is created, accepted, and whenever protected report details are accessed.
- Reject or revoke collaborator access for accounts that do not meet the report's 2FA requirements.
