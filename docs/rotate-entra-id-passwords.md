---
URL: https://bitwarden.com/help/rotate-entra-id-passwords/
---

# Rotate Microsoft Entra ID Passwords

[Privileged Controls](https://bitwarden.com/help/about-privileged-controls/) can rotate the passwords of Microsoft Entra ID user accounts. The Access Connector resets each password through Microsoft Graph, confirms the change, and saves the new password to the vault item. Users aren't asked to change the password at their next sign-in.

## Requirements

You'll need:

- A running [Access Connector](https://bitwarden.com/help/access-connector-setup/).
- Permission to create app registrations and grant admin consent in your Entra ID tenant.

## Create an app registration

The Access Connector signs in to your tenant as an app registration.

1. In the Microsoft Entra admin center, go to **App registrations** and select **New registration**.
2. Name the app, for example `Bitwarden Access Connector`, and select **Register**.
3. From the **Overview** page, copy the **Application (client) ID** and **Directory (tenant) ID**.
4. Select **Certificates & secrets** → **New client secret**, and copy the secret's **Value**.
5. Select **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**, and add:

 - `User-PasswordProfile.ReadWrite.All` to reset passwords.
 - `User.RevokeSessions.All` to end active sessions.
6. Select **Grant admin consent**.

> [!WARNING] Protect the app registration's client secret
> This app can reset passwords in your tenant. Store its client secret only on the Access Connector host, and renew it before it expires.

> [!NOTE] Accounts with directory roles
> If the accounts must be managed, assign the app registration the matching role. Entra ID won't let the app reset the password of a user with a higher-privileged directory role than the app has.

## Set up rotation

1. Create a [target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/) with the **Entra** integration type. To change it later, see [Manage target system settings](https://bitwarden.com/help/password-rotation/#manage-target-system-settings/).
2. Add the app registration's tenant ID, client ID, and client secret to the Access Connector as the `TENANT_ID`, `CLIENT_ID`, and `CLIENT_SECRET` settings. See [Give Access Connector access](https://bitwarden.com/help/password-rotation/#give-access-connector-access/).
3. Add managed credentials. For **Account ID**, enter the user's user principal name (UPN) or object ID.

## How rotations are verified

After a reset, the Access Connector checks that Entra ID recorded the password change before it saves the new password to the vault item. If the change can't be confirmed, the rotation fails. Check the [rotation history](https://bitwarden.com/help/password-rotation/#review-rotation-history/) for the failure, then confirm the account's password in Entra ID and reset it if needed.

To also confirm by signing in as the user, set `entra_verify_probe = true` in the Access Connector's configuration file. This only works for accounts that MFA and Conditional Access don't block from signing in this way, so it's off by default.
