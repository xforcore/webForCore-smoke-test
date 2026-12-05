# Kudu: migration notes

Status: verified, not migrated yet. https://github.com/projectkudu/kudu at `7e7e310d` (master, 2024-09-04, archived;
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
