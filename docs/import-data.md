---
URL: https://bitwarden.com/help/import-data/
---

# Import to your Vaults

Import logins and data from different password managers, other Bitwarden vaults, or [encrypted exports](https://bitwarden.com/help/encrypted-export/) to instantly transfer your information and skip manual entry. You can import data from any password management solution that allows exports.

> [!TIP] Import to org instead of individual
> This article covers importing to your own vault or to a [shared folder](https://bitwarden.com/help/about-shared-folders/) that you have access to. If you're an administrator of a shared vault, you may prefer to [import to a shared vault](https://bitwarden.com/help/import-to-shared-vault/) instead.

## Common password manager & file type imports

Bitwarden supports data imports from many common password management solutions, including:

- [Import from LastPass](https://bitwarden.com/help/import-from-lastpass/)
- [Import from 1Password](https://bitwarden.com/help/import-from-1password/)
- [Import from Firefox](https://bitwarden.com/help/import-from-firefox/)
- [Import from Google Chrome, Edge, or Chromium](https://bitwarden.com/help/import-from-chrome/)
- [Import from Password Safe](https://bitwarden.com/help/import-from-passwordsafe/)
- [Import from another Bitwarden vault](https://bitwarden.com/help/export-your-data/)

[Additional file types](https://bitwarden.com/help/import-faqs/#q-what-file-formats-does-bitwarden-support-for-import/) from other password managers are compatible with Bitwarden. If your solution isn’t listed but can export data, edit the file to match a [supported format](https://bitwarden.com/help/condition-bitwarden-import/).

## Import to your vault

Data can be imported to Bitwarden from the web app, browser extension, desktop app, and CLI. Data is [encrypted](https://bitwarden.com/help/what-encryption-is-used/) locally before being sent to the server for storage.

> [!NOTE] Items not imported
> While some item types cannot be imported, you can still add them to a vault:
> 
> - Upload [file attachments](https://bitwarden.com/help/attachments/) to the new vault individually.
> - Re-create [Sends](https://bitwarden.com/help/about-send/) in the new vault.
> - Passkeys can be imported from [Bitwarden JSON export](https://bitwarden.com/help/export-your-data/#export-file-types/) or [Credential Exchange (CXP)](https://bitwarden.com/help/storing-passkeys/#export-and-import-passkeys/).

### Web app

To import data to your Bitwarden vault:

1. Navigate to the **All items** view and select **Import**:

![Import items](https://bitwarden.com/assets/1NbyPb9dN545ZqKGRZYB3x/97c596088abbf87d2d281adba072b29e/2026-10-06_16-40-58.png)
*Import items*
2. From the **Vault** dropdown menu, select where to save the data:

 - To save data in your personal vault, select **My vault**. (*Optional*) Choose an existing [**folder**](https://bitwarden.com/help/folders/) to organize the imported items.

> [!NOTE] Choosing a folder with a folder defined in the import.
> If your data file contains folders from your previous password manager and you select a destination folder from the dropdown menu, the imported folders will be nested inside the folder you selected.
 - To save data in a shared vault, select the shared vault's name. (*Optional*) Choose a [shared folder](https://bitwarden.com/help/add-shared-folders/) to organize the imported items and share with other members. (You can only choose a shared folder for which you have [**Manage**](https://bitwarden.com/help/about-collections/#collections-permissions/) permission.)
3. From the **File format** dropdown menu, select the [file format](https://bitwarden.com/help/import-faqs/#q-what-file-formats-does-bitwarden-support-for-import/) of your exported data.
4. To enter your data, do one of the following:

 - Select **Choose file** and pick the exported file from your computer.
 - Copy and paste the contents of your exported file into the text box.

> [!WARNING] Duplicative Imports
> Importing does not check for duplicates. If you import the same file more than once or import items already in your vault, duplicate items will be created.
5. Select **Import**. If you're importing a password-protected `.json `file, enter the password into the **Confirm vault import** window that appears.
6. After your data is imported, delete the exported data file from your computer. This will protect you in the event your computer is compromised. If you're importing to Bitwarden from another password manager or browser, you may also want to delete data from that tool.

### Browser extension

To import data to your vault:

1. Select **Settings**.
2. Select **Vault options.**
3. Select **Import items**. A new window will appear**.**
4. From the **Vault** dropdown menu, select where to save the data:

 - To save data in your personal vault, select **My vault**. (*Optional*) Choose an existing [**folder**](https://bitwarden.com/help/folders/) to organize the imported items.

> [!NOTE] Choosing a folder with a folder defined in the import.
> If your data file contains folders from your previous password manager and you select a destination folder from the dropdown menu, the imported folders will be nested inside the folder you selected.
 - To save data in a shared vault, select the shared vault's name. (*Optional*) Choose a [shared folder](https://bitwarden.com/help/add-shared-folders/) to organize the imported items and share with other members. (You can only choose a shared folder for which you have [**Manage**](https://bitwarden.com/help/about-collections/#collections-permissions/) permission.)
5. From the **File format** dropdown menu, select the [import file format](https://bitwarden.com/help/import-faqs/#q-what-file-formats-does-bitwarden-support-for-import/).
6. Select **Choose file** and pick the file or copy and paste your file’s contents into the text box.

> [!WARNING] Duplicative Imports
> Importing does not check for duplicates. If you import the same file more than once or import items already in your vault, duplicate items will be created.
7. Select **Import data**. If you are importing a password protected `.json `file, enter the password into the **Confirm vault import** window that appears.
8. After your data is imported, delete the exported data file from your device. This will protect you in the event your computer is compromised. If you're importing to Bitwarden from another password manager or browser, you may also want to delete data from that tool.

### Mobile

There are two ways to import data when using a mobile device. Direct import with CXP is often the easiest, but is only supported by a limited number of password manager apps at this time.

### Most common method for mobile

For most devices, open a mobile browser. Log in to Bitwarden there and follow the [web app import steps](https://bitwarden.com/help/import-data/#tab-web-app-5ALQx9afSqWXX9jfXsY5sb/).

### Direct import with the Credential Exchange Protocol (CXP)

Bitwarden supports the [FIDO Credential Exchange Protocol (CXP)](https://fidoalliance.org/specifications-credential-exchange-specifications). This facilitates an alternate, often faster import path by removing the need to manually download and handle a data file. The password manager app that currently stores your data must also support CXP, and the steps vary by application.

#### CXP with iOS devices

To import data using a mobile device with **iOS 26+**:

1. Open the other CXP-compatible password manager app where your data is saved.
2. Depending on the app, find the export data option and choose which items to import. You may need to complete extra steps, like logging in or confirming you want to move data.

> [!NOTE] Apple Passwords CXP steps
> In the **Apple Passwords** app, for example:
> 
> 1. Tap the ⋯ **Options icon**.
> 2. Tap **Export Data to Another App**.
> 3. Check which passwords and passkeys you want to transfer from the list that appears. When done, tap **Continue**.
3. On the **Export Passwords** screen, tap **Continue**.
4. Select **Bitwarden** for the destination and then tap **Continue**.
5. Tap **Continue in "Bitwarden"**.
6. The Bitwarden app will open. Tap **Continue** to confirm the import.
7. Once complete, a message confirming that your data was imported will appear.

#### CXP with Android devices

To import data using a mobile device with **Android 14+**:

1. Open the Bitwarden app.
2. Tap **Settings**.
3. Tap **Vault**.
4. Tap **Import items**.
5. Tap **Import from another app**.
6. Select the other CXP-compatible password manager app where your data is saved and tap **Continue**.
7. Depending on the app, choose which items to import. You may need to complete extra steps, like logging in or confirming you want to move data.
8. Once complete, a message confirming that your data was imported will appear.

> [!NOTE] Android CXP doesn't support Dashlane.
> At this time, importing Dashlane data via CXP isn't supported on Android.

### Desktop

To import data to your vault:

1. Navigate to the **All items** view and select **Import**:

![Import from desktop](https://bitwarden.com/assets/6SMAerKWKmPG68LgXdQfii/c009aefa7d56c6929f78fadce905785e/2026-10-06_16-50-59.png)
*Import from desktop*
2. From the **Vault** dropdown menu, select where to save the data:

 - To save data in your personal vault, select **My vault**. (*Optional*) Choose an existing [**folder**](https://bitwarden.com/help/folders/) to organize the imported items.

> [!NOTE] Choosing a folder with a folder defined in the import.
> If your data file contains folders from your previous password manager and you select a destination folder from the dropdown menu, the imported folders will be nested inside the folder you selected.
 - To save data in a shared vault, select the shared vault's name. (*Optional*) Choose a [shared folder](https://bitwarden.com/help/add-shared-folders/) to organize the imported items and share with other members. (You can only choose a shared folder for which you have [**Manage**](https://bitwarden.com/help/about-collections/#collections-permissions/) permission.)
3. From the **File format** dropdown menu, select the [import file format](https://bitwarden.com/help/import-faqs/#q-what-file-formats-does-bitwarden-support-for-import/).
4. Select **Choose file** and pick the file or copy and paste your file’s contents into the text box.

> [!WARNING] Duplicative Imports
> Importing does not check for duplicates. If you import the same file more than once or import items already in your vault, duplicate items will be created.
5. Select **Import data**. If you are importing a password protected `.json `file, enter the password into the **Confirm vault import** window that appears.
6. After your data is imported, delete the exported data file from your computer. This will protect you in the event your computer is compromised. If you're importing to Bitwarden from another password manager or browser, you may also want to delete data from that tool.

### CLI

To import data to your vault, use the following [CLI](https://bitwarden.com/help/cli/) command:

```
bw import <format> <path>
```

`bw import` requires a format (use `bw import --formats` to retrieve a list of formats) and a path, for example:

```
bw import <format> /Users/myaccount/Documents/mydata.csv
```

After your data is imported, delete the exported data file from your computer. This will protect you in the event your computer is compromised. If you're importing to Bitwarden from another password manager or browser, you may also want to delete data from that tool.

## Import to a shared vault

Import data to a [shared folder](https://bitwarden.com/help/add-shared-folders/) to organize and share items with your teammates or family by selecting the **Vault** to import to choosing which shared folder to include the imported items in:

![Import to a shared vault](https://bitwarden.com/assets/5i5K8TyWXdbpJLNlsfyd3v/8aee7eeb760348a3788e915e0d1c2c87/2026-11-13_13-37-49.png)
*Import to a shared vault*

If you're an administrator of a shared vault, you may prefer to [import to a shared vault](https://bitwarden.com/help/import-to-shared-vault/) instead.

## Troubleshoot import errors

If a limit is exceeded or the file contains unassigned items, you will see an “Import error” message. No data is added to your vault when an import is rejected.

### File limits

Imported files can contain up to:

- 40,000 items
- 2,000 folders
- 2,000 shared folders
- 7,000 item-folder relationships (For example, a single item in three folders is counted as three item-folder relationships.)
- 80,000 item-shared folder relationships (For example, a single item in three shared folders is counted as three item-shared folder relationships.)

If your file is too large, split it into smaller ones and import each separately.

### Field length limits

If an item in your file (typically a `.csv`) exceeds a field’s **encrypted** character limit, Bitwarden will not import any of its contents. An “Import error” message will appear with details identifying the specific issue(s).

> [!TIP] Character counts when encryption
> Bitwarden's encryption process expands text 30-50% during import, which may push your field(s) beyond the character limit. For example, a `Notes `field—the most common offender—can increase from 8,000 to over 10,000 characters, exceeding the limit and triggering the error.

To fix this error and upload your data:

1. Open your `.csv` file in a text editor or spreadsheet program.
2. Review the error message details to find the item(s) causing the issue. For example, here’s how to interpret the following error:
`[2] [Login] “My New Item”: The field Notes exceeds the maximum encrypted value length of 10000 characters.`

 - `[2]` is the index number where the offending item is located, adjusted to match row numbering in most spreadsheet programs.
 - `[Login]` is the vault item `type` of the offending item.
 - `"My New Item"` is the name of the offending item.
 - `Notes` is the specific field that exceeds the character limit.
 - `10000` is the character limit allowed for that field.
3. Reduce the character count or delete the offending item(s).
4. Save the file.
5. Go back to Bitwarden and [import the updated file](https://bitwarden.com/help/import-data/#import-to-your-individual-vault/).

### File contains unassigned items

Members of shared vaults (except members with the [admin or owne](https://bitwarden.com/help/user-types-access-control/#member-roles/) roles) must assign all imported credentials to at least one shared folder. There are two ways to fix this import error:

- Assign an existing shared folder where you have the **Manage** permission.
- Create a new shared folder for the unassigned items. [Customize your import file](https://bitwarden.com/help/condition-bitwarden-import/) by entering a new shared folder name. This will automatically create that shared folder and add the items to it.

> [!NOTE] File contains unassigned items error
> To minimize this error, turn on the [Restrict shared folder creation to owners and admins setting](https://bitwarden.com/help/collection-management/#collection-management-settings/) to prevent members from creating shared folder.

### Shared vault can only have a maximum of two shared folders

Free 2-person shared vaults can have up to two [shared folders](https://bitwarden.com/help/about-shared-folders/). If you try importing a file that specifies more than two shared folders, an import error will appear. There are a few options to correct this:

- If you are trying to import a `.csv` or `.json`, [edit the file](https://bitwarden.com/help/condition-bitwarden-import/) to remove the additional shared folders.
- Upgrade your plan so you can create more shared folders and import your file as-is.
