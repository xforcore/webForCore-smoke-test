# ASP.NET Boilerplate MVC 5 template: migration notes

Status: migrated (webForCore 0.10.5, 27/27 on Linux and Windows, round 0.10.5). F169 (webForCore#252) is fixed in 0.10.5.
https://github.com/aspnetboilerplate/module-zero-template at `5b764763` (master, 2026-09-18). Found on 2026-12-03 by
checking ASP.NET 4.x applications not in the catalog; the repo, licence (MIT), web project and its
`<TargetFrameworkVersion>` (v4.6.1, System.Web) were checked through the GitHub API. webForCore 0.10.4 packages.

## Assessment

ASP.NET Boilerplate's startup template for MVC 5 (the multi-page site, `WebMpa`; the AngularJS site isn't migrated):
ABP 7.3 (`Abp.Web.Mvc`, `Abp.Web.Api`, `Abp.Owin`, `Abp.Web.SignalR`, `Abp.Zero.EntityFramework`) on Castle Windsor 5.1,
EF 6.4 with migrations, ASP.NET Identity 2 through ABP Zero, OWIN cookie authentication, SignalR 2, Hangfire 1.8
(referenced, off by default), AutoMapper 10, log4net, .NET Framework 4.6.1. Web project plus four libraries
(`Core`, `Application`, `EntityFramework`, `WebApi`) and a console `Migrator` (`src/Tools`) that creates and seeds the
database. `scripts/wfc.cs assess`: no blockers, no notices.

- Dependencies: (a) replaced by webForCore: MVC 5, Web API 2, Web Pages, Optimization, Katana, Identity 2, SignalR 2.
  (b) .NET Standard builds: ABP's core packages, Castle Windsor, AutoMapper, EF 6.4+, log4net, Hangfire. (c) .NET
  Framework-only, tested: `Abp.Web`, `Abp.Web.Mvc`, `Abp.Web.Api`, `Abp.Owin`, `Abp.Web.SignalR`,
  `Castle.Facilities.AspNet.SystemWeb`.
- **Go**, with SQL Server from `services/compose.yml`.

## Migration

1. `scripts/convert.cs` on `WebMpa` with `--lib` for Core, Application, EntityFramework and WebApi: SDK-style projects
   with the webForCore 0.10.4 packages, EntityFramework 6.4.4 → 6.5.1, Newtonsoft.Json → 13.0.4 (F7), `Program.cs`,
   `<system.codedom>` removed, `packages.config` kept as `.netfx`.
2. `packages.config` listed every transitive dependency, pinned at the version 7.3 needed, so restore failed with
   `NU1605` downgrades against what ABP and webForCore need (`Microsoft.Extensions.*` 6.0 against 8.0 and 10.0,
   `TimeZoneConverter` 3.5 against 5.0). The pins of ABP's own dependencies were removed (`Microsoft.Extensions.*`,
   `TimeZoneConverter`, `JetBrains.Annotations`, `NUglify`, `System.Linq.Dynamic.Core`, `Nito.*`, `Castle.Core`,
   `Castle.Windsor`, `Castle.LoggingFacility`, ...); NuGet resolves them from ABP's packages.
3. **ABP 7.3 → 8.0** (every `Abp.*` package) and **AutoMapper 10.1 → 12.0.1** (AutoMapper.Collection 7.0 → 9.0):
   `Application_Start` failed in AutoMapper 10's configuration (`Method System.Linq.Enumerable.MaxFloat: type argument
   'System.Int64' violates the constraint of type parameter 'T'`, F22: AutoMapper before 12 doesn't run on .NET), and
   `Abp.AutoMapper` 7.3 calls AutoMapper 10's `ConvertUsing`, which 12 doesn't have (`MissingMethodException`). ABP 8.0
   is the first release on AutoMapper 12, and it still ships its System.Web packages for .NET Framework (4.6.2).
4. **A migration for ABP 8.0** (`202612031825252_Upgraded_To_ABP_8_0`: `TargetNotifiers` columns of
   `AbpNotifications`/`AbpUserNotifications` become `nvarchar(1024)`), scaffolded with EF 6.5's `ef6` tool (its
   `net6.0` build runs on .NET 10) against a database at the template's last migration (7.3), as ABP's upgrade notes
   have each template do. Without it the model is ahead of the last migration, and EF's `DbMigrator` skips `Seed` when
   it is (DbMigrator.Upgrade: `!IsModelOutOfDate(...)`), so automatic migrations left the database with no tenant,
   user or language ("No language defined!").
5. The `Migrator` (`src/Tools`) as a .NET 10 console project, so `setup` can run it (`[[setup.run]]`, added to the
   runner for this app): project references to Core and EntityFramework, `Abp.Castle.Log4Net` 8.0, `App.config` (as
   the `.dll.config`) with the compose SQL Server. Run with `-s`, it creates the schema and seeds the host, the default
   tenant, their admin users (`admin`/`123qwe`) and the languages, as the template's instructions have you do.
6. `Web.config`: the `Default` connection string at the compose SQL Server instead of a trusted local one.
7. `log4net.config`/`log4net.Production.config`: `../App_Data/Logs/Logs.txt`. log4net resolves the relative path
   against `bin_dotnet/` on .NET, so the log was written there and every write restarted the application
   (`BinDirChangeOrDirectoryRename`; webForCore's MIGRATING.md, "Code").

Also seen, not changed: `Application_Start` configures logging with `Server.MapPath("log4net.Production.config")`, a
path relative to the first request's folder, as on IIS (`HttpServerUtility.MapPath` from `Application_Start` uses that
request, deliberately). If the first request is `/Account/Login`, it looks for `Account/log4net.Production.config`,
Castle's log4net factory throws `DirectoryNotFoundException`, ABP never initializes, and every page is "No component
for supporting the service Abp.Resources.Embedded.IEmbeddedResourceManager was found" until a restart. Setup's first
request is `/`.

## Smoke

- **webForCore 0.10.4 (Linux):** builds, setup 1/1 (the Migrator, then `/`), smoke 14/27. The log-in POST is a 500,
  "This operation requires IIS version 7.5 or higher running in integrated pipeline mode." (F169:
  `HttpResponse.ClientDisconnectedToken`, which ABP passes to every EF query), so every signed-in page and API fails
  with it.
- **webForCore main with #253 (packed locally as 0.10.4.2, Linux):** 27/27 (20 probes and the 7 forbidden paths):
  anonymous home page (302 to the log-in), the log-in page, ABP's generated scripts, SignalR's hub proxies
  (`abpCommonHub`), a static file; the log-in AJAX POST with ABP's anti-forgery header; the dashboard, Users, Roles,
  Tenants and About pages; the dynamic Web API (session, roles, tenants, users), a user created and deleted again
  (Castle interceptors, unit of work, EF 6, Identity's password hasher); log-out.
- **Round 0.10.5 (webForCore 0.10.5, CI):** 27/27 on Linux and on Windows.

## Open problems

- [F169](../../FINDINGS.md#f169) (webForCore bug, #252): fixed in 0.10.5.
- Not probed: the AngularJS site (`WebSpaAngular`), SignalR's real-time notifications (only the hub proxies), Hangfire
  (off in the template).
