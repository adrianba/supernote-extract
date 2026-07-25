---
name: supernote-extract
description: >-
    Extract handwritten pages from Ratta Supernote `.note` files using supernote-tool / supernotelib
    via uvx, as raster (PNG), vector (SVG), or PDF, and turn the handwriting into text by reading the
    exported images. Use when the user mentions a .note file, Supernote, supernote-tool, supernotelib,
    or wants to transcribe, OCR, or search handwritten notebook pages.
user-invocable: true
---

# Extracting handwriting from Supernote `.note` files

[`supernote-tool`](https://github.com/jya-dev/supernote-tool) (PyPI package `supernotelib`, Apache-2.0)
reads Ratta Supernote `.note` files and converts pages to PNG, SVG, PDF or plain text — no device
required.

This skill is **self-contained**: every command runs through `uvx`, so there is no project to set up,
no `pyproject.toml`, no virtualenv to activate, and no dependency to install. It works in any
directory containing a `.note` file.

Everything below was verified against a real 14-page, 20 MB `.note` file
(`APPLY_EQUIPMENT: N5`, signature `SN_FILE_VER_20230015`) with **supernotelib 0.7.1** on
**CPython 3.13.5**. Timings are from that run and scale roughly linearly with page count.

## Prerequisite: uv

Only [uv](https://docs.astral.sh/uv/) is required:

```bash
uv --version || curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Invocation

**`--from` is mandatory.** The console script is `supernote-tool` but the PyPI package is
`supernotelib`, so a bare `uvx supernote-tool` fails with
*"supernote-tool was not found in the package registry"*. Always use:

```bash
uvx --from supernotelib supernote-tool --version    # supernote-tool 0.7.1
```

First run downloads the 15 dependencies (~2.3 s); afterwards uv serves it from cache in **~0.4 s**, so
there is no real penalty versus an installed copy.

To keep the examples short, set a shell variable first:

```bash
SN="uvx --from supernotelib supernote-tool"
$SN --version
```

If you use this often, `uv tool install supernotelib` puts a persistent `supernote-tool` on your PATH
instead — but it is not required by this skill.

## Working directory conventions

- `.note` files are personal notebooks. Keep them and their output local; never upload them anywhere.
- **Write output to a temp directory**, since one notebook can produce tens of megabytes:

```bash
OUT=$(mktemp -d); echo "$OUT"
# ... work ...
rm -rf "$OUT"
```

## Command surface

```
supernote-tool {analyze,convert,merge,reconstruct}
```

`merge` and `reconstruct` are flagged EXPERIMENTAL by the tool itself and are not covered here.

```
supernote-tool convert [-n NUMBER] [-a] [-j WORKERS] [-c COLOR] [-t {png,svg,pdf,txt}]
                       [--exclude-background] [--pdf-type {original,vector}] [--no-link]
                       [--add-keyword] [--text-page-separator SEP] [--policy {strict,loose}]
                       input output
```

`--exclude-background`, `--policy`, `--no-link` and `--add-keyword` are **not** in the project README —
trust `--help` over the README for the full flag list.

## Step 1 — inspect the notebook first

```bash
uvx --from supernotelib supernote-tool analyze in.note > "$OUT/meta.json"   # ~0.4s
```

Dumps header, footer, per-page and per-layer metadata as JSON. Fields worth checking before choosing
an extraction strategy:

| Field | Meaning |
| --- | --- |
| `__header__.APPLY_EQUIPMENT` | Device model (e.g. `N5`) |
| `__header__.FILE_RECOGN_TYPE` / `FILE_RECOGN_LANGUAGE` | Whether on-device handwriting recognition ran, and in what language |
| `__footer__.PAGE1..PAGEn` | One entry per page — quickest way to count pages |
| `__pages__[i].RECOGNTEXT` | Non-zero offset ⇒ recognised text is stored for that page |
| `__pages__[i].LAYERINFO` | Layer names, visibility and `isDeleted` flags |

Page count directly:

```bash
uv run --no-project --with supernotelib python -c \
  "import supernotelib as sn; print(sn.load_notebook('in.note').get_total_pages())"
```

## Step 2 — raster extraction (PNG)

```bash
# every page
uvx --from supernotelib supernote-tool convert -a in.note "$OUT/page.png"

# one page
uvx --from supernotelib supernote-tool convert -n 0 in.note "$OUT/first.png"
```

**Page numbers are 0-based.** `-n 0` is the first page; a 14-page note accepts `-n 0` … `-n 13` and
raises `IndexError: page number out of range: 14` beyond that. The README's `-n 3` example is
misleading — it yields the *fourth* page.

With `-a`, the output path is used as a stem: pages are written as `page_00.png`, `page_01.png`, …
(zero-padded to two digits). The literal `page.png` is never created.

Observed on the 14-page sample:

| | Result |
| --- | --- |
| Resolution | 1920 × 2560, mode `RGB` |
| Size per page | 137–298 KB |
| One page | ~1.0 s |
| All 14 pages | ~5.2 s (8 worker processes by default; tune with `-j`) |

### Useful PNG variants

```bash
# drop the ruled/template background -> transparent, strokes only
uvx --from supernotelib supernote-tool convert -a --exclude-background in.note "$OUT/page.png"

# recolour: black, darkgray, gray, white
uvx --from supernotelib supernote-tool convert -n 0 -c "#ff0000,#9d9d9d,#c9c9c9,#fefefe" in.note "$OUT/red.png"
```

`--exclude-background` yields mode `RGBA` with a transparent background. Use `#fefefe` rather than
`#ffffff` for white in `-c`, because `#ffffff` is treated as fully transparent.

## Step 3 — vector extraction (SVG)

```bash
uvx --from supernotelib supernote-tool convert -t svg -n 0 in.note "$OUT/page.svg"
uvx --from supernotelib supernote-tool convert -t svg -a --exclude-background in.note "$OUT/page.svg"
```

**Default SVG output is a hybrid, not pure vector.** Without `--exclude-background` the file contains
an `<image>` element holding the page template as a base64 PNG, plus a single `<path>` with the traced
handwriting. Add `--exclude-background` for a genuine vector-only file: one `<path>` of bezier curves,
zero base64.

| | Result |
| --- | --- |
| One page | ~8 s, ~750–775 KB |
| All 14 pages | ~35 s, ~10.5 MB total, named `page_00.svg` … `page_13.svg` |

Tracing uses `potracer` (pure-Python Potrace), which is why vector output is ~8× slower per page than
PNG.

## Step 4 — PDF

```bash
uvx --from supernotelib supernote-tool convert -t pdf -a in.note "$OUT/raster.pdf"                   # ~4.9s, 3.4 MB
uvx --from supernotelib supernote-tool convert -t pdf --pdf-type vector -a in.note "$OUT/vector.pdf" # ~36s, 2.5 MB
```

Unlike PNG/SVG, `-a` produces a **single** multi-page PDF. The vector variant is smaller and scales
cleanly but costs ~7× the wall-clock time (~3 minutes of CPU across workers for 14 pages). Add
`--no-link` to strip internal links, `--add-keyword` to embed keywords.

## Choosing raster vs vector

| Goal | Use |
| --- | --- |
| Reading handwriting with AI / OCR | **PNG** — see below; SVG cannot be read by vision models |
| Fast bulk export, thumbnails, diffing | PNG |
| Re-editing strokes, printing at arbitrary scale, importing into Illustrator/Inkscape/Figma | SVG with `--exclude-background` |
| Archival / sharing a whole notebook | PDF (`--pdf-type vector` if size and fidelity matter more than time) |

## Step 5 — text extraction

### 5a. The fast path: on-device recognition

If the notebook was written on firmware with real-time recognition (Chauvet 2.7.21+) and the feature
was enabled, recognised text is already embedded in the file:

```bash
uvx --from supernotelib supernote-tool convert -t txt -a \
    --text-page-separator='---- page ----' in.note "$OUT/note.txt"
```

Essentially free — ~1.2 s for 14 pages, producing one text file with the separator between pages.

Check availability before relying on it:

```bash
uv run --no-project --with supernotelib python -c \
  "import supernotelib as sn; print(sn.load_notebook('in.note').is_realtime_recognition())"
```

**The output is lossy.** On the sample notebook the on-device engine produced `Rescore Goop` for
"Resource Group", `Foondtry` for "Foundry", and unrecoverable garbage such as
`uhsetsd.ca?iojnb%1dmodd` for a whole line. It also flattens layout: arrows, marginal annotations,
diagrams and indentation are lost or reordered. Treat it as a cheap first draft or a search index,
not as a transcript.

### 5b. The accurate path: export PNGs and read them

The reliable method is to render pages as PNG and read them with the `view` tool. No API key, no extra
dependency, and it handles diagrams and layout the on-device engine cannot.

```bash
OUT=$(mktemp -d)
uvx --from supernotelib supernote-tool convert -a --exclude-background in.note "$OUT/page.png"
```

Then `view` each `$OUT/page_NN.png` in turn and transcribe.

Verified behaviour and practical guidance:

- **Read PNGs at native 1920 × 2560.** Files are only ~150–300 KB and the `view` tool handles them
  directly; handwriting is comfortably legible without cropping, tiling or upscaling.
- **Prefer `--exclude-background`.** Removing the ruled-line template measurably declutters the image
  and leaves only ink, which reads better than the default.
- **You cannot read SVG.** The `view` tool treats `.svg` as a text file and refuses large ones
  (`File too large to read at once (305.5 KB)`). Always rasterise for AI reading.
- **One page per `view` call.** Transcribe page-by-page rather than batching, so nothing is skipped.
- **Cross-check against 5a when available.** Running `-t txt` first gives a cheap baseline; where the
  image and the recognition text disagree, the image is authoritative.
- **Preserve structure.** Notes contain arrows (`→`), marginal markers, indentation and boxes.
  Reproduce them in Markdown rather than flattening to prose.
- **Don't guess.** Mark genuinely illegible words `[illegible]` instead of inventing plausible text.

End-to-end recipe:

```bash
OUT=$(mktemp -d)
uvx --from supernotelib supernote-tool convert -a --exclude-background in.note "$OUT/page.png"
uvx --from supernotelib supernote-tool convert -t txt -a in.note "$OUT/draft.txt"   # optional baseline
# then: view each $OUT/page_NN.png, transcribe, write the result to a .md file
rm -rf "$OUT"
```

## Python API

For anything beyond the CLI, drive `supernotelib` directly. `--no-project` keeps uv from picking up an
unrelated surrounding project:

```bash
uv run --no-project --with supernotelib python transcribe.py
```

```python
import supernotelib as sn
from supernotelib.converter import (
    ImageConverter, SvgConverter, TextConverter, PdfConverter,
    VisibilityOverlay, build_visibility_overlay,
)

nb = sn.load_notebook('in.note')              # policy='loose' to tolerate unknown signatures
nb.get_total_pages()                          # 14
nb.get_width(), nb.get_height()               # (1920, 2560)
nb.is_realtime_recognition()                  # True

hide_bg = build_visibility_overlay(background=VisibilityOverlay.INVISIBLE)

img = ImageConverter(nb).convert(0, visibility_overlay=hide_bg)   # PIL.Image, RGBA
img.save('page0.png')

svg = SvgConverter(nb).convert(0, visibility_overlay=hide_bg)     # str, pure <path> when bg hidden
text = TextConverter(nb).convert(0)                               # str, on-device recognition

page = nb.get_page(0)
page.get_recogn_status()      # Page.RECOGNSTATUS_DONE / _NONE / _RUNNING
page.get_recogn_text()
page.get_layers()
```

Gotchas:

- `Page` has **no** `get_width()` / `get_height()` — dimensions live on `Notebook`.
- `ImageConverter.convert()` returns a `PIL.Image`; `SvgConverter` and `TextConverter` return `str`,
  so you write those out yourself.
- Page indices here are 0-based too, matching the CLI's `-n`.
- `sn.load_notebook(..., policy='loose')` is the escape hatch for firmware signatures the parser
  doesn't recognise; the default `strict` raises instead.

## Quick reference

All prefixed with `uvx --from supernotelib supernote-tool`:

| Task | Arguments |
| --- | --- |
| Metadata as JSON | `analyze in.note` |
| All pages → PNG | `convert -a in.note out.png` |
| First page → PNG | `convert -n 0 in.note out.png` |
| Ink-only PNG (best for AI) | `convert -a --exclude-background in.note out.png` |
| All pages → vector SVG | `convert -t svg -a --exclude-background in.note out.svg` |
| All pages → PDF | `convert -t pdf -a in.note out.pdf` |
| All pages → vector PDF | `convert -t pdf --pdf-type vector -a in.note out.pdf` |
| On-device text | `convert -t txt -a in.note out.txt` |

## Installing this skill

This skill ships as the [`supernote-extract`](https://github.com/adrianba/supernote-extract) Copilot
CLI plugin. Because it depends only on `uv`, it works on any machine with no further setup:

```bash
copilot plugin install adrianba/supernote-extract
copilot plugin list                   # confirm it is installed and enabled
copilot plugin update supernote-extract
copilot plugin uninstall supernote-extract
```

It can also be installed on its own, without the plugin wrapper:

```bash
copilot skill add https://raw.githubusercontent.com/adrianba/supernote-extract/main/skills/supernote-extract/SKILL.md
```
