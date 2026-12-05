---
URL: https://bitwarden.com/help/filter-your-vault/
---

# Filter your Vault

Filtering your vault controls which items are listed in the All items view or in the vault you're currently viewing. To filter your vault:

### Web app

Either:

- Select a characteristic from the **Filter**row (in the following screenshot, **Login**).
- Select a folder from the **Shared folders** or **My folders** columns.

![Web app filtering](https://bitwarden.com/assets/1UhfLlwmahJgbi0bcBtPLT/cdf3dc89af47d8617beb0608c75a7599/2026-11-09_14-47-00.png)
*Web app filtering*

You can control which columns will appear in your items table with the **Customize** button.

### Browser extension

Select the 🎚️ **filter**s icon and select to filter by **Type**, **Vaults**, **Shared folders**, or **My folders**.

![Browser extension filters](https://bitwarden.com/assets/12UsFuA2sxbUCBMIczJsxv/ee92113837602e74df323bdeb937c0cf/2026-11-09_13-19-14.png)
*Browser extension filters*

### Mobile

Choose a vault by selecting the **Vault**menu button (⋯ ) on the **Vaults**tab:

![Filter vaults on mobile](https://bitwarden.com/assets/44WqYfqzP9JOJPSZ4Yrzjb/9167f19bc2e27a158be5ed3fc29a5689/2025-01-21_15-38-59.png)

### Desktop

Select a filter criterion from the filter row:

![Filtering on desktop](https://bitwarden.com/assets/2Lng0L2TRQ177CaU8EUQ1m/b16970941ec551025a06ece59ea8d55a/2026-11-09_14-49-29.png)
*Filtering on desktop*

You can control which columns will appear in your items table with the **Customize** button.

### CLI

Use the `bw list` command with the `--organizationid` option, which can take either an organization identifier or `null`, to list items by vault. [Learn more](https://bitwarden.com/help/cli/#list/).

## Applied filters

Filters you apply appear as chips in the header of the item list, so you can always see what's currently applied. Dismiss a chip to remove that filter.

You can combine filters to narrow the list further, for example a **Type** filter with a **Shared folders** filter.

## Filters persist as you navigate

In the web app and desktop app, filters stay applied as you move around your vault during a session. If you leave the item list and come back, your filters are still in place.

In the browser extension, your selected vault is remembered as you move between pages and between sessions, so the extension no longer resets to **All items**. Filters are saved separately for each vault: a filter you apply in one vault isn't applied to your other vaults.

Vault and filter selections aren't shared between Bitwarden apps. For example, a filter applied in the web app isn't applied in the browser extension.

## Keyboard shortcuts

- `Ctrl/Cmd` + `F`: Focus the vault search field. In the web app, this is used instead of your browser's find-in-page tool.
- `Esc`: In a filter menu, press once to clear the search text, then again to close the menu.
