# Disco ICT: migration notes

Status: blocked (app/environment): it is built for a Windows domain. Every user is an Active Directory account and
most of the application reads the directory, which neither CI machine (Linux, or a Windows runner not joined to a
domain) has. Not migrated. https://github.com/garysharp/Disco at `fc264090`. Licence: AGPL-3.0 (checked on
2026-12-05; maintained, last commit 2026-12-03).

## Assessment

School IT asset management: MVC 5, Web API, Web Pages, SignalR and OWIN on .NET Framework 4.8, Entity Framework 5 on
SQL Server. Web project (`Disco.Web`) plus five libraries (Disco.BI, Disco.Data, Disco.Models, Disco.Services,
Disco.Web.Extensions). `scripts/wfc.cs assess` (webForCore 0.10.6): blocked: `ef-objectcontext`, `windows-auth`.

- **Windows authentication and Active Directory (the blocker).** `<authentication mode="Windows" />`; users are
  identified by their domain account (`WindowsIdentity`, `UserService`), and 111 source files use its
  `ActiveDirectory` layer (System.DirectoryServices: domains, domain controllers, organisational units, groups) for
  users, devices and configuration. Entra ID sign-in (OpenID Connect) exists only as an addition to a domain. There
  is no local account mode to run it without a directory.
- `ef-objectcontext`: Entity Framework 5 (`System.Data.Objects`, 2 files); the guide's move to EF6
  (`System.Data.Entity.Core.Objects`) would handle it.
- **Not migrated:** a directory to run against would be an environment of its own (Samba as a domain controller, for
  example), beyond this test bed's services. Reconsider if one is added.
