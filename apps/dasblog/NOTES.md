# DasBlog: migration notes

Status: migrated (webForCore 0.10.6, 24/24 on Linux and Windows, round 0.10.6). F171 was fixed in 0.10.5, F172 (the post editor) in 0.10.6.
https://github.com/shanselman/dasblog at `036f9f29` (master, 2018-02-10). Found on 2026-12-03 by checking ASP.NET 4.x
applications not in the catalog; the repo, licence (MIT), web project and its `<TargetFrameworkVersion>` (v4.5,
System.Web, Web Forms) were checked through the GitHub API.

## Assessment

DasBlog 2.x, the Web Forms blog engine (newtelligence's, later maintained by Scott Hanselman): posts, comments and
statistics in XML files under the site (`content/`, `logs/`), no database; ASMX web services (RSS, Atom, MetaWeblog
editing); its own HTTP modules (URL and title rewriting, HTTP compression). .NET Framework 4.5, with .NET Framework
DLLs checked in under `lib/` (DotNetOpenAuth, FreeTextBox, CookComputing.XmlRpc, BasicFrame's BasicDatePicker,
blowery's HttpCompress, ...). Web project plus seven libraries, one of them VB (`WebControlCaptcha`, .NET 3.5).
`scripts/wfc.cs assess`: blocked: Windows authentication (`ImpersonationSharing.cs`, `Global.asax.cs:115`) and
`Thread.Abort` (`Global.asax.cs:192-204`, in `Application_End`).

- Windows impersonation: DasBlog impersonates the application's own identity around every content read and write
  (`Impersonation.Impersonate()`, the identity from `WindowsIdentity.GetCurrent()` on the first request), so it changes
  nothing: made a no-op on .NET (Migration, 3).
- `Thread.Abort`: only in `Application_End`, to stop its mail threads; it throws on .NET at shutdown. Not changed.
- **Go.**

## Migration

1. `scripts/convert.cs` on the web project with `--lib` for `newtelligence.DasBlog.Runtime`, `.Runtime.Proxies`,
   `.Util`, `.Web.Core`, `.Web.Services`, `Lesnikowski.Pawel.Mail.Pop3` and `Subtext.Akismet`: SDK-style projects with the
   webForCore 0.10.4 packages; the checked-in DLLs kept as `HintPath` references.
2. `WebControlCaptcha.vbproj` by hand (the converter handles C# only): an SDK-style VB project, net10.0, the original's
   Option settings, `MyType` `Empty` (no `My.` use), the webForCore package.
3. Impersonation (`newtelligence.DasBlog.Runtime.Proxies/ImpersonationSharing.cs`): on .NET, `Impersonate()` returns
   a context whose `Undo()` and `Dispose()` do nothing (.NET has no `WindowsImpersonationContext`, and Linux no Windows
   identities); its five callers (`DayEntry`, `DayExtra`, `SiteConfig`, `SeoMetaTags`, and `using` in
   `LoggingDataService`) declare it with `var`. `Global.asax.cs` reads `WindowsIdentity.GetCurrent()` on Windows only.
4. Design-time classes (`System.Web.UI.Design` doesn't exist on .NET; webForCore MIGRATING.md, #144):
   `BookControlDesigner` and `ShadowBoxDesigner` in `#if NETFRAMEWORK`, and their `[Designer(typeof(...))]` by name.
5. `newtelligence.DasBlog.Web.Core`: `webForCore.Web.Mobile` (`SharedBasePage` uses System.Web.Mobile's device
   capabilities).
6. `newtelligence.DasBlog.Web.Services`: `GenerateResourceUsePreserializedResources` and `System.Resources.Extensions`
   (a .resx with an image: MSB3822; MIGRATING.md, #36).
7. `newtelligence.DasBlog.Web`: `licenses.licx` out of the build (MSB4803: .NET's MSBuild has no license compiler; F173).
   It lists FreeTextBox, whose free edition needs no compiled license.

Not changed: `SiteConfig/site.config`'s `<Root>` is `http://localhost:9655/DasBlog/`, which DasBlog writes into links
and redirects (after signing in, for example); the probes request paths on the server and don't follow redirects. Its
`<EntryEditControl>` names `newtelligence.DasBlog.Web.FreeTextBoxAdapter`, a class this version of the source doesn't
have (the editor falls back).

## Smoke

- **webForCore 0.10.4 (Linux):** builds; smoke 7/21 (only the forbidden paths): every page is a Configuration Error,
  "Section or group name 'uri' is already defined" (F171: web.config declares `uri` as .NET Framework's machine.config
  does).
- **webForCore main with #256 (packed locally as 0.10.4.3, Linux):** 21/21 (14 probes and the 7 forbidden paths): the home
  page with the sample post, its permalink through DasBlog's title rewriting, the archives, a category, a search, the
  RSS and Atom feeds (ASMX), a theme's stylesheet; signing in (the LoginBox control posted with its view state; 302),
  the site's configuration, the user's settings, the event log and the referrers.
- **Round 0.10.5 (webForCore 0.10.5, CI):** 21/21 on Linux and on Windows.
- **The post editor (F172):** three probes after it: the editor (with the date picker's text box), a post saved through
  it (its postback, with the view state, 302), and the post on the home page. On 0.10.5 the editor is a parser error
  (the first fails, so the next two do); with webForCore#262's packages (a local 0.10.5.2 build, Linux) 24/24. The
  post is written to `content/`, which the app's `.gitignore` covers.
- **Round 0.10.6 (webForCore 0.10.6, CI):** 24/24 on Linux and on Windows.

## Open problems

- [F171](../../FINDINGS.md#f171) (webForCore bug, #255): fixed in 0.10.5.
- [F172](../../FINDINGS.md#f172) (webForCore gap, #257): the post editor failed parsing (BasicDatePicker's designer);
  fixed in 0.10.6.
- `SyndicationService.asmx`'s help page (the service description) is a 500, "Cannot serialize member of type
  RssRoot: XmlAnyElement can only be used with classes of type XmlNode or a type deriving from XmlNode" while
  reflecting `GetRss`; the feeds themselves work. The app's own: `GetRss` is `[return: XmlAnyElement] RssRoot`, and
  XmlSerializer's reflection importer rejects `[XmlAnyElement]` on a type that isn't an `XmlNode` on .NET Framework
  too (its `XmlIllegalAnyElement` error); the help page and WSDL reflect every method, the feed is written by the
  service itself.
- Not probed: comments, the MetaWeblog API (XML-RPC), e-mail posting, the mail threads.
