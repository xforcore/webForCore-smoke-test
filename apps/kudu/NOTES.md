# Kudu: migration notes

Status: blocked by F178 (webForCore#265, fixed in #266, not merged): 20/23 on Linux and Windows with webForCore 0.10.6 (CI), its three Web Pages pages failing to compile; 23/23 with #266 (a local 0.10.6.1 build). https://github.com/projectkudu/kudu at `7e7e310d` (master, 2024-09-04, archived;
the last commit). Licence: Apache-2.0 (checked on 2026-12-05). The web project is `Kudu.Services.Web`, .NET Framework
4.6 with System.Web.

## Assessment

Azure App Service's deployment and diagnostics engine (the "SCM" site): Web API 5.2.3, SignalR 2.1.1, OWIN and a few
MVC/Web Pages views on .NET Framework 4.5.2-4.6. Web project plus four libraries (Kudu.Console, Kudu.Contracts,
Kudu.Core, Kudu.Services). `scripts/wfc.cs assess` (webForCore 0.10.6): blocked: `appdomain-thread-abort`,
`web-references`, `windows-auth`, `windows-only`. Read, they are smaller than they sound:

- `web-references` (`Web.config:126`): a false positive, request filtering's `<remove segment="App_WebReferences" />`.
- `windows-auth` (`ProcessExtensions.cs:305`): a process's user name from its token, a diagnostics feature.
- `windows-only` (`RuntimeController.cs:52`): the registry's Windows build, in the runtime information API.
- `appdomain-thread-abort` (`ContinuousJobRunner.cs:280`): continuous WebJobs stopped with `Thread.Abort`, which .NET
  doesn't have (PlatformNotSupportedException).
- Kudu already has an `OSDetector` and ran on Linux under Mono once (App Service on Linux), so some paths are guarded.
- The real work: it expects App Service's environment (a site root, `HOME`, git and other executables, IIS's process
  model), set up by environment variables. **Go**, expecting environment findings; good Web API and SignalR coverage
  (the deployment and log-stream APIs, the process and file APIs).

## Migration

webForCore 0.10.6, webForCore-thirdparty 0.8.0 (WebActivatorEx).

1. `scripts/convert.cs` on Kudu.Services.Web with `--lib` Kudu.Contracts, Kudu.Core, Kudu.Services and Kudu.Console (the
   web project references the console's executable): SDK-style projects, `packages.config` kept as `.netfx`.
2. `Kudu.Services.Web.csproj`: `Infrastruture/BackgroundTask.cs` (sic) back in the build: the .NET Framework project
   lists it as `Infrastructure\BackgroundTask.cs`, the converter didn't find it and left it out; `NinjectServices` uses
   it. `App_Data` out of the default items: it is Kudu's home folder here (below), and Kudu writes files there.
3. **Packages** (NU1605 and NU1107 against webForCore's dependencies):
   - `Microsoft.CodeAnalysis.Analyzers` 2.9.8 removed (an analyzer; webForCore's Roslyn brings 5.x);
   - DotNetZip 1.15.0 → 1.16.0 (1.15 caps System.Security.Permissions below 6.0);
   - Kudu.Core's 14 ASP.NET Core 1.0 packages (Data Protection and its abstractions) removed for a
     `FrameworkReference` to `Microsoft.AspNetCore.App` (.NET 10's, newer); `SecurityUtility.cs` then names Azure's
     `DataProtectionProvider` in full (ASP.NET Core 2.0 added one of the same name, CS0104);
   - `NuGet.Core` with the `nugetcore` alias its .NET Framework reference had (`DummyReference.cs` uses
     `extern alias nugetcore`; convert.cs drops aliases);
   - `Microsoft.Diagnostics.Tracing.EventRegister` without its build step (`ExcludeAssets="build"`): it runs
     `eventRegister.exe`, a Windows program;
   - Kudu.Services: `webForCore.Web.Http` and `webForCore.Net.Http.Formatting`, which convert.cs didn't add for a library
     of Web API controllers without WebHost (fixed in convert.cs for the next app).
4. **Ninject 3.2.2 → 3.3.6, Ninject.Web.Common 3.2.3 → 3.3.2 with Ninject.Web.Common.WebHost 3.3.2** (the guide's
   versions): 3.2's module loader made an AppDomain (`AppDomain.Evidence`, MissingMethodException). `NinjectServices.cs`
   imports `Ninject.Web.Common.WebHost` for `NinjectHttpModule`.
5. Kudu.Core: `Scripts/` copied to the output (the .NET Framework project copied 15 of its files with
   `CopyToOutputDirectory`, which convert.cs didn't keep), and `starter.sh` executable (F179).
6. Kudu.Core's Linux paths (F179): `/usr/bin/xbuild` and `/usr/bin/npm-cli.js` returned without checking that they exist.

## Smoke

- `env` (app.toml): `HOME` is the web project's `App_Data` (`{site}`, a runner feature added for this: Kudu's home
  folder, with its site, logs and deployments; webForCore creates App_Data before Kudu starts, Kudu's .gitignore
  ignores it), `KUDU_RUN_USER` for its Linux mode.
- **webForCore 0.10.6 (Linux):** 20/23 (16 probes and the 7 forbidden paths), from a clean checkout with the overlay:
  the REST API's settings, source control info, the virtual file system, deployments, WebJobs, a folder as a zip, the
  debug console's SignalR negotiation; verbs: a file written through the vfs (PUT), read back and listed, a command run
  (POST), the file deleted (DELETE) and gone. The home page, the environment page and the debug console fail to
  compile (F178).
- **CI (run 47538907903):** 20/23 on Linux and on Windows, the same three pages (F178).
- **With #266's packages (a local 0.10.6.1 build, Linux):** 23/23.
- **Round 0.10.7 (CI run 48193728113):** 23/23 on Linux, 22/23 on Windows: the debug console's probe looked for the
  Linux console's `KuduExecConsole`; Kudu renders `WindowsConsole.cshtml` on Windows (as on IIS), so the probe checks the
  page's title now.

## Open problems

- [F178](../../FINDINGS.md#f178) (webForCore bug, #265): fixed in 0.10.7.
- [F179](../../FINDINGS.md#f179) (app/environment): Kudu's Linux mode; `/api/environment`, processes and runtime
  diagnostics don't work on Linux (not probed).
- Not probed: git push deployments (the `/git` endpoint; needs a git client), zip deployments (a binary body), WebJobs
  runs, site extensions from a gallery, the log stream.
