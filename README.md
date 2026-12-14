<!-- this_file: README.md -->

# vexy-subs

**Documentation:** https://vexy.dev/vexy-subs/

Generate local video subtitles with a consistent colour for each diarized voice,
sentence punctuation, and your own recognition vocabulary.

```bash
# Published package, with Apple inference and CPU clustering:
uv tool install 'vexy-subs[apple,cluster]'
# Or from sibling source checkouts:
uv tool install --with ../vexy-audioflexy-project/vexy-audioflexy './[apple,cluster]'
vexy-subs doctor
vexy-subs transcribe clip.mp4 --prompt_file=hints.md --output_dir=subtitles
vexy-subs batch videos --prompt_dir=hints --output_dir=subtitles
vexy-subs batch urls.txt --output_dir=pack --visual   # YouTube URLs or a playlist
vexy-subs visual clip.mp4 --output_dir=subtitles      # shots, keyframes, scan page
vexy-subs beautify subtitles
vexy-subs verify subtitles --source_dir=videos
vexy-subs translate subtitles/clip.ass subtitles/clip.pl.ass PROFILE English Polish
```

The base package uses `vexy-audioflexy[editorial]>=1.0.3` for shared speech,
language and POS APIs, without installing GPU or speech model runtimes. Install the `apple` extra
for local inference on Apple Silicon, plus FFmpeg and ffprobe on PATH. The first
run downloads open model weights. No API key or paid inference service is needed;
only `translate` and the optional LLM post-fix call an endpoint you configure.
The base package can render manually edited timed words without model inference:
`vexy-subs render edited.words.json subtitles/edited`.

Audioflexy 1.0.3 or later supplies the shared speech API. To install locally built
artifacts instead, build both repositories and install their exact wheels together
(substitute the actual filenames):

```bash
uv tool install --with ./wheels/vexy_audioflexy-VERSION-py3-none-any.whl ./wheels/vexy_subs-VERSION-py3-none-any.whl
# For Apple inference/clustering, quote the consumer wheel path with [apple,cluster].
```

Checkout development uses a relative uv source override to the sibling
`vexy-audioflexy-project/vexy-audioflexy` checkout. Wheel dependencies contain
package requirements, never that checkout path. `doctor` and `models` identify
the installed provider. Existing `VEXY_SUBS_*` model settings still work;
`VEXY_AUDIOFLEXY_*` equivalents take precedence. An empty workspace root uses
Audioflexy's installed ASR adapters; explicit legacy workspace roots remain valid.

**Default stack:** Qwen3-ASR 1.7B (MLX 8-bit), Qwen3 ForcedAligner 0.6B,
Nemotron diarization, preserved ASR punctuation and audited local editing.
`--asr_backend=auto` uses MLX on supported Apple Silicon installations and Qwen
through audio.cpp elsewhere. It never substitutes another ASR family after an
inference failure. `vexy-subs models` lists the selected stack.

For native inference, install audio.cpp separately, put `audiocpp_cli` on PATH,
and configure user-owned GGUF paths:

```bash
export VEXY_SUBS_QWEN_MODEL=/models/qwen3-asr-1.7b-q8_0.gguf
export VEXY_SUBS_QWEN_ALIGNER=/models/qwen3-forced-aligner-0.6b-q8_0.gguf
export VEXY_SUBS_NEMOTRON_MODEL=/models/nemotron-3-diarization-bf16.gguf
vexy-subs transcribe clip.mp4 --asr_backend=audiocpp --diar_backend=audiocpp
```

Use `VEXY_SUBS_AUDIOCPP_BIN` or `--audiocpp_bin` for a binary outside PATH.
`--audiocpp_backend=auto` chooses Metal on Apple Silicon, otherwise CPU;
CUDA, Vulkan and HIP are explicit choices for compatible builds. Alternatively,
install `[cluster]` for CPU diarization. `[native]` adds optional FullStop
punctuation; base/native caption generation needs no MLX installation.
See the [native setup instructions](https://vexy.dev/vexy-subs/installation/).

`--prompt_file` accepts a nonempty UTF-8 `.md` or `.txt` file. Use concise
`Names:` and `Terms:` lines; their entries reach **every Qwen chunk**. Otherwise
free-form hints reach Qwen directly. Hints do not establish speaker identity.

```text
Terms: QuasarAPI, OpenType, Python.
```

`--prompt` adds inline hints. `--language=en` is the default. Qwen word times
come from acoustic forced alignment, not proportional interpolation or chunk
bounds. Names, quantities and technical instructions still need review.
`--punctuation_model=auto` preserves Qwen punctuation; select
`oliverguhr/fullstop-punctuation-multilang-large` to restore it with FullStop.
The default conservative editing pass removes supported disfluencies and applies
typography, with recorded deletions. Use `--beautify=False` for verbatim output.
`--asr_backend=whisper` retains an explicit MLX cross-check route. Voxtral,
Granite and Kroko are excluded from selectable recognition.

Outputs are `.srt`, `.vtt`, `.ass`, `.words.json` and `.vexy-subs.json`.
ASS stores named per-speaker colour styles. WebVTT stores voice spans, cue
classes and CSS `STYLE` rules. SRT uses `<font color>` tags; players may ignore
them. Use ASS for reliable desktop styling and WebVTT for browser playback.

The pipeline recognizes timed words, diarizes a continuous recording, attributes
words to speaker activity, preserves ASR punctuation or restores it with a model,
then detects language, removes disfluencies and lays out balanced captions.
Normal cues have at most two 42-character lines and seven seconds;
indivisible long words are retained rather than rewritten. Raw recognition and
speaker turns remain in the local `.work` directory for inspection and recovery.
Failed stages can resume without repeating successful model inference.
Collapsed word timestamps are checked against an audio aligner; reliable native
neighbour timings are preserved. Unresolved instantaneous words stay with
adjacent caption text, and uncertain speaker activity uses a neutral white colour.
Instantaneous-word speaker assignments are marked ambiguous and inherit the
nearest timed word's voice; they never merge two speaker IDs into one coloured cue.

Speaker labels are anonymous session-local IDs. Programme names cannot establish
voice identity. If you have verified who each speaker is, pass
`--speaker_map=labels.json` with a mapping such as `{"speaker_0": "Presenter"}`.
Nemotron tracks up to eight speakers; larger meetings require a different
diarization backend. Default `--diar_backend=auto` switches to CPU clustering
when all eight slots are filled; it fails with setup guidance if that extra is
missing. Install the `cluster` extra and use `--diar_backend=cluster`
for CPU WeSpeaker/spectral clustering with `--max_speakers=40` (default). This
estimates the actual count rather than assigning a fixed list of names.
An externally verified JSON turn file can be supplied with `--turns_file`; it
contains `turns` with `start`, `end`, `speaker` fields and a `capacity` value.
Colours remain distinct beyond eight voices. Automatic clustering can merge or
split voices, particularly in short or noisy turns. Overlapping speech is marked ambiguous in `.words.json`;
mono audio cannot reliably isolate simultaneously spoken words. Punctuation and
diarization are model predictions and still benefit from editorial review.

Batch processing isolates models in a subprocess per video. When `--prompt_dir`
is supplied, every video must have exactly one matching `<video-stem>.md` or
`.txt` before processing starts. Existing outputs are verified and skipped;
changed inputs/settings require `--force`. Failures are reported after attempting
the remaining inputs. Verification checks hashes, text, timelines, colour styles
and voice tags. JSON results go to stdout; progress goes to stderr.
`verify --source_dir=videos` also checks every expected input hash and rejects
missing video outputs; without it, verification audits the completed output sets.

## YouTube batches and visual scan pages

`batch` also accepts a YouTube video or playlist URL, or a `.txt` file with one
URL per line. Install the `youtube` extra; yt-dlp saves `<id>.mp4`,
`<id>.info.json` and only uploader-supplied English captions to `--download_dir`
(default `<output_dir>/sources`). Automatic captions are never used. Each video
gets `<id>.hints.md` with `Title:` and a cleaned, bounded `Description:`; these
tagged lines reach every Qwen chunk even alongside a `Names:`/`Terms:` glossary.
A human caption file becomes `--reference_file`: every 30-second chunk sees only
the caption text that overlaps it, for spelling. Local folders with yt-dlp
sidecars get the same treatment.

`vexy-subs visual video.mp4` (the `video` extra: OpenCV and NumPy) detects camera
cuts with an adaptive histogram/edge/pixel test that ignores talking-head motion,
plus in-shot changes such as slide switches that then hold still. Each segment
gets a keyframe a quarter second after its start (after a dissolve settles) and
one before its end; the second is dropped when under 3% of the frame differs.
`<stem>.shots.json` stores shots, segments, motion labels, face/graphic heuristics,
palettes and timestamped keyframes. `<stem>.html` is a Basecoat page (CDN) with
keyframes on the left and the cues of each interval on the right, with
timestamp links and a filter box. `batch --visual` adds both per video and an
`index.html`. Cut detection and content labels are heuristics.

Recordings, prompt files, personal names, models and run artifacts are user-owned
private data. They are excluded from the source/wheel allowlists. The package
contains synthetic test fixtures only and does not upload videos or prompts.

## Subtitle post-fix

Beautification runs by default in `transcribe`, `batch` and `render`. Disable it
with `--beautify=False` to retain the old verbatim rendering. Existing captions
can be improved without repeating ASR, diarization or punctuation inference:

```bash
vexy-subs beautify /path/to/videos --recursive --backend=local
vexy-subs beautify talk.words.json --language=en --fps=25
vexy-subs beautify captions.srt --output_dir=cleaned
vexy-subs beautify captions.ass --strict
```

`beautify` accepts a folder, SRT, WebVTT, ASS, `.words.json` or a completion
receipt; `--verbose` adds debug detail on stderr. It writes grouped SRT/VTT/ASS
with consistent text and speaker styles. Default replacement is in place;
original captions, timed words and receipts are saved once in
`<stem>.work/beautify-original/`. `--output_dir` writes elsewhere. Repeat runs
with unchanged settings verify hashes and skip; `--force` reprocesses the saved
original words, so edits never accumulate. Archive folders named `private`,
inference `.work` directories and environments are excluded from recursion.
For caption-only imports, proportional word timing is an estimate and is marked
as such in the receipt. Original word timing is always preferred when available.

The default local route uses langid's bundled 97-language Naive Bayes model;
no language-model service is needed. For English, NLTK's small averaged-perceptron
POS tagger protects article/adjective/noun groups, pronoun/verb groups, auxiliaries
and names. Its JSON weights download once into the platformdirs user cache.
Other languages use explicit grammatical boundary rules. Pillow measures the
actual font advances, preferring installed Arial. Dynamic programming chooses
cue boundaries and penalizes short cues and excessive reading speed strongly;
each two-line candidate also minimizes optical imbalance and avoids orphan lines.
These are grammatical predictions, not a guarantee of perfect editorial phrasing.

Language-specific hesitation tokens such as `uhm`, `err`, `ähm` and `euh` are
removed. Adjacent accidental restarts are collapsed within a speaker turn;
English discourse padding such as hedging `kind of`, `basically` and marked
`you know`/`I mean` is also removed. Literal expressions such as `a special kind of font`, `works well` and `what you know` are protected. Sentence capitalization
and standalone-response punctuation are repaired before caption layout.
intentional emphasis, negation, valid `had had`/`that that`, names and numbers
are retained conservatively. Every deletion has its original text, times and reason
in the receipt; out-of-order instantaneous tokens get logged timing repairs.
Unicode normalization, curly apostrophes, smart ellipses and
language-specific quotation marks are applied across runs, not separately to
each display line. French typography uses nonbreaking punctuation spacing.
Use `--language` to override detection for a short or multilingual recording.

Timing uses the source frame rate when a neighboring video is present; standalone
captions/audio default to 25 fps, overridable with `--fps`. Starts snap within one
frame; endings can borrow up to 0.5 seconds of available space. Cues target a
minimum of 5/6 second, maximum seven seconds, a two-frame gap and either a
two-frame or at-least-half-second inter-cue gap. English adult subtitles target
20 visible characters/second; German, French and Polish target 17. Other
languages currently use a conservative, explicitly unverified 42/17 fallback.
Tags do not count toward visible lengths. Long indivisible tokens and dense
speaker changes can make these constraints impossible without changing meaning.
The receipt's `beautification.audit.violations` lists unresolved cues;
`--strict` refuses to replace a set unless its supported numeric rules pass.
Passing numeric checks does not certify Netflix delivery: shot changes, dialogue
sync, glyph coverage, regional editorial rules and full playback need review.
The existing speaker colours are retained; they are a project convention rather
than Netflix's white-text delivery style.

## Translation

`translate` turns an SRT, VTT, ASS or SSA file into another language with any
OpenAI-compatible model. It keeps every cue's timing, and an ASS input keeps its
speaker styles and colours. The output extension picks the format.

```bash
vexy-subs translate talk.ass talk.pl.ass cerebras-code English Polish
vexy-subs translate talk.srt talk.de.vtt \
  "gpt-4o::OPENAI_API_KEY::https://api.openai.com/v1" en de --vocab=glossary.json
vexy-subs translate talk.srt talk.fr.srt fast,careful en fr   # try fast, then careful
```

Cues go to the model in chunks of 40 (`--chunk_size`) with the glossary and the
previous translated chunk as context. A second pass refines stiff phrasing
(`--refine=False` skips it). Cues travel as numbered JSON, so a reply that drops,
merges or reorders a cue is retried, then the next model in the list is tried,
then the chunk is halved, and finally the command fails rather than shifting
timestamps. Keys can come from `--env_file` or the `.env` files described below.
The glossary is a JSON object of exact term translations, e.g.
`{"kerning": "kerning"}`. An existing output needs `--force`. Subtitle text is
sent to the endpoint you name.

The same API is importable:

```python
from vexy_subs import load_subtitles, save_subtitles, translate_subtitles_sync

subs = load_subtitles("talk.srt")
save_subtitles(translate_subtitles_sync(subs, "cerebras-code", "en", "pl"), "talk.pl.vtt")
```

`translate_subtitles` is the awaitable form. This replaces the retired `vttrix`
package: `vttrix translate a b llm src dst --vocab=v.json` becomes
`vexy-subs translate a b llm src dst --vocab=v.json`, and `from vttrix import ...`
becomes `from vexy_subs import ...`. Move `[model_providers.*]` and `[profiles.*]`
from vttrix's `config.toml` into the vexy-subs one below.

## Optional LLM and configuration

Configuration lives at `platformdirs.user_config_path("vexy-subs", appauthor=False)`
plus `config.toml`. On macOS this is
`~/Library/Application Support/vexy-subs/config.toml`; Linux uses the XDG config
directory and Windows the user's local application-data directory.

```toml
[beautify]
backend = "auto" # local, llm, or auto: llm only when a model is configured
# font = "/absolute/path/to/Arial.ttf"
[llm]
model = "your-loaded-model"
base_url = "http://localhost:1234/v1" # OpenAI-compatible chat completions
api_key_env = "VEXY_SUBS_LLM_API_KEY"
timeout = 60
```

Environment equivalents are `VEXY_SUBS_BEAUTIFY_BACKEND`, `VEXY_SUBS_LLM_MODEL`,
`VEXY_SUBS_LLM_BASE_URL`, `VEXY_SUBS_LLM_API_KEY`, `VEXY_SUBS_LLM_TIMEOUT` and
`VEXY_SUBS_FONT`. python-dotenv loads a discovered working-directory `.env`
and then `.env` beside the canonical TOML, without overriding existing variables.
Explicit CLI choices take precedence over environment, then TOML, then defaults.
Use `--env_file` / `--config_file` for explicit paths. The integrated commands use
`--beautify_backend` and `--beautify_language`; standalone `beautify` uses
`--backend` and `--language`. `batch` forwards backend/config/env/strict choices.

LLM providers and profiles use the Codex CLI layout in the same file. A profile
or explicit `model::ENV_KEY::base_url` spec selects the model for `translate`;
pass it as `--llm` to `transcribe`, `render`, `batch` or `beautify`, set
`VEXY_SUBS_LLM`, or set `[llm] profile`, and it replaces the `[llm]` model,
base URL and key (beautify uses the first spec of a list; `VEXY_SUBS_LLM_MODEL`
and `_BASE_URL` still beat a TOML profile). Only key variable names are stored; values stay in the
environment.

```toml
[model_providers.cerebras]
base_url = "https://api.cerebras.ai/v1"
env_key = "CEREBRAS_API_KEY"

[profiles.cerebras-code]
model = "zai-glm-4.7"
model_provider = "cerebras"
```

Providers are also discovered from `{PREFIX}_API_KEY` paired with
`{PREFIX}_API_ENDPOINT` or `{PREFIX}_API_OPENAI`. `vexy-subs llm profiles` lists
both, `vexy-subs llm discover --save` appends discovered providers to the file
without touching existing text, `vexy-subs llm check SPEC` resolves a spec
without calling it, and `vexy-subs llm path` prints the file location.

An LLM receives batches of subtitle tokens and anonymous speaker IDs. It may
remove unnecessary tokens and correct casing/punctuation; validation rejects
inserted/reordered tokens, lexical rewrites, deleted numbers/acronyms or deletion
of more than 30% of a batch. Timestamps and speaker IDs stay local and unchanged.
The LLM route does send caption text to the configured endpoint, including a
remote provider if you choose one. API keys never enter receipts or stdout.
Use `--backend=local` / `--beautify_backend=local` for fully local post-fix.

Rules are based on Netflix's [general requirements](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617-Timed-Text-Style-Guide-General-Requirements),
[timing guidelines](https://partnerhelp.netflixstudios.com/hc/en-us/articles/360051554394-Timed-Text-Style-Guide-Subtitle-Timing-Guidelines),
[English](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217350977-English-USA-Timed-Text-Style-Guide),
[German](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217351587-German-Timed-Text-Style-Guide),
[French](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217351577-French-France-Timed-Text-Style-Guide)
and [Polish](https://partnerhelp.netflixstudios.com/hc/en-us/articles/216787928-Polish-Timed-Text-Style-Guide)
style guides, consulted on 2026-10-12.

## Development

```bash
./test.sh                 # pytest with coverage, then ruff
./build.sh                # docs into docs/, then uv build and twine check
./build.sh docs           # documentation only (src_docs/build.sh)
./build.sh package        # package only
./publish.sh              # dispatch the GitHub release workflow for the next patch
```

Versions come from Git tags through hatch-vcs. Untagged commits build as development versions with a local
segment, which PyPI rejects. The generated `src/vexy_subs/__version__.py` is ignored by git.

Run `./test.sh` and push the release commit to the default branch before running
`./publish.sh`. GitHub Actions builds the tagged wheel and source distribution,
attaches them to a GitHub release and uploads them to PyPI through Trusted Publishing.

Edit the documentation in `src_docs/md/`. Run `./build.sh docs` for a strict
ProperDocs build into `docs/`, which GitHub Pages serves. The site uses
fly-january 0.4.0 or later (remote theme assets) with `extra.fly.chrome` set to `none` in `src_docs/mkdocs.yml`.

Implementation sources: [MLX Whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper),
[Nemotron diarization](https://github.com/Blaizzy/mlx-audio/tree/main/mlx_audio/vad/models/nemotron_diarization),
[FullStop punctuation](https://github.com/oliverguhr/deepmultilingualpunctuation),
[CPU diarization](https://github.com/notch-up/diarize),
[WebVTT](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API).
