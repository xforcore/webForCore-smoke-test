# AspxCommerce 2.7: migration notes

Status: verified, not migrated yet. https://github.com/AspxCommerce/AspxCommerce2.7 at `a3138682` (master, 2015, the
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
