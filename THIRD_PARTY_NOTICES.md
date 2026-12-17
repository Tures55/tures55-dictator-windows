# Third-party components / Componenti di terze parti

Tures55 Dictator is free for personal use, under its own license. It uses and redistributes the following components.
Tures55 Dictator è gratuito per uso personale, con una licenza propria. Usa e ridistribuisce i componenti seguenti.

| Component | Use | License |
|---|---|---|
| **Cohere Transcribe 2 Nano** (Cohere, Cohere Labs) — https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano | Speech recognition model (not bundled: downloaded on first start) | Apache License 2.0 |
| **GGUF conversion** `handy-computer/cohere-transcribe-2.0-nano-gguf` — https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf | Q8_0 file downloaded on first start | Apache License 2.0 |
| **transcribe.cpp** (`transcribe-cpp`, `transcribe-cpp-native`) — https://github.com/handy-computer/transcribe.cpp | Inference engine (Vulkan / CPU) | MIT |
| **ggml** — https://github.com/ggml-org/ggml | Tensor library used by transcribe.cpp | MIT |
| **Hy-MT3 7B GGUF** (Tencent) — https://huggingface.co/tencent/Hy-MT3-7B-GGUF | Translation model (not bundled: downloaded only if translation is used) | Apache License 2.0 |
| **llama.cpp** (Vulkan build) — https://github.com/ggml-org/llama.cpp | Translation engine (not bundled: downloaded only if translation is used) | MIT |
| Python 3.12 | Runtime | PSF License |
| NumPy | Audio buffers | BSD-3-Clause (and bundled permissive licenses) |
| sounddevice + PortAudio | Microphone | MIT |
| text2num | Numbers written as digits | MIT |
| pystray | Notification area icon | LGPL-3.0 (used unmodified as a separate, replaceable module) |
| Pillow | Icon drawing | MIT-CMU (HPND) |
| comtypes | UI Automation (text-field detection) | MIT |
| PyInstaller (bootloader) | Packaging | GPL-2.0 with bootloader exception |
| Inno Setup | Installer | Inno Setup License |

The model weights are © Cohere and are used under the Apache License 2.0; see the model card for
details and intended use. The full license texts of transcribe.cpp, ggml and the Python packages are
included in the installed program folder (`_internal\…dist-info\licenses`).

I pesi del modello sono © Cohere e sono usati secondo la licenza Apache 2.0. I testi completi delle
licenze di transcribe.cpp, ggml e dei pacchetti Python sono nella cartella del programma installato.
