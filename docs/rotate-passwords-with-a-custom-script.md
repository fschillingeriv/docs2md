---
URL: https://bitwarden.com/help/rotate-passwords-with-a-custom-script/
---

# Rotate Passwords with a Custom Script

[Privileged Controls](https://bitwarden.com/help/about-privileged-controls/) can rotate passwords on systems without a built-in integration, such as Linux and Windows servers, databases, or SaaS admin APIs, using a script you write. The [Access Connector](https://bitwarden.com/help/access-connector-setup/) generates each new password and saves it to the vault item. Your script sets the password on the target system and confirms that it works.

## Requirements

You'll need:

- The [Bitwarden Access Connector](https://bitwarden.com/help/access-connector-setup/) running on a host that can reach the target system.
- Any tools your script calls, such as `jq` or `pwsh`, installed on that host.

## How a rotation runs a script

The Access Connector starts your script as a new process for each operation, with the operation name as its only argument. Each rotation goes like this:

1. The Access Connector generates a password from the target system's password policy.
2. It runs your script with the `rotate `argument. Your script sets the new password on the target system.
3. If `rotate` succeeds, it runs your script with the `verify` argument, your script confirms the new password works.
4. It saves the new password to the vault item and then reports the result to Bitwarden.
5. If **End active sessions** is turned on for the managed credential, it runs your script with the `terminate` argument. Your script ends the account's active sessions on the [target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/).

If your script exits with `4`, the Access Connector runs the same operation again with the same password, up to `max_retry_attempts` tries in total (`5` by default). Any other failure ends the attempt, and the next attempt starts with a new password. As such your script must:

- Reset the password as an administrator would, because the Access Connector never has the account's current password.
- Succeed when `rotate` runs twice with the same password.
- Confirm in `verify` that the new password took effect, by signing in as the account or checking something like a last-changed timestamp. The Access Connector relies on `verify` alone to decide whether to save the new password.

> [!NOTE] Custom scripts can't end active sessions
> The **End active sessions** setting isn’t available on managed credentials that use a custom script [target system](https://bitwarden.com/help/password-rotation/), so the Access Connector never runs your script with the `terminate` operation.

## Handle input and set up the script’s environment

The Access Connector writes one `json` document to your script's stdin:

```javascript
{
 "operation": "rotate",
 "targetSystemId": "85808642-baba-4b8e-8c34-b48000d60a0a",
 "accountIdentity": "alice",
 "newPassword": "hK9$mQ2vTx8pLw4nZr6E",
 "credentials": {
 "HTPASSWD_FILE": "/etc/nginx/.htpasswd"
 }
}
```

| Field | Value |
|------|------|
| `operation` | `rotate`, `verify`, or `terminate`, the same as the argument. |
| `targetSystemId` | The target system's ID, in lowercase with hyphens. |
| `accountIdentity` | The **Account ID** entered on the managed credential. |
| `newPassword` | The generated password. (This field is only present for `rotate` and `verify`.) |
| `credentials` | The target system's settings, except `SCRIPT` and `SCRIPT_TYPE`, keyed by the name after `BWAC_<TARGET_ID>_`. |

The account’s current password is never included. Read stdin to the end in every operation, even when your script doesn’t need the input. If your script exits before the Access Connector writes the whole document, the run can fail with `internal`.

> [!WARNING] Custom scripts, treat account ID carefully
> Handle input safely:
> 
> - Treat the account ID as untrusted input. `accountIdentity` holds whatever was entered in **Account ID** on the managed credential, so confirm it names an account your script should manage and escape it before you use it in a shell command, SQL query, or URL path.
> - Don't log `newPassword` or `credentials`, and don't use `set -x`.
> - Keep secrets out of command-line arguments, which other users on the host can read. Pass them to other programs another way, for example on stdin.

Your script runs as the Access Connector's service account. A direct script starts with no environment variables, not even `PATH` or `HOME`, so set `PATH` in your script or call every tool by its full path. Anything your script writes to stdout or stderr is discarded, and after `script_timeout` seconds (60 by default), the script is stopped with no chance to clean up.

## Return exit codes

Your script's exit code tells the Access Connector what happened on the [target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/) and whether to retry. If it reports the wrong result, the vault item and the target system can end up with different passwords, and nothing will flag it.

### rotate

For `rotate`, return the code that matches what happened to the password on the target system:

| Result | Retried | Password on the target system | Use when |
|------|------|------|------|
| `0` | No | Changed | The password is set. |
| `1` | No | Unchanged | The target system refused, and nothing changed. |
| `2` | No | Changed | The password was set, then a later step in the script failed. |
| `3` | No | Unknown | You can't tell whether the password was set. |
| `4` | Yes | Unchanged | A retry might work, for example after a network error, a rate limit, or a 5xx response. |
| Any other code, a signal, or a timeout | No | Unknown | Don't use these. The Access Connector treats them as unexpected failures. |

When rotate fails, Bitwarden records the target system's state from the password on the target system column:

- `target_unchanged` (Unchanged): The vault item and target system still match.
- `target_updated` (Changed): The target system has a new password that the vault item doesn't. Reset the account by hand.
- `indeterminate` (Unknown): Check the target system by hand.

### verify

For `verify`, `0` means success and `4` is retried. Any other result fails the rotation with `target_updated`, because `rotate` already changed the password and the vault item still holds the old one. Reset the account manually.

### terminate

For `terminate`, `0` means the sessions were ended and `4` is retried. Any other result is recorded as a failure to end sessions, but the rotation itself still succeeds. If the target system has no sessions to end, exit with `1`, because `0` records the sessions as ended.

## Choose a script type

The file extension decides how the Access Connector runs your script on every operating system. A `.ps1` file runs through PowerShell, and any other file runs directly. If the extension doesn't match how your script should run, set `SCRIPT_TYPE` to `direct` or `powershell`.

### PowerShell scripts

A `.ps1` script runs through a PowerShell host. Everything above applies, with these differences:

- **PowerShell host**: The Access Connector uses `powershell_path` if it’s set. Otherwise, it searches `PATH` for `pwsh` (PowerShell 7), then `powershell.exe` (Windows PowerShell). A PowerShell script without the `.ps1` extension needs `pwsh`, because Windows PowerShell `5.1` only runs .ps1 files.
- **Execution policy**: `powershell_execution_policy` defaults to `Bypass`. Set it to `AllSigned` if you sign your scripts.
- **Environment**: The host gets a few system variables from the Access Connector's environment, where they're set, such as `PATH`, `SystemRoot`, and `TEMP`. Secrets still arrive only on stdin.
- **Errors**: Set `$ErrorActionPreference = 'Stop'`. Otherwise with the default, a failing cmdlet lets the script carry on and exit with `0`, recording a failed rotation as a success. An uncaught exception exits with `1`, so if the reset worked and a later step fails, catch the error and exit with `2`.
- **Host failures**: If PowerShell can't run the script, for example because of the execution policy or a syntax error, the rotation fails with `script_failed` and exit code `1`. To see the error, run the script yourself as the Access Connector's service account. See [Test your script](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/#test-your-script/).

Use this as a starting point:

```plain text
param([Parameter(Mandatory)][string]$Operation)

$ErrorActionPreference = 'Stop'

$payload = [Console]::In.ReadToEnd() | ConvertFrom-Json
$account = $payload.accountIdentity
$password = $payload.newPassword # not set for 'terminate'

switch ($Operation) {
 'rotate' {
 # Reset $account's password to $password.
 }
 'verify' {
 # exit 1 if $password doesn't work for $account.
 }
 default {
 exit 1
 }
}

exit 0
```

### Direct scripts

The Access Connector runs a direct script as a program, with the operation as its only argument, for example:

```bash
/opt/bwac/scripts/rotate-htpasswd.sh rotate
```

The file needs execute permission and, if it's a script, a shebang line such as `#!/bin/sh`.

### Example: Rotate an htpasswd file

This direct script rotates a user's password in an htpasswd file, which Apache and nginx use for HTTP basic authentication. It needs `jq`, `htpasswd`, and write access to the file, and passes the password to `htpasswd` on stdin so it never appears in a command line.

```bash
#!/bin/sh
# Rotates a user's password in an htpasswd file, as used for HTTP basic auth.
# Needs jq, htpasswd, and write access to the file.
set -u

# The connector starts the script with an empty environment.
PATH=/usr/local/bin:/usr/bin:/bin:/usr/sbin
export PATH

operation="${1:-}"
payload="$(cat)"

account="$(printf '%s' "$payload" | jq -r '.accountIdentity')"
password="$(printf '%s' "$payload" | jq -r '.newPassword // empty')"
file="$(printf '%s' "$payload" | jq -r '.credentials.HTPASSWD_FILE // empty')"

# accountIdentity is untrusted input, so only accept a user that's already in the file.
[ -f "$file" ] || exit 1
case "$account" in ''|-*) exit 1 ;; esac
cut -d: -f1 "$file" | grep -Fqx -- "$account" || exit 1

case "$operation" in
 rotate)
 [ -w "$file" ] || exit 1
 # If htpasswd fails while rewriting the file, we can't tell which password it holds.
 printf '%s\n' "$password" | htpasswd -i -B "$file" "$account" || exit 3
 ;;
 verify)
 printf '%s\n' "$password" | htpasswd -v -i "$file" "$account" || exit 1
 ;;
 *)
 # An htpasswd file has no sessions to end.
 exit 1
 ;;
esac
exit 0
```

> [!NOTE] Custom scripts, example info
> Make the htpasswd file writable. On Linux, the access connector's systemd unit sets `ProtectSystem=strict`, which makes the htpasswd file read-only. Add the file to `ReadWritePaths=` in `/etc/systemd/system/bwac.service`, then run `sudo systemctl daemon-reload` and `sudo systemctl restart bwac`.

## Connect your script to a target system

You create the target system in the Admin Console, but your script and its settings stay on the Access Connector host and are never sent to Bitwarden. The target system's ID links the two; for each rotation, the Access Connector uses it to look up which script to run and what settings to pass it.

To connect your custom script with a target system:

1. [Create a target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/) with the **Custom script** integration type and the **Automatic** rotation method. Select **Save**. To change these later, see [Manage target system settings](https://bitwarden.com/help/password-rotation/#manage-target-system-settings/).
2. On the same row as the target system, select the ⋯ **Menu icon** and choose **Copy system ID**.
3. Save your script on the Access Connector host inside the `script_root` directory, if you set one, for example `/opt/bwac/scripts`. The script's path, after following symlinks, must be inside this directory, and the Access Connector's service account shouldn't be able to write to it.
4. Add the settings below to the Access Connector, in the same place as its token. See [Add target system credentials](https://bitwarden.com/help/access-connector-setup/#add-target-system-credentials/).
5. Restart the Access Connector.
6. [Add a managed credential](https://bitwarden.com/help/password-rotation/#add-managed-credentials/) that uses this target system. Its **Account ID** is the account your script rotates, and reaches your script as `accountIdentity`. Leave **Schedule** set to **None** until you’ve [tested your script](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/#test-your-script/).

| Setting | Required | Environment variable | `[targets]` key | Value |
|------|------|------|------|------|
| `SCRIPT` | Yes | `BWAC_<TARGET_ID>_SCRIPT` | script | Absolute path to the script file, with no arguments. |
| `SCRIPT_TYPE` | No | `BWAC_<TARGET_ID>_SCRIPT_TYPE` | script_type | `direct` or `powershell`. See [Choose a script type](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/#choose-a-script-type/). |
| Your own | No | `BWAC_<TARGET_ID>_<NAME>` | None | Passed to the script as `credentials.<NAME>`. |

`<TARGET_ID>` is the target system's ID in uppercase, with the hyphens replaced by underscores. `[targets]` keys go in a `[targets.<target-system-id>]` section of the Access Connector's configuration file. If a setting is in both places, the `[targets]` value wins. Your script's own settings, such as an admin token or an API URL, can only come from the environment.

For example, to use the script from [Example: Rotate an htpasswd file](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/#example-rotate-an-htpasswd-file/) on Linux, add these lines to your existing files:

```plain text
# /etc/bwac/config.toml
script_root = "/opt/bwac/scripts"

[targets.85808642-baba-4b8e-8c34-b48000d60a0a]
script = "/opt/bwac/scripts/rotate-htpasswd.sh"
```

```plain text
# /etc/bwac/env
BWAC_85808642_BABA_4B8E_8C34_B48000D60A0A_HTPASSWD_FILE=/etc/nginx/.htpasswd
```

> [!NOTE] Configuration file keys for password rotation
> These keys in the Access Connector's configuration file apply to every script: `script_root`, `script_timeout`, `powershell_path`, and `powershell_execution_policy`. Learn about their [defaults and descriptions](https://bitwarden.com/help/access-connector-setup/#configuration-file/).

## Test your script

Run your script the way the Access Connector does: as its service account, with an empty environment and the input on stdin. `verify` changes nothing, so it's a safe first test:

```bash
jq -nc '{operation: "verify",
 targetSystemId: "85808642-baba-4b8e-8c34-b48000d60a0a",
 accountIdentity: "alice",
 newPassword: "not-the-real-password",
 credentials: {HTPASSWD_FILE: "/etc/nginx/.htpasswd"}}' |
 sudo -u bwac env -i /opt/bwac/scripts/rotate-htpasswd.sh verify
echo "exit $?"
```

This example runs the script as `bwac`, the service account from the Linux steps in [Access Connector Setup](https://bitwarden.com/help/access-connector-setup/#tab-linux-3xogAbFZ9ID4HALfBVt3ok/). On macOS, use `_bwac` instead.

With a wrong password, this prints `exit 1`. Unlike the Access Connector, it also shows your script's output.

To test the Access Connector setup before you write a real script, install `examples/always-succeeds.sh` or `examples/succeeds-half-the-time.sh` from the release bundle into your `script_root` directory with execute permission, for example with `install -m 0755`. Then set `SCRIPT` for the target system to the script's absolute path, and restart the Access Connector. Neither script rotates anything.

When your script works, [run a rotation manually](https://bitwarden.com/help/password-rotation/#test-rotation/) against a non-production account before you set a schedule.

## Troubleshoot script failures

When your script fails, Bitwarden records `script_failed` with the exit code or signal, or `script_timeout`, in the [rotation history](https://bitwarden.com/help/password-rotation/#review-rotation-history/). Your script's output is never included.

These failures happen before your script runs, and leave the target system unchanged:

| Failure code | Detail | Cause |
|------|------|------|
| `credentials_unresolved` | The missing variable's name | `SCRIPT` isn't set for the target system. |
| `credentials_unresolved` | `error kind: ScriptNotFound` | The `SCRIPT` path doesn't exist. |
| `credentials_unresolved` | `error kind: ScriptOutsideRoot` | The script isn't inside `script_root`, after following symlinks. |
| `credentials_unresolved` | `error kind: ScriptRootInvalid` | The `script_root` directory can't be resolved, for example because it doesn't exist. |
| `credentials_unresolved` | `error kind: UnknownScriptType` | `SCRIPT_TYPE` isn't `direct` or `powershell`. |
| `credentials_unresolved` | `error kind: PowerShellHostNotFound` | `powershell_path` isn't set, and there's no PowerShell host on `PATH`. |
| `internal` | `error kind: ScriptSpawnError` | The script isn't executable, its shebang names a missing interpreter, or `powershell_path` is wrong. |

Two other `internal` failures can happen while the script runs: `ScriptStdinWriteFailed` if writing the input fails, and `ScriptWaitFailed` if waiting for the process fails. During `rotate`, both are reported as `indeterminate`.
