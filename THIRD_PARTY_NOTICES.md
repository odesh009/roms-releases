# Third-Party Notices — ROMS

**ROMS** is free, local-first speech-to-text software developed by Om Deshmukh (`https://roms.omdeshmukh.com`).
ROMS is independent software and is not affiliated with or endorsed by `tinyasr` or Telegram.

ROMS incorporates or downloads on-demand the following open-source software and models:

---

## 1. tinyasr (Speech Engine Library & Quantized Zipformer Models)
- **Repository:** https://github.com/dkaraush/tinyasr
- **Pinned Commit:** `c2e03f26442ab2e4b9e14c3919a85eede2f86d84` (2026-12-29)
- **License:** Apache License, Version 2.0
- **Full License Text:** Bundled as `TINYASR_LICENSE.txt` inside `ROMS.app/Contents/Resources/` (and in `Native/TINYASR_LICENSE.txt` in source).
- **Models Mirror:** https://huggingface.co/TelegramMessenger/TinyASR

---

## 2. YODAS v3 Training Corpus Attribution (via tinyasr models)
- The `tinyasr` models were trained primarily on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet), licensed under [Creative Commons Attribution 3.0 (CC BY 3.0)](https://creativecommons.org/licenses/by/3.0/). See the dataset card for per-source attribution.
- The Uzbek model was trained in collaboration with [kotib.ai](https://kotib.ai/).

---

## 3. Silero VAD (Voice Activity Detection Model)
- **Repository:** https://github.com/snakers4/silero-vad
- **License:** MIT License

```text
MIT License

Copyright (c) 2020-present Silero Team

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

---

## 4. Sparkle 2 (macOS Direct-Distribution Auto-Updater Framework)
- **Repository:** https://github.com/sparkle-project/Sparkle
- **License:** MIT License

```text
Copyright (c) 2006-2013 Andy Matuschak.
Copyright (c) 2009-2013 Elgato Systems GmbH.
Copyright (c) 2011-2014 Kornel Lesiński.
Copyright (c) 2015-2017 Mayur Pawashe.
Copyright (c) 2014 C.W. Betts.
Copyright (c) 2014 Petroules Corporation.
Copyright (c) 2014 Big Nerd Ranch.
All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
