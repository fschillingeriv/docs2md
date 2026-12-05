---
URL: https://bitwarden.com/help/import-to-shared-vault/
---

# Import to a Shared Vault

Import data directly to your shared vault for easy migration to Bitwarden from any password management solution. Bitwarden supports many [import file formats](https://bitwarden.com/help/import-faqs/#q-what-file-formats-does-bitwarden-support-for-import/) and, if yours is not supported, you can manually create a [compatible .csv or .json file](https://bitwarden.com/help/condition-bitwarden-import/). There are two methods for importing data directly to your shared vault:

- [Owners, admins, and custom role users with the correct permission](https://bitwarden.com/help/user-types-access-control/) can import items with the Admin Console using the instructions in this article.
- Members with the [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) for a [shared folder](https://bitwarden.com/help/about-shared-folders/) can import data directly to any shared folder for which they have that permission by following [this process](https://bitwarden.com/help/import-data/).

## Import to a shared vault

Data can only be imported to a shared vault using the web app. Data is [encrypted](https://bitwarden.com/help/what-encryption-is-used/) locally before being sent to the server for storage.

> [!NOTE] Items not imported
> While some item types cannot be imported, you can still add them to a vault:
> 
> - Upload [file attachments](https://bitwarden.com/help/attachments/) to the new vault individually.
> - Re-create [Sends](https://bitwarden.com/help/about-send/) in the new vault.
> - Passkeys can be imported from [Bitwarden JSON export](https://bitwarden.com/help/export-your-data/#export-file-types/) or [Credential Exchange (CXP)](https://bitwarden.com/help/storing-passkeys/#export-and-import-passkeys/).

To import data to a shared vault:

1. Log in to the Bitwarden web app and open the Admin Console.
2. Go to **Settings** → **Import**:

![Import to a shared vault](https://bitwarden.com/assets/12fA17Iq9LdCXdhPsPYQyq/d57f8da9c44a406db407325d5c0e01d5/2026-10-07_10-43-58.png)
*Import to a shared vault*
3. (Optional) To import to a specific [shared folder](https://bitwarden.com/help/about-shared-folders/), select it from the **Shared folder** dropdown menu. This can be helpful when importing data in batches for one segment of users at a time.
4. From the **File format** dropdown menu, select the [import file format](https://bitwarden.com/help/import-faqs/#q-what-file-formats-does-bitwarden-support-for-import/).

> [!NOTE] Encrypted imports
> If you're importing an [encrypted export](https://bitwarden.com/help/encrypted-export/), there isn't a separate option. Select `.json` and a handler will determine that the file is encrypted and attempt to decrypt the file using your [account's encryption key](https://bitwarden.com/help/account-encryption-key/) or encrypted export password.
5. Select **Choose file** and add the file to import, or copy/paste the contents of your file into the input box.

> [!WARNING] Duplicative Imports
> Importing does not check for duplicates. If you import the same file more than once or import items already in your vault, duplicate items will be created.
6. Select **Import** to trigger the import. If you are importing a password protected `.json `file, enter the password into the **Confirm Vault Import** window that appears.

## Troubleshoot import errors

If an "Import error" message appears, no data was added to your vault. [Fix the import file issue](https://bitwarden.com/help/import-data/#troubleshoot-import-errors/) and try again.

Some import errors are specific to shared vaults:

- **File contains unassigned items**: Ensure all [items are assigned to at least one shared folder](https://bitwarden.com/help/import-data/#file-contains-unassigned-items/) before trying to upload the file again.

> [!NOTE] File contains unassigned items error
> To minimize this error, turn on the [Restrict shared folder creation to owners and admins setting](https://bitwarden.com/help/collection-management/#collection-management-settings/) to prevent members from creating shared folder.
- **Free plan can only have a maximum of two shared folders**: If you're on the Free plan, your shared vault supports up to two shared folders. If your import file exceeds this limit, [reduce the number of shared folders](https://bitwarden.com/help/import-data/#organization-can-only-have-a-maximum-of-two-collections/) in the file or upgrade to import more.
