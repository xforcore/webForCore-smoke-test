# AspxCommerce 2.7: migration notes

Status: migrated (webForCore 0.10.6, 24/24 on Linux and Windows, CI run 47537156459). https://github.com/AspxCommerce/AspxCommerce2.7 at `a3138682` (master, 2015, the
last commit). Licence: MIT (checked on 2026-12-05). The site is `SageFrame/`, a Web Site Project.

## Assessment

E-commerce on SageFrame (its CMS), Web Forms on .NET Framework 4.5.1, with SignalR and OWIN, LINQ to SQL and SQL
Server. `SageFrame/` is a **Web Site Project**: the solution lists it as a web site (`{E24C65DC-...}`), it has no
`.csproj`, and its pages and controls use `CodeFile=` (MIGRATING.md, "A Web Site Project"). Its code is in 53 class
library projects (48 on 4.5.1, 4 on 4.0, 1 on 3.5: the `AspxCommerce.*` modules and `SageFrame.*`), which build into
the site's `bin`. `scripts/wfc.cs assess` (webForCore 0.10.6): blocked: `windows-auth`; notices: BinaryFormatter
(the USPS shipping module), LINQ to SQL.

- `windows-auth`: `WindowsIdentity.GetCurrent()` in the install wizard (it checks the folders' ACLs for the
  application's identity) and the portal settings page (shows the identity's name). Not authentication: both need a
  guard on Linux (`WindowsIdentity` is Windows only), the wizard's ACL check skipped there.
- LINQ to SQL: webForCore's `webForCore.System.Data.Linq`.
- Database: the install wizard creates it (scripts in `SageFrame/Install`), as nopCommerce's did: a `[setup]`.
- **Go**: the test bed's first Web Site Project with this many libraries; the size is in the 53 projects to convert.

## Migration

webForCore 0.10.6 packages, webForCore-thirdparty 0.8.0 (AjaxControlToolkit).

1. **The site's project.** `SageFrame/` has none (a Web Site Project), so the overlay adds a .NET Framework-style
   `SageFrame/SageFrame.csproj` with no `<Compile>` items, the site's `packages.config`, and references to the 48
   libraries that build into the site's `bin` (the solution's 44, OauthID, which the log-in control uses, and
   MegaCategory, Moneybookers and Upgrade, site modules the solution leaves out). `scripts/convert.cs` then makes the SDK
   project the guide describes for a Web Site Project: `Program.cs` only (358 `.cs` files compiled at run time, as on
   IIS). AspxCommerce.GoogleCheckOut is left out: Google Checkout closed in 2013 and its DLL isn't in the repository.
2. `scripts/convert.cs` on the site and the 48 libraries (`--lib`): SDK-style projects with the webForCore packages,
   `packages.config` kept as `.netfx`. SignalR 2.2 and OWIN come from webForCore.
3. **Third-party DLLs the repository doesn't have** (F177): NuGet packages instead. SharpZipLib 0.86.0 (Core,
   FileManager, Localization: 0.85's API; 1.x renamed `Checksums`), DotNetZip 1.16.0 (Ionic.Zip, Core),
   DocumentFormat.OpenXml 2.20.0 and iTextSharp 5.5.13.4 (AspxCommerce.Core's Excel export and PDFs), DotNetOpenAuth
   3.4.7 and System.Json 4.7.1 (the site: the log-in control's OpenID and Facebook sign-in), System.Management (Core).
4. `SageFrame.Core`: `SageFrameAJaxEditor.cs` out of the build. It subclasses AjaxControlToolkit's old
   `HTMLEditor.Editor`, which later versions of the toolkit (and webForCore-thirdparty's) don't have, and nothing uses it.
5. **WCF attributes on classes nothing hosts** (F120's update): `[AspNetCompatibilityRequirements]` and `[WebInvoke]` (and
   their `using`s) removed from the PayPal, Moneybookers and Authorize.Net (AIM) modules' `*WCFService` classes,
   `FileHelperController` and `RewardPointsProvider`. There are no `.svc` files: the pages construct the classes.
6. `SageFrame.OauthID/JsonParser.cs`: a stand-in for a class the log-in control uses that isn't in the repository
   (F177).
7. `web.config`: `<compilation><assemblies>` entries for assemblies .NET doesn't have removed (SQL Server Management
   Objects 10.0, System.Design, System.Web.Extensions.Design, Windows Forms, Visual Basic Compatibility), as the guide
   says. SMO is used only by the SQL query analyser and upgrade modules (not probed).
8. **Paths** (F176): `Application.ApplicationMapPath` is `HttpRuntime.AppDomainAppPath` (it was `AppDomain`'s
   `BaseDirectory`, the build output on .NET), not turned to backslashes; the config files' paths and backup folders
   (`Config.cs`, `SystemSetting.cs`) use `/`.
9. **The install wizard** (`InstallWizard.aspx.cs`): its folder-permission check reads the identity and ACLs inside its
   `try` (Windows only on .NET; its `catch` already answered "writable"), with `DirectoryInfo.GetAccessControl()`
   (`Directory.GetAccessControl` on .NET Framework); it runs its scripts in name order (F176).
10. **ServiceInvoker** (`ServiceProcesser.cs`, `Converter.cs`): a parameter's type is the type itself, not a second
    copy from `Assembly.LoadFile` (F175).
11. `Install/Providers/DataProviders/SqlDataProvider/4-smoketest.sql`: the sample products were active until
    2020-09-18, so their pages are empty now, on IIS too; the wizard runs this last and moves the date to 2099.

## Smoke

- `[setup]`: the install wizard on an empty database: the connection and template posted, then its AJAX timer's seven
  ticks as full postbacks (the view state and connection carried from each answer): the four scripts, then the
  connection string saved and the redirect to the store. 7/7. Checked against the scripts: 1,482 procedures, 17 views,
  and the row counts of the largest tables of the data scripts.
- **webForCore 0.10.6 (Linux):** 24/24 (17 probes and the 7 forbidden paths), from a clean checkout with the overlay:
  the home page, the brands, a brand, search, a product's page, a script, SignalR's hub proxies; the cart through the
  store's JSON handlers (a product added, the cart read back with it, the item deleted, the cart read back empty);
  the administration's redirect to log in, the Login control's postback (admin), the dashboard, the users and the
  store settings.
- **CI (run 47537156459):** 24/24 on Linux and on Windows, setup 7/7 on both.
- Checked by hand, not probed: 78 of the administration's 80 pages the dashboard links render signed in; the Module
  Maker is a 500 on Linux (F176).

## Open problems

- [F175](../../FINDINGS.md#f175) (guide gap, #264): `Assembly.LoadFile`, worked around in ServiceInvoker.
- [F176](../../FINDINGS.md#f176) (app/environment): Windows paths; on Linux the file manager, installers, module maker
  and editors that write files aren't expected to work.
- [F177](../../FINDINGS.md#f177) (app/environment): the repository lacks the site's `bin`.
- Not probed: checkout and payment (PayPal, Authorize.Net, Moneybookers: external services), the SMO modules, e-mail.
