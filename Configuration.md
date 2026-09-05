# Configuration

## The four sources

Every setting is resolved independently, highest source wins:

1. **Command-line option** — only for the handful of settings that have one
   (`--server`, `--drive`, `--skip-cert-check`, `--force`, `--cleanup`, `--verbose`).
2. **Environment variable** — process, user or machine scope; the tool just reads
   the variable.
3. **Registry policy** — the Group Policy path first, then the MDM PolicyManager
   path. This is the CSP/OMA-URI channel used for Intune-delivered policy.
4. **YAML file** — `C:\ProgramData\ManagedEncryption\config.yaml`.

If none of them supply a value, the built-in default applies.

Two consequences worth internalising: a machine-scoped environment variable beats
your Intune policy, and `checkin config set` only ever writes the *lowest*-priority
source, so it cannot override an environment variable or a policy value.

## Config file

Location: `C:\ProgramData\ManagedEncryption\config.yaml`, created by the installer's
postinstall script or by `checkin config set`. Keys use snake_case. Unknown keys are
ignored rather than rejected, so a typo is silent.

### `server`

| Key | Type | Default | Notes |
|---|---|---|---|
| `url` | string | none | Crypt Server base URL. Trailing `/` is trimmed. Required. |
| `verify_ssl` | bool | `true` | Set `false` to disable TLS validation. This is the YAML key that feeds `skip_cert_check`. |
| `timeout_seconds` | int | `30` | Parsed into the model but **not currently applied** — the HTTP client hard-codes a 30 s timeout. |
| `retry_attempts` | int | `3` | Parsed into the model but **not currently applied** — the checkin retry count is hard-coded to 3. |
| `auth` | map | — | See below. |

### `server.auth`

| Key | Type | Default | Notes |
|---|---|---|---|
| `api_key` | string | none | Sent as a request header on every call. |
| `api_key_header` | string | `X-API-Key` | Header name for `api_key`. |
| `use_mtls` | bool | `false` | Master switch for client-certificate auth. With this `false`, no certificate is loaded regardless of the other keys. |
| `certificate_subject` | string | none | Subject (CN) to find in the Windows certificate store. |
| `certificate_thumbprint` | string | none | Thumbprint to find in the store. Tried before subject. Spaces are stripped, case-insensitive. |
| `certificate_store_location` | string | `LocalMachine` | `LocalMachine` or `CurrentUser`. Anything else falls back to `LocalMachine`. Read from YAML only — no env var, no registry value. |
| `certificate_store_name` | string | `My` | `My`, `Root`, `TrustedPeople`, `TrustedPublisher`. Anything else falls back to `My`. Read from YAML only. |
| `pfx_path` | string | none | Path to a PKCS#12 file. |
| `pfx_password_credential` | string | none | Name of a **generic Windows Credential Manager** entry whose password is the PFX passphrase. Omit for a passphrase-less PFX. |
| `client_cert_path` | string | none | Path to a PEM certificate. Must be paired with `client_key_path`. |
| `client_key_path` | string | none | Path to the matching unencrypted PEM private key. |

### `escrow`

| Key | Type | Default | Notes |
|---|---|---|---|
| `secret_type` | string | `recovery_key` | Parsed into the model but **not currently applied** — the value sent to the server is always `recovery_key`. |
| `auto_rotate` | bool | `true` | When the server answers `rotation_required: true`, immediately run a rotation. |
| `cleanup_old_protectors` | bool | `true` | After a rotation, remove every other RecoveryPassword protector on the volume. |
| `key_escrow_interval_hours` | int | `1` | Minimum hours between escrow runs. A run inside the window exits `10` without contacting the server. `--force` bypasses it. |
| `validate_key` | bool | `true` | Read by the config layer but **no code path consumes it yet**. |
| `skip_users` | list of strings | none | Read by the config layer but **no code path consumes it yet**. |
| `post_run_command` | string | none | Read by the config layer but **no code path consumes it yet**. |

The three "not consumed yet" settings exist to mirror the Mac Crypt client's
`ValidateKey`, `SkipUsers` and `PostRunCommand` preferences. They parse and they
round-trip through every source, but nothing acts on them in this version. Do not
rely on them for enforcement.

### `logging`

| Key | Type | Default | Notes |
|---|---|---|---|
| `level` | string | `INFO` | `VERBOSE`, `DEBUG`, `INFO`/`INFORMATION`, `WARN`/`WARNING`, `ERROR`, `FATAL`. Case-insensitive. An unrecognised value silently becomes `INFO`. |
| `file_path` | string | `C:\ProgramData\ManagedEncryption\logs\crypt-escrow.log` | Full path to a log file. Only its directory and file name are used: the directory becomes the log root, and the file name is written inside a `yyyy-MM-dd` day directory under it. |
| `retained_days` | int | `30` | Days of day directories kept. Older ones are deleted whole. |

`file_path` keeps its old spelling for compatibility with existing configs and with
the installer, but the file no longer sits where the value literally points.
`C:\ProgramData\ManagedEncryption\logs\crypt-escrow.log` resolves to
`C:\ProgramData\ManagedEncryption\logs\2026-04-11\crypt-escrow.log`, with
`events.jsonl` beside it. Do not put a date in the value — the day directory already
supplies one. See [Logging](Logging).

## Worked example

A complete file using API-key auth, a two-hour escrow interval and debug logging:

```yaml
server:
  url: https://crypt.example.com
  verify_ssl: true
  timeout_seconds: 30
  retry_attempts: 3
  auth:
    api_key: REPLACE_WITH_YOUR_API_KEY
    api_key_header: X-API-Key
    use_mtls: false

escrow:
  secret_type: recovery_key
  auto_rotate: true
  cleanup_old_protectors: true
  key_escrow_interval_hours: 2
  validate_key: true
  skip_users:
    - CONTOSO\svc-imaging
  post_run_command: null

logging:
  level: DEBUG
  file_path: C:\ProgramData\ManagedEncryption\logs\crypt-escrow.log
  retained_days: 30
```

The same file with mutual TLS from the Windows certificate store instead of an API
key:

```yaml
server:
  url: https://crypt.example.com
  verify_ssl: true
  auth:
    use_mtls: true
    certificate_thumbprint: REPLACE_WITH_YOUR_THUMBPRINT
    certificate_store_location: LocalMachine
    certificate_store_name: My

escrow:
  auto_rotate: true
  cleanup_old_protectors: true
  key_escrow_interval_hours: 1

logging:
  level: INFO
  retained_days: 30
```

## Environment variables

| Variable | Maps to | Parsing |
|---|---|---|
| `CRYPT_ESCROW_SERVER_URL` | `server.url` | any non-blank string |
| `CRYPT_ESCROW_SKIP_CERT_CHECK` | inverse of `server.verify_ssl` | `bool.TryParse` — `true`/`false`; anything else is ignored, not treated as false |
| `CRYPT_ESCROW_AUTO_ROTATE` | `escrow.auto_rotate` | `bool.TryParse` |
| `CRYPT_ESCROW_CLEANUP_OLD_PROTECTORS` | `escrow.cleanup_old_protectors` | `bool.TryParse` |
| `CRYPT_KEY_ESCROW_INTERVAL` | `escrow.key_escrow_interval_hours` | `int.TryParse` |
| `CRYPT_VALIDATE_KEY` | `escrow.validate_key` | `bool.TryParse` |
| `CRYPT_SKIP_USERS` | `escrow.skip_users` | comma-separated, entries trimmed, blanks dropped |
| `CRYPT_POST_RUN_COMMAND` | `escrow.post_run_command` | any non-blank string |
| `CRYPT_API_KEY` | `server.auth.api_key` | any non-blank string |
| `CRYPT_API_KEY_HEADER` | `server.auth.api_key_header` | any non-blank string |
| `CRYPT_USE_MTLS` | `server.auth.use_mtls` | `bool.TryParse` |
| `CRYPT_CERT_SUBJECT` | `server.auth.certificate_subject` | any non-blank string |
| `CRYPT_CERT_THUMBPRINT` | `server.auth.certificate_thumbprint` | any non-blank string |
| `CRYPT_PFX_PATH` | `server.auth.pfx_path` | any non-blank string |
| `CRYPT_PFX_PASSWORD_CRED` | `server.auth.pfx_password_credential` | any non-blank string |
| `CRYPT_CLIENT_CERT_PATH` | `server.auth.client_cert_path` | any non-blank string |
| `CRYPT_CLIENT_KEY_PATH` | `server.auth.client_key_path` | any non-blank string |

There is no environment variable for the certificate store location or name, for
the log level, or for the log path.

Setting a machine-scoped variable so a `SYSTEM` scheduled task sees it:

```powershell
setx CRYPT_ESCROW_SERVER_URL "https://crypt.example.com" /M
```

## Registry policy (CSP / OMA-URI)

Two paths are read, in this order — Group Policy first, MDM PolicyManager second:

```text
HKLM\SOFTWARE\Policies\Crypt\ManagedEncryption
HKLM\SOFTWARE\Microsoft\PolicyManager\current\device\Crypt~Policy~ManagedEncryption
```

`REG_SZ`, `REG_EXPAND_SZ`, `REG_DWORD` and `REG_QWORD` are all understood. An empty
or whitespace-only string counts as unset. `REG_BINARY` and `REG_MULTI_SZ` are
ignored. Booleans accept `true`/`false` as a string or `1`/`0` as a DWORD; integers
accept either form.

| Value name | Type | Maps to |
|---|---|---|
| `ServerUrl` | `REG_SZ` | `server.url` |
| `SkipCertCheck` | `REG_SZ` / `REG_DWORD` | inverse of `server.verify_ssl` |
| `AutoRotate` | `REG_SZ` / `REG_DWORD` | `escrow.auto_rotate` |
| `CleanupOldProtectors` | `REG_SZ` / `REG_DWORD` | `escrow.cleanup_old_protectors` |
| `KeyEscrowIntervalHours` | `REG_SZ` / `REG_DWORD` | `escrow.key_escrow_interval_hours` |
| `ValidateKey` | `REG_SZ` / `REG_DWORD` | `escrow.validate_key` |
| `SkipUsers` | `REG_SZ` | `escrow.skip_users`, comma-separated |
| `PostRunCommand` | `REG_SZ` | `escrow.post_run_command` |
| `ApiKey` | `REG_SZ` | `server.auth.api_key` |
| `ApiKeyHeader` | `REG_SZ` | `server.auth.api_key_header` |
| `UseMtls` | `REG_SZ` / `REG_DWORD` | `server.auth.use_mtls` |
| `CertificateSubject` | `REG_SZ` | `server.auth.certificate_subject` |
| `CertificateThumbprint` | `REG_SZ` | `server.auth.certificate_thumbprint` |
| `PfxPath` | `REG_SZ` | `server.auth.pfx_path` |
| `PfxPasswordCredential` | `REG_SZ` | `server.auth.pfx_password_credential` |
| `ClientCertPath` | `REG_SZ` | `server.auth.client_cert_path` |
| `ClientKeyPath` | `REG_SZ` | `server.auth.client_key_path` |

There is deliberately **no** registry value for the PFX passphrase itself. It comes
only from Credential Manager.

An Intune Custom OMA-URI setting for the server URL:

| Field | Value |
|---|---|
| OMA-URI | `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Crypt/ManagedEncryption/ServerUrl` |
| Data type | String |
| Value | `https://crypt.example.com` |

The same settings via a PowerShell platform script, running in system context:

```powershell
$key = 'HKLM:\SOFTWARE\Policies\Crypt\ManagedEncryption'
New-Item -Path $key -Force | Out-Null
New-ItemProperty -Path $key -Name 'ServerUrl' -Value 'https://crypt.example.com' -PropertyType String -Force | Out-Null
New-ItemProperty -Path $key -Name 'AutoRotate' -Value 1 -PropertyType DWord -Force | Out-Null
New-ItemProperty -Path $key -Name 'KeyEscrowIntervalHours' -Value 1 -PropertyType DWord -Force | Out-Null
```

Read back what policy is actually in place:

```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Crypt\ManagedEncryption'
```

## Authentication

Three client-certificate strategies exist, tried in this order and stopping at the
first that yields a certificate. They only run at all when `use_mtls` is true.

| Order | Strategy | Configured by | Key protection |
|---|---|---|---|
| 1 | Windows certificate store | `certificate_thumbprint`, else `certificate_subject` | DPAPI; can be marked non-exportable at import |
| 2 | PFX file + Credential Manager passphrase | `pfx_path` + `pfx_password_credential` | Encrypted at rest; passphrase DPAPI-protected |
| 3 | PEM cert + PEM key | `client_cert_path` + `client_key_path` | **Plaintext key on disk**, filesystem ACLs only |

Strategy 1 short-circuits when neither thumbprint nor subject is set, so a file-based
deployment does not pay for a store lookup or produce misleading warnings. When
matching by subject, only certificates that have a private key are considered and the
one with the latest expiry wins; when matching by thumbprint, expiry is not checked.

Provision the PFX passphrase into Credential Manager once, as the account the tool
runs under:

```cmd
cmdkey /generic:CryptPfxPassword /user:cryptescrow /pass:<pfx-passphrase>
```

Then reference the target name:

```yaml
server:
  auth:
    use_mtls: true
    pfx_path: C:\ProgramData\ManagedEncryption\client.pfx
    pfx_password_credential: CryptPfxPassword
```

If you must use PEM, lock the key file down:

```cmd
icacls C:\ProgramData\ManagedEncryption\client.key /inheritance:r /grant:r SYSTEM:R
```

Credential Manager entries are per-user. A task running as `SYSTEM` reads
`SYSTEM`'s credential store, so the entry must have been created in that context —
see [Troubleshooting](Troubleshooting#mtls-and-certificates).

## `checkin config set`

`config set` writes the YAML file, and it understands exactly five keys:

| Key | Value parsing |
|---|---|
| `server.url` | string, stored as-is |
| `server.verify_ssl` | `bool.Parse` — must be `true` or `false` |
| `server.timeout_seconds` | `int.Parse` |
| `escrow.auto_rotate` | `bool.Parse` |
| `escrow.cleanup_old_protectors` | `bool.Parse` |

Anything else raises `Unknown configuration key: <key>`, which is caught, logged and
printed — the process still exits 0. `escrow.key_escrow_interval_hours` and every
`server.auth.*` key are **not** settable this way; edit the YAML, or use an
environment variable or policy.

Rewriting the file also normalises it: comments are lost, and every property of the
model is serialised with its current value, so the file after a `config set` is
longer than the one you hand-wrote.

## TLS validation key trap

`skip_cert_check` is a CLI flag, an environment variable and a registry value — but
it is **not** a YAML key. In YAML, the setting is `server.verify_ssl`, and the tool
treats "skip the check" as `verify_ssl == false`.

The starter config written by the installer's postinstall script emits
`server.skip_cert_check: false`, which the YAML model has no property for. It is
harmlessly ignored, and because `verify_ssl` defaults to `true`, the effective
behaviour is still "validate the certificate" — the right outcome, by accident. If
you actually need to disable validation from YAML, write `verify_ssl: false`.

Disabling TLS validation is a lab-only setting. See
[Security Model](Security-Model).
