---
URL: https://bitwarden.com/help/getting-started-organizations/
---

# Shared Vault Quick Start

With Bitwarden, storing and accessing unique and secure passwords across all of your devices is simple and secure, keeping your online accounts safer than ever. Organizations and their shared vaults add a layer of collaboration and sharing to password management for your family, team, or enterprise, allowing you to securely share credentials like office wifi passwords, shared account logins, and company credit cards.

If you're not familiar with the concept of organizations and shared vaults, we recommend you check out our [overview article](https://bitwarden.com/help/about-organizations/). At a high-level:

- An **Organization** is the administrative tool you'll use to manage access to shared vault items. You'll use the **Admin Console** to give members access, set up policies and integrations, and more. Only administrative member roles can manage things at the organization level.
- A **Shared vault** is the location where shared vault items can be accessed by members. All members, including administrative members, will gain access the shared vault, but which [shared folders](https://bitwarden.com/help/about-shared-folders/) they can access and what options they have is controlled at the organization level.

This article will help you get started experiencing secure sharing in no time:

1. **Sign up for a Bitwarden account**. [Create a Bitwarden account](https://bitwarden.com/go/start-free/), and make sure that you pick a strong and memorable [master password](https://bitwarden.com/help/master-password/). We even recommend writing down your master password and storing it in a safe location.

> [!NOTE] Master password reminder 
> **Don't forget your Master Password!** Bitwarden is a zero-knowledge encryption solution, meaning that the team at Bitwarden, as well as Bitwarden systems themselves, have no knowledge of, way to retrieve, or way to reset your master password.
2. **Start a new organization**. The Admin Console is available on the Bitwarden Password Manager web app, so you'll need to complete this process from there:

 1. Log in to the Bitwarden web app and select **Settings** → **Add plan**:

![Add a plan](https://bitwarden.com/assets/3eSqWiTIuPSFxXdo5AAjT9/a56345c66867dc93f60cf4c7bb655534/2026-10-05_11-57-32.png)
*Add a plan*
 2. On the **Add plan** screen:

 - Fill in a vault name and billing email.
 - Choose your plan.
 - If you chose Teams or Enterprise, choose how many users to start with. You can [add or remove seats later](https://bitwarden.com/help/manage-subscription-seats-in-your-organization/).
 - Choose whether to add additional storage. Your plan comes with 5 GB of shared encrypted [file attachments](https://bitwarden.com/help/attachments/), and you can add additional storage later if needed.
 - If you chose Teams or Enterprise, choose whether to be billed annually or monthly.

> [!TIP] Activate SM during org creation
> If you want your organization to have access to [Secrets Manager](https://bitwarden.com/help/secrets-manager-overview/), select the **Subscribe to Secrets Manager** box and set the number of users seats and additional machine accounts you want to have before checking out.
> 
> - **User seats**: This must be lower than or equal to the number of seats specified for your Password Manager subscription.
> - **Additional machine accounts**: Teams and Enterprise plans come pre-packaged with 50 and 200 service accounts, respectively.
 - Enter your [payment information](https://bitwarden.com/help/payment-methods/).
 3. When you're done, select **Submit** to launch your paid organization.

> [!NOTE] Organization owner setup
> Organizations and shared vaults have a deep level of [member-level permissions customization](https://bitwarden.com/help/user-types-access-control/). Whichever member you completed this process with is the **Owner**.

## Get to know your organization

Once created, you'll land in the Admin Console, the central hub for all things administration. As the [owner](https://bitwarden.com/help/user-types-access-control/), you can see Shared vault items and [shared folders](https://bitwarden.com/help/getting-started-organizations/#get-to-know-collections/), manage **Members,** run **Reports**, change **Billing**settings, and configure other **Settings**:

![Admin Console](https://bitwarden.com/assets/5WvQ1YOrh3q9LjjaAHHqdR/c35d1bb6a7583aa28d6a105d6646a996/2026-10-13_16-41-01.png)
*Admin Console*

Users with access to the Admin Console can get to it from any time in the web app using the left-hand navigation:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*

### Get to know shared folders

Shared folders are an important part of a shared vault, because they represent the logical grouping of shared vault items. Your shared vault comes pre-loaded with a **Default shared folder** and an **Unassigned** indicator. With a free plan, you can create up to two shared folders from the All items view or from the Admin Console:

![Add a shared folder](https://bitwarden.com/assets/3rq5lVSQlvNT9gu2M2bCbk/259ead107d2318e22cb2d767d0683200/2026-10-05_15-37-37.png)
*Add a shared folder*

## Add another member

Now that you are familiar with your shared vault, it's a good time to add the other member(s) you'll be sharing with. To ensure the security of your data, Bitwarden applies a three-step process for onboarding a new member, [Invite](https://bitwarden.com/help/getting-started-organizations/#invite/) → [Accept](https://bitwarden.com/help/getting-started-organizations/#accept/) → [Confirm](https://bitwarden.com/help/getting-started-organizations/#confirm/).

> [!NOTE] invite accept confirm workflow req
> Completing the full [Invite](https://bitwarden.com/help/getting-started-organizations/#invite/) → [Accept](https://bitwarden.com/help/getting-started-organizations/#accept/) → [Confirm](https://bitwarden.com/help/getting-started-organizations/#confirm/) process is required to ensure that members receive full access to shared vault items.

### Invite

As the owner, invite a new member:

1. In the Admin Console, select **Members** from the navigation and use the + **Invite member** button:

![Invite a member](https://bitwarden.com/assets/7AJjR4oqEnCH3A89YYoWpH/d65070b547df1c2338723f2a3290e809/2026-10-13_16-48-57.png)
*Invite a member*
2. Enter the **Email** of your next member, which should match the email they signed up for Bitwarden with if they've already signed up for an account.
3. Then, select a [Member role](https://bitwarden.com/help/user-types-access-control/#user-types/). In many cases, it's a good idea to add a second user with the **Owner** role to the organization.
4. Under **More settings**, you can optionally assign them to shared folders and groups, as well as assign what level of [permission](https://bitwarden.com/help/user-types-access-control/#access-control/) to give them for each shared folder.
5. Select **Save** to send the invitation to the designated email address.

Once your invitation is sent, inform your new member and help them [accept the invitation](https://bitwarden.com/help/getting-started-organizations/#accept/).

### Accept

As the newly invited member, open your email inbox and look for an email from Bitwarden inviting you to join a shared vault. Clicking the link in the email will open an invitation window:

![Bitwarden Invitation ](https://bitwarden.com/assets/6ZzHPswxQoqTbjkSWodwxw/9381e27fdee50d5cfe062473633ef7ed/Screen_Shot_2023-04-28_at_10.40.35_AM.png)

Since you have already [signed up for Bitwarden](https://bitwarden.com/help/getting-started-organizations/#sign-up-for-bitwarden-again/), simply log in. Fully logging in to Bitwarden will accept the invitation.

> [!NOTE] Invitations expiration 
> Invitations expire after five days. Make sure you accept the invitation within that window, otherwise the owner will have to [re-invite you](https://bitwarden.com/help/getting-started-organizations/#invite/).

### Confirm

Confirming accepted members is the last step to grant members access to the shared vault. To complete the process:

1. In the Admin Console, select **Members** from the navigation.
2. Select any `Needs confirmation` users and use the ⋮ Options menu to ✓ **Confirm selected**:

![Confirm a member](https://bitwarden.com/assets/5eRDRAooRSGqRWJYZB5fgz/c5e5a893a154a4af44e54d275c1db943/2026-10-13_16-57-19.png)
*Confirm a member*
3. Verify that the [fingerprint phrase](https://bitwarden.com/help/fingerprint-phrase/) on your screen matches the one your new member can find in **Settings** → **My account**:

![Fingerprint phrase ](https://bitwarden.com/assets/6sWPBv5GFAyMcULNxfCCJG/b3115a77e0d8d8d48fcc1f9e24e42d70/fingerprint-phrase.png)

Each fingerprint phrase is unique to its account, and ensures a final layer of oversight in securely adding users. If they match, select **Submit**.

## Get to know your vault

Items that belong to you and items that [belong to the shared vault](https://bitwarden.com/help/getting-started-organizations/#shared-items/) are accessible side-by-side from your **All items** view. You can filter between your individual items (**My vault**) and shared items (**Acme Corp**):

![Access a shared vault](https://bitwarden.com/assets/4D2tlh9YKPzDY20SYGVKcG/f4278fb2fb94bd4dc358b5bacb00c9ce/2026-10-05_11-42-22.png)
*Access a shared vault*

### Items shared from a vault

You might not have an [item in your shared vault](https://bitwarden.com/help/getting-started-organizations/#share-a-login/) yet, but when you do it will be displayed in your vault with clear indications of where the item is from:

![Personal item vs. shared item](https://bitwarden.com/assets/6tnBV4hUxUNtWvGNAp8eua/7175660602670aa4ecc8f0628d2722f8/2026-10-13_17-04-10.png)
*Personal item vs. shared item*

Shared items are **owned** by the shared vault. This means that anyone with permission can alter the item or delete it, which would remove it from your vault as well.

## Move an item to the shared vault

The last step on the road to secure sharing is to create an item and move it to the shared vault so other members can access it. An existing [vault item](https://bitwarden.com/help/managing-items/#add-a-vault-item/) can be moved after it's created, but for this guide, we'll focus on creating a new login that's located in a shared vault:

1. On the **All items** view, select the + **Add** button and select **Login**.
2. Fill in all the relevant information for your new login item (for example, username and password). The item can be anything you want both yourself and the other member to have access to, for example a family streaming account.
3. In the **Vault** section at the top of the **Add item**panel, select the shared vault to designate the item for sharing.
4. Select one or more shared folders to put this item into. Which shared fodler you put the item into will determine who can access it.
5. Select the **Save** button to finishing creating the shared item.

This new item will be accessible to both yourself and the other shared vault member! As long as members can access the shared folder it's in, it will appear for members in the **All items** view alongside other vault items.

## Unshare an item

There are two options for unsharing an item:

1. Clone the item back to your individual vault by using the product switcher to open the Admin Console and selecting **Clone** from the Options menu for the item you want to clone. Only users with user type admin or higher can clone items into their individual vault by changing the **Ownership** setting.
2. Delete the item from the shared vault by selecting **Delete** from the same menu.

Alternatively, you can unshare items by moving them to a different shared folder with higher access control restrictions.

## Congratulations!

You have setup your new Bitwarden accounts, created a shared vault, learned a bit about your vaults, and shared an item! If you want to upgrade to a paid plan to unlock [lots of additional features](https://bitwarden.com/help/password-manager-plans/), navigate to the Admin Console's **Billing** → **Subscription** view and select the **Upgrade plan** button.
