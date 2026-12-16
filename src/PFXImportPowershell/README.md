# Intune PFX Import PowerShell module

Use this module to import RSA or ECC PFX certificates into Intune. Version 3
runs on Windows PowerShell 5.1 and PowerShell 7 without a module build. It adds
ECC support, Entra app onboarding, and runtime authentication settings without
requiring changes to the module manifest. See
[Version 2 compatibility](#version-2-compatibility) before migrating scripts.

## Requirements

- Windows PowerShell 5.1 with .NET Framework 4.7.2, or PowerShell 7 on Windows.
- An Entra application with `DeviceManagementConfiguration.ReadWrite.All`,
  `User.Read.All`, and, for delegated authentication, `User.Read`, with admin
  consent for those Graph permissions.
- A Windows CNG provider and machine key accessible to the Intune Certificate
  Connector. Run key creation and import from an elevated PowerShell session.

## Install

From `src\PFXImportPowershell`:

```powershell
Import-Module .\PFXImportPS\IntunePfxImport.psd1
```

The separate [on-premises validation tools](OnPremValidation/README.md) are
optional and are not module dependencies.

## Quick start

### Option 1: Configure the Entra application with the cmdlet

```powershell
Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Applications `
    -Scope CurrentUser

Import-Module .\PFXImportPS\IntunePfxImport.psd1

$setup = Initialize-IntunePfxImportApplication `
    -DisplayName 'Intune PFX Import' `
    -TenantId '<tenant-id>' `
    -AuthenticationMode PublicClient `
    -ConnectGraph

Start-Process $setup.AdminConsentUri
# Grant admin consent before continuing.

Set-IntuneAuthenticationToken -Setup $setup
```

The cmdlet configures the application and service principal but does not
grant consent. See [Entra application onboarding](#entra-application-onboarding)
for app selection, validation, and unattended setup.

### Option 2: Configure the Entra application manually

1. Follow [Quickstart: Register an application with the Microsoft identity
   platform](https://learn.microsoft.com/entra/identity-platform/quickstart-register-app)
   and create a single-tenant application.
2. For interactive browser authentication, add the **Mobile and desktop
   applications** platform and enable public-client flows. Register
   `https://login.microsoftonline.com/common/oauth2/nativeclient` for legacy
   Windows PowerShell browser sign-in and `http://localhost` for PowerShell 7
   browser sign-in. Register both if you use both editions.
3. Add delegated Microsoft Graph permissions
   `DeviceManagementConfiguration.ReadWrite.All`, `User.Read.All`, and
   `User.Read`.
4. Grant tenant-wide admin consent.
5. Record the application (client) ID and directory (tenant) ID, then
   authenticate:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
Import-Module .\PFXImportPS\IntunePfxImport.psd1

Set-IntuneAuthenticationToken `
    -ClientId '<application-client-id>' `
    -TenantId '<tenant-id>' `
    -AdminUserName 'admin@contoso.com'
```

For unattended authentication, configure
`DeviceManagementConfiguration.ReadWrite.All` and `User.Read.All` as
**application** permissions, grant admin consent, and create a client secret.
Pass the secret at runtime instead of storing it in the module manifest:

```powershell
$clientSecret = Read-Host 'Application client secret' -AsSecureString
Set-IntuneAuthenticationToken `
    -ClientId '<application-client-id>' `
    -TenantId '<tenant-id>' `
    -ClientSecret $clientSecret
```

### Create and import the PFX record

After signing in, create a machine CNG key for the connector to decrypt the
PFX password. The key is separate from the private key inside the PFX.

`-UPN` is required. It identifies the certificate recipient in the signed-in
tenant, not the operator. The cmdlet does not infer it from the PFX. To check
the recipient before importing, run `Get-IntuneUserId -UPN user@contoso.com`.

```powershell
Add-IntuneKspKey `
    -ProviderName 'Microsoft Software Key Storage Provider' `
    -KeyName 'PfxImportKey' `
    -ConnectorServiceAccount 'CONTOSO\IntuneConnector'

$pfxPassword = Read-Host 'PFX password' -AsSecureString
$record = New-IntuneUserPfxCertificate `
    -PathToPfxFile .\user.pfx `
    -PfxPassword $pfxPassword `
    -UPN user@contoso.com `
    -ProviderName 'Microsoft Software Key Storage Provider' `
    -KeyName 'PfxImportKey' `
    -IntendedPurpose smimeEncryption

Import-IntuneUserPfxCertificate -CertificateList $record
Get-IntuneUserPfxCertificate -UserList user@contoso.com
```

Run `Remove-IntuneAuthenticationToken` when finished.

## Entra application onboarding

Onboarding uses `Microsoft.Graph.Authentication` and
`Microsoft.Graph.Applications` with `Application.ReadWrite.All` and
`Application.Read.All`. `-ConnectGraph` signs in if no Graph SDK connection
exists. If you supply `-TenantId`, the connection must match it.

The cmdlet reuses one exact display-name match or creates a single-tenant
application. If multiple apps match, use `-ExistingApplicationId`. For
unattended setup, use `-AuthenticationMode ClientSecret -CreateClientSecret`.
The new secret is returned once in `$setup.ClientSecret`.

For application permissions, a Privileged Role Administrator or Global
Administrator must grant tenant-wide consent at `$setup.AdminConsentUri`.

`-ValidateOnly` reports missing permissions, public-client configuration, and
service-principal creation without changing the tenant:

```powershell
Initialize-IntunePfxImportApplication `
    -ExistingApplicationId '<application-client-id>' `
    -AuthenticationMode Both `
    -ValidateOnly
```

For GCC High, use the matching endpoints during onboarding and authentication:

```powershell
$setup = Initialize-IntunePfxImportApplication `
    -AuthenticationMode Both `
    -AuthUri 'login.microsoftonline.us' `
    -GraphUri 'https://graph.microsoft.us' `
    -ConnectGraph

Set-IntuneAuthenticationToken -Setup $setup
```

## Authentication options

Pass `-Setup` from onboarding or supply the app settings directly.

| Mode | How to use it |
| --- | --- |
| Browser (default for delegated sign-in) | Install `Microsoft.Graph.Authentication` in the PowerShell edition you use. The module loads its prebuilt MSAL library but does not reuse the Graph SDK session. `-AdminUserName` is a login hint, not an account restriction. |
| Device code | Pass `-UseDeviceCode` if your tenant permits it. MSAL is not required. `-AdminUserName` is a reminder only. Sign in again when the token expires. |
| Client secret | Pass `-ClientSecret` as a `SecureString` or use a setup object that contains a secret. Tokens renew automatically. |
| Legacy username/password | Requires MSAL. Pass `-AdminUserName` and `-AdminPassword`. This flow does not support MFA. |

On PowerShell 7, browser sign-in requires a registered loopback redirect URI,
normally `http://localhost`. Windows PowerShell 5.1 can use the legacy
native-client URI. Onboarding registers both by default; rerun it for an
existing app to add the missing redirect.

Version 2 manifest `PrivateData` keys remain as a migration fallback:
`ClientId`, `ClientSecret`, `TenantId`, `AuthURI`, `GraphURI`,
`SchemaVersion`, and `RedirectURI`. Existing scripts can still call
`Set-IntuneAuthenticationToken -AdminUserName ...` or, when all application
credentials are configured, `Set-IntuneAuthenticationToken` with no arguments.
Do not store new secrets in the manifest--use `-Setup` or command-line
`SecureString` input.

Tokens are cached only in the current module session. MSAL renews tokens
silently when Entra allows it. If Entra requires interaction, call
`Set-IntuneAuthenticationToken` again; Graph cmdlets do not open the browser.
An explicit client-secret or password sign-in validates the supplied credential
again. Use `Remove-IntuneAuthenticationToken` to clear the session.

## CNG encryption key

Create the machine key once on the encryption computer, as shown in the quick
start. `Microsoft Software Key Storage Provider` is suitable for testing.

The software-provider ACL grants built-in Administrators full control and
Server Operators read access, matching Version 2. Supply
`-ConnectorServiceAccount` to explicitly grant the Certificate Connector
account read access, including `NT AUTHORITY\SYSTEM` if needed.

Provider and key values supplied to `New-IntuneUserPfxCertificate` are remembered
for later calls in the same module session, matching Version 2 behavior.

For encryption on a different computer, export the public key:

```powershell
Export-IntunePublicKey `
    -ProviderName 'Microsoft Software Key Storage Provider' `
    -KeyName 'PfxImportKey' `
    -FilePath .\PfxImportKey.pem `
    -FileFormat Pem

$record = New-IntuneUserPfxCertificate `
    -PathToPfxFile .\user.pfx `
    -PfxPassword $pfxPassword `
    -UPN user@contoso.com `
    -KeyFilePath .\PfxImportKey.pem
```

PEM content is detected regardless of file extension. Public CNG blobs use
`RSAPUBLICBLOB`. Private-key migration retains the Version 2
`RSAFULLPRIVATEBLOB` format. Treat exported private-key files as secrets.

## Create, import, verify, and remove

The module loads PFX data with `EphemeralKeySet` by default. If an existing
workflow requires Version 2 key storage, pass `-UseLegacyKeyStorage` to
`New-IntuneUserPfxCertificate`. It uses `DefaultKeySet` for file and Base64
inputs and may write the private key to disk.

Use ASCII-only PFX passwords; the connector decodes them as ASCII. The local
`KeyAlgorithm` property (`rsa`, `ecc`, or `unknown`) is not sent to Graph.

Version 2 purpose numbers remain accepted:

| Value | Purpose |
| --- | --- |
| `0` | `unassigned` |
| `1` | `smimeEncryption` |
| `2` | `smimeSigning` |
| `4` | `vpn` |
| `8` | `wifi` |

`-PaddingScheme None` (or `0`) remains a compatibility alias for `OaepSha512`.
Version 2 numeric padding values `3`, `4`, and `5` select `OaepSha256`,
`OaepSha384`, and `OaepSha512`, respectively. Obsolete padding values `1`
(`Pkcs1`) and `2` (`OaepSha1`) remain unsupported for encryption.

Verify an import by UPN and thumbprint:

```powershell
$persisted = Get-IntuneUserPfxCertificate -UserThumbprintList @{
    User = $record.UserPrincipalName
    Thumbprint = $record.Thumbprint
}
```

Graph redacts the PFX blob (`AA==` in Base64) and password (empty). Verify the
UPN, thumbprint, purpose, and dates instead.

Removal accepts either the Version 2 directory user ID or a UPN in each
`UserThumbprintList.User` value:

```powershell
Remove-IntuneUserPfxCertificate -UserThumbprintList @{
    User = $record.UserPrincipalName
    Thumbprint = $record.Thumbprint
}
```

Import and removal continue to later records after an item failure. Use
`-ErrorAction Stop` when the caller needs fail-fast behavior. State-changing
commands support `-WhatIf` and `-Confirm`.

Relative paths resolve from the caller's current PowerShell location.

## Version 2 compatibility

Version 3 preserves:

- All 12 shipped Version 2 command names.
- Existing positional indexes and pipeline input.
- Existing parameter-set names for list and removal operations.
- Existing CNG key formats, with public-key export values `CngBlob` (`0`)
  and `Pem` (`1`).
- Intended-purpose and supported padding numbers.
- Manifest-based authentication as a deprecated migration fallback.
- The `Microsoft.Management.Services.Api.UserPFXCertificate`,
  `UserPfxIntendedPurpose`, and `UserPfxPaddingScheme` public CLR types.
- The `Microsoft.Management.Powershell.PFXImport.Cmdlets.UserThumbprint`
  struct for typed list/removal filters.
- PascalCase PFX properties, Graph paths, and update behavior.

### Breaking change: sovereign-cloud manifest

Replace `IntunePfxImport-gov-cloud.psd1` with `IntunePfxImport.psd1` and pass
the government-cloud endpoints explicitly:

```powershell
Import-Module .\IntunePfxImport.psd1
Set-IntuneAuthenticationToken `
    -ClientId '<application-client-id>' `
    -TenantId '<tenant-id>' `
    -AuthUri 'login.microsoftonline.us' `
    -GraphUri 'https://graph.microsoft.us'
```

Omitting the endpoint overrides uses the commercial-cloud defaults.
Existing manifest-based configurations must migrate their `PrivateData`
values into `IntunePfxImport.psd1`, including `AuthURI` and `GraphURI`.

## Non-production E2E sample

`Examples\Test-IntunePfxImportE2E.ps1` demonstrates the full workflow against a
live tenant. It generates an RSA 2048 certificate by default:

```powershell
. .\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com
```

Initial onboarding replaces any existing Graph SDK connection with a
process-scoped sign-in, then signs in separately to the Intune app. Use
`-TenantId` to pin the tenant. Dot-source the sample to retain `$setup`, then
reuse it to skip onboarding and sign in only to the Intune app:

```powershell
. .\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -Setup $setup
```

If `$setup` is unavailable, pass `-ApplicationId` with the app client ID
printed by onboarding. Without `-TenantId`, this mode looks up the tenant GUID
using the target UPN's domain.

The certificate defaults to `CN=<TargetUpn>` and expires in seven days.
Override the subject with `-CertificateSubject` without changing the target
user. Use `-CertificateNotAfter` with a future timestamp and explicit time zone
to override expiry. Use `-IntendedPurpose` to change the default of
`smimeEncryption`.

Select the certificate algorithm and its algorithm-specific settings as needed:

```powershell
# RSA supports 2048, 3072, and 4096-bit keys.
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -Algorithm rsa `
    -KeySize 4096

# ECC supports the nistP256, nistP384, and nistP521 curves.
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -Algorithm ecc `
    -Curve nistP384
```

### Compare PFX packaging across platforms

The runtime chooses the default export profile. For compatibility testing,
`-PfxExportProfile` accepts `Pbes2Aes256Sha256` (AES-256-CBC, PBKDF2-HMAC-SHA256,
and SHA-256 PKCS#12 MAC) or `Pkcs12TripleDesSha1` (legacy diagnosis only).
Both profiles set matching `localKeyId` attributes to link the certificate and
private key. The cipher alone does not establish macOS profile-import
compatibility.

To compare direct Mac/iOS import with Intune delivery, retain the **same PFX
bytes submitted to Intune**, not a second export of the certificate:

```powershell
$password = Read-Host 'PFX password' -AsSecureString
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -Setup $setup `
    -PfxExportProfile Pbes2Aes256Sha256 `
    -CertificateNotAfter '2027-01-01T00:00:00Z' `
    -PfxOutputPath .\repro.pfx `
    -PfxPassword $password
```

`-PfxOutputPath` requires an existing directory and never overwrites a file.
The copy remains even if import fails. Without `-PfxPassword`, specifying an
output path prompts for a password; with neither option, the script generates
one. Compare the printed SHA-256 PFX hash with a separately hashed device
payload, not the certificate thumbprint. Keep the PFX and password secure and
separate, and delete the copy after testing.

### What the sample leaves behind

Run only in a non-production tenant from elevated PowerShell 7. Use
`-ConnectorServiceAccount` if the connector runs under a separate account.
The sample can install Graph modules and create an Entra app. It disconnects
its Graph SDK session and deletes its temporary PFX. After submission, the
Entra app, machine key, Intune record, and module auth context remain. Wait for
the connector to finish before removing the record and key. If the run fails
before submission, the script removes any machine key it created.

## Tests

```powershell
Invoke-Pester .\Tests\IntunePfxImport.Tests.ps1 -Output Detailed
```
