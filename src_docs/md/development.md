<!-- this_file: src_docs/md/development.md -->

# Development

## Set up

1. Clone the repository:

   ```bash
   git clone https://github.com/vexyart/vexy-subs.git
   cd vexy-subs
   ```

1. Place the Audioflexy source at the sibling
   `vexy-audioflexy-project/vexy-audioflexy` path used by `[tool.uv.sources]`.
   This development override is relative and is excluded from wheel dependencies.
   Run the tests. uv creates the environment with the `test` extra:

   ```bash
   ./test.sh
   ```

   `test.sh` runs `pytest` with coverage of `vexy_subs` and fails below 80%
   coverage. It then runs `ruff check` on `src` and `tests`.

The tests use synthetic fixtures only. They do not need the `apple` extra.

## Source layout

| Module                                                                   | Responsibility                                                     |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `cli.py`                                                                 | Fire commands: `render`, `batch`, `verify`, `doctor`, `llm`        |
| `pipeline.py`                                                            | the `transcribe` pipeline and its resumable stages                 |
| `inference.py`, `qwen.py`, `audiocpp.py`, `workspace.py`                 | compatibility aliases to Audioflexy speech APIs                    |
| `alignment.py`, `punctuation.py`, `syntax.py`                            | compatibility aliases to Audioflexy alignment, punctuation and POS |
| `speech_identity.py`                                                     | provider source/runtime fingerprints for stage receipts            |
| `speakers.py`                                                            | assigning words to speakers                                        |
| `hints.py`                                                               | reading hint files and `Names:`/`Terms:` vocabulary                |
| `cues.py`                                                                | the plain cue layout used with `--beautify=False`                  |
| `beautify.py`, `editorial.py`, `typography.py`, `layout.py`, `syntax.py` | beautification                                                     |
| `beautify_config.py`, `beautify_llm.py`                                  | beautification settings and the LLM route                          |
| `postprocess.py`                                                         | the `beautify` command                                             |
| `formats.py`                                                             | writing and checking ASS, WebVTT and SRT                           |
| `translate.py`                                                           | the `translate` command and the Python API                         |
| `llm.py`                                                                 | providers, profiles, specs and validated JSON chat calls           |
| `io.py`, `types.py`                                                      | decoding, hashing, stage caching and data classes                  |

## Build

```bash
./build.sh            # documentation and package
./build.sh docs       # documentation only
./build.sh package    # package only
```

The package step removes `dist/`, runs `uv build` and checks the result with
`twine check`. The version comes from the git tag through hatch-vcs and is
written to `src/vexy_subs/__version__.py`, which git ignores. An untagged commit
builds a development version, which PyPI does not accept.

## Documentation

Edit pages in `src_docs/md/`. The ProperDocs configuration in `src_docs/mkdocs.yml`
uses fly-january 0.4.0 or later (remote theme assets) with `extra.fly.chrome` set to `none`.

```bash
src_docs/build.sh          # strict build into docs/
src_docs/build.sh serve    # live preview on http://127.0.0.1:8000
```

GitHub Pages serves `docs/` at <https://vexy.dev/vexy-subs/>. A push to `main`
that changes `src_docs/` rebuilds `docs/` through the `Docs` workflow.

## Release

Run `./test.sh` and push the release commit to the default branch. With the
GitHub CLI signed in, request the next patch release:

```bash
./publish.sh
```

To choose the version, pass a `vMAJOR.MINOR.PATCH` tag to `./publish.sh`.
The script dispatches `release.yml`. For a new tag, the workflow tags the
remote default branch. For an existing tag, it builds the tagged commit.
It attaches the wheel and source distribution to a GitHub release and uploads
the same files to PyPI through Trusted Publishing in the `pypi` environment.

## Sources

[MLX Whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper),
[Nemotron diarization](https://github.com/Blaizzy/mlx-audio/tree/main/mlx_audio/vad/models/nemotron_diarization),
[FullStop punctuation](https://github.com/oliverguhr/deepmultilingualpunctuation),
[CPU diarization](https://github.com/notch-up/diarize),
[WebVTT](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API).

Provider speech source bytes and installed runtime versions identify inference
caches. Punctuation has its own implementation identity; language/POS bytes and
langid/NLTK versions belong only to the beautification receipt. Subtitle editorial
or layout changes therefore leave recognition stages reusable. Changed settings
still require `--force` before replacing existing output. Engine-boundary tests
exercise real library functions with fake model loaders/generators; they do not
claim acoustic model quality. Real inference acceptance is recorded privately.
