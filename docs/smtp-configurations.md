---
URL: https://bitwarden.com/help/smtp-configurations/
---

# SMTP Configurations

This guide covers SMTP (simple mail transfer protocol) setup and common configuration issues for Bitwarden self-hosted servers. SMTP is handled across the `api`, `identity`, `admin`, and `notifications` containers. All settings are configured in `global.override.env`. For more information, refer to the [environment variables reference document](https://bitwarden.com/help/environment-variables/).

> [!NOTE] SMTP required in self-host deployments
> SMTP is required in self-hosted deployments, as it is necessary for sending [emails from Bitwarden](https://bitwarden.com/help/list-of-emails/) and facilitating [system administrator portal](https://bitwarden.com/help/system-administrator-portal/) access.

## Best practices

### Port recommendations

> [!NOTE] Bitwarden port configuation 
> Always configure Bitwarden to use port 587 unless you have specific technical requirements and explicit approval from your hosting provider.

- **Use port 587**: Port 587 is the default mail submission port. This port is the industry standard for mail submission, works with TLS encryption and follows IETF guidelines.
- **Avoid port 25**: Port 25 should not be used for Bitwarden email configuration and is not suitable for application level email submission. This port is intended for server-to-server SMTP relaying only, and commonly blocked by residential ISPs and cloud hosting providers.

### Security recommendations

- **Enable TLS encryption**: Always use TLS encryption to protect email contents and credentials. Port 587 uses TLS by default through `startTls`, so if you're using 587 set `ssl=false`:

```bash
globalSettings__mail__smtp__port=587
globalSettings__mail__smtp__ssl=false
globalSettings__mail__smtp__startTls=true
```
- Ensure your SMTP server has a **valid and trusted SSL/TLS certificate**. For troubleshooting, development, or testing environments with self-signed certificates, you can use the following to explicitly trust the presented certificate, but it's not recommended in production: 

```bash
globalSettings__mail__smtp__trustServer=true
```

> [!NOTE] In production always use validated certificates
> Only use `trustServer=true` in controlled development environments. For production systems, always use properly validated certificates to prevent man-in-the-middle attacks.

To configure Bitwarden to validate your server certificate:

### Docker

1. Copy your root CA certificate into `./bwdata/ca-certificates`.
2. Run the `./bitwarden.sh restart` command to apply the certificate to your containers and restart your server.

### Helm

1. In your `my-values.yaml` configuration file, set the value `caCertificate.enabled: true`.
2. Create a ConfigMap object that contains your certificate file. The simplest way is to add a `preInstall` [RawManifest](https://bitwarden.com/help/add-rawmanifest-files/) to your `my-values.yaml` file, as in the following example:

```bash
rawManifests:
 preInstall:
 - kind: ConfigMap
 apiVersion: v1
 metadata:
 name: cacert
 data:
 rootca.crt: |
 -----BEGIN CERTIFICATE-----
 ...
 -----END CERTIFICATE-----
 postInstall:
```

## Common configurations

The section demonstrates common SMTP configurations to reference when setting up a self-hosted environment. Bitwarden offers three authentication methods for SMTP, which you can learn more about in the [environment variables reference document](https://bitwarden.com/help/environment-variables/).

### Basic auth example

The following is an example of a standard basic auth configuration:

```bash
globalSettings__mail__replyToEmail=no-reply@yourdomain.com
globalSettings__mail__smtp__host=mail.yourdomain.com
globalSettings__mail__smtp__port=587
globalSettings__mail__smtp__ssl=false
globalSettings__mail__smtp__startTls=true
globalSettings__mail__smtp__username=bitwarden@yourdomain.com
globalSettings__mail__smtp__password=your-secure-password
```

### Microsoft 365 OAuth example

> [!WARNING] MS365 OAuth for SMTP
> At the end of December 2026, Microsoft will **automatically disable SMTP basic auth for existing tenants**. Migrating your configuration to OAuth prior to this event is recommended, however until the second half of 2027 existing tenants will be able to [temporarily re-activate basic auth](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission) to ensure continuity. New tenants created after December 2026 **must** use OAuth.

The following is an example of an OAuth configuration for customers using Microsoft 365:

```bash
globalSettings__mail__replyToEmail=no-reply@yourdomain.com
globalSettings__mail__smtp__host=smtp.office365.com
globalSettings__mail__smtp__port=587
globalSettings__mail__smtp__ssl=false
globalSettings__mail__smtp__authType=MicrosoftOAuth
globalSettings__mail__smtp__tenantId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
globalSettings__mail__smtp__clientId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
globalSettings__mail__smtp__clientSecret=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
globalSettings__mail__smtp__outboundMailbox=no-reply@yourdomain.com
```

## More information

### Applying changes

Configuration changes require a full server restart to take effect. Apply your configuration changes to `global.override.env` and then perform a restart to apply your changes:

```bash
./bitwarden.sh restart
```

> [!NOTE] Always compelte stop and start cycle
> Only restarting individual containers will not apply configuration changes.

### Verifying container health

Before deploying to production, always verify that all containers are healthy:

```plain text
docker ps
```

### Testing connectivity

Before going live, test SMTP connectivity from within the API container to ensure network paths are clear and authentication works correctly.

1. Access the API container:

```plain text
sudo docker ps
sudo docker exec -it <CONTAINER_ID> sh
```
2. Install testing tools:

```bash
apk update
apk add busybox-extras
```
3. Test connectivity:

```bash
telnet <smtp_server> 587
```

A successful connection confirms that network connectivity and firewall rules are properly configured.

### Monitoring logs

Regularly review email-related logs in these locations to catch issues early:

- `./bwdata/logs/admin/`
- `./bwdata/logs/api/`
- `./bwdata/logs/identity/`
- `./bwdata/logs/notifications/`

Implement log monitoring or alerting for email delivery failures in production environments.

## Summary checklist

Before deploying your Bitwarden SMTP configuration, check for the following best practices:

- A Port configured for email submission (such as port 587)
- TLS encryption enabled
- Professional reply-to address set
- Connectivity tested from API container
- All containers show as healthy
- Configuration applied via full server restart
- Log monitoring implemented
- Valid SSL/TLS certificates in use (production)
- Documentation updated with configuration details
