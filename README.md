# pdfur

A chafa-style PDF viewer for [kitty](https://sw.kovidgoyal.net/kitty/).

`pdfur` renders every page of a PDF as **real pixels** down your terminal — one
after another — so you browse the document with normal scrollback. Unlike an
ASCII approximation, the pages are genuine raster images.

Rasterization is delegated to poppler's `pdftoppm`, and display is delegated to
kitty's own [`icat`](https://sw.kovidgoyal.net/kitty/kittens/icat/) kitten. There's
no Rust toolchain, no image-decoding library, and no Pillow — just two programs you
almost certainly already have if you're a kitty user.

AI Slop Warning: This is vibe-coded by Claude Opus 4.8 Max

## Requirements

- **kitty** — provides `icat`, which does the actual drawing. The graphics protocol
  is kitty-specific, so other terminals won't render the output.
- **poppler-utils** — provides `pdftoppm`, which rasterizes the pages.
- **Python 3.6+** — standard library only.

Install poppler-utils:

```sh
# Debian / Ubuntu
sudo apt install poppler-utils

# Fedora / RHEL
sudo dnf install poppler-utils

# Gentoo
sudo emerge app-text/poppler

# Arch
sudo pacman -S poppler

# macOS
brew install poppler
```

`pdfur` prefers PNG output from `pdftoppm` but falls back to PPM automatically, so
it works even if your poppler was built **without** the `png` flag (e.g. a minimal
Gentoo build) — no special USE flags required.

## Install

`pdfur` is a single self-contained script. Drop it somewhere on your `PATH`:

```sh
git clone https://github.com/<you>/pdfur.git
cp pdfur/pdfur ~/bin/pdfur      # or /usr/local/bin
chmod +x ~/bin/pdfur
```

## Usage

```sh
pdfur FILE.pdf
```

That's it — each page scrolls past with a `-- page N/total --` marker between them.
Scroll up through kitty's scrollback to read.

| Option | Description |
| --- | --- |
| `-r N`, `--dpi N` | Rasterization resolution in DPI (default 150). Controls sharpness, not on-screen size. |
| `-h`, `--help` | Show usage. |

Pages are auto-fit to your terminal width by `icat`, so `--dpi` only affects render
quality. Bump it for crisper text on a large window:

```sh
pdfur -r 200 paper.pdf
```

## Running inside tmux

kitty's graphics protocol travels over escape sequences that tmux intercepts. To let
them through, enable passthrough in `~/.tmux.conf`:

```
set -g allow-passthrough on
```

Then reload (`tmux source-file ~/.tmux.conf`) or start a fresh tmux server. `icat`
handles the tmux-specific wrapping itself once passthrough is on.

If images don't appear and you're unsure tmux is the cause, run `pdfur` in a bare
kitty window with no tmux — if it renders there, passthrough is the missing piece.

## How it works

For each invocation, `pdfur`:

1. Runs `pdftoppm` once to rasterize the whole document to image files in a temp
   directory — preferring PNG, falling back to PPM. It deliberately uses the barest
   invocation (`pdftoppm -r DPI FILE PREFIX`), avoiding the `-singlefile` and
   page-range flags that some poppler builds reject.
2. Sorts the resulting pages numerically (so page 10 doesn't sort before page 2).
3. Pipes each page to `kitten icat`, which emits the graphics protocol — handling
   image sizing and tmux passthrough — and prints a separator between pages.

Delegating display to `icat` rather than hand-rolling the graphics protocol means
sizing, format handling, and terminal/tmux quirks are all someone else's
well-tested problem.

## Limitations

- **kitty only.** The graphics protocol is not portable to other terminals.
- **No interactive navigation.** Pages dump to scrollback; there's no paging,
  search, or zoom-in-place. For very long documents that's a lot of pixels held in
  scrollback at once — fine for slides and short papers, heavier for a 300-page book.

## License

MIT. See [LICENSE](LICENSE).
