---
URL: https://bitwarden.com/help/transfer-ownership/
---

# Transfer Items to a Shared Vault

When a shared vault you're a member of activates the [Centralize organization ownership](https://bitwarden.com/help/policies/#centralize-organization-ownership/) policy, you may be asked within a Bitwarden browser extension to transfer your items to the shared vault. Your team, through this policy, requires all items to be owned by the shared vault for security and compliance. 

![Transfer items](https://bitwarden.com/assets/1rhoCL30l2gE2FAPxmfbU4/1729e16b866a165386059737d7dbd471/2026-10-14_10-17-29.png)
*Transfer items*

If you are prompted to transfer items, you have two options:

- **Accept Transfer**: Accepting the transfer of your items will move the items in **My vault** to a new location called **My Items**. [My Items](https://bitwarden.com/help/my-items/), unlike shared folders, is a place for you to store items that do not need to be shared with other members. Once the transfer is complete:

 - Transferred items can be found in **My Items**, only directly shared with you but visible by and owned by administrators.
 - You should begin saving new items that don't need to be shared in **My Items**, as your old **My vault** location will no longer be available.
- **Decline and leave**: You can decline the transfer of items to the shared vault if you need to move personal items out of your vault before transferring, **but your access will be**[**revoked**](https://bitwarden.com/help/revoke-users/)**and you will therefore lose access to shared vault items and any active features of your shared vault**. If you do decide to do so, the recommended workflow is:

 1. [Export your items](https://bitwarden.com/help/export-your-data/) and remove items that should belong to the shared vault from the downloaded file.
 2. Import the curated file, which should only include your personal items, into a personal Bitwarden account.
 3. In your member account, delete the items that you moved over to your personal account to prevent them from being transferred to the shared vault.
 4. Contact an administrator to get access to the shared vault restored, and this time **Accept Transfer**.
 5. Delete the downloaded export file.

## What happens if this policy is disabled?

Turning off the **Centralize organization ownership** policy will not return previously transferred items to individual ownership or vaults. Items already in **My Items** will remain under shared vault ownership. Turning the policy off will stop new items from being saved into My Items by default. 

Members retain the ability to save new items to My Items, but no existing items will be transferred automatically. There is no supported path to reverse individual item ownership once a member has accepted the transfer prompt. 

If the policy is turned back on later, My Items becomes the default save location again, and any member who was on boarded while the policy was off will have a My Items created for them at the time.
