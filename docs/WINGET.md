# WinGet preparation

The current candidate is **aesgalexis.MouseWithOutBorders 0.1.25**, built from the
[published 0.1.25 release](https://github.com/aesgalexis/mouse-without-borders/releases/tag/v0.1.25).
[WinGet PR #471495](https://github.com/microsoft/winget-pkgs/pull/471495) now carries
this candidate for community review. The package is awaiting inclusion in the public catalog.

## Package identity

| Field | Value |
| --- | --- |
| PackageIdentifier | `aesgalexis.MouseWithOutBorders` |
| PackageName / Publisher | `Mouse, with out borders` |
| License | `MIT` |
| Installer | Inno Setup, Windows x64, self-contained |
| Scope | Current user, no elevation required |
| Default location | `%LOCALAPPDATA%\Programs\MouseWithOutBorders` |
| ProductCode / uninstall key | `{BAA10551-2B65-4E83-B102-1F184AE6C673}_is1` |
| AppsAndFeatures DisplayName | `Mouse, with out borders <version>` |
| DisplayVersion | Three-component release version |

The identifier uses the repository owner's namespace and does not claim to be
Microsoft's PowerToys Mouse Without Borders. Keep the existing installer AppId,
publisher, install location and executable name stable so upgrades preserve the
same installation. The license does not need an acceptance dialog.

The manifest uses `InstallerType: inno`, `Scope: user` and `UpgradeBehavior: install`.
Inno's standard silent switches suppress the first-launch checkbox. Do not add
`/MWBUPDATE=1` to the WinGet manifest: that parameter explicitly reopens the app
and belongs to the existing in-app updater. The package is self-contained and
does not need a separate .NET dependency in WinGet. Firewall setup remains the
existing explicit private-LAN action described in [INSTALLATION.md](INSTALLATION.md).

## Generate a candidate from published bytes

Run from the repository root in Windows PowerShell 5.1 or PowerShell 7:

```powershell
./scripts/New-WinGetManifest.ps1 -Version 0.1.25
```

The generator reads the exact public release, downloads its Setup.exe and
SHA256SUMS.txt, and verifies the installer before producing three YAML files.
If the direct release download fails, it retries through the GitHub asset API.
The manifest keeps the version-specific public installer URL used by WinGet.
It does not run the installer, change WinGet settings or submit a pull request.
Do not calculate a submission hash from a local rebuild: a build of the same
source can have different bytes from the published download.

The checked-in candidate is under
`packaging/winget/manifests/a/aesgalexis/MouseWithOutBorders/0.1.25`.
To regenerate the checked-in location, pass
`-OutputRoot ./packaging/winget/manifests`; the default is
`dist/winget/manifests`. Each generation replaces this default output; use an
explicit `-OutputRoot` when preparing manifests that must be kept separately.
The published Setup.exe hash is:

```text
633de0b7f2c62b69f7ccc3bfda602175dc042618eae5de2b409b8bd34c809627
```

Release URLs must remain version-specific. Both main and tag publication now
use `gh release create` and skip existing releases. Never delete and recreate an
existing release or replace its assets to ship these packaging changes. Use a
new application version for the next release, and regenerate that version's
manifests after publication.

## Validate before submission

The 0.1.25 manifests passed `winget validate` with WinGet **1.29.380** on
**2026-12-07**. The published installer matches both SHA256SUMS.txt and the GitHub
asset digest. The [Windows release workflow](https://github.com/aesgalexis/mouse-without-borders/actions/runs/47873186852)
passed native installer, upgrade and uninstall tests. See the [review record](REVIEW-2026-11-05.md)
for the original 0.1.18 submission.

1. Confirm the manifest's `LicenseUrl` resolves to the MIT license and that the
   published installer and portable archive bundle it.
2. Run the full Windows workflow for the final release. It includes installer
   checks in a disposable account; do not run installer tests against your daily
   account or a working MWB installation.
3. Run `winget validate --manifest <version-folder>` using a current WinGet client.
   A schema check alone does not prove installation or upgrade behavior.
4. In Windows Sandbox or a disposable Windows account, enable local manifests
   (`winget settings --enable LocalManifestFiles`, with elevation if requested),
   then run the following with the final version's folder:

   ```powershell
   winget install --manifest <version-folder> --silent --disable-interactivity
   winget show --manifest <version-folder>
   winget list --name "Mouse, with out borders 0.1.25" --exact
   winget uninstall --manifest <version-folder> --silent --disable-interactivity
   ```

   Before the package is available in the public catalog, a local manifest does
   not register its PackageIdentifier in that catalog. Detection uses the
   installer's Apps and Features identity; after catalog publication, use
   `winget list --id aesgalexis.MouseWithOutBorders --exact`.

   Confirm silent installation does not launch MWB, the correct per-user entry
   is detected, and uninstall removes program files and registration while
   retaining personal settings. Also test an upgrade from an older installed
   version, both with its window open and hidden in the tray, and verify that
   preferences are retained. Run the two-PC acceptance checks for the release
   you intend to distribute; do not infer hardware results from CI.
5. Check the proposed identifier is still available in `microsoft/winget-pkgs`
   and confirm the metadata against the final installer's actual registry values.
6. Copy the three YAML files into the same `manifests/a/aesgalexis/...` path in a
   fork of `microsoft/winget-pkgs`, then open a pull request for review. Community
   validation includes security scans and installation checks; acceptance is
   determined by that repository. The initial 0.1.18 submission is linked above.

The existing unsigned installer can be prepared as an Inno package; WinGet
validation and security scans still apply. Code signing is a distribution
improvement to plan, and should not be described as completed.

## Runtime support

Since **0.1.18**, MWB targets **.NET 10 LTS**. Release packages include the runtime
so users can run MWB directly. Shipping a newer bundled runtime requires a new
MWB release.
The migration preserves application logic and uses the regression suites,
real Windows clipboard-format checks and disposable native installer checks.
Those checks do not replace physical two-PC acceptance.

## Official references

- [Manifest structure and creation](https://learn.microsoft.com/en-us/windows/package-manager/package/manifest)
- [Community repository policies](https://github.com/microsoft/winget-pkgs/blob/master/doc/Policies.md)
- [Community validation pipeline](https://github.com/microsoft/winget-pkgs/blob/master/doc/Validation.md)
- [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy)
