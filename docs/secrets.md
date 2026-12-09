---
URL: https://bitwarden.com/help/secrets/
---

# Secrets

Secrets are sensitive key-value pairs that your team needs securely stored and should never be exposed in plain code or transmitted over unencrypted channels, for example:

- API Keys
- Application Configurations
- Database Connection Strings
- Environment Variables

Secrets that your user account has access [through assigned projects](https://bitwarden.com/help/projects/) are listed in the primary Secrets Manager view as well as by selecting **Secrets** from the navigation:

![Secrets view](https://bitwarden.com/assets/6a5Yuy6zL4ifepqTEwsHSL/44e4a28b1d815673e2636a16a771e651/2026-10-15_11-14-53.png)
*Secrets view*

## Create a secret

To create a new secret:

1. Use the **New** dropdown to select **Secret**:

![Add a secret](https://bitwarden.com/assets/3uEcZ7G5L2TJM4QgMmFZ4H/4192e22ff77d72bde918a13e02771b28/2026-10-15_10-50-01.png)
*Add a secret*
2. On the New Secret window's top-most section, enter a **Name**and **Value**. Adding **Notes**is optional.
3. Within **Project**, pick an existing [project to associate with the secret](https://bitwarden.com/help/secrets/#add-secrets-to-a-project/) or create a new project to that will include the secret. Each secret can only be associated with a single project at a time.
4. Optionally, use the **People** and **Machine accounts** tabs to grant people or machine accounts direct access to the secret.
5. When you're finished, select the **Save**button.

## Add secrets to a project

Secrets may only be assigned to one project at a time. By adding a secret to a project:

- Members with access to the project will be able to see or manipulate this secret.
- [Machine accounts](https://bitwarden.com/help/machine-accounts/) with access to the project will be able to create a pathway for injecting and editing this secret.

To add your secrets to a project:

1. Go to **Secrets** and select the secret to add.
2. In the Edit Secret window, in the **Project**section, type or select the project to associate the secret with. Each secret can only be associated with a single project at a time.
3. When you're finished, select the **Save**button.

### Assign secrets to people or machine accounts

From the same window, you can grant secret access directly to people and machine accounts:

- Granting secret access directly to users will allow them to interact with it from the **Secrets** view.
- Granting secret access directly to machine accounts will grant programmatic access to the secret using the machine account's access token(s).

## Delete a secret

When you delete a secret, it moves to **Trash** for 30 days. After that time, it will be permanently deleted.

> [!WARNING] Permanently deleted secret
> Once a secret is permanently deleted, it cannot be recovered.

To delete a secret:

1. Go to **Secrets**.
2. On the same line as the secret, select the ⋮ **icon**.
3. Select **Delete secret**:

![Secret options](https://bitwarden.com/assets/mQdIhUsvlFy5YfC3d8G3p/2356182610e424caa3c8a7cf808470be/2026-10-15_11-17-00.png)
*Secret options*

To undo a deletion or permanently delete a secret before 30 days:

1. Go to **Trash**.
2. On the same line as the secret, select the ⋮ **icon**.
3. Select **Restore secret**or **Permanently delete**:

![Secret in the trash](https://bitwarden.com/assets/35KZdrj3ve0EHvOC0nbxTf/8e6c442abbb23fd447661bcb83ee988f/2026-10-15_11-19-20.png)
*Secret in the trash*
4. Select **Delete secret** to confirm.

## Version history

Secrets Manager maintains a history of updated or rotated secret values. The version history of a secret will display the value, version date, and who edited the secret. To access the version history:

1. Navigate to **Secrets Manager → Secrets** and then select the ⋮ options for the specific secret and choose 🕐 **Version history**.
2. To restore a secret value, use the **previous versions**drop down and [Embedded content] copy the **value**of the version you wish to restore. Paste the copied value into the secret and save the updated secret.

![Secret version history](https://bitwarden.com/assets/3hKjduCeoAffoAqOMwFh3P/b923e45b2ec43e32333a2a1302557db4/Select_secret_version_history.png)
*Secret version history*

In order to access the version history of a secret, users must have read access to the secret. The secret version will display up to 10 previously saved secret values.

> [!NOTE] Secret changes saved in event logs
> Accessing secrets and editing secrets, including rotating a secret value are tracked in [Event logs](https://bitwarden.com/help/event-logs/).
