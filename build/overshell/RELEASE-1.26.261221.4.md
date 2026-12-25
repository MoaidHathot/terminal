# Command output and prompt navigation for WPF

Two additive flat APIs on the 1.26.261221 base, for the terminal child HWND on
its owner thread. Neither inspects input nor changes the selection or clipboard.

* `TerminalReadCommand(HWND, uint32_t* code, wchar_t** line, wchar_t** output)`:
  query on demand, after the shell reports `OSC 133;D;status`. Looks back up to
  eight prompt marks. Returns rendered UTF-16 text with soft wraps joined and
  CRLF between hard lines. Free both strings with `CoTaskMemFree`. Returns
  `E_BOUNDS` beyond 2 Mi UTF-16 units per field. This is the retained terminal
  buffer, not raw stdout/stderr or a record of overwritten or evicted rows.
* `TerminalScrollToPrompt(HWND, int direction)`: -1 for previous, +1 for next,
  relative to the top visible row. Clamps to the live viewport.

`S_OK` for success, `S_FALSE` if no suitable mark, failed HRESULT for an error.
`build/overshell/Test-Sixel.ps1` also exercises the command API against the real
opaque and composed x64 controls before packaging. AI assistance disclosed with
permission from the fork maintainer.
