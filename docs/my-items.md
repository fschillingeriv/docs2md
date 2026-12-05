---
URL: https://bitwarden.com/help/my-items/
---

# My Items

**My Items** is a location for shared vault members to store items that do not need to be shared with other users, while remaining under the ownership of the organization. My Items is available to members when they're subject to the [Centralize organization ownership](https://bitwarden.com/help/policies/#centralize-organization-ownership/) policy. 

Once the policy has been enabled by an owner or admin, **My Items** will be added to each member's vault and, depending on the policy settings, users may be prompted to [transfer items from My Vault to My Items](https://bitwarden.com/help/transfer-ownership/).

**My Items** is each member's primary location for storing items, specifically those that don't need to be shared with other members:

- Items in **My Items** are owned by the organization. These items are not directly accessible by anyone except that member, but is subject to [event logging](https://bitwarden.com/help/event-logs/) and organization [health reports](https://bitwarden.com/help/reports/).
- Members can't share items in **My Items** with other member without first [assigning them to a shared folder](https://bitwarden.com/help/sharing/).
- Items shared with a member via a [shared folder](https://bitwarden.com/help/about-shared-folders/) can't be moved or added to **My Items**.
- When the member account is [removed](https://bitwarden.com/help/remove-users/) or [deleted](https://bitwarden.com/help/delete-member-accounts/), items in **My Items** is transferred to administrators.

## Locating My Items

You can filter any Bitwarden app to list **My Items**, for example in the web app:

![My Items in the web app](https://bitwarden.com/assets/7f20Jamu35GDGYF4sOmsgn/95b3805a857949b8a785fa0fff1242dc/my_items_in_the_web_app.png)
*My Items in the web app*

Note in this screenshot that the **Owner** column indicates the item is owned by the Enterprise organization.

## Using My Items

### Save to My Items

For that have access to it, **My Items** will be the default folder to save new items to:

![Save to My Items](https://bitwarden.com/assets/5Z9lis0vkv5MNSWWIy8XHW/a18d44479f4e3387f015327fb6e7c00c/Save_to_My_items.png)
*Save to My Items*

### Import to My Items

For members that have access to it, **My Items** can be selected as the folder to [import data](https://bitwarden.com/help/import-data/) into:

![Import to My Items](https://bitwarden.com/assets/3PO3iAbypeTCIXsWCu2jQ2/b2d501f51022f5b974299dd4a5dbf04a/Import_to_My_items.png)
*Import to My Items*

Members may [import items](https://bitwarden.com/help/import-data/) into My Items from any Bitwarden client by selecting **My Items** from the **Shared folder** dropdown:

> [!NOTE] My Items imports ignore folders
> When you import a file to **My Items**, any folder references within that file will not carry over. You can organize your imported data into [folders](https://bitwarden.com/help/folders/) after the import is complete.

## After offboarding

When a member is [removed](https://bitwarden.com/help/remove-users/) or [deleted](https://bitwarden.com/help/delete-member-accounts/), items in **My Items** is automatically transferred to administrators. From there, administrators can decide how to handle these items, for example transferring them to shared folders for use by other members or purging them. Learn more about [transferring items after employee offboarding and succession](https://bitwarden.com/help/remove-users/).

> [!NOTE] Turning off Centralized ownership 
> Disabling the **Centralized** organization ownership policy does not restore individually owned status to items already in **My Items**. See [what happens if this policy is disabled](https://bitwarden.com/help/transfer-ownership/#what-happens-if-this-policy-is-disabled/).
