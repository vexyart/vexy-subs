<!-- this_file: DEPENDENCIES.md -->

# Dependencies

Shared model provider: `vexy-audioflexy[editorial]>=1.0.3` supplies speech,
language and POS APIs. Normal package installation resolves the provider; install
both exact wheels together when testing local builds. Checkout uv uses a relative sibling source
override; built wheel requirements are portable. Existing model libraries below
are provided through Audioflexy extras, rather than duplicated package pins.

Core: Fire (CLI), pysubs2 (ASS/SRT serialization and parsing), webvtt-py (WebVTT
voices/styles), intervaltree (efficient word-to-speaker activity lookup).

Apple extra: mlx-whisper 0.4.3 (explicit Whisper cross-check), mlx-audio 0.5.7
(Qwen ASR, forced alignment and Nemotron diarization), torch/Transformers (FullStop token classification),
deepmultilingualpunctuation 1.0.1 (word-aligned punctuation prediction).
FFmpeg/ffprobe are external executables. No service authentication is required.

Runtime model weights are fetched from their authors' Hugging Face repositories;
they are not distributed with this package and retain their own licenses:
Whisper MIT, Nemotron OpenMDW 1.1, FullStop MIT. Normal inference stays local.
Names and terms in user-owned hint files are not package resources.
Qwen3 ForcedAligner (MLX, Apache-2.0 weights) checks degenerate word timestamps.
SoundFile reads local audio only for this optional repair stage.
Optional `cluster` extra: diarize 0.1.2 supplies Silero VAD, WeSpeaker ONNX
embeddings, speaker-count estimation and spectral clustering without account
registration. Its compatible torch/torchaudio bounds are declared upstream;
installing both extras selects a version satisfying both sets of constraints.

Translation reuses pysubs2 (all subtitle formats, styles kept), HTTPX
(OpenAI-compatible chat completions) and platformdirs/tomllib (provider and
profile config); it adds no dependencies. vttrix's pydantic, pydantic-ai,
tiktoken, rich and tomli-w were dropped: plain dataclasses, one HTTP call per
pass and text appends to the TOML file cover the same ground.

Optional `video` extra: opencv-python-headless and NumPy for cut features,
optical-flow motion, Haar face counts and K-means palettes. Frames are decoded by
the FFmpeg executable through a raw pipe, so OpenCV video I/O is not used.
PySceneDetect and TransNetV2 were considered; the transplanted adaptive selector
plus in-shot change detection suits slide talks without model weights.
Optional `youtube` extra: yt-dlp for video, metadata and caption download.
The scan page loads basecoat-css 1.1.0 from jsDelivr when opened.

Build: hatchling with hatch-vcs (version from git tags).
Documentation: `src_docs/build.sh` installs ProperDocs, fly-january 0.4.0 or later (remote theme assets) and the
site's Markdown and navigation dependencies with `uvx`.
Tests/build: pytest, pytest-cov, ruff, build and twine.

Subtitle post-fix: langid 1.1.6 (bundled lightweight Naive Bayes language model),
NLTK (small averaged-perceptron English POS model, cached outside the project),
Pillow (proportional font advances), python-dotenv (private environment files),
platformdirs (canonical config/cache paths), Loguru (optional debug logging), and HTTPX (optional configured
OpenAI-compatible LLM endpoint). No LLM, GPU or ASR libraries are needed to
beautify existing subtitles. NLTK weights download on first English post-fix.

Qwen primary: mlx-community/Qwen3-ASR-1.7B-8bit and Qwen3-ForcedAligner-0.6B-8bit
through mlx-audio 0.5.7; Apache-2.0 model weights. The compatible community
conversion is used directly, without a private tensor-layout adapter.
Native fallback: separately installed audio.cpp 0.9.1-compatible CLI, Qwen3-ASR
1.7B Q8_0 and Qwen3 ForcedAligner GGUF; Nemotron GGUF supports native diarization.
Native models/binary are external and fingerprinted for cache identity. No rejected
ASR family or private workspace is required. The native extra installs the
optional FullStop dependencies; Qwen punctuation is retained by default.
