---
URL: https://bitwarden.com/help/password-and-generator-history/
---

# Password & Generator History

Bitwarden maintains two distinct histories: one for saved login passwords and another for [generated usernames, passwords, and passphrases](https://bitwarden.com/help/generator/). Finding a previous password is helpful when you generate a password but forget to save it or don't finish resetting a password.

## Password history

Bitwarden stores the last five saved passwords for each [login item](https://bitwarden.com/help/managing-items/), including [deleted items](https://bitwarden.com/help/managing-items/#delete/) before they're permanently removed. The password history includes those that were [rotated automatically with Privileged Controls](https://bitwarden.com/help/password-rotation/). When you edit a [hidden custom field](https://bitwarden.com/help/custom-fields/), its previous value is also saved in the password history and counts as one of the five saved entries. Logging out or switching Bitwarden clients doesn't impact or clear the password history.

> [!WARNING] Password history plain text
> Accessing password history immediately reveals the older passwords in plain text.

To review an item's password history:

### Web app

Open the item and select **Password history**:

![Password history on web](https://bitwarden.com/assets/RT3R5a33WrejA8qnIcmqa/c3b3975bc4a31943e82e10597c843d7f/Password_history_on_web.png)
*Password history on web*

### Mobile app

Open the item and select **Password history**near the bottom of the window:

![Password history on mobile](https://bitwarden.com/assets/1RJbcOMMkIfVTprx3NZbyQ/ccc58b4b268feec91d941a327ccaec8f/Password_history_on_mobile.png)
*Password history on mobile*

### Browser extension

Open the item and select **Password history**:

![Password history on browser](https://bitwarden.com/assets/2XVetRKi7VLJ7Ctq7scOll/cb646b002209d4968da09fae712cc07f/Password_history_on_browser.png)
*Password history on browser*

### Desktop app

Open the item and select **Password history**near the bottom of the window:

![Password history on desktop](https://bitwarden.com/assets/lvf2rvKuNcJNUYzXOTI99/c4ed4f8648e077fbec1fa177fd985337/Password_history_on_desktop.png)
*Password history on desktop*

## Generator history

You can also access the [generator's](https://bitwarden.com/help/generator/) recent history. Each client stores its own generated usernames, passwords, and passphrases; generator history is not synced across Bitwarden clients. Logging out erases that client's specific generator history.

For example, passwords generated in the mobile app only appear in the mobile app's generator history. They don't appear in the web app's generator history, and logging out of the web app doesn't remove the mobile app's generator history.

> [!WARNING] Generator history plain text
> Accessing generator history immediately reveals the previously generated options in plain text.

### Web app

To access the generator history:

1. Select **Tools**.
2. Select **Generator**.
3. Select **Generator history**:

![Generator history on web](https://bitwarden.com/assets/W3Cbil4ZzaNUgIoarf6Qm/be66ea21eb072e8b944a86eab3acecc3/Generator_history_on_web.png)
*Generator history on web*

### Mobile app

Generated passwords and passphrases are listed in the mobile app’s generator history. Generated usernames are not currently included.

To access the generator history:

1. Tap the [generate] **Generator icon**.
2. Tap the ⋮ **Menu icon**.
3. Tap **Password history**.

### Browser extension

To access the generator history:

1. Select **Generator**.
2. Scroll down and select **Generator history**:

![Generator history on browser](https://bitwarden.com/assets/10EgyHZiwC9p2gkuOdhbkN/882cb140ca174b32c7a4893769f67918/Generator_history_on_browser.png)
*Generator history on browser*

### Desktop app

To access the generator history, go to **View** → **Generator history** from the menu bar.
