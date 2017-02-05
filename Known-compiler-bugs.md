The table contains a brief description of known compiler bugs and their current status.

Description                                                          | Status
:--------------------------------------------------------------------|:-----------
Returning string literals directly crashes the compiler              | [Fixed][1]
Using string literals in ternary operator results in a compile error | [Fixed][2]
Calling a function at global scope crashes the compiler              | [Fixed][3]
Calling an unused native function with SYSREQ.C doesn't work         | [Fixed][4]
Function names are resolved to invalid addresses in #emit code       | [Fixed][5]
Lines cannot be longer than 512 characters                           | [Fixed?][6]
Using the CALL instruction in #emit crashes the compiler             | [Fixed][7]
Functions with tag result are skipped if used before forwarded       | [Fixed][8]
Inline assembly following a conditional block becomes part of it     | Unresolved
Returning a string from a variadic function causes a run-time crash  | [Fixed][10]
Unrecognized assembly instructions crash the compiler                | [Fixed][11]
find_symbol() prefers global symbols over ones in the current file   | [Fixed][12]
The #file directive does not add files to debug info                 | [Fixed][13]
Conditional compilation doesn't work with #emit directives           | [Fixed][14]
Negative and floating-point numbers don't work in `#emit`            | Fixed ([#128][pr-128], [#133][pr-133])
Global variables are omitted from AMX even when used without warning | [Fixed][16] ([#131][issue-131])

Originally based on [Known Runtime/Compiler PAWN Bugs][topic] by Y_Less.

**Note:** This table does not include bugs that are not found in the official SA-MP compiler.

[1]: https://github.com/Zeex/pawn/commit/6133e9d1835b642c6b314e70a06619d004d6c69a
[2]: https://github.com/Zeex/pawn/commit/764b373e38a33ccd18b7fd50fc02539f2d60d8b1
[3]: https://github.com/Zeex/pawn/commit/c20d9cb33b45a4ce15f34b4536dd01b8c41ee214
[4]: https://github.com/Zeex/pawn/commit/569f8118048f46012c583bb45fb9d59aca6f7114
[6]: https://github.com/Zeex/pawn/blob/patches/line_length.patch
[5]: https://github.com/Zeex/pawn/commit/eba8474294c1c106dd6e4f62a73160798f16458d
[7]: https://github.com/Zeex/pawn/commit/8d238c483007c681f680d91b8656906f01ea7de0
[8]: https://github.com/Zeex/pawn/commit/6592db03fd2ac7969ec983a2ddd1eea6b95f5795
[10]: https://github.com/Zeex/pawn/commit/1d1244c2f04845051ef94f5455b18703b59e113f
[11]: https://github.com/Zeex/pawn/commit/80eceb586df6fd4f4999c8ace2c2989dcd9c2785
[12]: https://github.com/Zeex/pawn/commit/e35f9c9a21a6671f1dbf032f8dbcd27145774655
[13]: https://github.com/Zeex/pawn/commit/e04192699c9c25df7222f2386f5467cd27e09aa6
[14]: https://github.com/Zeex/pawn/commit/6aa5ae3b00cb7919555200df67d2911a4d6d3643
[pr-128]: https://github.com/Zeex/pawn/pull/128
[pr-133]: https://github.com/Zeex/pawn/pull/133
[16]: https://github.com/Zeex/pawn/commit/f9e9c181dd49aa8c3f7c0b7292dd2dce9f9f4bcf
[issue-131]: https://github.com/Zeex/pawn/issues/131
[topic]: http://forum.sa-mp.com/showthread.php?t=355877