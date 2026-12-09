---
URL: https://bitwarden.com/help/access-rules/
---

# Access Rules

Access rules define how members get access to privileged credentials protected by [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/). Each rule applies to one or more shared folders, and governs every item within the shared folder(s). Members can see that an item exists, but its credentials remain unavailable until they request access, the request is approved, and they [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/). Use access rules to set how long access lasts, whether requests need approval, and what conditions a request must meet.

## Requirements

To create or manage access rules, you'll need:

- An organization with an Enterprise plan and Privileged Controls. If your organization doesn’t have it yet, [contact the Bitwarden Sales team](https://bitwarden.com/contact-sales/).
- The owner or admin role, or a [custom role](https://bitwarden.com/help/user-types-access-control/#custom-roles/) with the **Manage access rules** permission.
- An existing [shared folder](https://bitwarden.com/help/about-shared-folders/) with members assigned.

## Create an access rule

To create an access rule:

1. Log in to the Bitwarden web app and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Go to 🔒 **Privileged Controls** → **Access rules**.
3. Select + **Create access rule**.
4. From the dropdown, choose a template with prefilled settings or a **Custom** rule:

 - 🔒 **Custom**: Combines settings to fit your organization’s needs.
 - 🕐 **Just-in-time**: Approves each request automatically so members can start access immediately
 - ✓ **Approval required**: Sends each request to an approver to review before granting access.
 - [wireless]**IP-restricted**: Limits requests to approved IP addresses.
5. Complete or edit the fields that appear and select **Save** when done. If you selected a template, some of the settings below will already be configured:

| Field | Description |
|------|------|
| Name (**Required**) | The name that appears on the Admin Console's **Privileged Controls**→ **Access rule** page. Rule names must be unique within an organization. |
| Description | A summary of that rule, visible only when the access rule is viewed on the Admin Console's **Privileged Controls**→ **Access rules** page. |
| Select shared folders (**Required**) | Choose which shared folder(s) the rule covers. |
| Active (**Required**) | Check **Active** to enforce the rule once saved. If unchecked, the status will be inactive and the rule will not be applied. |
| Default duration (**Required**) | The duration pre-filled for members when they request access, which is set to **1 hour** by default. Members can choose a different duration within the rule’s limits. |
| Maximum duration | The longest a single period of access can last, counted from when the member starts access. Choose **No cap** to set no limit. |
| Allow access extensions | If checked, members can [extend their active access](https://bitwarden.com/help/request-privileged-access/#extend-access/) once without a second approval, as long as the total stays within the **Maximum duration**. |
| Require approval | Check **Require approval** to send a request for an [approver to review](https://bitwarden.com/help/grant-privileged-access/) before the member can access the item. Leaving it unchecked means requests are automatically approved. |
| Restrict IP address | If checked, enter each allowed IP address or range in CIDR notation. To enter more than one, select + **Add CIDR range**. |
| Only 1 user can have active access at a time | If checked, multiple people can have an approved request. Only one person, however, can [start or have access](https://bitwarden.com/help/request-privileged-access/#3-start-access/) at a time. Others with approval can start access only once the current access ends or is revoked. |

> [!NOTE] Shared folders only have one access rule
> A shared folder can only have one access rule. If a shared folder already has a rule, remove the rule before creating a new one.

The rule now appears on the **Access rules** page. While it's active, [what members can see](https://bitwarden.com/help/access-rules/#what-members-see/) of items in its shared folders varies by Bitwarden app.

## Manage access rules

Once a rule has been created, open the **Admin Console**and go to **Privileged Controls** → **Access rules**:

![Access rules in Admin Console](https://bitwarden.com/assets/3kchPrZXckGtWH3d6dxymm/11ea5b9bde7f59b8cd21b6d17cda0d2b/Access_rules_in_Admin_Console.jpg)
*Access rules in Admin Console*

Select ⋯ **Options icon** to:

- [pencil]**Edit**: Change the rule's settings, and then select **Save**. Changes apply to new requests only. Requests that are already approved, including active access, keep the settings they were approved with.
- [clone]**Make a copy**: Create a new access rule with the same settings as an existing one. Because each shared folder can only be covered by one rule, the copy doesn't include shared folders, so select them before you activate it.
- - **Deactivate rule**: Stop applying the rule to new requests while keeping its configuration. To apply it again, select **Activate rule**.
- 🗑️ **Delete**: Permanently remove the rule. The shared folders and their items remain, but their items are no longer privileged. Items in the shared folder become available to anyone with access to that shared folder.

To change several rules at once, select their checkboxes and use the actions in the bar that appears. 

## Items in multiple shared folders

Each shared folder can have only one access rule. The same item, however, can be in several shared folders, each with a different rule or no rule at all. When that happens, Bitwarden checks the following conditions in order, and the first one that applies determines how a member gets access to the item:

1. **A shared folder without an active access rule**: Members of that shared folder can view the item's credentials without requesting access, even if the item's other shared folders have active rules. Members with **Edit items** or **Edit items, hidden passwords** [permission](https://bitwarden.com/help/shared-folder-permissions/#permissions/) on the shared folder without a rule can also remove the item from any of its other shared folders they have access to, including shared folders with an access rule.
2. **A rule that approves requests automatically**: For example, an IP-restricted rule that matches the member's IP address.
3. **A rule that requires an approver**: The member's request is sent to an approver.
4. **A rule that denies requests automatically**: The member's request is denied.

If more than one rule falls in the same group, the oldest rule applies, based on when it was first created. To require requests from every member for a specific item, make sure each shared folder the item is in has an active access rule, or remove the item from shared folders without one.

## What members see

After an access rule becomes active, items in its shared folder(s) cannot be [shared via link](https://bitwarden.com/help/sharing/#share-via-link/) and appear differently depending on which Bitwarden app a member uses:

### Web app

When using the web app, items in shared folders with an active access rule show a 🔑 **Privileged** badge in the **Controlled access** column of the vault:

![Privileged item in your web vault](https://bitwarden.com/assets/4P5fNuH610zRWOn75bgaS4/21e3c693a5959d9d89074d5b257fc448/2026-11-03_09-44-56.png)
*Privileged item in your web vault*

This column is empty for items without an access rule. Members can also apply a **Controlled access** [filter](https://bitwarden.com/help/filter-your-vault/) by [status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/).

If a member opens an item located in a privileged shared folder before they're granted access, the member can still see the item’s:

- Name
- Website
- When the item was first created
- When the item was last edited

The item's password, verification code, and other credential fields are not available until the member [starts an approved access request](https://bitwarden.com/help/request-privileged-access/#3-start-access/). Owners and admins will also have to request access. Privileged items can't be edited or deleted without an active access session.

### Browser extension

When using the browser extension, items in shared folders with an active access rule show a 🔒 **Lock** icon next to the item's name:

![Privileged item in your browser vault](https://bitwarden.com/assets/1uN1CtR0bw2FB7Q8b0FdO4/447c65d6bd04145542256d2c2336dfa5/Privileged_item_in_your_browser_vault.png)
*Privileged item in your browser vault*

Members can also apply a **Controlled access** [filter](https://bitwarden.com/help/filter-your-vault/) by [status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/).

If a member opens an item located in a privileged shared folder before they're granted access, the member can still see the item’s:

- Name
- Website
- When the item was first created
- When the item was last edited

The item's password, verification code, and other credential fields are not available until the member [starts an approved access request](https://bitwarden.com/help/request-privileged-access/#3-start-access/). Owners and admins will also have to request access. Privileged items can't be edited or deleted without an active access session.

### Mobile

When using a Bitwarden mobile app, items in shared folders with an active access rule are not visible in a member's vault. Use the Bitwarden web app or browser extension instead.

### Desktop

When using the desktop app, items in shared folders with an active access rule are not visible in a member's vault. Use the Bitwarden web app or browser extension instead.

### CLI

When using the Bitwarden CLI, items in shared folders with an active access rule are not accessible. Use the Bitwarden web app or browser extension instead.

> [!WARNING] Privileged credentials hidden without a license
> Once an access rule is active, members cannot fully access any items in that shared folder until they meet the rule’s requirements. If a member without a Privileged Controls license tries to open an item, they’ll see an error directing them to ask an admin for a [Privileged Controls license](https://bitwarden.com/help/about-privileged-controls/#assign-members-a-privileged-controls-license/). To avoid interruptions, make sure members of the shared folder have licenses before you create an access rule.
