---
URL: https://bitwarden.com/help/rotate-bitwarden-lite-identity-certificate-password/
---

# Rotate Bitwarden Lite Identity Certificate Password

This article covers a fixed vulnerability in some Bitwarden lite deployments. The issue only affects installations that meet the criteria below: 

> [!NOTE] Lite cert rotation requirements
> Rotation is **required** for deployments that meet all of the following criteria:
> 
> - You deployed Bitwarden lite (`ghcr.io/bitwarden/lite`), including from a cloud marketplace image.
> - Your deployment was **first started** prior to image `2026.11.3`.
> - You did **not** set your own `globalSettings__identityServer__certificatePassword` value in `settings.env` before the server's first start.
> 
> Standard Docker deployments `bitwarden.sh` and Helm deployments first installed on chart `2.0.0` or later are not affected.

The Bitwarden Identity Server signs its access and refresh tokens with a `.pfx` certificate, stored at `/etc/bitwarden/identity.pfx`.

Lite versions before 2026.11.3 encrypted the certificate with a fixed password, `default_cert_password`. Because the value is public and identical on every install, anyone who obtains a copy of your `identity.pfx` (for example, from a backup or a support bundle) can decrypt it and recover your token-signing private key. This key only signs login tokens and can't be used to decrypt vault data, which remains end-to-end encrypted.

Versions 2026.11.3 and later generate a random password for each installation. Upgrading doesn't change the password of an existing certificate, so you must manually rotate it. Until you do, the server logs this warning every time it starts:

```plain text
Warning: /etc/bitwarden/identity.pfx uses the default password from earlier Bitwarden Lite images. Rotate it.
```

The server keeps working while it shows this warning, but you should rotate the password as soon as possible.

## Rotate your certificate password

To confirm whether you're affected, run:

```plain text
docker compose exec bitwarden sh -c '
 for flag in "" -legacy; do
 printf "%s\n" default_cert_password |
 openssl pkcs12 $flag -in /etc/bitwarden/identity.pfx -noout -passin stdin 2>/dev/null &&
 { echo "Default password: rotate it."; exit 0; }
 done
 echo "Install-specific password."'
```

If you use `docker run`, replace `docker compose exec bitwarden` with `docker exec bitwarden`.

If the command returns `Default password: rotate it.`, you're affected, and you should rotate your password as soon as possible. If it returns `Install-specific password.`, no action is needed.

### What happens after you rotate

Rotating re-encrypts your existing certificate with a new password. It doesn’t change the signing key, so tokens that were already issued stay valid and users aren’t signed out. If you use SSO, your identity provider doesn’t need any changes.

After you rotate, versions before `2026.11.3` can't open the certificate. If you ever need to run one of them again, first add the new password to `settings.env`. The procedure restarts the container, so expect a short interruption to sign-in.

### Rotation procedure

The following procedure upgrades your server first, then re-encrypts the existing certificate with a new random password:

### Docker Compose

Run the commands in this article from the directory that contains your `docker-compose.yml` file. They assume your service is named `bitwarden`.

1. Update your server to Lite version `2026.11.3` or later.
2. Back up your current certificate:

```bash
docker compose exec bitwarden cp -p /etc/bitwarden/identity.pfx /etc/bitwarden/identity.pfx.before-rotation
```
3. Generate a new password and re-encrypt the certificate with it:

```bash
docker compose exec bitwarden sh -eu -c '
 umask 077
 cd /etc/bitwarden
 openssl rand -hex 16 > identity.pfx.password.new
 openssl pkcs12 -in identity.pfx -nodes -passin pass:default_cert_password -out /tmp/identity.pem 2>/dev/null ||
 openssl pkcs12 -legacy -in identity.pfx -nodes -passin pass:default_cert_password -out /tmp/identity.pem
 openssl pkcs12 -export -in /tmp/identity.pem -out identity.pfx.new -passout file:identity.pfx.password.new
 rm -f /tmp/identity.pem
 echo "Re-encrypted."'
```

The command should print `Re-encrypted`.
4. Move the new files into place, password first, then restart the server:

```bash
docker compose exec bitwarden sh -eu -c '
 cd /etc/bitwarden
 mv identity.pfx.password.new identity.pfx.password
 mv identity.pfx.new identity.pfx'
docker compose restart bitwarden
```
5. Run the check again. It should now return `Install-specific password.` Confirm that the startup warning is gone and that you can log in.
6. Delete the backup. It's still protected by the default password. After you delete it, you can't undo the rotation.

```plain text
docker compose exec bitwarden rm /etc/bitwarden/identity.pfx.before-rotation
```

### Docker run

Run from the directory with the `settings.env` you pass to `--env-file`, and the commands assume a container named `bitwarden`.

1. Update your server to Lite version to 2026.11.3 or later.
2. Back up your current certificate:

```plain text
docker exec bitwarden cp -p /etc/bitwarden/identity.pfx /etc/bitwarden/identity.pfx.before-rotation
```
3. Generate a new password and re-encrypt the certificate with it. This command should return `Re-encrypted.
`

```bash
docker exec bitwarden sh -eu -c '
 umask 077
 cd /etc/bitwarden
 openssl rand -hex 16 > identity.pfx.password.new
 openssl pkcs12 -in identity.pfx -nodes -passin pass:default_cert_password -out /tmp/identity.pem 2>/dev/null ||
 openssl pkcs12 -legacy -in identity.pfx -nodes -passin pass:default_cert_password -out /tmp/identity.pem
 openssl pkcs12 -export -in /tmp/identity.pem -out identity.pfx.new -passout file:identity.pfx.password.new
 rm -f /tmp/identity.pem
 echo "Re-encrypted."'
```
4. Move the new files into place and restart the server:

```bash
docker exec bitwarden sh -eu -c '
 cd /etc/bitwarden
 mv identity.pfx.password.new identity.pfx.password
 mv identity.pfx.new identity.pfx'
docker restart bitwarden
```
5. Run the check again. It should now return `Install-specific password.` Confirm that the startup warning is gone and that you can log in.
6. Delete the backup. It's still protected by the default password. After you delete it, you can't undo the rotation.

```bash
docker exec bitwarden rm /etc/bitwarden/identity.pfx.before-rotation
```

> [!NOTE]
> To rotate before you upgrade, complete steps 2 and 3. Then, run the following commands in place of step 4:
> 
> 
> ```plain text
> printf '\nglobalSettings__identityServer__certificatePassword=%s\n' "$(docker compose exec -T bitwarden cat /etc/bitwarden/identity.pfx.password.new)" >> settings.env
> docker compose exec bitwarden sh -eu -c '
> cd /etc/bitwarden
> mv identity.pfx.password.new identity.pfx.password
> mv identity.pfx.new identity.pfx'
> docker compose up -d --force-recreate bitwarden
> ```
> 
> If you use `docker run`, replace `docker compose exec bitwarden` with `docker exec bitwarden`.
> 
> Then, finish with steps 5 and 6. Earlier versions only read the password from `settings.env`, and a plain restart does not reload that file.

## Undo a rotation

You can undo a rotation only while the backup from step 2 still exists. To undo:

### Docker Compose

1. If you added a `globalSettings__identityServer__certificatePassword` line to `settings.env`, remove it.
2. Restore the original certificate, remove the password file, and recreate the container:

```bash
docker compose exec bitwarden sh -eu -c '
 cd /etc/bitwarden
 mv identity.pfx.before-rotation identity.pfx
 rm -f identity.pfx.password'
docker compose up -d --force-recreate bitwarden
```

### Docker run

1. If you added a `globalSettings__identityServer__certificatePassword` line to `settings.env`, remove it.
2. Restore the original certificate and remove the password file:

```bash
docker exec bitwarden sh -eu -c '
 cd /etc/bitwarden
 mv identity.pfx.before-rotation identity.pfx
 rm -f identity.pfx.password'
```
3. Stop and remove the container:

```bash
docker stop bitwarden
docker rm bitwarden
```
4. Start the server again with the same `docker run` command you originally used. Your data is kept, because it's stored in the volume mounted at `/etc/bitwarden`.
