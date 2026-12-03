# N2 CMS: migration notes

Status: migrated. 20/20 on Linux and Windows on webForCore 0.10.4 (CI run 47179360862), and locally from a clean checkout with the overlay.
https://github.com/n2cms/n2cms at `db0ec9d1` (master, 2018-11-20, the last commit). Licence: LGPL-2.1 (LICENSE.md,
checked on 2026-12-03). The site is Dinamico (`src/Mvc/Dinamico`), N2's MVC 5 site; its management interface (`~/N2`)
is Web Forms. webForCore 0.10.4 packages.

## Assessment

N2 2.9 (a content management framework) with Dinamico, its Razor "template first" site, on .NET Framework 4.5.2: MVC 5
and Web Pages for the site, Web Forms for the management interface (`src/Mvc/MvcTemplates/N2`, N2.Management) and its
web installer. N2 persists content with NHibernate 4.0.3 and proxies content items with a copy of Castle.Core 3.x's
DynamicProxy in its own source (`src/Framework/N2/Engine/DynamicProxy`), searches with Lucene.Net 3.0.3, and keeps
SQLite as the default database. Web project plus six libraries (N2, Extensions, Razor, ReusableParts, Search.Lucene,
N2.Management). `scripts/wfc.cs assess`: no blockers; notices: BinaryFormatter (content details, the XML import and
export, the proxy cache), SmtpClient configuration.

- Dependencies: (a) replaced by webForCore: MVC 5, Web Pages, Razor. (b) .NET-compatible: Lucene.Net 3.0.3 (its net40
  build runs), SharpZipLib, log4net. (c) .NET Framework-only, tested: NHibernate 4.0.3, Iesi.Collections 4.0;
  System.Data.SQLite.Core 1.0.96 (its native library is Windows only: not used, see 7).
- **Go**, with SQL Server from `services/compose.yml`.

## Migration

1. `scripts/convert.cs` on Dinamico with `--lib` for the six libraries: SDK-style projects with the webForCore 0.10.4
   packages, `Program.cs`, `<system.codedom>` removed, `packages.config` kept as `.netfx`.
2. `N2.csproj`: `Persistence/Xml/ContentDataContractSurrogate.cs` out of the build. It is unused, and .NET has no
   `IDataContractSurrogate` (CS0246; DataContractSerializer's surrogates are `ISerializationSurrogateProvider` there).
3. Names .NET added, now ambiguous (CS0104): `CollectionExtensions` (System.Collections.Generic) as
   `N2.Collections.CollectionExtensions` in `SyncChildCollectionStateAttribute.cs`, `Range` (System.Range) as
   `N2.Persistence.Range` in `Edit/Api/ContentHandler.cs`.
4. BinaryFormatter (SYSLIB0011 is an error on .NET 10): webForCore's port, as the guide says, through a `using` alias in
   N2's `SerializationUtility.cs`, `XmlReader.cs` and `ContentDetail.cs`, and N2.Management's `N2XmlReader.cs` and
   `N2XmlWriter.cs`. The port isn't an `IFormatter`, so `ContentDetail` declares its formatter with `var`.
5. **N2's copy of Castle.Core 3.x → Castle.Core 4.1.1** (the guide's version for Castle 3.x code): `Engine/DynamicProxy`
   out of the build but `InterceptableAttribute.cs` (N2's own `[NonInterceptable]`, in Castle's namespace), and a
   package reference. Compiled for .NET, the copy needed `AppDomain.DefineDynamicAssembly`, `AssemblyBuilder.Save` and
   remoting changes, and then still failed creating every proxy: `Value cannot be null. (Parameter 'field')` in
   `FieldReference.LoadReference` while emitting (the content import failed with it). 4.1.1 doesn't skip
   `[NonInterceptable]` members as the copy did; N2's `DetailPropertyInterceptor` proceeds on any method it doesn't
   handle, so they behave the same.
6. `N2.Search.Lucene.csproj`: `<GenerateAssemblyInfo>false</GenerateAssemblyInfo>`. It links `../AssemblyVersion.cs`,
   which has the assembly attributes (CS0579 otherwise); the converter only turns it off for a project's own
   `Properties/AssemblyInfo.cs`.
7. `Dinamico.csproj`:
   - `<UseAppHost>false</UseAppHost>`: a `Dinamico` folder (themes) is copied to the output too, where .NET's launcher
     would go (MSB3024); webforcore-host runs the DLL.
   - `CopyN2ManagementFiles`: N2's management interface into `~/N2` before each build, as its NOZIP management pack
     installs it (the files of `src/Mvc/MvcTemplates/N2` but its code, which is N2.Management.dll). N2's own build makes
     `~/N2` a directory link to that folder (`mklink /D`, Windows only; `build/n2.dinamico.targets`). The app's
     `.gitignore` already ignores `src/Mvc/Dinamico/N2`, so the copies stay out of the overlay.
8. `web.config`:
   - The `N2CMS` connection string at the compose SQL Server (N2 supports it with `flavour="AutoDetect"`) instead of
     SQLite.
   - `<database><hibernateProperties>`: `adonet.factory_class` = `NonBatchingBatcherFactory`. NHibernate 4's SQL Server
     batcher reflects into SqlClient's internal `SqlCommandSet`, which .NET's SqlClient doesn't have, so every save
     failed (F170: the guide only says to move to NHibernate 5.1).

`webForCore.Compat` isn't needed: N2 builds its proxies with Castle, not with NHibernate's proxy factory (which calls
`AppDomain.DefineDynamicAssembly`).

## Smoke

- `[setup]`: N2's web installer, as a new site's first page sends there: log in with web.config's credentials through
  the Login control (a Web Forms postback), "Create tables" (NHibernate's schema export), then import Dinamico's sample
  package (155 items in five languages). 3/3.
- **webForCore 0.10.4 (Linux):** 20/20 (13 probes and the 7 forbidden paths), from a clean checkout with the overlay:
  the root's redirect to `/en`, the English and Swedish start pages, a content page, the site map, the theme's
  stylesheet; the management interface's redirect to its log-in, the Login control posted with its view state, the
  dashboard, the content tree, a page's editor, the users.
- Checked by hand, not probed: editing a page's title in the editor and "Save and publish" (a postback of the whole
  editor form): the public page shows the new title.
- **CI (run 47179360862):** 20/20 on Linux and on Windows, setup 3/3 on both.

## Open problems

- [F170](../../FINDINGS.md#f170) (guide gap, #254): NHibernate 4's batcher, worked around in web.config.
- Not probed: search (`/en/nifty-search` pages render; a query wasn't run), file uploads, the Collaboration, Statistics
  and Targeting add-ons (separate projects, not built).
