## December servicing update

Based on [Windows Terminal Preview v1.26.3552.0](https://github.com/microsoft/terminal/releases/tag/v1.26.3552.0).
The update includes upstream input, VT parsing, text buffer and Sixel fixes.
The fork keeps its checked 256-colour palette lookup, translucent backgrounds,
read-only preview mirrors and styled snapshots. The x64 Release build pins
MSVC 14.51 to follow Microsoft's [compatibility correction for processors
without AVX](https://github.com/microsoft/terminal/issues/21082).

AI assistance was used for this maintainer-requested sync, conflict resolution,
build updates and automated verification. This release is for the OverShell fork.
