---
URL: https://bitwarden.com/help/managing-items/
---

# Vault Items

## Item types

Bitwarden can securely store more than just usernames and passwords. There are five types of items you can store in your vault:

- **Login**: Store username and password combinations for easy autofill [on browser extensions](https://bitwarden.com/help/auto-fill-browser/), [on iOS apps](https://bitwarden.com/help/auto-fill-ios/) and [on Android apps](https://bitwarden.com/help/auto-fill-android/). Login items can also store [passkeys](https://bitwarden.com/help/storing-passkeys/) and, for Premium users, [verification codes](https://bitwarden.com/help/integrated-authenticator/).
- **Card**: Store credit or debit card information for easy [autofill on browser extensions and Android](https://bitwarden.com/help/auto-fill-card-id/) apps during online checkouts.
- **Identity**: Store identity information, like mailing addresses, for easy [autofill on browser extensions and Android](https://bitwarden.com/help/auto-fill-card-id/) apps during a variety of online form submissions.
- **Secure note**: Store freeform text for any kind of information you want protected.
- **SSH key**: Use Bitwarden [as an SSH agent](https://bitwarden.com/help/ssh-agent/).

## Add items

> [!TIP] This's manual, but you can also import.
> This section will cover manually adding a vault item, but for many users Bitwarden recommends [importing items](https://bitwarden.com/help/import-data/) directly into your vault from most password managers or web browsers.

You can add vault items from any Bitwarden app:

### Web app

Select the + **Add** button and choose the item type to create:

![Add an item](https://bitwarden.com/assets/5kGYpHHu4197INxX5kOetu/9e3d87a81e955f96a1a7a1f74f946b39/2026-11-09_14-36-21.png)
*Add an item*

### Browser extension

Select the + button and choose the item type to create:

![Add an item](https://bitwarden.com/assets/3CGG1jYRfgQqi5UlWuwliO/935a59d4e9d8d2deebaeeed8ce51f6f6/2026-11-09_14-15-11.png)
*Add an item*

### Mobile

Select the + **Add** button and choose the item type to create:

![Add an item](https://bitwarden.com/assets/cMVnILAl9uoih1iTqIHx9/19168711ae327ea490fa51c8d9c27ff3/mobilenew1.png)
*Add an item*

### Desktop

Select the + **Add** button and choose the item type to create:

![Add an item](https://bitwarden.com/assets/7xia34eJyx1K8Gy8IXajQ7/696c0bdb8aef93adb1a3b6fa2aa9fda5/2026-11-09_14-17-32.png)
*Add an item*

### CLI

Use the `create` command to add a new item. Refer to the [CLI documentation](https://bitwarden.com/help/cli/) for more information.

## Copy item credentials

To copy an item's details:

### Web app

Hover over an item and select the [clone] **Copy icon** that appears next to an item. A menu will then appear where you select **Copy username** or **Copy password**:

![Copy in web app](https://bitwarden.com/assets/45nnuRuxCcsbYiqG0q1kJM/f32bf86fde349b3f1d97f5702341489a/2026-11-09_14-25-29.png)
*Copy in web app*

You can also go to **Settings** → **Appearance** and check **Show quick copy actions in vault**. When you then hover over an item, icons will appear to specifically copy your username, password, or verification code to the clipboard:

![Quick copy in web app](https://bitwarden.com/assets/71DuuvJA5TlEBrS28GwaR3/63bc5db8509d8c2e4afdf5b78104a597/2026-11-09_14-25-49.png)
*Quick copy in web app*

### Browser extension

Several [autofill methods](https://bitwarden.com/help/auto-fill-browser/) are available in the Bitwarden browser extension, including a [copy button](https://bitwarden.com/help/auto-fill-browser/#copy-credentials/).

![Copy a password](https://bitwarden.com/assets/7y8WE9sWACC2KLASo9yASw/ec527c6f34836768e99d363e818a6911/2026-10-13_10-33-52.png)
*Copy a password*

You can also go to ⚙️ **Settings**→ **Appearance** and check **Show quick copy actions in vault**. When you then hover over an item, icons will appear to specifically copy your username, password, or verification code to the clipboard:

![Quick copy actions](https://bitwarden.com/assets/5w7lobEk81aOGfLKFjRp2e/060b6f3a74577cb602f868c6df173aca/2026-10-19_10-24-14.png)
*Quick copy actions*

### Mobile

You can autofill your items using the [iOS app](https://bitwarden.com/help/auto-fill-ios/) and the [Android app](https://bitwarden.com/help/auto-fill-android/).

### Desktop

Select the [clone] **Copy icon** next to a field:

![Copy credential on desktop](https://bitwarden.com/assets/7KlGYgWWe0BdkY5UQFerwN/8298b586a96559c8f6c7bc581bcc9653/2026-11-09_14-29-17.png)
*Copy credential on desktop*

You can also go to **Settings** → **App** **settings** and check **Show quick copy actions in vault**. When you then hover over an item, icons will appear to specifically copy your username, password, or verification code to the clipboard:

![Quick copy desktop app](https://bitwarden.com/assets/RburuyxTBjseLlCQSU5PE/68ac04e972aedef0395077620a62bfa3/2026-11-09_14-30-15.png)
*Quick copy desktop app*

<u></u>

### CLI

Use the `get` command to retrieve an object, like a username or password. Refer to the [CLI documentation](https://bitwarden.com/help/cli/#get/) for more information.

## Manage items

You can manage your vault items from any Bitwarden app:

### Edit

To edit an item:

### Web app

Select item name of the iem you want to edit:

![Edit or delete an item](https://bitwarden.com/assets/5FmC9ha8GQ4IKU8UM1ra4x/dde106bb065397421e681c3389460d40/2026-09-02_15-31-31.png)
*Edit or delete an item*

### Browser extension

Select the ⋮ **icon** and then choose **edit**:

![Edit or delete an item](https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png)
*Edit or delete an item*

### Mobile

Select the ⋮ options menu for the item you want to edit and select **Edit**:

![Edit an item](https://bitwarden.com/assets/357lJe8JKMXNKEhYKUDn4u/31d5f1f811eb35b8b142f9a6f751dae2/2025-11-10_12-05-53.png)
*Edit an item*

### Desktop

Select the ⋮ **icon** and then choose **edit**:

![Edit an item](https://bitwarden.com/assets/6Y4kK7J9aLmo9SDY7Ne8VE/78a8f83f6fd94ee4d82b4b3efd8400f9/2026-11-02_12-46-23.png)
*Edit an item*

### CLI

Use the `edit` command to add a new item. Refer to the [CLI documentation](https://bitwarden.com/help/cli/) for more information.

### Archive

Archiving is a useful tool for decluttering your vault. Archived items are excluded from search results and autofill suggestions, but included in exports. Archiving:

- Is available for all paid plans, including premium users and members of paid shared vaults. If that subscription ever lapses, users **will not** lose access to archived items.
- Is available for shared folder items and personal items. Like [favorites](https://bitwarden.com/help/favorites/), one user's choice to archive an item will not archive that item for any other users who have access to it.
- **Does not** remove items from reporting or exports.

To archive an item:

### Web app

To archive an item:

1. Select the options menu for the item you want to archive and use the action bar to choose **Archive**:

![Delete an item](https://bitwarden.com/assets/3OYHvfRCDy3OphkbEHIJEA/5827606863ebff70733f35eed041a0d2/2026-11-09_14-39-17.png)
*Delete an item*
2. Confirm your choice by selecting **Archive** in the dialogue.

##### Unarchive

On the web app, select **Archive** from the **Manage** menu to see your archived items. Select the item(s) you want to restore and choose **Unarchive** for each from the options menu.

### Browser extension

To archive an item:

1. Use the ⋮ options menu for the item you want to archive and choose **Archive**.

![Edit or delete an item](https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png)
*Edit or delete an item*
2. Confirm your choice by selecting **Archive** in the dialogue.

##### Unarchive

On browser extensions, navigate to **Settings** → **Vault options** → **Archive** to view your archived items and use the ⋮ options menu to choose **Unarchive**to restore an item to normal vault behavior.

### Mobile

To archive an item, use the ⋯ options menu for the item you want to archive and choose **Archive**:

![Archive with the mobile app](https://bitwarden.com/assets/rrxmgUU3pLqQrYa5wDDb9/fd90c478bacd1c366e59b4be3d07b185/2026-02-23_11-48-54.png)
*Archive with the mobile app*

##### Unarchive

On mobile apps, select **Archive** from your vault filters in order to view your archived items and use the ⋯ options menu to choose **Unarchive**to restore an item to normal vault behavior.

### Desktop

To archive an item:

1. To archive an item, use the ⋯ options menu for the item you want to archive and choose **Archive**:

![Item options](https://bitwarden.com/assets/2CsQz1pb2n2HQ46J70UcEr/92990720145ac9b0b07e2fc0a8b91e41/2026-11-09_14-41-10.png)
*Item options*
2. Confirm your choice by selecting **Archive** in the dialogue.

##### Unarchive

On the desktop app, select **Archive** from the **Manage** menu, select the item(s) to restore, and choose **Unarchive** from the action bar.

### CLI

To archive an item, use the command `bw archive item <item-id>` where `<item-id>` represents the unique identifier of the item you want to archive.

To view items in your archive, use the command `bw list --archive`.

### Delete

To delete an item:

### Web app

Select the ⋮ options menu for the item and select 🗑️ **Delete**:

![Delete an item](https://bitwarden.com/assets/3OYHvfRCDy3OphkbEHIJEA/5827606863ebff70733f35eed041a0d2/2026-11-09_14-39-17.png)
*Delete an item*

Delete multiple items using the action bar:

![Delete multiple items](https://bitwarden.com/assets/7zvvNDdxoagjN3OIfutrxo/a5419f72d79912226b16290f11a142bf/Delete_multiple_items_web.png)
*Delete multiple items*

### Browser extension

Select the ⋮ options menu for the item and select 🗑️ **Delete**:

![Edit or delete an item](https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png)
*Edit or delete an item*

### Mobile

Tap an item to open it and select the ⋮ options menu for the item:

![Item options](https://bitwarden.com/assets/6XFamLqIYX26cUY5LWQbPE/1a6000050526e7f4f9e8bfcad93619fe/2025-11-10_12-06-19.png)
*Item options*

### Desktop

Select the ⋮ options menu for the item and select 🗑️ **Delete**:

![Item options](https://bitwarden.com/assets/2CsQz1pb2n2HQ46J70UcEr/92990720145ac9b0b07e2fc0a8b91e41/2026-11-09_14-41-10.png)
*Item options*

Delete multiple items using the action bar:

![Delete multiple items on desktop](https://bitwarden.com/assets/5OBKzVV9IS7fuym9g5gchb/666c837c2ab8360fc7eb54ec9e1abeba/Delete_multiple_items_on_desktop.png)
*Delete multiple items on desktop*

### CLI

Use the `delete` command to add a new item. Refer to the [CLI documentation](https://bitwarden.com/help/cli/) for more information.

#### Vault trash

Deleted items are sent to the trash, where they remain for 30 days after deletion. Once 30 days have elapsed, the item will be permanently deleted and not recoverable. In the trash, you can **Restore** an item to your vault or **Permanently delete** it prior to the 30-day waiting period using the ⋮ menu:

### Web app

Select **Trash**from the Filters menu and use the options menu to restore or delete an item:

![Vault trash](https://bitwarden.com/assets/z7YjYY2P5gMAWldkZKnKm/2ebac3e29533614703b19f2ec78585eb/Trash_in_the_web_app.png)
*Vault trash*

### Browser extension

Navigate to **Settings** → **Vault** → **Trash**:

![Vault trash](https://bitwarden.com/assets/Coa400zhIHPfczlnQSO17/3472f56eb8907e72e197376145cac1ef/Trash_in_browser_extension.png)
*Vault trash*

### Mobile

On the **Vaults** tab, scroll down to **Trash** and select the item:

![Trash in mobile apps](https://bitwarden.com/assets/7HwDVQp0ma6RxU95ILNVtI/52275cc54ff5d789f8825d225edb0ecf/2025-04-15_10-22-16.png)

### Desktop

Select **Trash**from the navigation:

![Vault trash](https://bitwarden.com/assets/viaKopya1CJ9N6mWKyLV6/b2cf6704615d0b78156dc1d209393c90/Trash_in_the_desktop_app.png)
*Vault trash*

### Clone

You can clone any item that you have ownership of to create a duplicate item. If an item is part of a shared vault, it can only be cloned by members with [**Can manage**](https://bitwarden.com/help/collection-management/#collection-management-settings/) access to the item's shared folder and can only be done from the web app:

### Web app

Select the ⋮ options menu for the item you want to duplicate and select [clone] **Clone**:

![Delete an item](https://bitwarden.com/assets/3OYHvfRCDy3OphkbEHIJEA/5827606863ebff70733f35eed041a0d2/2026-11-09_14-39-17.png)
*Delete an item*

### Browser extension

Select the ⋮ options menu for the item you want to duplicate and select [clone] **Clone**:

![Edit or delete an item](https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png)
*Edit or delete an item*

### Mobile

Tap an item to open it and select the ⋮ options menu for the item:

![Item options](https://bitwarden.com/assets/6XFamLqIYX26cUY5LWQbPE/1a6000050526e7f4f9e8bfcad93619fe/2025-11-10_12-06-19.png)
*Item options*

### Desktop

Select the ⋮ options menu for the item you want to duplicate and select [clone] **Clone**:

![Item options](https://bitwarden.com/assets/2CsQz1pb2n2HQ46J70UcEr/92990720145ac9b0b07e2fc0a8b91e41/2026-11-09_14-41-10.png)
*Item options*

> [!NOTE] Passkeys not cloned
> [Passkeys](https://bitwarden.com/help/storing-passkeys/) are not copied when an item is cloned. The new item will include the same details as the original one, except the passkey field will be empty.

## Share items

If you're a member of a [shared vault](https://bitwarden.com/help/about-organizations/), you can [assign vault items to your shared folder](https://bitwarden.com/help/sharing/), transferring ownership of the vault item to the organization. To share with other members, use the action bar:

![Assign to Shared folder](https://bitwarden.com/assets/stm9byteqzZn9dvqonHrc/2aa5cdc81ce2dfd67601d7393ea2fca6/2026-09-02_15-35-134.png)
*Assign to Shared folder*

## Next steps

Now that you understand the basics of working with vault items, we recommend:

- Learning how to navigate your vault using [search](https://bitwarden.com/help/searching-vault/), [filtering](https://bitwarden.com/help/filter-your-vault/), and organizing items in [favorites](https://bitwarden.com/help/favorites/) and [folders](https://bitwarden.com/help/folders/).
- Learning about what else you can add to items, including [custom fields](https://bitwarden.com/help/custom-fields/), [TOTP seeds](https://bitwarden.com/help/integrated-authenticator/), and [file attachments](https://bitwarden.com/help/attachments/).
