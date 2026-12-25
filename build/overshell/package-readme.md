# OverShell.Terminal.Wpf

This is the **renderer library** for WPF developers.

Looking for [OverShell](https://moaidhathot.github.io/OverShell/), the Windows application?
**A terminal your AI knows how to use.** [Install the .NET tool](https://www.nuget.org/packages/OverShell)
or [download a signed Windows build](https://github.com/MoaidHathot/OverShell/releases/latest).

The Windows Terminal WPF control, built from source by [OverShell's fork of
microsoft/terminal](https://github.com/MoaidHathot/terminal/tree/overshell) for
[OverShell](https://github.com/MoaidHathot/OverShell). Two files, the same two the official
`WpfTerminalControl` pack target produces:

| File | What |
|---|---|
| `lib/net472/Microsoft.Terminal.Wpf.dll`, `lib/net8.0-windows7.0/Microsoft.Terminal.Wpf.dll` | the managed `HwndHost` control (`TerminalControl`, `TerminalContainer`, `ITerminalConnection`) |
| `runtimes/win-x64/native/Microsoft.Terminal.Control.dll`, `runtimes/win-arm64/native/...` | the native engine: the VT parser, the text buffer, the AtlasEngine renderer, the `HwndTerminal` C API |

Version `A.B.YYMMDD.N` means: upstream branch `A.B`, upstream base commit dated `YYMMDD`, fork
revision `N` on that base. The exact upstream commit and the list of patches applied on top of it are
in the repository's [`build/overshell/README.md`](https://github.com/MoaidHathot/terminal/blob/overshell/build/overshell/README.md)
and in the package's repository metadata (`commit`).

Native symbols (`Microsoft.Terminal.Control.pdb`, ~80 MB per platform) are not in the package;
they are attached to the matching GitHub release at
https://github.com/MoaidHathot/terminal/releases.

## 1.26.261221.1: Windows Terminal December servicing

Based on [Windows Terminal Preview v1.26.3552.0](https://github.com/microsoft/terminal/releases/tag/v1.26.3552.0).
Includes the upstream VT and Sixel fixes and preserves the fork's checked
palette lookup, transparency, composition mirrors and snapshots. The x64 Release
build pins MSVC 14.51 for compatibility with older processors.

## 1.26.260930.5: Sixel crash fix

Fix a native termination when applications display Sixel images, including the portrait
in `dnx MoaidHathot`. The checked palette lookup avoids an optimized MSVC hardening
failure while preserving native images, all 256 colors and bounds checking.

The compiled x64 DLL passes 16 native checks across opaque and composed hosts before
packaging. See the [diagnosis and regression coverage](https://github.com/MoaidHathot/terminal/blob/wpf-v1.26.260930.5/build/overshell/SIXEL.md).

## 1.26.260930.4: terminal previews

Read-only DirectComposition mirrors share a terminal's rendered surface while keeping
its original grid. Styled viewport snapshots retain colours, formatting and wide glyph
widths for opaque terminals. The [preview ABI](https://github.com/MoaidHathot/terminal/blob/overshell/build/overshell/PREVIEWS.md)
describes lifetime, threading and snapshot validation.

AI assistance was used for the fork-specific implementation, December sync and automated validation. The
fork's maintainer explicitly authorized publication under its contribution policy.

Licence: MIT, as upstream. Not affiliated with Microsoft; Windows Terminal is a trademark of
Microsoft Corporation.
