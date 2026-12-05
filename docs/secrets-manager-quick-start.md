---
URL: https://bitwarden.com/help/secrets-manager-quick-start/
---

# Secrets Manager Quick Start

> [!TIP] Switch the developer guide
> If you're a developer, you may prefer [Developer Quick Start](https://bitwarden.com/help/developer-quick-start/). The article you're currently on will cover Secrets Manager from an administrative and setup point of view.

Bitwarden Secrets Manager enables developers, DevOps, and cybersecurity teams to centrally store, manage, and deploy secrets at scale. Use the **Secrets Manager web app** to add and organize [secrets](https://bitwarden.com/help/secrets-manager-quick-start/#add-secrets/), create [systems of permissions](https://bitwarden.com/help/secrets-manager-quick-start/#assign-members-to-your-project/) to fit your needs, and [generate access tokens](https://bitwarden.com/help/secrets-manager-quick-start/#create-an-access-token/) for your applications.

Once Secrets Manager is set up, learn how to inject secrets into your machines and applications with the [Developer Quick Start](https://bitwarden.com/help/developer-quick-start/) guide.

## Access Secrets Manager

Log in to the Bitwarden web app and select **Secrets Manager**from the product switcher in the navigation menu:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*

## Set up Secrets Manager

### Add Secrets Manager to your plan

Only owners can add Secrets Manager to their plan. To start using Secrets Manager: 

1. In Admin Console, go to **Billing **→ **Subscription**.
2. In the **More from Bitwarden** section, check **Subscribe to Secrets Manager**:

![Add Secrets Manager](https://bitwarden.com/assets/eYPz7jQRhG0PvU7gclzXk/04bbea42872c078a1aa3d38e755ae2bc/Screenshot_2024-04-09_at_10.21.39_AM.png)
*Add Secrets Manager*
3. Depending on your plan:

 - If you are on the Free shared vault plan, select **Submit**.
 - If you are on an upgraded plan, enter the desired number of **Subscription seats** (up to your Password Manager subscription's total) and **Additional machine accounts** beyond your plan's included amount (20 for Teams and 50 for Enterprise). Select **Save**.

> [!NOTE] User seat and service account scaling info
> Secrets Manager will automatically scale your user seats and machine accounts when new users or machine accounts are added. At any time, you can go to **Billing **→ **Subscription** to change the total allowed user seats and machine accounts. To set a scaling limit, select **Limit subscription** and **Limit machine accounts**:
> 
> 
> ![Limit subscription seats and machine accounts](https://bitwarden.com/assets/6tcOx1PSHT54CQGPkbBZZ2/33a91dde38fdad0fd921403c2de77e00/Limit_subscription_seats_and_machine_accounts.png)
> *Limit subscription seats and machine accounts*

Once activated, you can open Secrets Manager from the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*

### Give members access

> [!NOTE] Create SM Groups
> Before proceeding, we recommend [creating groups](https://bitwarden.com/help/about-groups/#create-a-group/) for Secrets Manager users. Groups let you to quickly assign access to secrets once users have Secrets Manager access.

Owners and admins can grant access to Secrets Manager. To give members access:

1. In Admin Console, go to **Members**.
2. Select which users you want to add to the Secrets Manager.
3. Click the ⋮ **icon** and select **Activate Secrets Manager**:

![Add Secrets Manager users](https://bitwarden.com/assets/3IBNL6FdndgPeuXa7m3rlP/fba7616f18f0fc388907dbd3fe32488e/2026-10-15_10-35-27.png)
*Add Secrets Manager users*

Alternatively, go to **Members** → **Member role**and select **This user can access Secrets Manager**:

![Edit member to grant Secrets Manager access](https://bitwarden.com/assets/3xGmMTCDMgY5V3tYSdA6O7/0985d810e606288976b30328e9327277/2026-10-15_10-38-55.png)
*Edit member to grant Secrets Manager access*

> [!NOTE] Refresh after SM access granted
> Once Secrets Manager access is granted to a user (or yourself), you may need to refresh your browser for Secrets Manager to appear.

## First steps

### Your secrets vault

Use the product switcher to open the Secrets Manager web app. If this is your first time opening the app you'll have an empty vault, but eventually it'll be full of your projects and secrets:

![Secrets vault](https://bitwarden.com/assets/644qYsogVg0ztLkZ90cKPi/080182689bb3e689a2dea13136ebb7de/2026-10-15_10-42-25.png)
*Secrets vault*

Let's start filling your vault.

### Add a project

Projects group related secrets in order to manage acess to specific secrets. To create a project:

1. Use the **Add**dropdown to select **Project**:

![Add a project](https://bitwarden.com/assets/3gGgCYT0CgS3MKAngKDooL/500c880eaf3e960f896a5bc9ff838f34/2026-10-15_10-44-25.png)
*Add a project*
2. Enter a **Project name**.
3. Select the **Save**button.

See [Projects](https://bitwarden.com/help/projects/) for more information on using projects to manage access.

### Assign members to your project

Adding members to your project will allow those users to interact with the project's secrets. To add people to your project:

1. In the new project, select the **People**tab.
2. From the People dropdown, type or select the member(s) or group(s) to add to the project. Once you've selected the right people, use the **Add**button:

![Add people to a project](https://bitwarden.com/assets/4Vu9wuBd8ceEz7ji7V2kHZ/279b9a106a8b10238acfa1d3d613dc3b/2026-10-15_10-47-01.png)
*Add people to a project*
3. Once members or groups are added to the project, set a permission level of **Can read** or **Can read, write** for each. See [Projects](https://bitwarden.com/help/projects/#add-people-to-a-project/) for more information on each permission level.

### Add secrets

Now that you have a project with a handful of members who can help you manage it, let's add some **secrets** to the project. Secrets are sensitive key-value pairs stored in your vault, typically things that should never be exposed in plain code or transmitted over unencrypted channels, for example:

- API Keys
- Application Configurations
- Database Connection Strings
- Environment Variables

You can import secrets directly to your vault as a `.json` file or add secrets manually:

### Import secrets

To import your secrets:

1. Review [this document](https://bitwarden.com/help/import-secrets-data/) for help properly formatting an import file.
2. Select **Settings**→ **Import data** from the left-hand navigation:

![Import secrets data](https://bitwarden.com/assets/1YQuiYqXIuYYG1TpXoSJoU/d15452e8b0b75791b3c90b24192c14c6/2026-10-12_16-09-24.png)
*Import secrets data*
3. Select **Choose File**and choose a `.json` file for import.

### Add secrets manually

To add secrets manually:

1. Use the Add dropdown to select **Secret**:

![Add a secret](https://bitwarden.com/assets/3uEcZ7G5L2TJM4QgMmFZ4H/4192e22ff77d72bde918a13e02771b28/2026-10-15_10-50-01.png)
*Add a secret*
2. In the new secret window's top-most section, enter a **Name**and **Value**. Adding **Notes**is optional.
3. In the Project section, type or select the project to associate the secret with. A few key points:

 - Each secret can only be associated with a single project at a time.
 - Only members with access to the project will be able to see or manipulate this secret.
 - Only machine accounts with access to the project will be able to create a pathway for injecting this secret ([more on that soon](https://bitwarden.com/help/secrets-manager-quick-start/#add-a-service-account/)).
4. When you're finished, select the **Save**button.

Repeat this process for as many secrets as you want to add to your vault.

### Add a machine account

Machine accounts represent non-human machine users, or groups of machine users, that require programmatic access to some of the secrets stored in your vault. To add a machine account for this project:

1. Use the **Add**dropdown to select **Machine account**:

![Add a machine account](https://bitwarden.com/assets/LaVwicbqhvbliXPm6loOU/2cb5d6c88c34685de2e635b5034ce06c/2026-10-15_10-52-54.png)
*Add a machine account*
2. Enter a **Machine account name** and select **Save**.
3. Open the machine account and, in the **Projects** tab, type or select the name of the project(s) that this machine account should be able to access. For each added project, select a permission level of **Can read** or **Can read, write.**

See [Machine Accounts](https://bitwarden.com/help/machine-accounts/) for more information.

### Create an access token

**Access tokens** facilitate programmatic access to, and the ability to decrypt and edit, secrets stored in your vault. Access tokens are issued to a particular machine account, and will give any machine that they're applied to the ability to access **only the secrets associated with that machine account**. To create an access token:

1. Select **Machine accounts**from the navigation.
2. Select the machine account to create an access token for, and open the **Access tokens**tab:

![Create access token](https://bitwarden.com/assets/6EINDaXiPQp9qQcO6q1zt5/83777aa19c642f362ca85a306ad1543f/2026-10-15_10-57-35.png)
*Create access token*
3. Select the **Create access token**button.
4. On the Create Access Token panel, provide:

 - A **Name**for the token.
 - When the token **Expires**. By default, Never.
5. Select the **Create access token**button when you're finished configuring the token.
6. A window will appear printing your access token to the screen. Copy your token to somewhere safe before closing this window, as your token**cannot be retrieved later**:

![Access token example](https://bitwarden.com/assets/3QfpdSQai2hFrWGdGSlQRN/1c942d4bee1443de72ce8b124513eae5/2026-10-15_10-58-05.png)
*Access token example*

This access token is the authentication vehicle through which you'll be able to script secret injection to your machines and applications. 

## Next steps

Now that you've got the hang of creating the infrastructure for securely managing secrets, and of creating pathways for machine access to secrets, let's continue on to the [Developer Quick Start](https://bitwarden.com/help/developer-quick-start/) guide.

Or, for more information about Secrets Manager:

- [Bitwarden brings open source security and zero knowledge encryption to secrets management](https://bitwarden.com/blog/bitwarden-brings-open-source-security-to-secrets-management/)
- [Why does my development team need a secrets manager?](https://bitwarden.com/blog/why-does-my-development-team-need-a-secrets-manager/)
- [Why end-to-end encryption is crucial for developer secrets management](https://bitwarden.com/blog/why-end-to-end-encryption-is-crucial-for-developer-secrets-management/)
