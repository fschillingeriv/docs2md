---
URL: https://bitwarden.com/help/send-privacy/
---

# Send Privacy

Protect the contents of your Send by configuring a [password for access](https://bitwarden.com/help/send-privacy/#send-passwords/) so unintended recipients can't see the information, and/or to [hide your email](https://bitwarden.com/help/send-privacy/#hide-email/) from recipients. For text Sends, you can also optionally require recipients to [toggle visibility](https://bitwarden.com/help/send-privacy/#hide-text/) to prevent exposure to unintentional onlookers.

The **Password**, **Hide Email**, and **Hide Text** options can be set while creating a new Send, or when [editing a Send](https://bitwarden.com/help/create-send/#edit-a-send/) at any time prior to the Send's [deletion](https://bitwarden.com/help/send-lifespan/#deletion-behavior/).

## Email-verified recipients

Paid Bitwarden users (Premium, Families, Teams, and Enterprise) can require email verification to access a Send. When [creating a Send](https://bitwarden.com/help/create-send/#create-a-send/), select **Specific people** from the **Who can view** dropdown menu. Then, add the recipient(s) to the **Emails**field:

![Emailed-verified Send](https://bitwarden.com/assets/9isz2fm2soiJJOau1sq7b/37b1e9530693b2cdffead7155056d303/Verified_email_Send.png)
*Emailed-verified Send*

After going to the Send link, recipients are asked to enter their email address. If it matches an address you specified, a verification code is emailed to the recipient. They enter the verification code and select **View Send** to access it:

![Enter Send verification code](https://bitwarden.com/assets/7qM22jPeoKCnGE6GS03wz7/4f959a8b1b7b9f13674bdda975af9a5d/2026-02-24_17-04-46.png)
*Enter Send verification code*

## Send passwords

For any Send, you can set a password that recipients will be required to enter in order to access it. Password-protecting a Send is a good way to ensure the information in it is not exposed to unintended recipients:

![Receiving a password-protected Send](https://bitwarden.com/assets/7DyqQ9YHNrAIvmlyDrOCmr/fd237c32480dfd1a5d8c8d911e13abff/send-password.png)
*Receiving a password-protected Send*

Once you password-protect a Send, you won't be able to view the configured password again. You can, however, [change](https://bitwarden.com/help/send-privacy/#change-send-passwords/) or [remove](https://bitwarden.com/help/send-privacy/#remove-send-passwords/) it at any time.

### Change Send passwords

You can change a Send's password at any time when [editing a Send](https://bitwarden.com/help/create-send/#edit-a-send/). Changing a Send's password will not require you to enter the previous password. When changing a Send's password, the **Password** field will change to **New Password.**

### Remove Send passwords

You can remove a Send's password at any time using the [undo] **Remove Password** menu option. Removing a Send's password will not require you to enter the previous password:

![Remove password from Send](https://bitwarden.com/assets/GIVACRQbGQyj0fLzLUZOc/a23214faec5191b01e5918cfda4faad0/Remove_password_from_Send.png)
*Remove password from Send*

## Hide email

By default, Sends show the sender's email address to recipients. To remove your email address when creating the Send:

1. Select **Options**.
2. Check **Hide my email address from recipients**.

Recipients can still validate the trustworthiness of Sends by cross-referencing the **Send link** with their sender. Hidden-email send objects will issue a warning to recipients encouraging them to do so:

![Hidden-email text Send](https://bitwarden.com/assets/47RPmr6xOowzjJbG6JxVG3/42ba660b4316b57c4857ed7f7fcd58e3/Hidden_email_send.png)
*Hidden-email text Send*

> [!TIP] Send controls policy
> Enterprise plans can remove the **Hide my email address from recipients**option with the [Manage Send and share ](https://bitwarden.com/help/policies/#manage-send-and-share/)policy.

## Hide text

For text Sends, toggle the **When accessing the Send, hide the text by default** option to require recipients to [eye] **Toggle Visibility** in order to see its contents. Hiding the text is a good way to ensure the information in it is not exposed to unintentional onlookers:

![Receiving a hidden-text Send](https://bitwarden.com/assets/4KcdIWqSnADnv1TMtsrSIr/f9ab606faf3e7395f25b02ed8a11fc14/hidden_text.png)
*Receiving a hidden-text Send*
