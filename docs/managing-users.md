---
URL: https://bitwarden.com/help/managing-users/
---

# Invite & Manage Members

Add and manage your organization members to ensure the right people have access to Bitwarden.

> [!NOTE] Different user provisioning methods
> This article discusses only one of the available methods to invite users and manage your subscription’s seat count:
> 
> - All organization plans can [manually invite users](https://bitwarden.com/help/managing-users/) and update the [seat count](https://bitwarden.com/help/manage-subscription-seats-in-your-organization/).
> - Teams and Enterprise plans can use [SCIM](https://bitwarden.com/help/about-scim/).
> - Teams and Enterprise plans can use [Directory Connector](https://bitwarden.com/help/directory-sync/).
> - Enterprise plans can invite members using a shareable [invite link](https://bitwarden.com/help/managing-users/#tab-invite-by-link-1FpWqHUBGbhM3aGLCHtK6P/).
> - Enterprise plans can use [just-in-time (JIT)](https://bitwarden.com/help/jit-provisioning/).

## Add new members

To ensure the security of your organization, Bitwarden applies a three-step process for adding and onboarding a new member: [invite](https://bitwarden.com/help/managing-users/#invite/) → [accept](https://bitwarden.com/help/managing-users/#accept/) → [confirm](https://bitwarden.com/help/managing-users/#confirm/). This is designed to facilitate secure sharing between organizations and users by maintaining end-to-end encryption.

### Invite

> [!TIP] Enterprise policy before inviting users
> For Enterprise organizations, Bitwarden recommends configuring [Enterprise policies](https://bitwarden.com/help/policies/) prior to inviting members to ensure compliance on entrance to your organization. Once users have entered the [accept](https://bitwarden.com/help/managing-users/#accept/) state, they will be subject to organization policies.

Choose a method to invite a user to your organization:

### Email invite

1. Log in to the Bitwarden [web app](https://bitwarden.com/help/getting-started-webvault/) and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Navigate to **Members** and select + **Invite member**:

![Invite a member](https://bitwarden.com/assets/7AJjR4oqEnCH3A89YYoWpH/d65070b547df1c2338723f2a3290e809/2026-10-13_16-48-57.png)
*Invite a member*
3. Near the top of the window, select **By email** and then:

 - Enter the **Email** address where new users should receive invites. You can add multiple users at a time by comma-separating email addresses.
 - Select the **Member role** to be applied to new users. [Member role](https://bitwarden.com/help/user-types-access-control/) will determine what permissions these users will have at an organizational level.
4. (Optional) Select **More settings** and customize:

 - From the **Groups**dropdown, select which [groups](https://bitwarden.com/help/about-groups/) to add this user to.
 - Use the **Shared folders** dropdown to select which shared folder(s) the user can access, and the **Permission** dropdown to choose what they can do with those shared folders. Once added, the assigned shared folders will appear in a list below, where you can set a different [permission](https://bitwarden.com/help/user-types-access-control/#permissions/) for each shared folder.
5. Select **Invite** to send invitations to the user(s) you added.

### Invite by link

Enterprise organizations can generate a shareable invite link that anyone with the URL can use to request to join the organization, provided their email domain is on the link's allowed list. This lets administrators distribute invites through their preferred communication channels such as Slack or Teams messages, instead of relying on individual emails sent from Bitwarden.

![Copy link](https://bitwarden.com/assets/TFK2JVOdL4WqjCk4xtQEi/c57df92f2d832569b9d63dcbb084aaec/edited_copy_link.png)
*Copy link*

Valid invite links will consist of the following structure:

```plain text
https://vault.bitwarden.com/#/join/{inviteLinkCode}?key={inviteKey}
```

To generate an invite link:

1. Log in to the Bitwarden [web app](https://bitwarden.com/help/getting-started-webvault/) and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Navigate to **Members** and select + **Invite member**:

![Invite a member](https://bitwarden.com/assets/7AJjR4oqEnCH3A89YYoWpH/d65070b547df1c2338723f2a3290e809/2026-10-13_16-48-57.png)
*Invite a member*
3. Choose the **By link** tab.
4. Enter one or more **Allowed domains**. While using invite links:

 - Only email addresses on these domains can use the link to join.
 - At least one domain must always be present, you cannot generate an unrestricted link.

 - Allowed domains provide additional security to links. You should only allow trusted domains. Broad domains such as gmail.com are not recommended.
 - If the organization has a [claimed domain](https://bitwarden.com/help/claimed-domains/), the claimed domain will be pre-populated in the field.

> [!NOTE] Restrict link domain
> **Allowed** domains provide more control over who is able to attempt to join your organization. Additionally, please note that allowed domains are a different mechanism than **Claimed domains**. If your organization has a claimed domain, it will be automatically populated in the allowed domains for the first link generated.
5. Use the **Require admin confirmation** toggle to choose what happens after someone joins with an invite link:

 - **Off**: Members are confirmed automatically and they can access shared items right away. With the toggle off, the link includes an encrypted copy of the organization encryption key, so the member's Bitwarden client can complete confirmation on its own.
 - **On**: Members join with the Accepted status and an admin must confirm them before they can access shared items.
6. Select **Copy link** and share through your preferred channel.

> [!NOTE] To accept invite link
> In order to accept an invite link, a member's email address must be verified. Cloud accounts will typically be verified during [sign-up](https://bitwarden.com/help/create-bitwarden-account/). If an email is not verified, unverified users may log in to the web app and select **Verify Email**.

#### Refresh or restrict a link

The invite link does not expire on its own. To invalidate it, select **Refresh** to generate a new link, immediately deactivating the old one.

> [!NOTE] invite link for enterprise users
> Invite links are available for Enterprise organizations. If your organization was downgraded from Enterprise, existing links will no longer work and the **By link** tab will be unavailable.

> [!NOTE] Invitations expire
> **Email invitations expire after seven days.**If a member hasn't accepted, they're automatically sent reminder emails, 5, 10, and 15 days after the original invitation. A reminder that falls on a weekend is sent the following Monday. Each reminder includes a new invitation link that's valid for seven days, and reminders stop as soon as the member accepts.
> 
> If a member's invitation expires after the last reminder, you'll need to re-invite them. Re-invite members in bulk by selecting each member and using the ⋮ **Options icon**to select **Resend invitations**:
> 
> 
> ![Resend invitations in bulk](https://bitwarden.com/assets/1yj3MLJDTr7zOn5TwP0FGJ/67a16c6ee6ee14a92aa350986244e164/Resend_invitations.png)
> *Resend invitations in bulk*
> 
> If you're self-hosting Bitwarden, you can configure the invitation expiration period [using an environment variable](https://bitwarden.com/help/environment-variables/).
> 
> **Link invitations** will not expire unless the link is rotated or manually deactivated.

### Accept

In order for a user to accept an organization invite:

### Email invite

Invited users will receive an email from Bitwarden inviting them to join the organization. Clicking the link in the email will open the Bitwarden web app, where the user can log in or create an account to accept the invitation:

![Organization invitation](https://bitwarden.com/assets/4Fe96NuWb7yRe6muKf7UbZ/bcb1a8df0bc2ffdecbcd86b82d16c9a3/2025-09-03_10-41-25.png)
*Organization invitation*

You must **fully log in to the Bitwarden web app** to accept the invitation. When you accept an invitation, an administrator will need to [confirm](https://bitwarden.com/help/managing-users/#confirm/) access. Once confirmed, you'll be notified that you can access the organization. Additionally, organization members will have their [email automatically verified](https://bitwarden.com/help/product-faqs/#q-what-features-are-unlocked-when-i-verify-my-email/) when they accept an invitation.

### Link invite

Invited users will receive a link through organization administrator's preferred method, such as email, Slack, Teams, etc. Once users have verified that the link is from a reliable source, clicking the link will redirect them to the organization invitation:

![Open organization invite link](https://bitwarden.com/assets/3L7jnjSHjQpjVkhCwbkC5j/b309ddcd2bc75cac1d6a64a4d423da66/join_invite_link.png)
*Open organization invite link*

To join the organization:

- **New users**: Complete the fields shown in the dialogue to create a new Bitwarden account.
- **Existing users**: Select **Log in** located under the create account dialogue. Existing users must have an [email verified](https://bitwarden.com/help/product-faqs/#q-what-features-are-unlocked-when-i-verify-my-email/) account in order to accept an organization invitation.

Once you accept an invitation, an administrator will need to [confirm](https://bitwarden.com/help/managing-users/#confirm/) access. Once confirmed, you'll be notified that you can access the organization. 

> [!NOTE] Link failure checklist
> The email address used to log in or create a new account while accepting an invite link will be verified against the organization's list of allowed domains. If using the link is unsuccessful, check:
> 
> - The address domain is a match to the organization's list of allowed domains.
> - The administrators have not deleted, rotated, or deactivated the link.
> - Your existing Bitwarden account is compliant with organization policies such as [Single organization](https://bitwarden.com/help/policies/#single-organization/).
> - You have not previously accepted an invitation to join this organization.

> [!NOTE] Accepted status require compliance
> The following policies will require compliance before users can be [confirmed](https://bitwarden.com/help/managing-users/#confirm/). These policies include:
> 
> - [Single organization](https://bitwarden.com/help/policies/#single-organization/)
> - [Require two-step login](https://bitwarden.com/help/policies/?q=enterprise+policies#require-two-step-login/)

### Confirm

To confirm accepted invitations into your organization:

1. Log in to the Bitwarden [web app](https://bitwarden.com/help/getting-started-webvault/) and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Navigate to **Members**.
3. Select any `Accepted` users and use the ⋮ options menu to ✓ **Confirm selected**:

![Confirm a member](https://bitwarden.com/assets/5eRDRAooRSGqRWJYZB5fgz/c5e5a893a154a4af44e54d275c1db943/2026-10-13_16-57-19.png)
*Confirm a member*
4. Verify that the [fingerprint phrase](https://bitwarden.com/help/fingerprint-phrase/) on your screen matches the one your new member can find in **Settings** → **My account**:

![Fingerprint phrase ](https://bitwarden.com/assets/6sWPBv5GFAyMcULNxfCCJG/b3115a77e0d8d8d48fcc1f9e24e42d70/fingerprint-phrase.png)
*Fingerprint phrase *

Each fingerprint phrase is unique to its account, and ensures a final layer of oversight in securely adding users. If they match, select **Submit**.

> [!NOTE] Clear cache and cookie to restore fingerprint phrase prompt
> If **Never prompt to verify fingerprint phrases** has been toggled on, fingerprint phrase verification can be reactivated by clearing the browser cache and cookies.

## Manage existing members

From the **Members** page, you can also review and update individual members' accounts, like adding them to groups, shared folders,[ Secrets Manager](https://bitwarden.com/help/secrets-manager-overview/), or [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/#assign-members-a-privileged-controls-license/). Select the ⋮ **Menu icon** for available options per user:

![Update member](https://bitwarden.com/assets/5tspjHKPHunTlRhylIJo5O/9c99a3dd1312635f89fc1dcaaee023bd/Update_member.png)
*Update member*

### Member statuses

Members can have one of the following statuses relative to your organization:

| Status | Description |
|------|------|
| Staged | User was provisioned with the [**Automatically send email invitations**](https://bitwarden.com/help/about-scim/#invite-users-after-provisioning/) option **Off** (default) using SCIM or Directory Connector. These users **are not automatically issued an invitation**, do not occupy a license seat, and are not subject to organization policies. Until you [invite a staged user](https://bitwarden.com/help/managing-users/#invite-staged-members/), they can only be revoked or removed. |
| Invited | User was invited to join the organization, either by email or invite link, and has the opportunity to accept the invitation to join. |
| Accepted | User has accepted the invitation to join the organization and is awaiting confirmation by an administrator. |
| Confirmed | User has been confirmed by an administrator and has access to the data their account has been provisioning with access to (i.e. through assignment to shared folders). |
| Revoked | User has has their access to organization data [suspended by an administrator](https://bitwarden.com/help/revoke-users/). These users do not occupy a license seat, and are not be subject to organization policies. |

### Invite staged members

There are three ways to invite a `staged` user to join your organization:

- Go to **Members** and select⋮ **Menu icon**→ [envelope] **Send invite** next the staged user. This will send them an [email invite](https://bitwarden.com/help/managing-users/#tab-email-invite-1FpWqHUBGbhM3aGLCHtK6P/), which updates their status to `Invited`. After they [accept the invite](https://bitwarden.com/help/managing-users/#accept/), their account status will be `Accepted`.
- Use the [invite by link](https://bitwarden.com/help/managing-users/#tab-invite-by-link-1FpWqHUBGbhM3aGLCHtK6P/) option from the Admin Console. Once they complete the invitation flow, their account moves into the `Accepted` status.
- If your organization uses SSO, what happens when a staged user first logs in with SSO depends on whether they already have a Bitwarden account:

 - **They don't have a Bitwarden account**: The user is prompted to create one. Once created, their status updates to `Accepted`.
 - **They already have a Bitwarden account**: The user sees a message stating that an [invite was sent to their email](https://bitwarden.com/help/managing-users/#tab-email-invite-1FpWqHUBGbhM3aGLCHtK6P/), which updates their status to `Invited`. After they use the emailed link to join your organization, their status becomes `Accepted`.

### Review 2FA and account recovery status

The **Members** page also notes which users have set up certain features in the **Policies** column. The 🔑 **Key icon** means the member is enrolled in [account recovery](https://bitwarden.com/help/account-recovery/). The 🔒 **Lock icon** is present when [two-step login](https://bitwarden.com/help/setup-two-step-login/) is used: 

![2FA status](https://bitwarden.com/assets/HNlJNX9VJVURxGqrrBdRb/9359395fcb3e301b411a6a65f712a074/Member-s_2FA_status.png)
*2FA status*

### Download list of members

If you want to view or share a list of all organization members outside of the Admin Console, owners, admins, and [custom role](https://bitwarden.com/help/user-types-access-control/#custom-roles/) users with **Manage users** permission can export a `.csv`. This is available to all organizations.

To export your member list, go to **Members** and select the ⬇️ **Download icon**:

![Export member list](https://bitwarden.com/assets/6FCI1z0EtjbNAgeK5DZVx6/4ad5bb61c3b23004c543c4beacbf8779/Export_member_list.png)
*Export member list*

> [!NOTE] Custom role, account recovery, member export
> Custom role users with **Manage account recovery** permission but not **Manage users** permission can download a `.csv` that only shows members who are enrolled in [account recovery](https://bitwarden.com/help/account-recovery/). All other members are excluded from the file.

#### Included data

The member list export includes the following information about each account:

| Column | Description |
|------|------|
| Email | The email address of the account |
| Name | The name of the user, from **Settings** → **My account** |
| Status | Shows where the account is in [onboarding](https://bitwarden.com/help/managing-users/#add-new-members/) (**Staged**, **Invited**, **Accepted**, or **Confirmed**) or if the account is [**Revoked**](https://bitwarden.com/help/revoke-users/) from the organization |
| Role | The user's [member role](https://bitwarden.com/help/user-types-access-control/) in the organization |
| Two-step login | Shows if the user logs in with any [two-step login method](https://bitwarden.com/help/setup-two-step-login/) |
| Account recovery | Shows if the user is enrolled in [account recovery](https://bitwarden.com/help/account-recovery/) |
| Secrets Manager | Shows if the [Secrets Manager](https://bitwarden.com/help/secrets-manager-overview/) is activated for the member |
| Groups | Lists all groups that include the member |

> [!TIP] Check shared folder access via member access report
> Enterprise organizations can review the [Member access report](https://bitwarden.com/help/reports/#member-access/) to learn which shared folder(s) members have access to, their level of permission within each, and more.

### Update members' account email and name

If your organization uses claimed domains and a member does not have a master password, administrators can [change the member's email address and name](https://bitwarden.com/help/change-members-account-email-and-name/).

### Remove members

The **Members** page is also where you can withdraw someone from an organization. There are three methods:

- [Temporarily revoke access](https://bitwarden.com/help/revoke-users/)
- [Permanently remove access](https://bitwarden.com/help/remove-users/)
- [Delete organization member accounts](https://bitwarden.com/help/delete-member-accounts/)

> [!WARNING] Danger Zone
> Deleting an account or vault is **permanent, cannot be undone or restored, and will delete all associated vault data**. You may want to export data before proceeding with account or vault deletion:
> 
> - [Export individual vault data](https://bitwarden.com/help/export-your-data/).
> - [Export shared vault data](https://bitwarden.com/help/export-shared-vaults/).
