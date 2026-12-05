---
URL: https://bitwarden.com/help/delete-your-account/
---

# Delete an Account or Vault

> [!WARNING] Danger Zone
> Deleting an account or vault is **permanent, cannot be undone or restored, and will delete all associated vault data**. You may want to export data before proceeding with account or vault deletion:
> 
> - [Export individual vault data](https://bitwarden.com/help/export-your-data/).
> - [Export shared vault data](https://bitwarden.com/help/export-shared-vaults/).

Deleting an account or organization does not automatically cancel a subscription, it stops your subscription from renewing at the end of the next billing cycle. [Learn how to cancel a subscription](https://bitwarden.com/help/cancel-a-subscription/) before deleting an account.

## Delete an account

> [!NOTE] Deleting account as a sole owner
> If you are the sole owner of a [shared vault](https://bitwarden.com/help/about-organizations/), you can't delete your **account** until you add a second owner to the shared vault or delete the shared vault itself. If you've forgotten your master password, [contact us](https://bitwarden.com/contact/) from the email address that owns the vault.

### Without logging in

Provided you have access to the email address associated with your Bitwarden account, you can delete your Bitwarden account without needing to log in to Bitwarden. This can be used, for example, **if you have lost or forgotten your master password** and want to start fresh with a new account:

1. Open the standalone **Delete account**page:

 1. On US servers, [https://vault.bitwarden.com/#/recover-delete](https://vault.bitwarden.com/#/recover-delete).
 2. On EU servers, [https://vault.bitwarden.eu/#/recover-delete](https://vault.bitwarden.eu/#/recover-delete).
 3. On self-hosted servers, `https://<example>/#/recover-delete`.
2. Enter the **Email address** associated with the account you want to delete. Selecting **Submit** will issue a deletion confirmation email to that address.
3. Confirm via the email that you want to delete the account.

> [!TIP] Are you deleting an account so that you can start a new one?
> If you're deleting an account for which you've forgotten the master password **so that you can start a new account**:
> 
> - The email address associated with your deleted account will be available to re-register for a new account, should you wish to do so, immediately.
> - You can [import data into the new account](https://bitwarden.com/help/import-data/), provided that you have an export of your data saved.
> - You can transfer a premium subscription from the old account to the new account by [contacting us](https://bitwarden.com/contact/).

### While logged in

You can also delete your account from a logged-in web app, mobile app, or desktop app:

### Web app

To delete your Bitwarden account using the web app:

1. Go to **Settings** → **My account**.
2. Scroll down to **Danger Zone**and select **Delete account**.:

![My account settings](https://bitwarden.com/assets/74BqYDU6qE9evz6wEz8K7Y/64d695ca8ca667c17abc46cd388f7c7a/Delete_account.png)
*My account settings*

You will be prompted to enter your master password to confirm you have the authority to take this action.

### Mobile

To delete your Bitwarden account using the mobile app:

1. Select the **Settings**tab.
2. Select **Account security**.
3. Scroll to the bottom and select **Delete account**.
4. Confirm that you want to **Delete account**.

You will be prompted to enter your master password to confirm you have the authority to take this action.

### Desktop

To delete your Bitwarden account using the desktop app:

1. From the menu bar select **Account** → **Delete account**.
2. Enter your master password and select **Delete account**.

## Delete a shared vault

To delete a shared vault, you **must** be an [organization owner](https://bitwarden.com/help/user-types-access-control/):

1. Log in to the web app and open the **Admin Console** for the vault you want to delete:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. In the Admin Console, navigate to **Settings** → **Organization info**.
3. Scroll down to the **Danger Zone** and select **Delete Organization**.
4. When prompted, enter your master password to confirm you have the authority to take this action.
