---
URL: https://bitwarden.com/help/auto-fill-browser/
---

# Autofill from Browser Extension

Bitwarden makes logging in quick and secure with autofill. When you visit a website, the browser extension recognizes it and enters matching credentials from your vault into the login fields. Configure the autofill methods that you find most convenient.

> [!NOTE] Autofill for basic auth prompts
> [Basic authentication prompts](https://bitwarden.com/help/basic-auth-autofill/) work differently than the autofill methods described in this article.

## Set up autofill

First, all autofill methods with the browser extension require your login items to have an [assigned website URI](https://bitwarden.com/help/uri-match-detection/). This connects your saved credentials to the correct websites.

Next, the steps to configure and use autofill vary and are outlined in each method's description below.

Within the **Settings** → **Autofill** menu, some options apply to all or most autofill methods:

- For best performance, check **Make Bitwarden your default password manager** and [deactivate your browser's password manager](https://bitwarden.com/help/disable-browser-autofill/). This prevents the browser's password tool from interfering with the Bitwarden autofill.
- If you do not want a TOTP to be automatically copied when autofill is activated, uncheck [**Copy TOTP automatically**](https://bitwarden.com/help/auto-fill-browser/#totp-autofill/).
- From the **Clear clipboard** dropdown menu, select your preferred interval to control how long copied values from your vault remain available. The default is five minutes.
- Choose your**Default URI match detection**, the logic that Bitwarden uses to pair the website to your saved credential. The default, unless [specified by your organization](https://bitwarden.com/help/policies/#default-uri-match-detection/), is **Base domain**.
- Select and add [**Blocked domains**](https://bitwarden.com/help/blocking-uris/) to prevent autofilling on specific websites.

## Autofill methods in the browser extension

The most basic ways to autofill logins are by interacting with the Bitwarden browser extension. When you're on a website and at least one item's saved URI matches, the number of matching items for that website will appear on top of the Bitwarden extension icon.

> [!TIP] Disable badge counter
> To hide the matching items' total, go to ⚙️ **Settings** → **Appearance** and uncheck **Show number of login autofill suggestions on extension icon**.

Select the [shield] **Bitwarden extension badge** to open your vault, and the matching items will appear in the top **Autofill suggestions** section. If you want cards or identities included, go to **Settings** → **Autofill** and check **Always show cards as Autofill suggestions on Vault view**or **Always show identities as Autofill suggestions on Vault view**.

To find an item, select the 🎚️ **Filters icon** to open and apply filters to the **Autofill suggestions** and **All items** results:

![Browser extension filters](https://bitwarden.com/assets/12UsFuA2sxbUCBMIczJsxv/ee92113837602e74df323bdeb937c0cf/2026-11-09_13-19-14.png)
*Browser extension filters*

### Click item from Autofill suggestions

To autofill an item that appears within the top **Autofill suggestions** section:

1. When on the website's login page, open the Bitwarden browser extension.
2. Go to the **Vault** tab.
3. If the item is listed in the **Autofill suggestions** section, click anywhere on the item to autofill your credentials:

![Click item to autofill](https://bitwarden.com/assets/3tnagVMjtTufvRCrih3ctQ/592b00429018924b9d4a336d19d181a4/2026-10-13_10-30-07.png)
*Click item to autofill*

This will enter your saved details into the detected input fields. In cases where a web page or service has multiple items with relevant URIs, Bitwarden will always autofill the last-used login.

> [!NOTE] Autofill on untrusted iframes and mismatched SSL
> You may receive a warning before autofilling if the targeted fields are in an [untrusted iframe](https://bitwarden.com/help/auto-fill-browser/#autofill-in-iframes/) or the current site uses HTTP but the [item's saved URI](https://bitwarden.com/help/uri-match-detection/) requires HTTPS.

If you want to open an item when it's located within **Autofill suggestions**, select the⋮ **Menu icon** → **View**.

### Copy credentials

You can also select the [clone] **Copy icon** next to an item. A menu will appear where you select **Copy username** or **Copy password**:

![Copy a password](https://bitwarden.com/assets/7y8WE9sWACC2KLASo9yASw/ec527c6f34836768e99d363e818a6911/2026-10-13_10-33-52.png)
*Copy a password*

Alternatively, you can add three quick-copy action buttons next to items to specifically copy your username, password, or verification code to the clipboard:

![Quick copy actions](https://bitwarden.com/assets/5w7lobEk81aOGfLKFjRp2e/060b6f3a74577cb602f868c6df173aca/2026-10-19_10-24-14.png)
*Quick copy actions*

This option is off by default. To turn it on, go to **Settings** → **Appearance** and toggle on **Show quick copy actions on Vault**.

### View Login

When the browser is open to a saved URI, click on its corresponding login item in the extension to open the **View Login** page. Then select **Autofill** to enter your information on that page:

![Autofill on View login](https://bitwarden.com/assets/Y4VkZTrM140OgvjZe5lhc/c310185e7eb2e85e6883c2e1a2414afb/2026-10-19_10-37-43.png)
*Autofill on View login*

If you select **Autofill** and the website you're on does not match the login item's saved URI, you have the choice to **Autofill and add this website** to the login item or use **Autofill without adding the website** to your vault. 

### Drag-and-drop logins

The browser extension and desktop apps include a feature to drag the username and password fields into a login form to fill credentials. To drag-and-drop credentials:

1. Hover your cursor over the **Username** or **Password** field on the Bitwarden browser extension or desktop app.

![Hover username or password](https://bitwarden.com/assets/38KJr7zvVSKmYri1WaRXGg/5bab3513a7300ef20f9f55a33ba80c82/2025-02-20_11-07-33.png)
*Hover username or password*
2. Once the icon appears, drag the field into the desired login form.

## Other autofill methods

There are several more ways to autofill your credentials when your vault is unlocked within the browser extension. These options may be even faster because you don't need to interact with the browser extension.

For all of the autofill options described below, there are two instances where you may receive a warning before autofilling:

- If the targeted fields are in an [untrusted iframe](https://bitwarden.com/help/auto-fill-browser/#autofill-in-iframes/).
- The current site uses HTTP but the [item's saved URI](https://bitwarden.com/help/uri-match-detection/) requires HTTPS.

### Inline menu

Use the inline autofill menu to quickly input login credentials, [passkeys](https://bitwarden.com/help/storing-passkeys/), [SSH public keys](https://bitwarden.com/help/about-ssh/), and [TOTP](https://bitwarden.com/help/integrated-authenticator/) codes from your Bitwarden vault.

![Inline autofill menu](https://bitwarden.com/assets/H7DjdJNvQH00yGNLf5gsC/00d3f6a11aab80f0423735a29667ed48/2026-10-19_10-54-29.png)
*Inline autofill menu*

#### Activate the inline autofill menu

To turn on the inline autofill menu:

1. Log in and unlock the Bitwarden [browser extension](https://bitwarden.com/help/getting-started-browserext/).
2. Select ⚙️ **Settings** → **Autofill**.
3. Check **Show autofill suggestions on form fields**, which will open more options:

 - (Optional) Check **Display identities as suggestions** and/or **Display cards as suggestions** if you want the inline autofill menu to [suggest those item types](https://bitwarden.com/help/auto-fill-card-id/#using-the-inline-menu/).
 - (Optional) Check **Display suggestions when icon is selected** to display the matching items available for autofill only when the Bitwarden icon is selected. If this setting is unchecked, the matching item(s) immediately appear below the form field.

We also recommend [turning off your browser's autofill](https://bitwarden.com/help/disable-browser-autofill/) option. If your browser's autofill functionality is enabled, you may experience conflicts with the Bitwarden autofill menu.

#### Use the inline autofill menu

### Log in with inline autofill

To log in to an account using the inline autofill menu:

1. Select the login form's username field. If your vault is locked when you attempt this, the menu will prompt you to unlock the vault.
2. The inline autofill menu will display. When it does, select the login or passkey you wish to use for the website.

> [!NOTE] adding URI to auto-fill menu 
> Don't see the login credentials you would like to use? Edit the vault item and select **Autofill and save**, or manually enter the website in the URI field.
3. If no credentials are saved for this site, select + **New item**. The browser extension will open to a new item where you can save new login credentials. 

![Create an item inline](https://bitwarden.com/assets/1nVpqyl5FuzMPIaKezwZ8c/2f129d39bec874d349a9022a732bbff1/2026-10-19_11-35-54.png)
*Create an item inline*

> [!NOTE] Press Esc to close auto-fill menu
> If the inline autofill menu is causing unintended interference with your browser, press the `Esc` key to close it.

### Enter TOTP with inline autofill

To autofill TOTP codes with inline autofill, place your cursor into the TOTP field on the login form. When the inline autofill menu displays, select the TOTP code:

![Inline autofill TOTP](https://bitwarden.com/assets/3RaBZBRgkfwVF0mQPRZYBJ/b6ac1fd22a96004dbca9497e77f80f25/2026-10-19_11-42-49.png)
*Inline autofill TOTP*

If you have multiple logins for the website, the inline autofill menu will display each login with a TOTP code.

### Add an account with inline autofill

To add a new account to Bitwarden using the inline autofill menu, while either logging in with pre-existing credentials or creating a new account entirely:

1. Select the username in the login form. If you already have credentials for the site, enter in your username and password. If you don't, continue to the next step and Bitwarden will help you create them.

> [!TIP] Don't submit the form yet.
> Don't submit the login form just yet!
2. Select the inline **Save to Bitwarden** or **New login**button:

![Save to Bitwarden](https://bitwarden.com/assets/UuqBaeAqEKusL9ByoUi2q/8d1468f551a3e32649abe5a7215afe61/2026-10-19_15-37-26.png)
*Save to Bitwarden*
3. In the browser extension that pops out, either review the imported username and password or create a new set. If you're creating a new password, use the [password generator](https://bitwarden.com/help/generator/).
4. Now's also a good time to edit anything else about this item you might want to change, like its **Name** or **Owner**.
5. Select the **Save and fill** button to save the login in Bitwarden and automatically continue with the site's login or account creation process:

![Save and fill](https://bitwarden.com/assets/1ATTneDqBvNTFNds8YOCFh/cae4c9f4b872eec97aa5cae911633f1a/2026-07-14_10-17-33.png)
*Save and fill*

### Enter SSH key

To autofill an SSH public key, place your cursor into the **Public key** field on the key form. When the inline autofill menu displays, select the SSH key:

![Inline sutofill SSH key](https://bitwarden.com/assets/47O8MWOenK3aYalqWeXcN5/ad232eea97e16b0d07fe0352ea2e6ffb/SSH_inline_menu.png)
*Inline sutofill SSH key*

If you have multiple SSH keys, the inline menu will display each SSH key. 

### Context menu

Without opening your browser extension, you can right-click on an input field and use the **Bitwarden** → **Autofill** option. If your vault is locked when you attempt this, a window will open prompting you to unlock. Once unlocked, the browser extension will automatically proceed with autofilling your username, password, card, or identity.

![Browser Extension Context Menu](https://bitwarden.com/assets/6GKKvIe7GwwOBtp9gmh862/4d39f59a8a862bb83d53e50f9f68d107/2024-12-03_09-12-06.png)
*Browser Extension Context Menu*

> [!NOTE] No context-menu in safari extension
> Autofill with a context menu is currently unavailable in the Safari browser extension.

### Keyboard shortcuts

One of the fastest methods is with an autofill keyboard shortcut. This works when username and password fields appear together on one page and separately in split login workflows. 

#### Set up keyboard shortcuts

The default shortcut for login items is: `Ctrl/Cmd` + `Shift` + `L`. If you want to change it or the default doesn't work, [update your browser's shortcut settings](https://bitwarden.com/help/keyboard-shortcuts/#customize-browser-extension-shortcuts/). You can also create [shortcuts for cards and identities](https://bitwarden.com/help/auto-fill-card-id/#using-keyboard-shortcuts/).

If you use Microsoft Edge, make sure you upgrade to the latest Chromium-based version. 

#### Use keyboard shortcuts

To use the shortcut:

1. Place your cursor into the first login field, like username.
2. Press `Ctrl/Cmd` + `Shift` + `L`.
3. (Optional) If there are multiple logins with the detected URI, the last-used login will be used for the autofill operation. Press the same keyboard shortcut again to cycle through multiple logins.

If your vault is locked when you attempt the autofill shortcut, a window will open prompting you to unlock. Once unlocked, the browser extension will automatically proceed with autofilling your credentials.

> [!TIP] Authenticator keyboard shortcut
> If the login uses the [Bitwarden authenticator](https://bitwarden.com/help/integrated-authenticator/) for TOTPs and you use the autofill shortcut, the TOTP is automatically copied to the clipboard after autofill. Press `Cmd/Ctrl` + `V` to paste the TOTP.

### On page load

> [!WARNING] Why auto-fill on page load is "experimental".
> This feature is disabled by default because, while generally safe, compromised or untrusted websites could take advantage of this to steal credentials.
> 
> Browser extensions will not allow autofill on page load for [untrusted iframes](https://bitwarden.com/help/auto-fill-browser/#auto-fill-in-iframes/) and will warn users before auto-filling on an HTTP site when HTTPS is expected based on that [item's saved URI(s)](https://bitwarden.com/help/uri-match-detection/).

Autofill on page load will autofill login information when a web page corresponding to a login's URI value loads. By default, **on page load** is not turned on. Once enabled, you can set the default behavior to on or off for all items.

To enable this feature, navigate to **Settings** → **Autofill** in your browser extension, check on the **Autofill on page load** checkbox, and choose your default behavior. Once enabled and the default behavior is set, you can additionally specify autofill on page load behavior for each individual login:

![On page load options](https://bitwarden.com/assets/5PxR0j79XtzMCrF4R6xUtu/662d7f93d31c75d1a2303758294e49e1/2026-10-19_15-40-32.png)
*On page load options*

Using this convention, you can setup your browser extension to, for example:

- Autofill on page load for only a select few items (**off by default** for all items and **manually turned on** for select items).
- Autofill on page for all but a select few items (**on by default** for all items and **manually turned off** for select items).

## Troubleshoot autofill from the browser extension

If your browser extension is having issues autofilling usernames and passwords for a particular site, you can use [linked custom fields](https://bitwarden.com/help/auto-fill-custom-fields/#using-linked-custom-fields/) to force an autofill.

### Autofill in iframes

Browser extensions will quietly disable [autofill on page load](https://bitwarden.com/help/auto-fill-browser/#on-page-load/) for untrusted iframes and will warn you about the iframe if autofill is triggered manually using a keyboard shortcut, the context menu, or directly from the browser extension.

"Untrusted" iframes are defined as those for which the `src=""` value does not match a URI for the login item, as dictated by a globally-set or item-specific [match detection behavior](https://bitwarden.com/help/uri-match-detection/#match-detection-options/).

## Autofill less common credentials

### TOTP autofill

If you use the [integrated authenticator](https://bitwarden.com/help/integrated-authenticator/), the browser extension will autofill your TOTP code provided that you're using the context menu, keyboard shortcuts or manual autofill. You may also use the inline autofill menu for TOTP codes. Browser extensions **will not autofill your TOTP code if you're using autofill on page load**.

By default, your TOTP will also be copied to the clipboard when a login is autofilled. This is the recommended workflow if you're using autofill on page load.

> [!TIP] Extension TOTP copying
> Automatic TOTP copying is on by default when you use autofill in the browser extension. To turn it off, go to **Settings** → **Autofill** and uncheck **Copy TOTP automatically**. You can also use the nearby **Clear clipboard** dropdown menu to specify when copied values are cleared.

### Log in with passkeys stored in Bitwarden

You can [use passkeys to log in](https://bitwarden.com/help/storing-passkeys/) to websites. When storing a new passkey, the website URI is saved in the login item. To use the passkey, open the website and begin the passkey login workflow. Related passkeys will be displayed in a Bitwarden browser extension dialogue box. Select the passkey you would like to use and press **Confirm**:

![Log in with passkey](https://bitwarden.com/assets/5KeuUZox5shd0zDMxPHKXn/e28ff9f8b9e8716437963fb00c2aff5d/2026-10-19_15-49-23.png)
*Log in with passkey*

The [inline autofill menu](https://bitwarden.com/help/auto-fill-browser/#inline-autofill-menu/) can also be used to easily authenticate with passkeys.

> [!NOTE] Excluded domains supress passkeys
> The browser extension will not offer to save or use a passkey for any domain included in the [**excluded domains**](https://bitwarden.com/help/exclude-domains/) list.
