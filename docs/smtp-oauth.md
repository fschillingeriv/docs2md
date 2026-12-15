---
URL: https://bitwarden.com/help/smtp-oauth/
---

# Use OAuth for SMTP Authentication

Your self-hosted Bitwarden server uses SMTP to send [emails from Bitwarden](https://bitwarden.com/help/list-of-emails/), such as organization invitations. By default, your server authenticates to your SMTP server with a username and password. Starting with server version 2026.11.2, your server can instead authenticate using OAuth 2.0, which some providers, including Microsoft 365, are moving to as their only supported method. 

This article covers how to switch your server to OAuth for each self-hosted deployment method: standard (`bitwarden.sh` or `bitwarden.ps1`), Lite, and Helm.

> [!WARNING] MS365 OAuth for SMTP
> At the end of December 2026, Microsoft will **automatically disable SMTP basic auth for existing tenants**. Migrating your configuration to OAuth prior to this event is recommended, however until the second half of 2027 existing tenants will be able to [temporarily re-activate basic auth](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission) to ensure continuity. New tenants created after December 2026 **must** use OAuth.

If you use password authentication and your provider continues to support it, you don't need to change anything.

## Before you start

You'll need an application registered with your OAuth provider that can send mail as the mailbox your server uses. From it, collect:

- A client ID.
- A client secret.
- For Microsoft 365, your Microsoft Entra ID directory (tenant) ID.
- For any other provider, its token endpoint URL and the scope to request.

If you use Microsoft 365, see Microsoft's [Authenticate an IMAP, POP or SMTP connection using OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth) for how to set up the application and mailbox.

## Variables

OAuth uses the same connection variables as password authentication, such as `globalSettings__mail__smtp__host` and `globalSettings__mail__smtp__port`. For those and every other SMTP variable, see [Environment Variables](https://bitwarden.com/help/environment-variables/).

To use OAuth, set `globalSettings__mail__smtp__authType` to choose a method, then set the variables that method requires:

| **Variable** | **MicrosoftOAuth** | **CustomOAuth** | **Description** |
|------|------|------|------|
| `globalSettings__mail__smtp__authType` | Required | Required | `MicrosoftOAuth` for Microsoft 365, or `CustomOAuth` for any other provider that supports the client credentials grant. |
| `globalSettings__mail__smtp__clientId` | Required | Required | The client ID of your registered application. |
| `globalSettings__mail__smtp__clientSecret` | Required | Required | The client secret of your registered application. |
| `globalSettings__mail__smtp__outboundMailbox` | Required | Required | The mailbox your server sends email as, for example `no-reply@yourdomain.com`. Your application must have permission to send as this mailbox. |
| `globalSettings__mail__smtp__tenantId` | Required | — | Your Microsoft Entra ID directory (tenant) ID. |
| `globalSettings__mail__smtp__oAuth__tokenEndpoint` | — | Required | Your provider's token endpoint URL. |
| `globalSettings__mail__smtp__oAuth__scope` | — | Required | The scope to request when your server requests an access token. |
| `globalSettings__mail__smtp__oAuth__grantType` | — | Required | The OAuth grant type. Specify `client_credentials`, the only supported grant type. |

When `authType` is `MicrosoftOAuth` or `CustomOAuth`, your server ignores `globalSettings__mail__smtp__username` and `globalSettings__mail__smtp__password`, so you can leave them in place.

## Configure your server

### Standard

1. Open `./bwdata/env/global.override.env` (on Windows, `.\bwdata\env\global.override.env`).
2. Add the variables for your provider. For example, for Microsoft 365:

```bash
globalSettings__mail__smtp__authType=MicrosoftOAuth
globalSettings__mail__smtp__tenantId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
globalSettings__mail__smtp__clientId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
globalSettings__mail__smtp__clientSecret=your-client-secret
globalSettings__mail__smtp__outboundMailbox=no-reply@yourdomain.com
```
3. Restart your server to apply the changes:

```bash
./bitwarden.sh restart
```

On Windows:

```
.\bitwarden.ps1 -restart
```

### Lite

1. Add the variables for your provider to your `settings.env` file, using the names and values shown in the table. If you run Lite with `docker run` and `--env` flags instead of a file, add one `--env` flag per variable.
2. Restart the container to apply the changes. If you use `docker run`:

```
docker stop bitwarden
```

```
docker rm bitwarden
```

```
docker run -d --name bitwarden -v /$(pwd)/bwdata/:/etc/bitwarden -p 80:8080 --env-file settings.env ghcr.io/bitwarden/lite
```

If you use Docker Compose:

```
docker compose down
```

```
docker compose up -d
```

### Helm

The Bitwarden Helm chart doesn't include the OAuth variables yet, so you can't set them in `my-values.yaml`. Support will be added in a future chart version. Until then, set the variables directly on the Bitwarden server containers.

In most deployments, these settings are stored in a ConfigMap object in combination with a Secret object (or equivalent). Add each variable to the object it belongs in:

| **Object** | **Variables** |
|------|------|
| ConfigMap | `globalSettings__mail__smtp__authType` `globalSettings__mail__smtp__outboundMailbox` |
| Secret | `globalSettings__mail__smtp__clientId` `globalSettings__mail__smtp__clientSecret` `globalSettings__mail__smtp__tenantId` `globalSettings__mail__smtp__oAuth__tokenEndpoint` `globalSettings__mail__smtp__oAuth__scope` `globalSettings__mail__smtp__oAuth__grantType` |

1. Edit the ConfigMap. It's in your Bitwarden namespace and named `<release-name>-config-map`, where `<release-name>` is the release name you pass to `helm install` or `helm upgrade`, usually `bitwarden`:

```bash
kubectl edit configmap bitwarden-config-map -n bitwarden
```

Under `data`, add the ConfigMap variables for your provider. For example, for Microsoft 365:

```yaml
data:
 globalSettings__mail__smtp__authType: "MicrosoftOAuth"
 globalSettings__mail__smtp__outboundMailbox: "no-reply@yourdomain.com"
```
2. Add the Secret variables for your provider to your Bitwarden Secret object. This is the Secret you created when you [first installed Bitwarden](https://bitwarden.com/help/self-host-with-helm/#create-a-secret-object/). For example, for Microsoft 365:

```bash
kubectl patch secret <your-secret-name> -n bitwarden \
 --type merge \
 -p '{"stringData":{
 "globalSettings__mail__smtp__tenantId":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
 "globalSettings__mail__smtp__clientId":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
 "globalSettings__mail__smtp__clientSecret":"your-client-secret"
 }}'
```

If you manage Secret values in an external store through a SecretProviderClass, add the variables there instead.
3. Restart the affected pods so they pick up the new values:

```bash
kubectl rollout restart deployment -n bitwarden
```

> [!WARNING] Helm upgrade reverts ConfigMap SMTP OAuth variables
> The Helm chart manages the ConfigMap, so a `helm upgrade` reverts your changes to it. Until a chart version that supports these variables is available, or if you can't update your chart, re-add the ConfigMap variables after every upgrade and restart the pods again. The Secret isn't managed by the Helm chart, so your changes to it aren't affected.
