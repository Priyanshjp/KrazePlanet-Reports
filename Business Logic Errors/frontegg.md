## Title
Bypassing the block of Security Domain Restriction and normally invite blocked domains with special characters “"
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://frontegg.pwnedbox.site/

The application implements an organization-level email domain restriction intended to block invitations to certain domains, such as `yopmail.com`. However, the restriction can be bypassed by using a Unicode character (`İ`) in the email address. The application accepts the invitation despite the domain being restricted and displays a successful invitation message.

## Steps to Reproduce

1. Open https://frontegg.pwnedbox.site/ and log in using a valid account.
2. Navigate to the **Invite Users** section.
3. Enter an email address belonging to the blocked domain, such as `admin@yopmail.com`, and click **Send invites**. Observe that the application blocks the invitation.
4. Replace the normal `i` in the domain with the Unicode character `İ` and submit the invitation again.
5. Observe that the application accepts the invitation and displays **Invite sent**, despite the domain restriction.

## POC (Proof of Concept)


Screenshot 1: Application displays the organization policy blocking invitations to `yopmail.com`.
<img width="943" height="1015" alt="image" src="https://github.com/user-attachments/assets/32b295ba-07da-4bd4-ab3d-7c9a75ae02f2" />

Screenshot 2: Invitation attempt is rejected with a domain restriction error.

<img width="966" height="1026" alt="image" src="https://github.com/user-attachments/assets/7e9da46c-4b69-4776-8d68-b5d9584bb70f" />

Screenshot 3: Blocked-domain invitation attempt shown in the invite form.

<img width="962" height="1021" alt="image" src="https://github.com/user-attachments/assets/c1cc32a7-a007-44eb-a70b-9d6f34ca6e8b" />

Screenshot 4: Application displays a successful invitation message for the previously restricted domain.

<img width="958" height="1017" alt="image" src="https://github.com/user-attachments/assets/ed7cdbcd-4ae2-4747-932a-03be241b18ef" />

## Impact

- Allows attackers to bypass organization-level email domain restrictions.
- May enable unauthorized users from restricted domains to receive organization invitations.
- Can undermine organizational access-control policies and expose internal resources to unintended users.

## Remediation

- Apply consistent Unicode normalization and canonicalization to email addresses before validating domain restrictions.
- Validate email domains on the server side using a strict allowlist or blocklist after normalization.
- Ensure the same domain validation is applied consistently during invitation creation and email delivery.
