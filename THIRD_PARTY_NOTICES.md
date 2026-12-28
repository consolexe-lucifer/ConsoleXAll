# Third-Party Notices

ConsoleXAll is an independent native Windows application written in Rust. It
does not include third-party icon packs or copied visual assets.

## Rust Crates

Windows x86_64 Release build runtime components (74 runtime crates, plus
compile-time proc-macro and build dependencies):

| Component | License | Original copyright holder(s) |
|---|---|---|
| [tiny-skia](https://github.com/RazrFalcon/tiny-skia) / tiny-skia-path (`0.11.4`) | BSD-3-Clause | Google Inc. (2011); Yevhenii Reizner (2020) |
| [arrayref](https://github.com/droundy/arrayref) (`0.3.9`, via tiny-skia) | BSD-2-Clause | David Roundy (2015) |
| [rustybuzz](https://github.com/RazrFalcon/rustybuzz) (`0.14.1`, via cosmic-text) | MIT | HarfBuzz developers; Evgeniy Reizner (2020) |
| [fontdb](https://github.com/RazrFalcon/fontdb) (`0.16.2`, via cosmic-text) | MIT | Yevhenii Reizner (2020) |
| [color_quant](https://github.com/image-rs/color_quant) (`1.1.0`), [libm](https://github.com/rust-lang/compiler-builtins) (`0.2.16`), [simd-adler32](https://github.com/mcountryman/simd-adler32) (`0.3.10`), [strict-num](https://github.com/RazrFalcon/strict-num) (`0.1.1`), [zmij](https://github.com/dtolnay/zmij) (`1.0.23`) | MIT | PistonDevelopers; Jorge Aparicio & musl/Sun/Arm upstream authors; Marvin Countryman; Yevhenii Reizner; zmij authors |
| [cosmic-text](https://github.com/pop-os/cosmic-text) (`0.12.1`) | MIT OR Apache-2.0 | System76 (2022) |
| [serde](https://serde.rs/) / serde_core (`1.0.230`), serde_json (`1.0.157`) | MIT OR Apache-2.0 | serde / serde_json authors |
| [windows](https://github.com/microsoft/windows-rs) / windows-core (`0.58.0`) and `windows-*` runtime crates | MIT OR Apache-2.0 | Microsoft Corporation |
| [image](https://github.com/image-rs/image) (`0.24.9`, `png`, `jpeg`, `webp` features) | MIT OR Apache-2.0 | image-rs contributors |
| [unicode-linebreak](https://github.com/axelf4/unicode-linebreak) (`0.1.5`) | Apache-2.0 | unicode-linebreak contributors |
| [self_cell](https://github.com/Voultapher/self_cell) (`1.3.0`) | Apache-2.0 (elected from `Apache-2.0 OR GPL-2.0-only`) | self_cell contributors |
| [slotmap](https://github.com/orlp/slotmap) (`1.1.1`), [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs) (`0.6.9`) | Zlib | Orson Peters (2021); Trifecta Tech Foundation (2024) |
| [unicode-ident](https://github.com/dtolnay/unicode-ident) (`1.0.27`), [unicode-properties](https://github.com/unicode-rs/unicode-properties) (`0.1.5`) | (MIT OR Apache-2.0) AND Unicode-3.0 | Unicode, Inc. (1991-2023 / 1991-2026); The Rust Project Developers |
| [winresource](https://github.com/mxre/winresource) (`0.1.23`, build dependency) | MIT | winresource contributors |

Complete verbatim copyright notices and license texts are bundled alongside the
application:

- [`LICENSE`](LICENSE) — ConsoleXAll MIT License
- [`licenses/THIRD_PARTY_LICENSES.txt`](licenses/THIRD_PARTY_LICENSES.txt) — verbatim original copyright notices and license texts for all 74 redistributed runtime crates (and inventory of the 4 compile-time proc-macro crates)
- [`licenses/LICENSE-APACHE-2.0.txt`](licenses/LICENSE-APACHE-2.0.txt) — full Apache License, Version 2.0 text
- [`licenses/LICENSE-UNICODE-3.0.txt`](licenses/LICENSE-UNICODE-3.0.txt) — full Unicode License v3 text
- [`licenses/OFL.txt`](licenses/OFL.txt) — full SIL Open Font License 1.1 text for the bundled Geist font family

### Native Installer & Uninstaller (`ConsoleXAll-v0.2.1-win-x64-setup.exe`)

The optional native Setup installer and uninstaller (`consolexall-setup-ui`) use
a subset of the same Rust crate ecosystem (`tiny-skia`, `cosmic-text`, `image`,
`serde_json`, and transitive crates, including patch/minor updates `arrayvec
0.7.9`, `byteorder 1.5.1`, `memchr 2.8.4`, `smallvec 1.16.7`, and `zlib-rs
0.6.10` under the same MIT / Apache-2.0 / Unlicense / Zlib licenses), embed the
**Geist** font family (SIL Open Font License 1.1), and embed the official
**Inno Setup 6.7.3** installation engine:

- **[Inno Setup](https://jrsoftware.org/isinfo.php)** (`6.7.3`) — Inno Setup
  License (`Copyright (C) 1997-2026 Jordan Russell. All rights reserved.
  Portions Copyright (C) 2000-2026 Martijn Laan. All rights reserved.`).
  Original copyright notices and web site addresses are retained in the
  redistributed Inno Setup binary engine.

### tiny-skia / tiny-skia-path 0.11.4 (BSD-3-Clause)

```text
Copyright (c) 2011 Google Inc. All rights reserved.
Copyright (c) 2020 Yevhenii Reizner All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

  * Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.

  * Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions and the following disclaimer in
    the documentation and/or other materials provided with the
    distribution.

  * Neither the name of the copyright holder nor the names of its
    contributors may be used to endorse or promote products derived
    from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### arrayref 0.3.9 (BSD-2-Clause)

```text
Copyright (c) 2015 David Roundy <roundyd@physics.oregonstate.edu>
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in
   the documentation and/or other materials provided with the
   distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### rustybuzz 0.14.1 (MIT)

```text
The MIT License (MIT)

Copyright (c) HarfBuzz developers
Copyright (c) 2020 Evgeniy Reizner

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### fontdb 0.16.2 (MIT)

```text
The MIT License (MIT)

Copyright (c) 2020 Yevhenii Reizner

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### slotmap 1.1.1 / zlib-rs 0.6.9 (Zlib License)

```text
Copyright (c) 2021 Orson Peters <orsonpeters@gmail.com>

This software is provided 'as-is', without any express or implied warranty. In
no event will the authors be held liable for any damages arising from the use of
this software.

Permission is granted to anyone to use this software for any purpose, including
commercial applications, and to alter it and redistribute it freely, subject to
the following restrictions:

 1. The origin of this software must not be misrepresented; you must not claim
    that you wrote the original software. If you use this software in a product,
    an acknowledgment in the product documentation would be appreciated but is
    not required.

 2. Altered source versions must be plainly marked as such, and must not be
    misrepresented as being the original software.

 3. This notice may not be removed or altered from any source distribution.
```

```text
(C) 2024 Trifecta Tech Foundation

This software is provided 'as-is', without any express or implied
warranty. In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
   claim that you wrote the original software. If you use this software
   in a product, an acknowledgment in the product documentation would be
   appreciated but is not required.

2. Altered source versions must be plainly marked as such, and must not
   be misrepresented as being the original software.

3. This notice may not be removed or altered from any source distribution.
```

### Unicode Data / Tables (Unicode-3.0)

`unicode-ident 1.0.27` (`Copyright © 1991-2023 Unicode, Inc.`) and
`unicode-properties 0.1.5` (`Copyright © 1991-2026 Unicode, Inc.`) are
governed by the Unicode License v3. Full verbatim texts are provided in
[`licenses/LICENSE-UNICODE-3.0.txt`](licenses/LICENSE-UNICODE-3.0.txt) and
[`licenses/THIRD_PARTY_LICENSES.txt`](licenses/THIRD_PARTY_LICENSES.txt).

### Apache License 2.0

Components licensed under Apache-2.0 (`unicode-linebreak 0.1.5`,
`self_cell 1.3.0` under elected Apache-2.0, and MIT/Apache-2.0 crates) are
governed by the Apache License, Version 2.0. Full verbatim text is provided in
[`licenses/LICENSE-APACHE-2.0.txt`](licenses/LICENSE-APACHE-2.0.txt) and at
https://www.apache.org/licenses/LICENSE-2.0.

## Fonts

ConsoleXAll embeds the **Geist** font family (`Version 1.900`, Regular /
Medium / SemiBold / Bold static TrueType faces from
[vercel/geist-font](https://github.com/vercel/geist-font)) for offline
rendering across Windows versions, with runtime fallback to the Windows
`Segoe UI` system UI font.

### Geist Font License (SIL Open Font License 1.1)

Copyright 2024 The Geist Project Authors (https://github.com/vercel/geist-font).
Licensed under the **SIL Open Font License, Version 1.1**; the full license text
is bundled in [`licenses/OFL.txt`](licenses/OFL.txt) and available at
https://openfontlicense.org.

## Windows APIs, Local Storage & Network Access

- **Win32 / DirectComposition / Core Audio / SMTC / WinHTTP:** ConsoleXAll uses
  documented Windows APIs, does not require administrator privileges, does not
  open the microphone, and does not record audio.
- **Local storage (`%APPDATA%\ConsoleXAll\`):** settings, notes, tasks,
  calendar events, timers, file shelf, quick shortcuts, and optional clipboard
  history (disabled by default) are stored locally. User-supplied AI API keys
  are encrypted locally via Windows DPAPI bound to the current user account.
- **Automatic update checks (default, read-only):** starting with `v0.2.1`,
  ConsoleXAll checks public GitHub Releases (`consolexe-lucifer/ConsoleXAll`)
  once per day to detect new stable versions without sending personal data.
  Downloading and installing updates require explicit user confirmation.
- **Optional external services (all disabled by default):**
  - Open-Meteo (only when a weather city is configured);
  - LRCLIB (only when online lyrics lookup is enabled);
  - AI providers & local AI-agent hooks (only when explicitly enabled by the user).
