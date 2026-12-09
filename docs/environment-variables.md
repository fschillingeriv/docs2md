---
URL: https://bitwarden.com/help/environment-variables/
---

# Environment Variables

Some features of Bitwarden are not configured by the `bitwarden.sh` installer. Configure these settings by editing the environment file, located at `./bwdata/env/global.override.env`. This `.env` file comes pre-baked with configurable variables (see [Included variables](https://bitwarden.com/help/environment-variables/#included-variables/)), however there are additional variables which can be manually added (see [Optional variables](https://bitwarden.com/help/environment-variables/#optional-variables/)).

**Whenever you make changes to** `global.override.env`**, perform a** `./bitwarden.sh restart` **to apply your changes.**

> [!NOTE] Doesn't apply to Lite.
> The information in this article may not apply to Bitwarden Lite self-hosted deployments.

## Included variables

The following variables are among those that already exist in `global.override.env`:

| **Variable** | **Description** |
|------|------|
| `globalSettings__baseServiceUri__vault=` | Enter the domain of your Bitwarden instance. If not configured, domain will default to localhost. Must not include a trailing slash. |
| `globalSettings__sqlServer__connectionString=` | Use this field to [connect to an external MSSQL database](https://bitwarden.com/help/external-db/). |
| `globalSettings__oidcIdentityClientKey=` | A randomly generated OpenID Connect client key. For more information, see [OpenID Documentation](https://openid.net/specs/openid-connect-registration-1_0.html#RegistrationResponse). |
| `globalSettings__duo__aKey=` | A randomly generated Duo akey. For more information, see [Duo's Documentation](https://duo.com/docs/duoweb-v2#1.-generate-an-akey). |
| `globalSettings__yubico__clientId=` | Client ID for YubiCloud Validation Service or self-hosted Yubico Validation Server. If YubiCloud, get your client ID and secret key [here](https://upgrade.yubico.com/getapikey/). If self-hosted, see optional variable `globalSettings__yubico__validationUrls`. |
| `globalSettings__yubico__key=` | Secret Key for YubiCloud Validation Service or self-hosted Yubico Validation Server. If YubiCloud, get your client ID and secret key [here](https://upgrade.yubico.com/getapikey/). If self-hosted, see optional variable `globalSettings__yubico__validationUrls`. |
| `globalSettings__disableUserRegistration=` | Specify `true` to disable new users signing up for an account on this instance via the registration page. |
| `globalSettings__hibpApiKey=` | Your HaveIBeenPwned (HIBP) API Key, available [here](https://haveibeenpwned.com/API/Key). This key allows users to run the [Data Breach report](https://bitwarden.com/help/reports/#data-breach-individual-vaults-only/) and to check their master password for presence in breaches when they create an account. |
| `adminSettings__admins=` | Email addresses which may access the [System Administrator Portal](https://bitwarden.com/help/system-administrator-portal/). |

### SMTP variables

Your server uses SMTP to send [emails from Bitwarden](https://bitwarden.com/help/list-of-emails/), like invitations to join an organization. Bitwarden supports basic authentication or OAuth. Not all SMTP variables are included in the `.env` file by default, but for most installations a functional SMTP configuration is **required**.

The following variables are relevant regardless of how your server authenticates with your SMTP server:

| Variable | Description |
|------|------|
| `globalSettings__mail__replyToEmail=` | Email address used for invitations and other emails sent by your server, for example `no-reply@yourdomain.com`. |
| `globalSettings__mail__smtp__host=` | Your SMTP server hostname (recommended) or IP address. |
| `globalSettings__mail__smtp__port=` | The SMTP port used by the SMTP server. |
| `globalSettings__mail__smtp__ssl=` | (Boolean) Whether your SMTP server uses an encryption protocol: `true` = SSL `false` = TLS |
| `globalSettings__mail__smtp__startTls=` | Specify `true` to force STARTTLS (Opportunistic TLS). |
| `globalSettings__mail__smtp__sslOverride=` | Specify `true` to use SSL (not TLS) on port 25. |
| `globalSettings__mail__smtp__trustServer=` | Specify `true` to explicitly trust the certificate presented by the SMTP server (**not recommended for production**). |
| `globalSettings__mail__smtp__authType=` | The method your server uses to authenticate to your SMTP server. Specify `Password`, `MicrosoftOAuth`, or `CustomOAuth`. |

#### Basic authentication

Use the following variables for basic authentication, with a username and password, to the SMTP server. These variables are used when `authType` is `Password` or not set.

| Variable | Description |
|------|------|
| `globalSettings__mail__smtp__username=` | A valid username for the `smtp__host`. |
| `globalSettings__mail__smtp__password=` | A valid password for the `smtp__host`. Dollar sign `$` characters are not supported in SMTP passwords. |

#### OAuth

Use the following variables to use OAuth for authentication to the SMTP server. Two options are available and chosen via the `authType` variable:

- `MicrosoftOAuth`: Use this if you use Microsoft 365 for SMTP.
- `CustomOAuth`: Use this for any other SMTP service for which you'd like to use OAuth.

| Variable | Description |
|------|------|
| `globalSettings__mail__smtp__clientId=` | The client ID of the application registered with your OAuth provider. |
| `globalSettings__mail__smtp__clientSecret=` | The client secret of the application registered with your OAuth provider. |
| `globalSettings__mail__smtp__outboundMailbox=` | The mailbox your server sends email as, for example `no-reply@yourdomain.com`. Your OAuth application must have permission to send as this mailbox. |
| `globalSettings__mail__smtp__tenantId=` | (`MicrosoftOAuth` only) Your Microsoft Entra ID directory (tenant) ID. |
| `globalSettings__mail__smtp__oAuth__tokenEndpoint=` | (`CustomOAuth` only) The URL of your OAuth provider's token endpoint, for example `https://auth.yourdomain.com/oauth2/token`. |
| `globalSettings__mail__smtp__oAuth__scope=` | (`CustomOAuth` only) The scope to request from your OAuth provider when your server requests an access token. |
| `globalSettings__mail__smtp__oAuth__grantType=` | The OAuth grant type. Only `client_credentials` is supported. |

## Optional variables

The following variables do not already exist in `global.override.env`, and can be manually added:

| Variable | Description |
|------|------|
| `globalSettings__attachment__connectionString=` | Set a connection string to store file attachments in self-managed Azure Blob Storage, rather than the default location. For example, `=DefaultEndpointsProtocol=https;AccountName=<NAME>;AccountKey=<KEY>;EndpointSuffix=core.windows.net"`. Your `EndpointSuffix` will vary based on which Azure Cloud you're using. |
| `globalSettings__send__connectionString=` | Set a connection string to store file sends in self-managed Azure Blob Storage, rather than the default location. For example, `=DefaultEndpointsProtocol=https;AccountName=<NAME>;AccountKey=<KEY>;EndpointSuffix=core.windows.net"`. Your `EndpointSuffix` will vary based on which Azure Cloud you're using. |
| `globalSettings__logDirectory=` | Specifies the directory to save container log file output to. This must be a directory inside the container, by default, `globalSettings__logDirectory=etc/bitwarden/logs`. |
| `globalSettings__logRollBySizeLimit=` | Specify the size limit in bytes to use for container log files (for example, `globalSettings__logRollBySizeLimit=1073741824`). |
| `globalSettings__enableEmailVerification=` | Specify `true` to require users to verify their email address during account registration. By default, `false`. |
| `globalSettings__organizationInviteExpirationHours=` | Specify the number of hours after which an organization invite will expire (`120 `by default). |
| `globalSettings__yubico__validationUrls__0=` | Primary URL for self-hosted Yubico Validation Server. For example: `=https://your.url.com/wsapi/2.0/verify` Add additional validation server URLs by creating incremented environment variables, for example  `globalSettings__yubico__validationUrls__1=`, `globalSettings__yubico__validationUrls__2=` |
| `globalSettings__enableCloudCommunication=` | Set to `true `to allow communication between your server and our cloud system. Doing so [enables billing and license sync](https://bitwarden.com/help/self-host-an-organization/#step-4-setup-billing-and-license-sync/). |
| `adminSettings__deleteTrashDaysAgo=` | Specify the number of days after which to permanently delete items from the trash. By default, `adminSettings__deleteTrashDaysAgo=30`. |
| `globalSettings__baseServiceUri__fillAssistRules=` | Specify the URL at which your [custom fill assist ruleset](https://bitwarden.com/help/custom-fill-assist-rules/) directory is hosted. |
| `globalSettings__sso__enforceSsoPolicyForAllUsers=` | Specify `true` to enforce the [Require SSO authentication](https://bitwarden.com/help/policies/#require-single-sign-on-authentication/) policy for owner and admin roles. |
| `globalSettings__baseServiceUri__cloudRegion=` | Specify `US` or `EU` to designate [which cloud server](https://bitwarden.com/help/server-geographies/) your self-hosted server should hyperlink to. If you're using EU, you'll also need to setup a few other variables as documented [here](https://bitwarden.com/help/server-geographies/#connect-your-self-hosted-server/). |
| `globalSettings__sqlServer__DisableDatabaseMaintenanceJobs=` | Specify `true` to skip application-side maintenance of the statistics and index rebuild tasks in the database. These tasks require elevated MSSQL privileges and should be reconfigured to run as a database user if this value is set to `true`. [Learn more](https://bitwarden.com/help/database-options/). |
| `globalSettings__sqlServer__SkipDatabasePreparation=` | Specify `true` to skip application-side database preparation. If not specified, database preparation checks on installation whether a database with the name specified in `globalSettings__sqlServer__connectionString=` exists and, if not, creates one. This task requires elevated MSSQL privileges and, if this value is set to `true`, the named database must exist before initiating installation. [Learn more](https://bitwarden.com/help/database-options/). |
| `globalSettings__identityServer__AccessTokenLifetimeSeconds=` | Specify the number of seconds access tokens, which are issued on login to grant API access to resources, will remain valid for. Defaults to 1 hour. |

### Load balancers requiring authentication

Bitwarden clients without access to a shared cookie store (such as the Desktop and Mobile clients) cannot communicate with a self-hosted server utilizing a load balancer that requires authentication. To launch an SSO session whose cookie will be copied into the Bitwarden client cookie store, add the following variables to the `global.override.env` file:

| Variable | Description |
|------|------|
| `globalSettings__communication__bootstrap=` | To enable this feature, set to `ssoCookieVendor`. |
| `globalSettings__communication__ssoCookieVendor__cookieName=` | The name of the SSO cookie set by the identity provider (for example, `sso_token`). |
| `globalSettings__communication__ssoCookieVendor__cookieDomain=` | The domain from which the SSO cookie is read (such as `example.com`). |

> [!NOTE] load balancer exempt
> The `/api/config` and `/api/sso-cookie-vendor` endpoints must be excluded from your load balancer's authentication requirement so the session cookie can be copied into the Bitwarden client.
> 
> Endpoints used for server-to-server communication, such as those for SCIM and SSO OIDC, must also be excluded.

### Refresh token variables

Refresh token variables allow you to change the timeout of tokens. Administrators can use these values, for example, to require users to log in every day. Use the following variables to configure the handling of refresh tokens by your server:

| Variable | Description |
|------|------|
| `globalSettings__IdentityServer__ApplyAbsoluteExpirationOnRefreshToken=` | Specify `true` to use **only** a specified absolute lifetime for refresh tokens and ignore expiration sliding based on usage. When true, only `__AbsoluteRefreshTokenLifetimeSeconds=` will be considered to determine behavior. Specify `false` to allow refresh token expiration to slide (i.e. extend validity for a specified period of time) when they're used. When `false`, both of the following options will be considered to determine behavior. |
| `globalSettings__IdentityServer__AbsoluteRefreshTokenLifetimeSeconds=` | Specify a integer. Refresh tokens will expire after the absolute lifetime of that integer in seconds, regardless of whether sliding is allowed or not. This variable may only be `0` if `__ApplyAbsoluteExpirationOnRefreshToken=true`, in which case refresh tokens are always rejected. |
| `globalSettings__IdentityServer__SlidingRefreshTokenLifetimeSeconds=` | Specify a integer greater than `0`. Refresh tokens will extend their validity upon use by that integer, in seconds. Refresh tokens will always expire after their configured absolute lifetime, regardless of what's set here. |
