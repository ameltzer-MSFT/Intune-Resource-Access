# Intune PFX Import PowerShell module

Version 3.0 ports the shipped Version 2 compiled cmdlets to a PowerShell script
module. Existing command names and common invocation patterns remain available.
Version 3 adds PowerShell 7 support, ECC certificate handling, command-line
configuration, and Entra application onboarding.

`EncryptionUtilities` remains only for `OnPremValidation`; it is not a module
dependency.

## What's new in Version 3.0

Version 3.0 replaces the shipped Version 2 compiled module with a pure
PowerShell script module.

- **No module build required** -- import `IntunePfxImport.psd1` directly from
  `PFXImportPS`.
- **PowerShell 7 support** -- the module continues to support Windows
  PowerShell 5.1 and now also runs in PowerShell 7 on Windows.
- **Automated Entra application onboarding** --
  `Initialize-IntunePfxImportApplication` creates, validates, or updates the
  tenant-specific application registration and returns settings that can be
  passed directly to `Set-IntuneAuthenticationToken`.
- **Command-line authentication configuration** -- client IDs, tenant IDs,
  client secrets, cloud endpoints, and setup objects can be supplied at
  runtime. Editing `IntunePfxImport.psd1` is no longer required.
- **ECC PFX support** -- `New-IntuneUserPfxCertificate` accepts RSA and ECC PFX
  certificates while continuing to use the connector's RSA CNG key to encrypt
  the PFX password.
- **Safer certificate handling** -- PFX files are loaded with
  `EphemeralKeySet` and are not installed into a certificate store.
- **Sovereign cloud configuration** -- authentication and Graph endpoints can
  be selected at runtime, including GCC High.
- **Operational reliability** -- Graph paging, bounded retry behavior,
  per-record batch continuation, path handling, diagnostics, and
  `-WhatIf`/`-Confirm` support are improved.
- **Non-production E2E example** --
  `Examples\Test-IntunePfxImportE2E.ps1` demonstrates app setup, authentication,
  key creation, PFX generation, and import verification.

All 12 shipped Version 2 command names remain available. Common positional
arguments, pipeline input, parameter-set names, intended-purpose numbers, CNG
key formats, manifest authentication fallback, output property names, and
public PFX certificate CLR types are preserved. See
[Version 2 compatibility](#version-2-compatibility) for details.

## Requirements

- Windows PowerShell 5.1 with .NET Framework 4.7.2, or PowerShell 7 on Windows.
- An Entra application with `DeviceManagementConfiguration.ReadWrite.All`,
  `User.Read.All`, and, for delegated authentication, `User.Read`.
- Admin consent for the required Graph permissions.
- A Windows CNG provider and machine key accessible to the Intune Certificate
  Connector. `Microsoft Software Key Storage Provider` is suitable for testing.

CNG key operations are Windows-only. Run key creation and import from an
elevated PowerShell session.

## Install

The PowerShell module does not need to be built. Download or clone the
repository, then import the module manifest directly:

```powershell
Import-Module .\PFXImportPS\IntunePfxImport.psd1
```

The retained compiled projects are only used to test an on-premises connector's
ability to access the encryption key. Most administrators do not need them. See
[On-premises validation](OnPremValidation/README.md) if you need to build and
run those optional tools.

## Quick start

Choose either automated or manual Entra application configuration. Both paths
use the same Version 3 cmdlets for authentication and PFX import.

### Option 1: Configure the Entra application with the cmdlet

This is the quickest path for a new tenant-specific application:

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
# An authorized tenant administrator must review and grant admin consent.

Set-IntuneAuthenticationToken -Setup $setup
```

`Initialize-IntunePfxImportApplication`:

- Connects to Microsoft Graph with `Application.ReadWrite.All` and
  `Application.Read.All` when `-ConnectGraph` is specified and no Graph SDK
  connection exists.
- Validates that the Graph SDK context matches `-TenantId` when one is supplied.
- Reuses one exact display-name match or creates a single-tenant application.
- Configures the required Microsoft Graph permissions for the selected
  authentication mode. For public clients it registers the legacy native-client
  and `http://localhost` redirect URIs by default.
- Creates the application's service principal when it does not exist.
- Returns a setup object containing the client ID, tenant ID, cloud endpoints,
  authentication settings, and admin-consent URL.

The cmdlet does not grant admin consent. An authorized administrator must open
`$setup.AdminConsentUri` and approve the requested permissions. `$setup` can
then be passed directly to `Set-IntuneAuthenticationToken`; do not unpack it
into separate arguments.

Use `-ExistingApplicationId` to update a specific registration,
`-ValidateOnly` to report required changes without modifying the tenant, or
`-AuthenticationMode ClientSecret -CreateClientSecret` for unattended
authentication. A newly created secret is returned once in
`$setup.ClientSecret`.

### Option 2: Configure the Entra application manually

Admins who prefer portal configuration can keep the Version 2 setup workflow:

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

After authenticating with either option, create the connector encryption key,
prepare the Graph record, import it, and verify it:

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

`Add-IntuneKspKey` creates the machine CNG key used by the Intune Certificate
Connector to decrypt the PFX password. `New-IntuneUserPfxCertificate` reads the
PFX without installing it, encrypts its password with that CNG key, and creates
the local Graph record. `Import-IntuneUserPfxCertificate` sends the record to
Intune. `Get-IntuneUserPfxCertificate` reads the persisted record back.

Run `Remove-IntuneAuthenticationToken` when finished.

## Operator identity and target UPN

These are different identities:

- **Operator identity** -- the account or application authenticating to Graph.
- **Target UPN** -- the existing Entra user that receives the imported
  certificate record.

`-UPN` is required and does not control authentication. It must identify a user
in the tenant where the operator authenticated.

Validate the target before import:

```powershell
Get-IntuneUserId -UPN user@contoso.com
```

## Entra application onboarding

`Initialize-IntunePfxImportApplication` creates or validates the tenant-specific
application through `Microsoft.Graph.Authentication` and
`Microsoft.Graph.Applications`. The operator needs `Application.ReadWrite.All`
and `Application.Read.All`.

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

$setup = Initialize-IntunePfxImportApplication `
    -DisplayName 'Intune PFX Import' `
    -AuthenticationMode Both `
    -CreateClientSecret `
    -ConnectGraph
```

An exact display-name match is reused. Multiple matches cause an error. Use
`-ExistingApplicationId` to select an application deterministically.

For application permissions, a Privileged Role Administrator or Global
Administrator must open `$setup.AdminConsentUri`, review the permissions, and
grant tenant-wide consent. The Graph SDK cannot silently grant consent.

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

Prefer a setup object. For an existing unattended application:

```powershell
$clientSecret = Read-Host 'Application client secret' -AsSecureString
Set-IntuneAuthenticationToken `
    -ClientId '<application-client-id>' `
    -TenantId '<tenant-id>' `
    -ClientSecret $clientSecret
```

For interactive browser authentication, omit `ClientSecret`. Install
`Microsoft.Graph.Authentication` in the PowerShell edition you use if you
haven't already. The module uses the prebuilt MSAL library shipped with the
Graph SDK; it doesn't require a build or use your Graph SDK sign-in session.
`AdminUserName` is passed as a browser login hint, not an account restriction.

```powershell
Set-IntuneAuthenticationToken `
    -ClientId '<application-client-id>' `
    -TenantId '<tenant-id>' `
    -AdminUserName admin@contoso.com
```

PowerShell 7 uses the system browser and requires a registered loopback
redirect URI (normally `http://localhost`). Windows PowerShell 5.1 can use the
legacy native-client redirect URI. `Initialize-IntunePfxImportApplication`
registers both by default. For an existing app, add `http://localhost` before
using it with PowerShell 7, or rerun onboarding to add the missing redirect.

Use `-UseDeviceCode` explicitly when a local browser is unavailable and your
tenant permits device-code sign-in. In this mode `AdminUserName` is only a
reminder, and expired sessions require sign-in again. The legacy
`-AdminPassword` flow remains available, but does not support MFA.

Version 2 manifest `PrivateData` keys remain as a migration fallback:
`ClientId`, `ClientSecret`, `TenantId`, `AuthURI`, `GraphURI`,
`SchemaVersion`, and `RedirectURI`. Existing scripts can still call
`Set-IntuneAuthenticationToken -AdminUserName ...` or, when all application
credentials are configured, `Set-IntuneAuthenticationToken` with no arguments.
Do not store new secrets in the manifest--use `-Setup` or command-line
`SecureString` input.

Run `Remove-IntuneAuthenticationToken` when finished. Authentication state is
kept only in the current module session. Repeated interactive or device-code
sign-ins with matching settings reuse a valid cached token. MSAL renews
interactive tokens silently when possible. If Entra requires interaction,
call `Set-IntuneAuthenticationToken` again; Graph cmdlets do not open the
browser. Run `Remove-IntuneAuthenticationToken` first to discard the cached
session and start a new sign-in.
Calling `Set-IntuneAuthenticationToken` with a client secret or password
validates the credential again. Other cmdlets reuse the current session token.

## CNG encryption key

The CNG key does not replace the private key inside the imported PFX. It encrypts
the PFX password so the Certificate Connector can decrypt and install the PFX.
Create the machine key once on the encryption computer:

```powershell
Add-IntuneKspKey `
    -ProviderName 'Microsoft Software Key Storage Provider' `
    -KeyName 'PfxImportKey' `
    -ConnectorServiceAccount 'CONTOSO\IntuneConnector'
```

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

By default, the module loads PFX data with `EphemeralKeySet` and does not
persist the private key. If an existing workflow requires Version 2 key storage
behavior, pass `-UseLegacyKeyStorage` to `New-IntuneUserPfxCertificate`.
This uses `DefaultKeySet` for either file or Base64 input and may store the
private key on disk during loading. Leave the switch off unless needed for
compatibility.

PFX passwords must contain only ASCII
characters because the Certificate Connector decodes the decrypted password as
ASCII.

The local object reports `KeyAlgorithm` as `rsa`, `ecc`, or `unknown`.
`keyAlgorithm` is not part of the Graph `userPFXCertificate` schema and is not
sent during import.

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

Graph intentionally redacts sensitive fields on read-back:

- `EncryptedPfxBlob` appears as the Base64 value `AA==`.
- `EncryptedPfxPassword` is empty.

Those values do not mean the import failed. Verify the UPN, thumbprint, intended
purpose, and dates instead.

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
- CNG `RSAPUBLICBLOB`, PEM, and `RSAFULLPRIVATEBLOB` formats.
- Version 2 intended-purpose and supported padding numbers, including `PaddingScheme None`.
- Public-key export formats `CngBlob` (`0`) and `Pem` (`1`).
- Provider/key carry-forward within a module session.
- Manifest-based authentication as a deprecated migration fallback.
- The `Microsoft.Management.Services.Api.UserPFXCertificate`,
  `UserPfxIntendedPurpose`, and `UserPfxPaddingScheme` public CLR types.
- The `Microsoft.Management.Powershell.PFXImport.Cmdlets.UserThumbprint`
  struct for typed list/removal filters.
- PascalCase PFX object properties.
- Graph paths, update behavior, and per-record batch continuation.

`Initialize-IntunePfxImportApplication`, setup-object authentication,
ECC metadata, safer path handling, bounded retries, and `WhatIf`
support are Version 3 extensions.

`New-IntuneUserPfxCertificate` requires `-UPN`, as in Version 2. The cmdlet
does not infer the target user from the certificate.

Like Version 2, delegated browser sign-in uses MSAL with in-memory silent
renewal. See [Authentication options](#authentication-options) for redirect
URI requirements and the opt-in device-code flow.

### Breaking change: sovereign-cloud manifest

Version 3 removes `IntunePfxImport-gov-cloud.psd1`. Scripts that import that
manifest must change; its removal is not backward compatible. Import
`IntunePfxImport.psd1` instead and select the government-cloud endpoints
explicitly:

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

The sample disconnects any existing Graph SDK context, prompts for a fresh
process-scoped sign-in, and uses the tenant selected during that sign-in for
both application onboarding and Intune authentication. Supply `-TenantId` only
when sign-in must be restricted to a known tenant.

The certificate subject defaults to `CN=<TargetUpn>`. Use
`-CertificateSubject` to choose any valid X.500 subject without changing the
target user. The sample retains the target UPN in the email Subject Alternative
Name and passes it explicitly to the cmdlet:

```powershell
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -CertificateSubject 'CN=Intune PFX E2E Test,O=Contoso'
```

Certificates expire seven days after the run starts by default. Use
`-CertificateNotAfter` to set a future expiry date for either RSA or ECC
certificates. Include an explicit time zone to avoid ambiguity:

```powershell
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -CertificateNotAfter '2027-01-01T00:00:00Z'
```

Past expiry dates are rejected before the script creates local or tenant
artifacts. The script prints the generated certificate's expiry in UTC.

Application onboarding and application authentication use different client
identities, so the initial onboarding run requires two sign-ins. The script
is intended to be dot-sourced and retains the returned setup object as
`$setup`. Reuse that object on later runs to skip Graph SDK onboarding and
require only one sign-in:

```powershell
. .\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -Setup $setup
```

The setup object is preferred because it already contains the application ID,
tenant ID, authority, Graph endpoint, schema version, and redirect URI. In a
new PowerShell session where `$setup` is unavailable, use the application ID
printed by onboarding:

```powershell
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -ApplicationId '<application-client-id>'
```

When `-TenantId` is omitted in this mode, the script resolves the tenant GUID
from the target UPN domain's Microsoft Entra OpenID metadata. `ApplicationId`
and `TenantId` are different values; do not pass the application client ID as
the tenant ID or the tenant ID as the application client ID.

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

The runtime chooses the temporary PFX encryption and integrity algorithms by
default. Use `-PfxExportProfile` to make the profile explicit when testing
platform interoperability:

```powershell
# Broad compatibility: PKCS#12 3DES with SHA-1.
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -PfxExportProfile Pkcs12TripleDesSha1

# Explicit modern profile: PBES2 AES-256-CBC with SHA-256.
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -PfxExportProfile Pbes2Aes256Sha256
```

`Pbes2Aes256Sha256` selects AES-256-CBC encryption for both the certificate
and private key, PBKDF2-HMAC-SHA256 for encryption-key derivation, and a SHA-256
PKCS#12 MAC, each with 2048 iterations. AES-256-CBC is the cipher named in
Apple's macOS 15 release notes; that statement alone does not establish
configuration-profile importer compatibility with the complete PFX packaging.

Both explicit profiles include matching `localKeyId` bag attributes to associate
the certificate with its private key. Without these attributes, macOS can return
a certificate chain without a usable identity even when decoding reports success.

The profile controls both password-based encryption and PKCS#12 integrity
settings; it is not only the certificate signature hash. The 3DES/SHA-1 option
is intended for compatibility diagnosis, not as a recommendation for new
production certificate packaging.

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

`-PfxOutputPath` requires an existing parent directory and a new filename; it
never overwrites an existing file. The script exports once, saves those bytes
to both the temporary import file and the persistent file, and retains the
persistent file even if tenant import fails. Without `-PfxPassword`, an output
path triggers a secure password prompt before machine or tenant changes.
Supplying a `SecureString` supports noninteractive password input. Without
either option, the original random-password, no-prompt behavior is unchanged.

The output includes the persistent filename and its SHA-256 **PFX byte hash**.
The certificate thumbprint identifies the certificate, not the PFX packaging.
Saving the submitted bytes does not prove that the delivered/decrypted PFX on
the device is byte-identical: hash a recovered device payload separately and
compare its hash. Use the saved file and the same password for direct import.
The PFX contains a private key: restrict access, transfer it securely, and
delete it when the comparison is finished. The script never prints or saves
the password; retain it securely, separately from the file.

The imported record defaults to `smimeEncryption`. Select another supported
purpose with `-IntendedPurpose unassigned`, `smimeSigning`, `vpn`, or `wifi`.

If the Certificate Connector runs as a domain account, supply it when creating
the temporary key:

```powershell
.\Examples\Test-IntunePfxImportE2E.ps1 `
    -TargetUpn user@contoso.com `
    -ConnectorServiceAccount 'CONTOSO\IntuneConnector'
```

**Do not use this sample as production automation.** It requires elevated
PowerShell 7, can install Graph modules, creates or reuses an Entra application,
creates a machine key and temporary RSA or ECC PFX file, and writes an Intune
PFX record. It uses a process-scoped Microsoft Graph SDK connection to the
tenant selected during sign-in and disconnects that SDK context when finished.
The temporary PFX file is deleted; any requested `-PfxOutputPath` copy remains.
After a record is submitted, the Entra
application, machine key, Intune record, and module authentication context
remain available because Certificate Connector processing is asynchronous. A
newly created machine key is removed if the run fails before record submission.
Remove a submitted record and its key only after confirming that connector
processing has completed. The final output prints both the application ID and
tenant ID so they can be recorded without interchanging them.

## Tests

```powershell
Invoke-Pester .\Tests\IntunePfxImport.Tests.ps1 -Output Detailed
```
