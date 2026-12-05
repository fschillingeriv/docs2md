---
URL: https://bitwarden.com/help/business-unit-portal-quick-start/
---

# Business Unit Portal Quick Start

> [!NOTE] Sign up for Business Unit Portal
> Interested in managing a Business Unit? [Contact us](https://bitwarden.com/contact-sales/) to learn more about the Business Unit Portal. To get started, you must have at least one Enterprise organization.

## Onboard users

As the Business Unit Portal owner, you will be automatically given admin status, allowing you to fully manage all aspects of Business Unit organizations. Bitwarden strongly recommends that you provision additional admins for failover purposes.

Now, begin adding your employees as service users, which will allow them to administer all Business Unit organizations and create new ones, or manage the unit itself.

1. **Invite users**. From the Business Unit Portal 🎚️ **Manage** → **Members** tab, invite users as service users (or invite additional admins):

![Invite Business Unit members](https://bitwarden.com/assets/3pFCcxegChJXePdeG6Qku/ecf4a2734cc4342294b9acbe2109d0c9/2026-10-13_15-45-59.png)
*Invite Business Unit members*
2. **Instruct users to accept invites**. Invited users will receive an email from Bitwarden inviting them to join the Business Unit. Inform users that they should expect an invitation and that they will need to **Log In** with an existing Bitwarden account or **Create Account** to proceed.
3. **Confirm accepted invitations**. To complete the secure onboarding of your users, confirm accepted invitations from the Business Unit Portal **Members** tab:

![Confirm Business Unit members](https://bitwarden.com/assets/40cMs63Aj1g3xrZ8SwHqMX/f125a024a9cfb380784f8c3bbead9d26/2026-10-13_15-49-21.png)
*Confirm Business Unit members*

With the assembled team of service users, you're ready to start setting up Business Unit organizations.

## Business Unit organizations

Business Unit organizations are any organization that is attached to or administered by the Business Unit Portal. To your users, there's no difference between a "Business Unit" organization and a "regular" organization, except who is conducting the administration.

Business Unit organizations are any organization that is attached to or administered by a Business Unit. To your users, there's no difference between a "Business Unit" organization and a "regular" organization except for who is conducting administration. All Business Unit administrators have access to all unit organizations.

[Service users](https://bitwarden.com/help/provider-users/) also have a unique view, the**Admin Console**, where they can manage the items and members, run reporting, and configure organization settings:

![Business unit, Admin Console](https://bitwarden.com/assets/556sezsEi94WR2UMFWaXY0/2e62804cec24aa359e1ed303b0a14d2c/2026-10-13_11-42-19.png)
*Business unit, Admin Console*

Members who gain access to a shared vault through a client organization will find shared items in their **All items** view alongside personal items, as well as several methods for filtering the item list to only shared items or items in particular [shared folders](https://bitwarden.com/help/about-shared-folders/):

![Access a shared vault](https://bitwarden.com/assets/4D2tlh9YKPzDY20SYGVKcG/f4278fb2fb94bd4dc358b5bacb00c9ce/2026-10-05_11-42-22.png)
*Access a shared vault*

## Create a Business Unit organization

 To create a new Business Unit organization, you must be as a Business Unit Admin. Navigate to the [bank] **Business Units** tab of the Business Unit Portal and select the + **Add** button:

![Add a Business Unit](https://bitwarden.com/assets/3Z2OgnsPU5RUx5J05pPYs8/aef28e7b1f0f64fd5397df18e05c0349/2026-10-13_15-52-09.png)
*Add a Business Unit*

## Add an existing organization

To add an existing organization to the Business Unit, you must be an active Business Unit admin and owner of the organization you wish to add.

1. Navigate to the **Business Unit Portal** using the product switcher and select the + **Add** button → **Existing organization**:

![Add a Business Unit](https://bitwarden.com/assets/3Z2OgnsPU5RUx5J05pPYs8/aef28e7b1f0f64fd5397df18e05c0349/2026-10-13_15-52-09.png)
*Add a Business Unit*
2. The **Add existing organization** dialogue will appear. Select the organization you wish to add:

![Add existing organization as a Business Unit](https://bitwarden.com/assets/2j9Zja0U0NJ761L0AzJDJv/1a94aa5cc28857e0ed5bbd9b310fee2b/2026-10-13_15-55-34.png)
*Add existing organization as a Business Unit*
3. You will be prompted to confirm the subscription and billing changes to your provider subscription. Once complete, select **Add organization**.

## Setup the Business Unit organization

With your newly-created Business Unit, start building the perfect solution for your teams. Exact setup will be different for each Business Unit based on your its needs, but will typically involve:

- **Create shared folders**. A good first step is to [create a set of shared folders](https://bitwarden.com/help/about-collections/#create-a-collection/), which provide an organizing structure for the vault items you will add to the vault in the next step.

Common shared folder patterns include **by Department** (for example, users in the client's Marketing Team are assigned to a **Marketing** shared folder) or **by Function** (for example, users from the client's Marketing Team are assigned to a **Social Media** shared folder):
- **Import data**. Once the structure of how you will store vault items is in place, you can begin [importing data to the shared vault](https://bitwarden.com/help/import-to-shared-vault/).

> [!NOTE] Provider restricted access
> Note that you will not be able to directly view, create, or manage individual items.
- **Configure enterprise policies**. Before beginning the user management portion of setup, [configure enterprise policies](https://bitwarden.com/help/policies/) in order to set rules-of-use for things such as [master password complexity](https://bitwarden.com/help/policies/#master-password-requirements/), [use of two-step login](https://bitwarden.com/help/policies/#require-two-step-login/), and [admin password reset](https://bitwarden.com/help/policies/#account-recovery-administration/).

> [!NOTE] Enterprise policy
> Enterprise policies are **only available to Enterprise organizations**.
- **Setup login with SSO**. If you use single sign-on (SSO) to authenticate with other applications, [connect Bitwarden with their IdP](https://bitwarden.com/help/about-sso/) to allow authentication with Bitwarden using end-users' SSO credentials.
- **Create user groups**. For teams and enterprise organizations, [create a set of groups](https://bitwarden.com/help/about-groups/#create-a-group/) for scalable permissions assignment. When you start adding users, add them to groups to have each user automatically inherit the group's configured permissions (for example, access to which shared folders).

One common group-collection pattern is to create **Groups by Department** and **Collections by Function**, for example.

### Invite users

With the infrastructure for secure and scalable sharing of credentials in place, you can begin inviting users to the Business Unit. Onboarding users to Bitwarden can be accomplished in a few ways, depending on the size of your customer:

- **For smaller units**, you can send email invitations to users from the Admin Console **Members** view:

![Invite members as a provider](https://bitwarden.com/assets/4wUO7i6w8y4sqAvwuMVZyd/c8dba6e81db9c21707b3ed6cb69c0c91/2026-10-12_10-56-42.png)
*Invite members as a provider*
- **For larger units**who leverage an IdP such as Azure AD, Okta, OneLogin, or JumpCloud, use [SCIM](https://bitwarden.com/help/about-scim/) to provision users.
- **For larger units** who leverage a directory service (Active Directory, LDAP, Okta, and more), use [Directory Connector](https://bitwarden.com/help/directory-sync/) to sync organization users from the source directory.

Regardless of whether you invited users from the Admin Console, using SCIM, using Directory Connector, or using an [invite link](https://bitwarden.com/help/managing-users/#tab-invite-by-link-1FpWqHUBGbhM3aGLCHtK6P/), the same three-step process (Invite → Accept → Confirm) that you followed when onboarding service users will apply here as well.

## Managing self-hosted organizations

Business Unit Portal access to managed organizations is currently available for cloud-hosted environments only. To provide administrative services for a self-hosted instance, an additional service seat will need to be purchased to manage the self-hosted instance. For more information, see [managing self-hosted organizations](https://bitwarden.com/help/getting-started-providers/#managing-self-hosted-organizations/).

###
