# supernote-extract

A [GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli)
plugin for working with Ratta [Supernote](https://supernote.com) `.note` files.

It teaches Copilot how to pull handwritten pages out of a `.note` file as **PNG**, **SVG** or **PDF**
using [`supernote-tool`](https://github.com/jya-dev/supernote-tool), and then how to turn that
handwriting into text by reading the exported images — which is considerably more accurate than the
recognition text stored on the device.

Nothing is uploaded and no API key is needed: the conversion runs locally via `uvx`, and the
transcription is done by Copilot reading the exported PNGs directly.

## Prerequisites

Only [uv](https://docs.astral.sh/uv/) is required. The skill invokes `supernote-tool` through `uvx`,
so there is no Python project to create, no virtualenv to activate, and no package to install.

```bash
uv --version || curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Install

```bash
copilot plugin install adrianba/supernote-extract
```

Verify it loaded:

```bash
copilot plugin list
copilot skill list
```

> **Note:** Copilot CLI currently prints a deprecation warning for direct repository installs —
> a future release will only support `plugin@marketplace` installs. The install works today; if it
> stops working, use the standalone skill install below instead.

### Update

```bash
copilot plugin update supernote-extract
```

### Uninstall

```bash
copilot plugin uninstall supernote-extract
```

### Alternative: install as a standalone skill

If you would rather not install a plugin, the skill can be added on its own:

```bash
copilot skill add https://raw.githubusercontent.com/adrianba/supernote-extract/main/skills/supernote-extract/SKILL.md
```

This copies it to `~/.copilot/skills/supernote-extract/`. Remove it with
`copilot skill remove supernote-extract`. Note that skills installed this way are not versioned and
will not be updated by `copilot plugin update`.

## Usage

Once installed, just ask Copilot in a directory containing a `.note` file:

> Transcribe my-notebook.note into Markdown

> Export every page of my-notebook.note as SVG so I can edit the strokes in Inkscape

Copilot will pick the right conversion, run it, and read the results back. Under the hood the skill
uses commands like:

```bash
# ink-only PNGs, one per page — the best input for transcription
uvx --from supernotelib supernote-tool convert -a --exclude-background my-notebook.note out/page.png

# scalable vector strokes
uvx --from supernotelib supernote-tool convert -t svg -a --exclude-background my-notebook.note out/page.svg

# the whole notebook as a single PDF
uvx --from supernotelib supernote-tool convert -t pdf -a my-notebook.note out/notebook.pdf
```

## What the skill knows

The full reference lives in [`skills/supernote-extract/SKILL.md`](skills/supernote-extract/SKILL.md).
It documents the complete command surface, measured timings and file sizes for each output format,
guidance on choosing raster vs vector, the `supernotelib` Python API, and a number of behaviours that
the upstream README gets wrong or omits — including that page numbers are 0-based and that default SVG
output embeds a raster background unless `--exclude-background` is passed.

## Credits

All the heavy lifting is done by [`supernote-tool`](https://github.com/jya-dev/supernote-tool) by jya
(PyPI package `supernotelib`, Apache-2.0). This repository only contains documentation that teaches
Copilot how to drive it.

## Licence

[MIT](LICENSE)
