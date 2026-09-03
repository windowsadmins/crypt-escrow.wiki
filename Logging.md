# Logging

## Location

Default: `C:\ProgramData\ManagedEncryption\logs\crypt-escrow.log`

Override with `logging.file_path` in `config.yaml`. There is no environment variable
or registry value for the log path. The parent directory is created at startup if it
does not exist.

The base filename is static on purpose. An earlier version put the date in the
filename, which Serilog then appended *its own* date to — producing names like
`CryptEscrow_2026030220260302.log` and, worse, giving every day a different base
name, so the retention limit only ever saw a set of one file and deleted nothing.
One machine accumulated 179 daily files against a limit of 30. If you set
`file_path`, do not put a date in it.

## Rolling and retention

| Property | Value |
|---|---|
| Roll interval | Daily |
| Rolled name | The configured name with the date inserted by Serilog |
| Files kept | `logging.retained_days`, default `30` |
| Sharing | `shared: true`, so concurrent runs can write the same file |

## Levels

`logging.level` in `config.yaml`, case-insensitive, whitespace trimmed:

| Configured value | Effective level |
|---|---|
| `VERBOSE` | Verbose |
| `DEBUG` | Debug |
| `INFO`, `INFORMATION` | Information |
| `WARN`, `WARNING` | Warning |
| `ERROR` | Error |
| `FATAL` | Fatal |
| anything else, or unset | Information |

An unrecognised value falls back to Information rather than silencing the log. That
is deliberate: a typo in the level should not make a machine stop reporting.

`-v` / `--verbose` on any command lowers the level to Debug for that run, for both
the console and the file. It never *raises* it — a config already at Debug or
Verbose is left where it is. The flag is detected by scanning raw arguments before
the parser runs, so it applies to startup output too.

```powershell
checkin escrow --verbose
```

## Format

Two sinks with different templates.

Console:

```text
[HH:mm:ss] [INF] message
```

File:

```text
[yyyy-MM-dd HH:mm:ss] LEVEL message
```

Timestamps are local time. File level names come from a small enricher that pads
them to a fixed width, giving `DEBUG`, `INFO `, `WARN `, `ERROR`.

## Startup sequence

The logger is built twice. First, console-only at Information (or Debug with `-v`),
before the config file is read — so a failure to load or parse `config.yaml` is
still visible. Then the config's logging section is applied and the rolling file
sink is added.

Consequence: the very first moments of a run, including a "failed to load config"
warning, appear on the console but may not reach the file.

## What a successful escrow looks like

At the default Information level, a first escrow on a machine:

```text
[2026-04-11 08:00:01] INFO  Starting BitLocker key escrow to https://crypt.example.com
[2026-04-11 08:00:03] INFO  Device: EXAMPLE0001 (WKS-EXAMPLE-01), User: CONTOSO\jdoe
[2026-04-11 08:00:03] INFO  Sending key to Crypt Server: https://crypt.example.com/checkin/
[2026-04-11 08:00:04] INFO  Key escrowed successfully
```

Exit code `0`. Note there is no line containing the recovery password — it is never
logged at any level.

A subsequent run inside the interval window:

```text
[2026-04-11 08:30:00] INFO  Starting BitLocker key escrow to https://crypt.example.com
[2026-04-11 08:30:01] INFO  Escrow interval not elapsed. Last escrow: 04/11/2026 08:00:04 +00:00, Next escrow: 04/11/2026 09:00:04 +00:00
```

Exit code `10`. Healthy.

A run where the marker matches and the server confirms:

```text
[2026-04-11 09:00:00] INFO  Starting BitLocker key escrow to https://crypt.example.com
[2026-04-11 09:00:02] INFO  Key already escrowed and verified on server (protector: {00000000-0000-0000-0000-000000000000})
```

Exit code `10`. Also healthy.

## What a rotation looks like

Triggered by the server, with auto-rotate and cleanup on:

```text
[2026-04-11 10:00:04] INFO  Key escrowed successfully
[2026-04-11 10:00:04] WARN  Server requested key rotation
[2026-04-11 10:00:04] INFO  Auto-rotating key...
[2026-04-11 10:00:05] INFO  Starting key rotation on C:
[2026-04-11 10:00:06] INFO  Current protector: {00000000-0000-0000-0000-000000000000}
[2026-04-11 10:00:06] INFO  Creating new recovery password protector on C:
[2026-04-11 10:00:09] INFO  Created protector: {11111111-1111-1111-1111-111111111111}
[2026-04-11 10:00:09] INFO  Created new protector: {11111111-1111-1111-1111-111111111111}
[2026-04-11 10:00:10] INFO  Sending key to Crypt Server: https://crypt.example.com/checkin/
[2026-04-11 10:00:11] INFO  New key escrowed successfully
[2026-04-11 10:00:12] INFO  Removing protector {00000000-0000-0000-0000-000000000000} from C:
[2026-04-11 10:00:13] INFO  Removed protector {00000000-0000-0000-0000-000000000000}
[2026-04-11 10:00:13] INFO  Removed 1 old protector(s)
[2026-04-11 10:00:13] INFO  Key rotation completed successfully
```

`Server requested key rotation` is logged at Warning rather than Information, so it
stands out even in a Warning-level log. It is not an error.

## What failures look like

Not elevated — exit `6`:

```text
[2026-04-11 08:00:01] ERROR Administrator privileges required to access BitLocker. Please run as administrator.
```

No server URL — exit `4`:

```text
[2026-04-11 08:00:01] ERROR No server URL configured. Use --server, config file, or CRYPT_ESCROW_SERVER_URL environment variable.
```

BitLocker not enabled — exit `1`:

```text
[2026-04-11 08:00:03] WARN  BitLocker is not enabled on C:
```

Encrypted, but no recovery password protector — exit `2`:

```text
[2026-04-11 08:00:03] ERROR No recovery password protector found on C:
```

Server unreachable — three attempts, then exit `3`:

```text
[2026-04-11 08:00:35] WARN  Checkin attempt 1 failed: No such host is known. (crypt.example.com:443)
[2026-04-11 08:01:10] WARN  Checkin attempt 2 failed: No such host is known. (crypt.example.com:443)
[2026-04-11 08:01:50] WARN  Checkin attempt 3 failed: No such host is known. (crypt.example.com:443)
[2026-04-11 08:01:50] ERROR All checkin attempts failed
[2026-04-11 08:01:50] ERROR Failed to escrow key to Crypt Server
```

Rejected by the server — exit `7`, no retries:

```text
[2026-04-11 08:00:04] ERROR Authentication failed (401): <server response body>
[2026-04-11 08:00:04] ERROR Authentication error: API key required. Add 'auth.api_key' to config.yaml or set CRYPT_API_KEY environment variable.
```

Certificate validation switched off — worth alerting on:

```text
[2026-04-11 08:00:01] WARN  TLS certificate validation disabled
```

mTLS on but no usable certificate:

```text
[2026-04-11 08:00:01] WARN  mTLS enabled but no valid certificate found
```

Rotation could not create a protector — exit `5`:

```text
[2026-04-11 10:00:09] ERROR Failed to create new recovery protector
```

## Useful Debug lines

At Debug you additionally get the config source of each policy value, the BitLocker
volume summary, the verify URL, the resolved serial and its source, retry delays,
and the raw server response body:

```text
[2026-04-11 08:00:02] DEBUG Found registry value ServerUrl from GP
[2026-04-11 08:00:03] DEBUG Device serial (ComputerSystemProduct): EXAMPLE0001
[2026-04-11 08:00:03] DEBUG BitLocker status: FullyEncrypted, Protectors: 1
[2026-04-11 08:00:03] DEBUG API key authentication configured with header: X-API-Key
[2026-04-11 08:00:04] DEBUG Server response: {"serial":"EXAMPLE0001","rotation_required":false}
```

`Found registry value <name> from GP` / `from MDM` is the fastest way to prove which
policy path a setting actually came from.

The server response body is logged, and it contains no key material. The request
body is never logged.

## Reading the log

Tail the live file:

```powershell
Get-Content 'C:\ProgramData\ManagedEncryption\logs\crypt-escrow.log' -Tail 50 -Wait
```

Find every escrow success in the retained set:

```powershell
Select-String -Path 'C:\ProgramData\ManagedEncryption\logs\*.log' -Pattern 'Key escrowed successfully'
```

Find machines that have TLS validation disabled:

```powershell
Select-String -Path 'C:\ProgramData\ManagedEncryption\logs\*.log' -Pattern 'TLS certificate validation disabled'
```

An environment variable named `CRYPT_LOG_LEVEL` appears in an older deployment note
in the repo. It is not read by this tool. Use `logging.level` or `--verbose`.
