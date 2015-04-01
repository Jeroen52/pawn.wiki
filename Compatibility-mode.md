One of the features added in this compiler is a so called *compatibility mode*.

When running in this mode, the compiler will aim for best compatibility with the official SA-MP compiler, even on Linux. You can enable compatibility mode by passing `-Z` to pawncc at the command line or by adding `#pragma compat 1` to your script.

Below is the list of things that are different in compatibility mode:

1. `__Pawn` constant remains unchanged (that is, `0x0302`).
2. Automatic `#include` guards are enabled: `_inc_filename` symbols will be generated as usual.
3. Windows path separators (`\`) in `#include` directives are converted to native path separators on non-Windows platforms. On Linux they correspond to `/`.