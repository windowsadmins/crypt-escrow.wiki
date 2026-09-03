# Installation

## Requirements

| | |
|---|---|
| OS | Windows 10, Windows 11, Windows Server 2016 or later |
| Architecture | x64 and ARM64 (native binaries for both) |
| .NET runtime | None. The binary is published `--self-contained` with `PublishSingleFile` |
| Privilege | Administrator / `SYSTEM` for `escrow`, `rotate` and `register-task` |
| Drive state | BitLocker enabled on the target volume with a **RecoveryPassword** protector |
| Network | HTTPS to the Crypt Server |

`verify` and `config show` do not require elevation; every other command does. See
[Security Model](Security-Model) for why.

## What the release contains

Each tag build (`v*`) publishes, per architecture:

| Artifact | Contents |
|---|---|
| `Crypt-x64-<version>.msi`, `Crypt-arm64-<version>.msi` | Machine-wide installer |
| `Crypt-x64-<version>.nupkg`, `Crypt-arm64-<version>.nupkg` | NuGet-format package of the same payload |
| `checkin-x64.zip`, `checkin-arm64.zip` | Just the `checkin.exe` binary |

**Release artifacts are unsigned.** The GitHub Actions release job builds on a
hosted runner with no code-signing certificate, and the release notes say so
explicitly. Sign them with your own certificate before fleet distribution — see
[Development](Development#signing) for the `signtool` invocation the release notes
embed, and note that binaries must be signed *before* they are packaged into the
MSI if you want both signed.

There is no winget manifest and no Chocolatey listing in this repo.

## Install: MSI

The MSI installs per-machine into `C:\Program Files\Crypt\`, appends that directory
to the system `PATH`, and runs `checkin.exe register-task --frequency hourly` as a
deferred custom action on first install (`Return="ignore"`, so a failure there does
not fail the install).

```powershell
msiexec /i Crypt-x64-<version>.msi /qn /norestart
```

The package carries a fixed `UpgradeCode` and a `MajorUpgrade` element, so
installing a newer MSI over an older one upgrades in place. Installing an *older*
version over a newer one is blocked with "A newer version of Crypt is already
installed."

## Install: zip

Unpack `checkin-<arch>.zip` and drop `checkin.exe` wherever you keep tools. Nothing
else is needed to run it, but you then own the pieces the MSI would have done for
you:

- adding the directory to `PATH`
- creating `C:\ProgramData\ManagedEncryption\` and its `logs\` subdirectory
  (the tool creates the log directory itself on first run)
- registering the scheduled task — see [Scheduling](Scheduling)

## Install: management system package

The repo ships packaging inputs for a Cimian-style `.pkg` under `build/pkg/`
(`build-info.yaml`, `preinstall.ps1`, `postinstall.ps1`) plus example package
manifests under `deploy/`. The install location is `C:\Program Files\Crypt`.

The bundled `preinstall.ps1` checks for a TPM (informational only — it does not
block install) and unregisters any existing scheduled task whose name matches
`Crypt*`.

The bundled `postinstall.ps1`:

- appends `C:\Program Files\Crypt` to the machine `PATH`
- creates `C:\ProgramData\ManagedEncryption\` and `...\logs\`
- if the machine-scoped environment variable `CRYPT_ESCROW_SERVER_URL` is set **and**
  no `config.yaml` exists yet, writes a starter `config.yaml`
- registers the hourly scheduled task

One caveat on that generated starter config: it writes a `server.skip_cert_check`
key, which the YAML model does not have. The YAML key that controls TLS validation
is `server.verify_ssl`. See [Configuration](Configuration#tls-validation-key-trap).

## Verify the install

```powershell
checkin --help
```

```powershell
checkin config show
```

`config show` prints the resolved config file path, whether that file exists, the
effective server URL, `skip_cert_check`, `auto_rotate` and `cleanup_old_protectors`,
any set `CRYPT_ESCROW_*` environment variables, and the last escrowed protector GUID
if one has been recorded.

To confirm the scheduled task exists:

```powershell
Get-ScheduledTask -TaskName "CryptEscrow - BitLocker Key Sync"
```

To confirm the volume actually has something to escrow:

```powershell
(Get-BitLockerVolume -MountPoint C:).KeyProtector | Where-Object KeyProtectorType -eq 'RecoveryPassword'
```

If that returns nothing, `checkin escrow` will exit `2`.

## Uninstall

```powershell
msiexec /x Crypt-x64-<version>.msi /qn /norestart
```

Uninstalling removes the binary and the `PATH` entry. It does **not** remove:

- the scheduled task `CryptEscrow - BitLocker Key Sync`
- `C:\ProgramData\ManagedEncryption\` — config, escrow marker, timestamp, logs

Remove those yourself if you want a clean machine:

```powershell
Unregister-ScheduledTask -TaskName "CryptEscrow - BitLocker Key Sync" -Confirm:$false
```

```powershell
Remove-Item -Recurse -Force 'C:\ProgramData\ManagedEncryption'
```

Uninstalling does not touch BitLocker. Recovery protectors created by `rotate` stay
on the volume, and keys already escrowed stay on the server.

## Build from source

See [Development](Development). Short version, with the .NET 10 SDK installed:

```powershell
.\build.ps1 -NoSign -Runtime win-x64
```
