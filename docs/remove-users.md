---
URL: https://bitwarden.com/help/remove-users/
---

# Permanently Remove Access

Organization [admins, owners, and some custom role members](https://bitwarden.com/help/user-types-access-control/) can remove members from an organization. Removing a member:

- **Eliminates** their access to shared vault data. Removed members need to [re-join the organization](https://bitwarden.com/help/managing-users/#add-new-members/) to re-gain access.
- **Does not delete** their Bitwarden account in most cases. Removed members are still able to access their personally-owned vault items unless you [delete their account](https://bitwarden.com/help/delete-member-accounts/).
- Is **automatically** done for organizations using [directory sync](https://bitwarden.com/help/directory-sync/) if the **Remove disabled users during sync option** is turned on.

## Remove members from an organization

To remove members from your organization:

1. In the Admin Console, go to **Members**.
2. Select the users you want to remove and select the ⋮ **Options icon**.
3. Select **Remove**:

![Remove members ](https://bitwarden.com/assets/5hTYQXah4C90KJcZnWwnqs/5e88bd95c82430496307fdfa69d32422/2026-10-13_09-50-01.png)
*Remove members *
4. Select **Remove members** to confirm.

> [!TIP] Remove is Delete, if you're a Claimed Domain
> If your organization has a [claimed domain](https://bitwarden.com/help/claimed-domains/) and the user's account email address matches your claimed domain, **Remove** is not listed. Instead, you can select **Delete** to [delete the account permanently](https://bitwarden.com/help/delete-member-accounts/), effectively removing the user’s access to the organization:
> 
> 
> ![Delete a claimed account](https://bitwarden.com/assets/6HUnGTfMstF4IasZcKBfdi/100e9d8157198414116988599620ab3b/2026-10-12_17-03-35.png)
> *Delete a claimed account*

Offline devices cache a read-only copy of data, including shared vault items. Some clients may retain access to this read-only data for a short time after a member is removed. If you anticipate malicious exploitation of this, update credentials the member had access to when you remove them from the organization.

> [!WARNING] Accounts without MPs & TDE
> For member accounts that **do not have master passwords** as a result of [SSO with trusted devices](https://bitwarden.com/help/about-trusted-devices/):
> 
> - [Removing them from your shared vault](https://bitwarden.com/help/remove-users/#remove-members-from-an-organization/) eliminates all access to their Bitwarden account unless they were previously assigned a master password using [account recovery](https://bitwarden.com/help/account-recovery/) and they log in with that master password at least once before being removed.
> 
> These users will not be able to re-join your shared vault unless the above steps are taken **before** they are removed from the shared vault. If they aren't, each removed user will be required to [delete their account](https://bitwarden.com/help/delete-your-account/#delete-an-individual-account/) and be issued a new invitation to create an account and join your shared vault.
> - [Revoking their access](https://bitwarden.com/help/revoke-users/), but not removing them from the shared vault, will still fully lock them out of their account until their access to the shared vault is restored.

## What happens to removed members' data

Organizations own all [shared folders](https://bitwarden.com/help/about-shared-folders/). When you remove the only member with full [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) for a shared folder, owners and admins can grant a current member [access to the shared folder](https://bitwarden.com/help/assign-users-to-collections/#assign-access-to-un-managed-collections/).

Items saved in My vault are owned by the individual user. When a member is removed from an organization, the user keeps all items in their My vault.

In contrast, organizations using the [Centralize organization ownership](https://bitwarden.com/help/policies/#centralize-organization-ownership/) policy retain access to data when members are removed. This policy replaces the individually-owned My vault with the organization-owned [My Items](https://bitwarden.com/help/my-items/). When a member with data in My Items is removed, their My Items automatically converts into a shared folder named with the user's email address. Owners and admins can then [assign access to the shared folder](https://bitwarden.com/help/assign-users-to-collections/#assign-access-to-un-managed-collections/). After a current member is granted [Manage permission](https://bitwarden.com/help/shared-folder-permissions/), they can access, edit, and reassign items the same way as a standard Bitwarden shared folder.
