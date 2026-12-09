---
URL: https://bitwarden.com/help/access-connector-setup/
---

# Access Connector Setup

The Bitwarden Access Connector, `bwac`, is a standalone program that rotates passwords for [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/) by resetting passwords on [systems you target](https://bitwarden.com/help/password-rotation/) and saving a new password over-top of the existing item in your shared vault. Access connector:

- Runs locally as a background service on your network.
- Only makes outbound connections.
- Doesn't listen on any port.
- Never sees a plaintext password.
- Only accesses the single item at the time of rotation.
- Doesn't itself need root or administrator rights.

This article covers installing the Bitwarden Access Connector on Linux, macOS, or Windows. Once Access Connector is set up, learn how to [configure password rotation](https://bitwarden.com/help/password-rotation/#set-up-password-rotation/).

> [!TIP] Manual rotation doesn't require access connector.
> You only need the Access Connector for automatic rotation, like [Microsoft Entra ID passwords](https://bitwarden.com/help/rotate-entra-id-passwords/) and [custom scripts](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/). Credentials on **Manual** target systems don't use one.

## Requirements

To install the Access Connector, you'll need:

| Requirement | Details |
|------|------|
| Enterprise plan | An organization with an Enterprise plan that includes Privileged Controls. |
| Member role permission | Owner, admin, or custom role member with **Manage rotation** permission with [access to Privileged Controls](https://bitwarden.com/help/about-privileged-controls/#who-can-use-privileged-controls/) |
| Operating system | A host running Linux (x86-64 or ARM64), macOS (Apple silicon), or Windows (x86-64). |
| Privileges | Administrator or root access on the host **to install** the service. The Access Connector itself runs as an unprivileged service account. |
| Outbound network | Outbound HTTPS access from the host to the following destinations: Your Bitwarden server. For Bitwarden cloud, this will be `https://bitwarden.com` (US) or `https://bitwarden.eu` (EU). Your [target systems](https://bitwarden.com/help/password-rotation/). For example, if you want to use the included Entra ID target system, will include: `login.microsoftonline.com and graph.microsoft.com` |

> [!NOTE] Access connector self-host
> Access Connector is not available for self-host at this time, and will be included in a future release.

## Download the Access Connector

[Download the Access Connector archive](https://bwac.bitwarden.com/install) for your operating system and unpack it on the host. The archive contains:

- `bwac` (`bwac.exe` on Windows), the Access Connector.
- A `templates/` folder with the service and configuration files you'll copy and fill in during installation.
- An `examples/` folder with sample rotation scripts.

## Register an Access Connector

To register an Access Connector in the Admin Console:

1. Log in to the Bitwarden web app and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. In the Admin Console, navigate to **Privileged Controls** → **Rotation**.
3. Select + **Add** → **Access connector**.
4. Enter a descriptive **Name**. This cannot be updated later.
5. Select **Register access connector**.
6. When an access token is displayed, use the [clone]**Copy** button to copy the **entire** token value. The token will be in the following format: `0.access-connector.<id>.<secret>:<key>`:

![Access connector token](https://bitwarden.com/assets/6vgQsODOSQsrhQ82nzD63E/a39f81b620a5ec320995a9c57ca03803/2026-11-12_13-14-24.png)
*Access connector token*

> [!WARNING] Access connector token only shown once.
> The token is **only shown once**. Store it somewhere safe, for example in a vault item, until you've finished installing the Access Connector.

Each running Access Connector needs its own token. If you start a second Access Connector with a token that's already in use, it stops with exit code `5`. To [run more than one Access Connector](https://bitwarden.com/help/access-connector-setup/#run-more-than-one-access-connector/), register one for each.

## Install Access Connector

Use the following steps to install the Access Connector as a service that starts automatically. The paths they use are a suggested layout that you can change to suit your host:

> [!WARNING] Keep the token out of the configuration file.
> Access Connector reads its token only from the `BWAC_TOKEN` environment variable. Keep the token out of command lines, shell history, and the configuration file. The steps below store the token in a file that only administrators and the Access Connector can read. The Access Connector won't start if its configuration file contains a token, a client secret, or any key it doesn't recognize.

### 🐧 Linux

These steps use `systemd`. Run commands from the unpacked archive.

1. Create a service account for the Access Connector:

```bash
sudo groupadd --system bwac
sudo useradd --system --gid bwac --home-dir /var/lib/bwac --no-create-home \
 --shell /usr/sbin/nologin bwac
```
2. Install the binary, add required permissions, and create its directories:

```bash
sudo install -m 0755 -o root -g root bwac /usr/local/bin/bwac
sudo install -d -m 0755 -o root -g root /etc/bwac /opt/bwac/scripts
sudo install -d -m 0700 -o bwac -g bwac /var/lib/bwac
/usr/local/bin/bwac --version
```

Your rotation scripts go in `/opt/bwac/scripts`. The directory is owned by root, so the Access Connector can run your scripts but can't change them.
3. Create the configuration file, `/etc/bwac/config.toml`. Set `base` to your Bitwarden server's URL. :

```bash
script_root = "/opt/bwac/scripts"

[environment]
base = "https://bitwarden.com"
```

> [!NOTE] Do not add secrets to config file
> The service account can read this file, so don't put any secrets in it. The connector will not start if the file contains a token, a client secret, or any key it does not recognize.
4. Create the environment file, which holds the token:

```bash
sudo install -m 0400 -o root -g root templates/bwac.env.in /etc/bwac/env
sudoedit /etc/bwac/env
```

Replace `@TOKEN@` with your Access Connector token. You'll add your target systems' credentials to this file later. Systemd reads this file directly, so you don't source it from a shell.
5. Install the systemd unit:

```bash
sed -e 's|@SERVICE_USER@|bwac|g' \
 -e 's|@ENV_FILE@|/etc/bwac/env|g' \
 -e 's|@BINARY_PATH@|/usr/local/bin/bwac|g' \
 -e 's|@CONFIG_FILE@|/etc/bwac/config.toml|g' \
 -e 's|@STATE_DIR@|/var/lib/bwac|g' \
 templates/bwac.service.in | sudo tee /etc/systemd/system/bwac.service >/dev/null
```
6. Start the Access Connector and monitor the log:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bwac
sudo journalctl -u bwac -f
```

> [!NOTE] systemd hardening and the environment file
> The systemd unit makes the file system read-only for the Access Connector and your scripts, except for `/var/lib/bwac` and a private `/tmp`, and hides home directories. If your scripts need to write elsewhere, or use `sudo`, check the hardening settings in `/etc/systemd/system/bwac.service` against what they need.
> 
> systemd reads `/etc/bwac/env` directly. Don't `source` it from a shell.

On a host without systemd, run `bwac run --config /etc/bwac/config.toml` under the process supervisor you already use, with `BWAC_TOKEN` and your target credentials in its environment.

### 🍎 macOS

These steps use `launchd`. Run commands from the unpacked archive.

1. Create a hidden service account. Choose an ID between 300 and 400 that no user or group already has, this example uses `310`:

```bash
sudo dscl . -create /Groups/_bwac PrimaryGroupID 310
sudo dscl . -create /Users/_bwac UniqueID 310
sudo dscl . -create /Users/_bwac PrimaryGroupID 310
sudo dscl . -create /Users/_bwac UserShell /usr/bin/false
sudo dscl . -create /Users/_bwac NFSHomeDirectory /var/empty
sudo dscl . -create /Users/_bwac IsHidden 1
sudo dscl . -create /Users/_bwac Password <strong_password>
```

> [!TIP] Check for users/groups for access connector.
> To see the IDs already in use, run `dscl . -list /Users UniqueID` and `dscl . -list /Groups PrimaryGroupID`.
2. Install the binary, add required permissions, and create its directories:

```bash
sudo mkdir -p /usr/local/bin
sudo install -m 0755 -o root -g wheel bwac /usr/local/bin/bwac
sudo install -d -m 0755 -o root -g wheel /etc/bwac /opt/bwac/scripts
sudo install -d -m 0700 -o _bwac -g _bwac /var/lib/bwac
sudo install -d -m 0750 -o _bwac -g wheel /var/log/bwac
/usr/local/bin/bwac --version
```
3. Create the configuration file, `/etc/bwac/config.toml`:

```bash
script_root = "/opt/bwac/scripts"

[environment]
base = "https://bitwarden.com"
```

Set `base` to your Bitwarden server's URL. Don't put any secrets in this file.
4. Install the launchd job. launchd doesn't use an environment file, so on macOS the token and your target credentials go in the job file itself:

```bash
sudo install -m 0600 -o root -g wheel templates/launchd.plist.in \
 /Library/LaunchDaemons/com.bitwarden.bwac.plist
sudo vi /Library/LaunchDaemons/com.bitwarden.bwac.plist
```

Replace each placeholder in the file:

```bash
@LAUNCHD_LABEL@: com.bitwarden.bwac
@BINARY_PATH@: /usr/local/bin/bwac
@BINARY_NAME@: bwac
@CONFIG_FILE@: /etc/bwac/config.toml
@SERVICE_USER@: _bwac
@STATE_DIR@: /var/lib/bwac
@LOG_DIR@: /var/log/bwac
@PLIST_FILE@: /Library/LaunchDaemons/com.bitwarden.bwac.plist
@TOKEN@: your access connector token
```

The file is XML, so write any `&`, `<`, or `>` in a token or credential as `&amp;`, `&lt;`, or `&gt;`. To check the file for errors, run:

```bash
sudo plutil -lint /Library/LaunchDaemons/com.bitwarden.bwac.plist
```
5. Start the Access Connector and watch its log:

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/com.bitwarden.bwac.plist
sudo tail -f /var/log/bwac/bwac.log
```

The Access Connector writes its log to stderr, and the launchd job sends it to this file.

> [!NOTE] Reload the launchd job after editing it
> After you edit the plist, for example to add target credentials, reload it:
> 
> 
> ```bash
> sudo launchctl bootout system/com.bitwarden.bwac
> sudo launchctl bootstrap system /Library/LaunchDaemons/com.bitwarden.bwac.plist
> ```

### 🪟 Windows

On Windows, the Access Connector runs as a scheduled task under the **NETWORK SERVICE** account rather than as a Windows service. The task starts a launcher script, `Start-AccessConnector.ps1`, which loads the environment file into the Access Connector's process and writes its output to a log file.

Run the following commands in an elevated PowerShell window from the unpacked archive. Use the same window for all three steps, because later steps reuse the `$install` and `$data` variables.

Before starting, open PowerShell as an administrator and go to the folder where you unpacked the archive. For example, if you unpacked it in your Downloads folder:

```bash
Set-Location "$env:USERPROFILE\Downloads\<archive-folder>"
Get-ChildItem
```

1. Copy the files and set permissions:

```plain text
$install = 'C:\Program Files\Bitwarden\bwac'
$data = 'C:\ProgramData\Bitwarden\bwac'
New-Item -ItemType Directory -Force -Path $install, $data, "$data\scripts", "$data\logs" | Out-Null
Copy-Item .\bwac.exe $install
Copy-Item .\templates\bwac-launcher.ps1 "$install\Start-AccessConnector.ps1"
& "$install\bwac.exe" --version

# Administrators and SYSTEM get full control. NETWORK SERVICE, which runs the connector,
# can read the data directory, run scripts and write logs.
icacls $data /inheritance:r /grant:r '*S-1-5-32-544:(OI)(CI)F' /grant:r '*S-1-5-18:(OI)(CI)F' /grant:r '*S-1-5-20:(OI)(CI)R'
icacls "$data\scripts" /inheritance:r /grant:r '*S-1-5-32-544:(OI)(CI)F' /grant:r '*S-1-5-18:(OI)(CI)F' /grant:r '*S-1-5-20:(OI)(CI)RX'
icacls "$data\logs" /inheritance:r /grant:r '*S-1-5-32-544:(OI)(CI)F' /grant:r '*S-1-5-18:(OI)(CI)F' /grant:r '*S-1-5-20:(OI)(CI)M'
```

Your rotation scripts go in `C:\ProgramData\Bitwarden\bwac\scripts`.
2. Write the configuration file and the environment file. Both files must be UTF-8 without a byte order mark (BOM). Windows PowerShell's `Set-Content` and `Out-File` add a BOM, so write the files like this:

```plain text
[IO.File]::WriteAllLines("$data\config.toml", [string[]] @(
 "script_root = 'C:\ProgramData\Bitwarden\bwac\scripts'"
 ''
 '[environment]'
 'base = "https://bitwarden.com"'
))

# Prompts for the token, so it stays out of the command history.
$secure = Read-Host 'Access connector token' -AsSecureString
New-Item -ItemType File -Force -Path "$data\env" | Out-Null
icacls "$data\env" /inheritance:r /grant:r '*S-1-5-32-544:F' /grant:r '*S-1-5-18:R' /grant:r '*S-1-5-20:R'
[IO.File]::WriteAllLines("$data\env", [string[]] @(
 'BWAC_TOKEN=' + [Net.NetworkCredential]::new('', $secure).Password
 'RUST_LOG=info'
))
Remove-Variable secure
```

Set `base` to your Bitwarden server's URL.
3. Register the scheduled task and start it:

```plain text
$task = 'Bitwarden PAM access connector'
$powershell = "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe"
$arguments = '-NoProfile -NonInteractive -ExecutionPolicy Bypass -File "{0}\Start-AccessConnector.ps1" -Exe "{0}\bwac.exe" -Config "{1}\config.toml" -EnvFile "{1}\env" -LogFile "{1}\logs\bwac.log"' -f $install, $data

$action = New-ScheduledTaskAction -Execute $powershell -Argument $arguments -WorkingDirectory $install
$trigger = New-ScheduledTaskTrigger -AtStartup
$principal = New-ScheduledTaskPrincipal -UserId 'NT AUTHORITY\NETWORK SERVICE' -LogonType ServiceAccount -RunLevel Limited
$settings = New-ScheduledTaskSettingsSet -MultipleInstances IgnoreNew -StartWhenAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1) -ExecutionTimeLimit ([TimeSpan]::Zero)

Register-ScheduledTask -TaskName $task -Action $action -Trigger $trigger -Principal $principal -Settings $settings | Out-Null
Start-ScheduledTask -TaskName $task
Get-Content "$data\logs\bwac.log" -Tail 20 -Wait
```

> [!NOTE] Restart the access connector on Windows
> To restart the Access Connector, for example after you edit `env` or `config.toml`:
> 
> 1. Stop the task with `Stop-ScheduledTask -TaskName 'Bitwarden PAM access connector'`.
> 2. Wait until `(Get-ScheduledTask -TaskName 'Bitwarden PAM access connector').State` returns `Ready`. `Stop-ScheduledTask` returns before the Access Connector has exited, and the task ignores a start request while it's still running.
> 3. Start the task again with `Start-ScheduledTask`.
> 
> To edit `env` later, open it in Notepad run as administrator, and save it as UTF-8 without a byte order mark (BOM).

### Add target system credentials

The Access Connector needs credentials for each target system it rotates passwords on, for example the client ID and secret of a Microsoft Entra ID app registration, or the path to a custom rotation script. These credentials stay on the host.

Each credential is an environment variable named after the target system's ID, which is shown in the Admin Console. To build the name, start with `BWAC_`, add the ID in uppercase with each hyphen `-` replaced by an underscore `_`, then add an underscore and the setting name:

```plain text
BWAC_85808642_BABA_4B8E_8C34_B48000D60A0A_TENANT_ID=…
BWAC_85808642_BABA_4B8E_8C34_B48000D60A0A_CLIENT_ID=…
BWAC_85808642_BABA_4B8E_8C34_B48000D60A0A_CLIENT_SECRET=…
```

> [!NOTE] Add BWAC_ if Access Connector set up before GA
> If you set up the Access Connector before release 2026.11.2, add `BWAC_` to the start of each target system credential name and then restart the Access Connector. It ignores the old names, and rotations fail with `credentials_unresolved` until you rename them. 
> 
> `BWAC_TOKEN` and the other settings in [Environment variables](https://bitwarden.com/help/access-connector-setup/#environment-variables/) do not require this change.

Add the variables in the same place as the token:

| Operating system | Location | Format |
|------|------|------|
| Linux | `/etc/bwac/env` | One `NAME=value` per line |
| macOS | The `EnvironmentVariables` dictionary in `/Library/LaunchDaemons/com.bitwarden.bwac.plist` | `<key>NAME</key><string>value</string>` |
| Windows | `C:\ProgramData\Bitwarden\bwac\env` | One `NAME=value` per line, saved without a BOM |

Restart the Access Connector after any change. Settings that aren't secret, such as a script path or an Entra tenant ID and client ID, can go in the [configuration file](https://bitwarden.com/help/access-connector-setup/#configuration-file/) instead.

The settings each target system needs depend on its integration type. For more detail, see:

- [Rotate Active Directory Passwords](https://bitwarden.com/help/rotate-active-directory-passwords/)
- [Rotate Microsoft Entra ID accounts](https://bitwarden.com/help/rotate-entra-id-passwords/)
- [Rotate passwords with a custom script](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/).

### Check that the Access Connector is running

Within a few seconds of starting, the Access Connector's log should show:

```plain text
INFO access connector starting api_url=… identity_url=… …
INFO session authenticated
```

In the Admin Console, the **Access connectors** tab shows which are **Connected**, **Disconnected**, or **Inactive**: 

![Access connector badge](https://bitwarden.com/assets/6rqwMiZjrq6fDI6XutauBn/105bac7e41094d45c01adf8c2240d0a1/Access_Connector_statuses.png)
*Access connector badge*

If the Access Connector stops instead, check its log and its exit code. To see the exit code:

- **Linux:** Run `journalctl -u bwac -f`.
- **macOS:** Run `sudo launchctl print system/com.bitwarden.bwac`.
- **Windows:** Run `Get-ScheduledTaskInfo -TaskName 'Bitwarden PAM access connector'` and check `LastTaskResult`.

| Exit code | Meaning | What to do |
|------|------|------|
| `0` | The Access Connector shut down normally. | Nothing. |
| `1` | Startup error, such as an invalid configuration file or a missing token. | Fix the problem the log names. |
| `2` | The token was refused. | Ask an admin to issue a new token, then re-register and restart it. |
| `3` | The Access Connector isn't allowed to rotate. | Check that the Access Connector isn't revoked, your organization's license is active, and Privileged Controls is enabled. |
| `4` | Couldn't sign in, for example because of a network error. | Check that the host can reach your Bitwarden server. |
| `5` | Another Access Connector is already running with the same token. | Stop the other one, for example a copy of `bwac` you started from a terminal. |

## Update Access Connector

To update, replace the binary and restart the Access Connector. Your configuration file and credentials stay as they are.

> [!NOTE] Restart between rotations
> Restarting the Access Connector stops a rotation that's in progress without reporting it. Where you can, restart between rotations. The Access Connector's [audit log](https://bitwarden.com/help/privileged-controls-audit-log/) shows when a rotation is running.

### 🐧 Linux

```bash
sudo install -m 0755 -o root -g root bwac /usr/local/bin/bwac
sudo systemctl restart bwac
```

### 🍎 macOS

```bash
sudo install -m 0755 -o root -g wheel bwac /usr/local/bin/bwac
sudo launchctl kickstart -k system/com.bitwarden.bwac
```

### 🪟 Windows

1. Stop every Access Connector task on the host, because Windows can't replace a running program.
2. Copy the new `bwac.exe` over `C:\Program Files\Bitwarden\bwac\bwac.exe`.
3. Start the tasks again.

## Uninstall Access Connector

### 🐧 Linux

```bash
sudo systemctl disable --now bwac
sudo rm /etc/systemd/system/bwac.service /usr/local/bin/bwac
sudo rm -rf /etc/bwac /var/lib/bwac
sudo userdel bwac
```

These commands leave your scripts in `/opt/bwac/scripts`.

### 🍎 macOS

```bash
sudo launchctl bootout system/com.bitwarden.bwac
sudo rm /Library/LaunchDaemons/com.bitwarden.bwac.plist /usr/local/bin/bwac
sudo rm -rf /etc/bwac /var/lib/bwac /var/log/bwac
sudo dscl . -delete /Users/_bwac
sudo dscl . -delete /Groups/_bwac
```

These commands leave your scripts in `/opt/bwac/scripts`.

### 🪟 Windows

> [!NOTE] Uninstalling on Windows deletes your scripts
> These commands also delete `C:\ProgramData\Bitwarden\bwac\scripts`. Move your scripts somewhere else first if you want to keep them.

```plain text
Unregister-ScheduledTask -TaskName 'Bitwarden PAM access connector' -Confirm:$false
Remove-Item -Recurse 'C:\Program Files\Bitwarden\bwac'
Remove-Item -Recurse 'C:\ProgramData\Bitwarden\bwac'
```

After you uninstall an Access Connector, delete or deactivate it in the Admin Console:

1. From the Admin Console, navigate to **Privileged Controls**→ **Rotation**.
2. Select the ⋮ **Options** for the Access Connector you would like to remove.
3. Select 🕐 **Deactivate** or 🗑️ **Delete access connector**.

## Configuration reference

### Commands

| Command | Description |
|------|------|
| `bwac run` | Start the Access Connector. |
| `bwac run --config <PATH>` | Start the Access Connector with this configuration file. Setting `BWAC_CONFIG` does the same. |
| `bwac --version` | Print the version. |
| `bwac --help` | Print help. |

### Environment variables

| Variable | Description |
|------|------|
| `BWAC_TOKEN` (**Required**) | The Access Connector token. |
| `BWAC_CONFIG` | Path to the configuration file. |
| `BWAC_BASE_URL` | Bitwarden server URL. Overrides `base` in the configuration file. |
| `BWAC_API_URL` | Bitwarden API URL. Overrides the configuration file. |
| `BWAC_IDENTITY_URL` | Bitwarden identity URL. Overrides the configuration file. |
| `RUST_LOG` | Log detail level. Defaults to `info`. Use `debug` for more detail when troubleshooting. |
| `BWAC_<TARGET_ID>_<SETTING>` | A target system credential. See Add target system credentials, above. |

### Configuration file

Every key is optional. An unrecognized key stops the Access Connector from starting, so a typo doesn't go unnoticed. The sample configuration file is located at `templates/config.toml.in`.

```bash
# bwac configuration. After editing it, restart the service.
#
# Secrets do not belong here. The connector treats a config containing a token as a
# startup error, and rejects client_secret inside [targets], because config files end
# up in repositories. Unknown keys are rejected too, so a typo is loud.
#
# Defaults not shown: poll_interval 15, heartbeat_interval 30, offline_grace 60,
# max_retry_attempts 5, retry_base_delay 1, script_timeout 60.

script_root = "@SCRIPT_ROOT@"

[environment]
base = "@SERVER_URL@"

# For Bitwarden's cloud, set base to https://bitwarden.com (US) or https://bitwarden.eu (EU).
# api and identity override base; set both only for a non-standard layout:
# api = "https://bitwarden.example.com/api"
# identity = "https://bitwarden.example.com/identity"
```

| Key | Default | Description |
|------|------|------|
| `poll_interval` | `15` | Seconds between checks for new rotation jobs. The minimum is `15`. |
| `heartbeat_interval` | `30` | Seconds between status updates to Bitwarden during a rotation. Must be between `1` and `119`. |
| `offline_grace` | `60` | Seconds a rotation can continue without reaching Bitwarden. |
| `max_retry_attempts` | `5` | Tries per retryable step, including the first. |
| `retry_base_delay` | `1` | Seconds before the first retry. The delay doubles with each retry, up to 32 times this value. |
| `script_timeout` | `60` | Seconds a rotation script can run before it's stopped. |
| `script_root` | None | If set, rotation scripts must be inside this directory. Recommended. |
| `powershell_path` | None | The PowerShell host to use for `.ps1` scripts. If not set, the Access Connector looks for `pwsh`, then `powershell.exe`. |
| `powershell_execution_policy` | `Bypass` | Passed to PowerShell as `-ExecutionPolicy`. Use `AllSigned` if you sign your scripts. |
| `entra_verify_probe` | `false` | Also verify [Microsoft Entra ID rotations](https://bitwarden.com/help/rotate-entra-id-passwords/) by signing in as the user. |

#### Server settings

The `[environment]` section sets which Bitwarden server the Access Connector connects to:

| Key | Description |
|------|------|
| `base` | Your Bitwarden server's URL. `https://bitwarden.com` or `https://vault.bitwarden.com` connects to the US cloud, and `https://bitwarden.eu` or `https://vault.bitwarden.eu` to the EU cloud. |
| `api`, `identity` | Override the API and identity URLs worked out from `base`. If you set one, also set the other or `base`. |

If you don't set a server, the Access Connector connects to the US cloud.

#### Target system settings

A `[targets.<target-system-id>]` section holds settings for one target system that aren't secret:

```plain text
[targets.85808642-baba-4b8e-8c34-b48000d60a0a]
tenant_id = "…"
client_id = "…"
```

Only `script`, `script_type`, `tenant_id`,` client_id`, `idap_host`, `bind_dn`, `base_dn`, and `ca_certificate` are allowed here. Client secrets, bind passwords, and any other settings your scripts need, must be environment variables. If a setting is in both places, the configuration file's value is used.

## Run more than one Access Connector

Each Access Connector runs one rotation at a time. Run more than one Access Connector to:

- Rotate more passwords at the same time.
- Keep rotating if one host goes down.
- Reach target systems in different network segments that no single host can reach. Each Access Connector only needs credentials for the target systems it serves.

Register a separate Access Connector in the Admin Console for each one you run, and [assign each to the target systems](https://bitwarden.com/help/password-rotation/#manage-target-system-settings/) it should serve. When more than one Access Connector is assigned to a target system, whichever claims a rotation job first runs it.

### Multiple organizations on one host

A token belongs to one organization. To rotate passwords for more than one organization from the same host, run one Access Connector per organization. Give each one its own configuration file, environment file, state directory, and service. For example, on Linux:

- `/etc/bwac/acme/config.toml`
- `/etc/bwac/acme/env`
- `/var/lib/bwac/acme`
- `bwac-acme.service`

The Access Connector can share the binary, the service account, and the scripts directory, but not a token.
