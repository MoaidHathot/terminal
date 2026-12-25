# OverShell's fork of Windows Terminal

This branch (`overshell`) is [microsoft/terminal](https://github.com/microsoft/terminal) plus a
short series of commits, kept rebaseable, that exists for one reason: to build the **Windows
Terminal WPF control** from source as the NuGet package **`OverShell.Terminal.Wpf`**, with the
patches [OverShell](https://github.com/MoaidHathot/OverShell) needs and upstream does not ship.
Everything the fork adds lives under `build/overshell/` and `.github/workflows/overshell-*.yml`;
upstream files are touched only where a patch needs them, so a sync is a rebase, not a merge.

The consumer treats the result as a *distributable*, not as source: OverShell references the
package by version and upgrades by bumping it. Upstream moves on, the fork rebases, a new version
comes out, the consumer bumps. No submodule, no vendored binaries, no build of this tree on the
consumer's machine.

## What is in the package

Exactly what upstream's own `WpfTerminalControl` pack target produces (minus the 80 MB native PDBs,
which go to the GitHub release instead):

| | |
|---|---|
| `lib/net472/`, `lib/net8.0-windows7.0/` | `Microsoft.Terminal.Wpf.dll` - the managed `HwndHost` control (`src/cascadia/WpfTerminalControl`) |
| `runtimes/win-x64/native/`, `runtimes/win-arm64/native/` | `Microsoft.Terminal.Control.dll` - parser, buffer, AtlasEngine renderer, the `HwndTerminal` C API (`src/cascadia/TerminalControl`) |

Assembly and file names stay upstream's so the patch surface stays minimal; only the package id is
ours (`Microsoft.*` ids are reserved on nuget.org anyway).

## Versions

`A.B.YYMMDD.N`: upstream release branch `A.B`, the date of the upstream base commit, and the fork's
revision on that base. `build/overshell/UPSTREAM` records the base (`commit=`, `version=A.B.YYMMDD`, `runner=`);
a release tag is `wpf-v<version>.<N>`. So `1.25.260302.1` is the first fork build of upstream commit
`9ae724a` (2026-03-02, the 1.25 line - the same commit the third-party `CI.Microsoft.Terminal.Wpf
1.25.260303002` was built from; unchanged upstream bits, tagged on `rel/1.25.260302.1`), and
`1.25.260302.2` the second, with patches 2 and 3. `1.26.260930.1` is the first build on upstream
`v1.26.2734.0` (2026-09-30), the series rebased by the first sync; `1.26.260930.2` the same source,
the first package whose binaries are signed (see *Signing*); `1.26.260930.3` adds patch 4 (the
premultiplication fix - a translucent body is the theme's colour, not a red one).
`1.26.260930.4` adds read-only live composition mirrors and styled viewport snapshots.
`1.26.260930.5` fixes the optimized Sixel palette lookup crash and gates releases
on native image regression checks in both opaque and composed hosts.
`1.26.261109.1` follows `v1.26.3133.0`. `1.26.261221.1` follows the December
servicing release [v1.26.3552.0](https://github.com/microsoft/terminal/releases/tag/v1.26.3552.0),
keeping the checked palette lookup alongside the new Sixel buffer handling.

## The patch series

Version `1.26.260930.4` adds composition mirrors and styled viewport snapshots; the ABI
and validation contract are described in [PREVIEWS.md](PREVIEWS.md).

Each commit on top of upstream, oldest first. A sync rebases exactly these.

| # | What | Upstream files touched |
|---|---|---|
| 1 | **Build + publish infrastructure**: `build/overshell/` (this README, `Build.ps1`, `Pack.ps1`, the nuspec, `UPSTREAM`), `.github/workflows/overshell-{ci,release,sync}.yml`, `.github/dependabot.yml`, `CODEOWNERS` | none |
| 2 | **Composed rendering mode** (`TERMINAL_CREATE_COMPOSED`, `CreateTerminalEx`, `TerminalSetBackgroundOpacity`, `TerminalUpdateComposition`; `TerminalControl.UseComposition` / `BackgroundOpacity`): the terminal renders into a composition surface that the library wraps in a DirectComposition visual on the host's top-level window, over an input-only child HWND (`WS_EX_NOREDIRECTIONBITMAP`, which upstream itself adopted in 1.26), so the swap chain keeps its alpha and the default background can be translucent over the window's backdrop. One composition device per process, one target per top-level window; the visual follows the child's position, size, visibility and re-parenting. Existing callers see no change. | `src/cascadia/TerminalControl/HwndTerminal.{cpp,hpp}`, `dll/Microsoft.Terminal.Control.def`, `src/cascadia/WpfTerminalControl/{NativeMethods,TerminalContainer,TerminalControl.xaml}.cs`, and in the engine: `TargetSettings.undoXamlScale` + `AtlasEngine::SetUndoXamlScale` (the SwapChainPanel scale compensation gets an off switch: `common.h`, `AtlasEngine.{h,api.cpp,r.cpp}`) |
| 3 | **dcomp.dll for the composition path**: `AtlasEngine::_createSwapChain` loads `dcomp.dll` when no XAML host has (under WPF or plain Win32 `GetModuleHandle` returned null and the first frame threw, silently). A one-line fix worth sending upstream. | `src/renderer/atlas/AtlasEngine.r.cpp` |
| 4 | **Per-channel premultiplication**: `u32ColorPremultiply` divided the packed red/blue pair by 255 as one integer, so blue's remainder spilled into red at every alpha but 0 and 255 - `#0C0C0C` at 0.85 came out `#400A0A` premultiplied, a visibly red body. Upstream never meets it (its default background carries alpha 0 or 255: `til::color` to `COLORREF` drops alpha); the composed mode's `TerminalSetBackgroundOpacity` is the first caller with an alpha in between. Each channel is now scaled on its own; `static_assert`s pin the five cases. Worth sending upstream as a correctness fix. | `src/renderer/atlas/Backend.h` |
| 5 | **Read-only previews**: composition mirrors share the rendered surface without resizing the PTY; bounded, versioned snapshots retain cell colours/styles and wide glyphs for opaque-mode fallback. Preview tokens are released on disposal/source teardown and short-lived composition targets are pruned. See [PREVIEWS.md](PREVIEWS.md) for the ABI and automated evidence. | `src/cascadia/TerminalControl/HwndTerminal.{cpp,hpp}`, `dll/Microsoft.Terminal.Control.def` |
| 6 | **Sixel palette lookup**: use the checked `std::array::at` accessor to avoid MSVC 19.51 optimizing the hardened byte-indexed `operator[]` into an unconditional fail-fast. Native image output remains enabled, with all 256 palette entries and STL hardening retained. The built-DLL regression runs in opaque and composed hosts before CI/release packaging. See [SIXEL.md](SIXEL.md). | `src/terminal/adapter/SixelParser.cpp` |

| 7 | **Shell commands**: owner-thread `TerminalReadCommand` returns the most recent completed OSC 133 command, its status and rendered output. `TerminalScrollToPrompt` moves the viewport without sending input. [ABI and verification](RELEASE-1.26.261221.4.md). | `src/cascadia/TerminalControl/HwndTerminal.{cpp,hpp}`, `dll/Microsoft.Terminal.Control.def` |

**AI assistance disclosure:** the preview implementation, Sixel correction, command marks and automated
validation used AI assistance. The fork's maintainer explicitly authorized publication
under `AGENTS.md`'s maintainer-permission provision.

Why a child HWND stays: it keeps focus, keyboard, mouse (hit-testing is rect-based, so a window with
no pixels still gets the mouse), text services (IME) and UI Automation exactly as upstream has them;
only the pixels moved. Spike 8 / 8b in the OverShell repository (`spikes/dcomp-transparency`) are the
measurements behind the shape: a composition swap chain blends with the backdrop only as a visual on
the **top-level** window (a child-HWND target is non-deterministic, an HWND swap chain ignores alpha),
and a non-redirected child under a `topmost` target still hit-tests. A host must switch
`WS_CLIPCHILDREN` off on that window: WPF cannot repaint under a child HWND, so anything it painted
there before the child covered it would stay as a ghost under the translucent terminal.

Sending the patches upstream, with the issue and pull request texts ready to paste, is
[UPSTREAMING.md](UPSTREAMING.md); the branches `upstream/atlas-dcomp-load` and
`upstream/wpf-composed-rendering` sit on upstream `main` with nothing of the fork's own in them.

## How a release happens

1. CI is green on `overshell` (`overshell-ci`: build x64 and pack; ARM64 on request).
2. A maintainer pushes a tag: `git tag wpf-v1.25.260302.1 && git push origin wpf-v1.25.260302.1`.
3. `overshell-release` builds x64 and ARM64 on GitHub-hosted runners, packs, creates the GitHub
   release with the package, the native PDBs and `SHA256SUMS.txt`, then pushes the package to
   nuget.org through **Trusted Publishing**: `NuGet/login` exchanges the job's OIDC token for a
   one-hour API key against a policy on nuget.org that names this repository and this workflow
   file (`overshell-release.yml`). The only secret is `NUGET_USER`, the nuget.org profile name,
   which is public anyway. A dispatched run of the same workflow is a dry run: build and pack
   with a given version, package left as a workflow artifact, nothing tagged or pushed.
4. OverShell bumps `OverShell.Terminal.Wpf` in its `Directory.Packages.props`.

## How a sync happens

The first real run (base `9ae724a` -> `v1.26.2734.0`) ended in
[issue #2](https://github.com/MoaidHathot/terminal/issues/2), as it should: upstream added a
`.github/dependabot.yml` since the base, as the fork did, so the rebase stops on that file. The
resolution is the human's - merge the two Dependabot files - and a 1.26 base will also want
`vars.OVERSHELL_RUNNER` moved to a VS 2026 image if upstream's toolset floor moved with it.

`overshell-sync` runs weekly (and on demand, optionally with an explicit upstream ref): it finds
upstream's newest `vA.B.C.D` tag, rebases the patch series from the recorded base onto it on a
`sync/<tag>` branch, updates `UPSTREAM`, pushes, opens a pull request and starts `overshell-ci` for
it. Conflicts leave an issue with the file list instead. A human reviews the PR, checks CI, merges,
then tags. Nothing is merged or published without a person.

**How a sync lands.** Not with the merge button. The branch *is* "upstream plus the patch series",
and a merge commit would end that - the next rebase would have nothing linear to replay - so a
reviewed, green sync branch replaces `overshell` outright:

```powershell
git fetch origin
git push --force-with-lease=overshell:$(git rev-parse origin/overshell) origin sync/<tag>:overshell
```

GitHub marks the pull request merged (its head is now the base), the branch ruleset lets only the
repository administrator force-update `overshell` (the sync branch, like any other, takes normal
pushes), and the next sync rebases from the new base recorded in `UPSTREAM`. If `overshell` moved
after the sync branch was cut, cherry-pick those commits onto the sync branch first and let CI run
again. Each sync leaves one "sync to upstream" commit (the `UPSTREAM` update) in the series; they
re-apply cleanly on the next rebase and are harmless, if a little noisy.

Two things to expect from upstream over time:

- **Toolset moves.** This base wants Visual Studio 2022 (v143) and the 10.0.22621 SDK, which only
  the `windows-2022` runner has; 1.26 and `main` want VS 2026 (v145) and the 10.0.26100 SDK, which
  `windows-latest` has. The runner is part of the tree (`runner=` in `UPSTREAM`): the sync picks
  `windows-latest` when the target's `common.build.pre.props` names v145, so each branch builds on
  the image it needs; the repository variable `OVERSHELL_RUNNER` overrides for a one-off.
- **The pack target changes.** Upstream's `WpfTerminalControl.csproj` collects the native DLLs
  itself; we pack with our own nuspec from the built files, so that target's shape does not matter.

## Building locally

What the tree's base needs (`UPSTREAM`, `runner=`): for a 1.26 base, Visual Studio 2026 with
*Desktop development with C++* **and the C++ (v145) Universal Windows Platform tools**
(`Microsoft.VisualStudio.ComponentGroup.UWP.VC`) plus the 10.0.26100 SDK; for a 1.25 base the
same with Visual Studio 2022 (v143) and the 10.0.22621 SDK; PowerShell 7. The UWP C++ tools are
the part a "Desktop C++" install lacks: every project on the `TerminalControl` path is C++/WinRT
built as a Windows Store (AppContainer) component (`OpenConsoleUniversalApp` in
`src/cppwinrt.build.pre.props`), and without that component MSBuild stops with MSB8036 (no SDK
for the Windows Store application type) or MSB8020 (no `v145` Windows Store toolset) - the
repository's `.vsconfig` lists it, and opening `OpenConsole.slnx` in Visual Studio offers to
install it. `Build.ps1` checks before building and prints the installer command when something
is missing:

```powershell
& 'C:\Program Files (x86)\Microsoft Visual Studio\Installer\setup.exe' modify --installPath 'C:\Program Files\Microsoft Visual Studio\18\Enterprise' --add Microsoft.VisualStudio.ComponentGroup.UWP.VC --passive --norestart
```

For this base install **MSVC Build Tools v14.51 for x64/x86**
(`Microsoft.VisualStudio.Component.VC.14.51.x86.x64`) in VS 2026 as well. The
x64 Release configuration uses that toolset for both vcpkg and MSBuild. This
matches Microsoft's [non-AVX compatibility fix](https://github.com/microsoft/terminal/issues/21082).
The CI and release workflows request the side-by-side component on disposable
GitHub runners. On developer machines a missing compiler is reported before restore.

```powershell
./build/overshell/Build.ps1 -Platform x64 -Wpf       # bin\x64\Release\Microsoft.Terminal.Control\, bin\...\WpfTerminalControl\
./build/overshell/Build.ps1 -Platform ARM64
./build/overshell/Pack.ps1 -Version 0.0.1-local       # artifacts\packages\OverShell.Terminal.Wpf.0.0.1-local.nupkg
```

Run the Sixel regression against the actual x64 release DLL after building:

```powershell
./build/overshell/Test-Sixel.ps1
```

Every restore reads the repository's `NuGet.Config` and nothing else (`-ConfigFile` for
`nuget.exe`, `RestoreConfigFile` for MSBuild), so a machine whose global NuGet configuration maps
packages to feeds of its own does not break the WPF project's restore.

`Build.ps1` is a port of the `buildWPF` path of upstream's Azure Pipelines job
(`build/pipelines/templates-v2/job-build-project.yml`): vcpkg from Visual Studio, `VCToolsVersion`
pinned to the selected compiler, the three restores, then
`msbuild OpenConsole.slnx /t:Terminal\Control\TerminalControl;Terminal\wpf\WpfTerminalControl`.

## Signing

Upstream signs its CI output with Microsoft's certificate through internal tooling, which a fork
cannot use, so the binaries this fork builds are unsigned unless an **Azure Artifact Signing**
account (Public Trust certificate profile; an Entra app with a federated credential for GitHub
OIDC) is wired in through six secrets on the repository's `release` environment - the same six
OverShell's own `release.yml` names:

| Secret | What |
|---|---|
| `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` | the Entra app (no client secret; OIDC) |
| `AZURE_SIGNING_ENDPOINT` | e.g. `https://wus3.codesigning.azure.net` (the account's region) |
| `AZURE_SIGNING_ACCOUNT`, `AZURE_SIGNING_PROFILE` | the account and the certificate profile |

With them present, the release's `pack` job signs `Microsoft.Terminal.Control.dll` (x64, arm64) and
`Microsoft.Terminal.Wpf.dll` (both target frameworks) before packing, and refuses to pack unless
every one of them verifies. Without them the package ships unsigned and says nothing; OverShell's
release then signs the two binaries with its own certificate when *it* has one (its signing
catalogue takes them only while they are unsigned).

**As configured.** One account (`MoaidHathot`, West US 3) and its one Public Trust certificate
profile serve every project of the owner's - the Basic tier allows exactly one profile of that
type, so the profile is shared, and the certificate's subject is the owner's validated identity
either way. Each project has its own Entra app registration, so one can be revoked without the
others: *Shubbak release signing* for Shubbak, *OverShell release signing* for this fork and for
OverShell (two federated credentials, one per repository), each app assigned **Artifact Signing
Certificate Profile Signer** on the profile and nothing else. Wiring another repository up:

1. Entra ID > App registrations > the app > *Certificates & secrets* > *Federated credentials* >
   *GitHub Actions deploying Azure resources*: organization `MoaidHathot`, repository `<repo>`,
   entity type *Environment*, name `release`. Issuer `https://token.actions.githubusercontent.com`,
   audience `api://AzureADTokenExchange`. The subject must be what GitHub puts in the token, and
   since 2026 that carries the owner's and the repository's numeric ids:
   `repo:MoaidHathot@8770486/<repo>@<repository id>:environment:release` (`gh api repos/MoaidHathot/<repo> --jq .id`;
   `azure/login` prints the subject it received under *Federated token details* when it fails).
   No client secret is ever created. An app takes up to 20 credentials.
2. The signing account (or just the certificate profile) > *Access control (IAM)* > add the role
   **Artifact Signing Certificate Profile Signer** to the app's service principal (search by the
   app's name; the picker lists users only by default). Owner/Contributor do not grant signing.
3. The six secrets above on the repository's `release` environment. `AZURE_SIGNING_ENDPOINT` is the
   account's region: `https://<region>.codesigning.azure.net` (`wus3`, `eus`, `weu`, ...); a region
   mismatch is a 403.
4. Rehearse with a dispatched run (nothing is published), then push a `wpf-v*` tag; the `pack`
   job's *Verify the signatures* step prints every file's signer.

The action signs PE files (Authenticode). The `.nupkg` itself is not author-signed: nuget.org would
need the certificate registered on the account, and Artifact Signing rotates it every three days.

## Safety
- Workflows run with a read-only `GITHUB_TOKEN`; the release job alone gets `contents: write` and
  `id-token: write`, the sync job `contents`/`pull-requests`/`issues`/`actions: write`. The
  repository setting *Allow GitHub Actions to create and approve pull requests* is on for the
  sync job's pull request (it is the only workflow here that opens one; a fork's pull request still
  runs with a read-only token); issues are enabled so a conflict has somewhere to go. The sync job
  uses the REST endpoints for both: the GraphQL `createIssue` mutation refuses a forked
  repository's `GITHUB_TOKEN`.
- CI uses `pull_request`, never `pull_request_target`: a fork's PR runs with no secrets and cannot
  publish. Release and sync refuse to run outside `MoaidHathot/terminal`.
- Third-party actions are pinned to commit SHAs; Dependabot keeps them current.
- Publishing cannot happen from a laptop: there is no API key to leak, and the nuget.org policy is
  bound to this repository and workflow.

Security issues in the fork's own code (the patches, the scripts, the workflows): see the
[OverShell security policy](https://github.com/MoaidHathot/OverShell/blob/main/SECURITY.md).
Issues in Windows Terminal itself belong to Microsoft (`SECURITY.md` at the repository root).

## Licence

MIT, as upstream (`LICENSE`). Not affiliated with Microsoft; Windows Terminal is a trademark of
Microsoft Corporation.
