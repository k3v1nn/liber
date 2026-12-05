<p align="center">
  <img src="assets/icon.png" width="96" alt="Liber icon">
</p>

<h1 align="center">Liber</h1>

<p align="center">
  <strong>Convert PDFs, manga and comics to EPUB.</strong><br>
  Review chapters, cover and page order before the file is generated. Everything stays on your computer.
</p>

<p align="center">
  <a href="https://github.com/k3v1nn/liber/releases"><img alt="Download" src="https://img.shields.io/badge/download-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-b8432b"></a>
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-2f4a3f">
  <a href="LICENSE"><img alt="License AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-17130f"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#how-to-use">How to use</a> ·
  <a href="#run-from-source">Source</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<p align="center">
  <img src="docs/screenshots/abertura.gif" width="800" alt="Liber opening screen: books fall and form a curved shelf below the title">
</p>

*Liber* is Latin for "book", and also for "free". The app turns PDFs into reflowable EPUBs and manga or comic pages into fixed-layout EPUBs, with a review step in between. No file is ever uploaded to the internet.

## Features

**PDF book → reflowable EPUB**

- Detects chapters, headings, images, notes, likely covers and front-matter pages.
- Removes repeated headers, footers and page numbers.
- Runs Portuguese and English OCR on scanned pages when Tesseract is installed on the system.
- Shows the structure as a table of contents: click a block to fix its text, change the block or page type, and reorder.
- Compares the EPUB preview with the original PDF page.
- Uses a PDF page or your own image as the cover.

![PDF book: book details, structure with the editor open, and EPUB preview](docs/screenshots/livro-pdf.png)

**Manga / comics → fixed-layout EPUB**

- Imports images, a whole folder (in natural order: 2 before 10), a comic PDF, or the visible images of a public URL.
- Accepts several links at once, one per line, and merges the pages of all of them into the same comic.
- Reorders pages by dragging thumbnails.
- Marks the cover (★) and the start of each chapter (red ribbon).
- Reads right-to-left or left-to-right.
- Honors the EXIF rotation and mirroring of photos.

![Manga / comics: page thumbnails with chapters and page preview](docs/screenshots/manga-hq.png)

**Interface**

- The home screen shows your latest EPUBs on a shelf. Click a book to open its folder.
- Drop a PDF, images or a folder anywhere on the window.
- The layout adapts to narrow windows, and the interface is available in Portuguese and English.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/livro-pdf-original.png" alt="Preview of the original PDF page"></td>
    <td width="50%"><img src="docs/screenshots/janela-estreita.png" alt="Layout in a narrow window"></td>
  </tr>
  <tr>
    <td align="center"><sub>Original PDF page next to the structure</sub></td>
    <td align="center"><sub>Narrow window: book details move to the top</sub></td>
  </tr>
</table>

## Download

Executables are published under **[Releases](https://github.com/k3v1nn/liber/releases)**. Download only the ZIP for your system and extract it before opening:

| System | File | Open |
| --- | --- | --- |
| Windows 64-bit | `Liber-windows-x64.zip` | `Liber.exe` |
| macOS, Apple silicon (M1 or later) | `Liber-macos-arm64.zip` | `Liber.app` |
| macOS, Intel | `Liber-macos-x64.zip` | `Liber.app` |
| Linux 64-bit | `Liber-linux-x64.zip` | `Liber` |

You do not need to install Python. Each ZIP includes the license and the corresponding source code (`source-code.zip`).

The apps are not code-signed yet:

- **macOS:** if the first launch is blocked, try opening the app, then go to **System Settings → Privacy & Security → Open Anyway**.
- **Windows:** if SmartScreen shows a warning, check where the file came from and choose **More info → Run anyway**.
- **Linux:** the executable built on recent distributions may need an equally recent glibc.

## How to use

### PDF book

1. Click **Livro em PDF** (PDF book) and import the file, or drop the PDF on the window.
2. Review the **Structure**. Selecting a block opens the editor right below it: fix the text, change the type (Chapter, Paragraph, Note, Image, Ignore…) and apply. The arrows reorder blocks within a page, and the filters show only chapters, notes, images or ignored blocks.
3. Pick the cover: a PDF page or your own image.
4. Click **Gerar EPUB** (Generate EPUB). The e-book reader controls font and text size.

The EPUB table of contents uses the blocks marked as **Chapter**. Text before the first chapter goes in a separate section.

### Manga / comics

1. Click **Mangá / HQ** and add pages with **Images**, **Folder**, **Comic PDF** or **Public URL**. Each page of a comic PDF becomes an image, in the original order.
2. Drag thumbnails to reorder, and mark the cover and chapter starts.
3. Set the reading direction and click **Generate EPUB**.

Imports add up: images, folders, PDFs and links go into the same comic, in the order you review them.

For URL imports, relative image paths are resolved from the page's final address, including after redirects. Sites that build images with JavaScript, require a login or only offer thumbnails may need manually downloaded files. The importer does not work around these restrictions. Make sure you are allowed to download and reuse the content.

#### Several links at once

In **Public URL**, paste one link per line: chapter pages or direct image addresses. Lines that are not `http://` or `https://` addresses are discarded, and the dialog shows how many links are ready.

- All pages go into the same comic, in link order and in image order within each link. One EPUB comes out.
- A failing link does not stop the others: the footer summarizes the import and lists each failure by link number (`link 3 failed: …`).
- Each link contributes up to 300 images; above that the footer warns `limited to 300`.
- **Cancel**, or **Esc**, stops the download and discards the pages of that import. Whatever was already in the comic stays.
- If the clipboard holds links, they already appear in the field.

### Shortcuts, drag and drop, and session

| Shortcut | What it does |
| --- | --- |
| **Ctrl+O** | In **Manga / comics**, adds images. Otherwise, picks the book PDF. |
| **Ctrl+S** | Generates the EPUB when the generate button is available. |
| **Esc** | Cancels the running task; outside a task it still closes dialogs and menus. |

Drop a PDF, images or a folder anywhere on the window. Images and folders go to the comic in natural order (`2` before `10`); a PDF becomes a book, or comic pages if you are already in **Manga / comics** mode. When several PDFs are dropped, only the first is used and the footer says so.

On exit the app remembers the window size, the mode and the screen you were on, and returns there on the next launch. Pages and the PDF itself are not restored: import again.

### Privacy

PDFs and images are processed locally. The only network access is URL import, when you ask to download the images of a page. Your original files are never modified.

## Run from source

Requires Python 3.10 or later:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m liber
```

On Windows, use `.venv\Scripts\python.exe` in place of `.venv/bin/python`.

### Build executables

```bash
.venv/bin/python -m pip install 'pyinstaller>=6.15,<7'
.venv/bin/python build.py
```

The package ends up in `release/`, with the app, the license and `source-code.zip` (code, tests and the `docs/` screenshots used in this README). PyInstaller only builds for the system it runs on, so the [build workflow](.github/workflows/build.yml) assembles Linux x64, Windows x64 and macOS (Intel and Apple silicon) builds. It runs manually or when a `v*` tag is pushed, in which case it attaches the ZIPs to that tag's release. The workflow also runs the tests on every pull request and branch push, plus a check against the minimum versions declared in `requirements.txt`.

### Development

| File | Contents |
| --- | --- |
| `liber/pdf_analysis.py` | PDF analysis, block classification and OCR |
| `liber/epub_export.py` | Reflowable and fixed-layout EPUB generation |
| `liber/gui.py` | Window behavior |
| `liber/ui_layout.py` | Screen assembly |
| `liber/widgets.py` | Custom-drawn components: shelf, table of contents, thumbnails, responsive layout |
| `liber/appearance.py` | Colors, fonts, icons, logo, paper texture and style |

```bash
.venv/bin/python -m unittest discover -s tests -v
```

The same suite runs with `pytest -q`, which is how CI runs it. Either way, GUI tests use Qt in `offscreen` mode and a temporary settings file. They open no windows and do not change the preferences of whoever runs them.

PDF analysis is a heuristic, correctable in the interface. Complex tables, notes with cross-references and fine typography still need dedicated handling. Tests with real PDFs (digital book, scanned, two columns, illustrated) help calibrate detection.

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

The code is distributed under the [GNU Affero General Public License, version 3](LICENSE) (`AGPL-3.0-only`). You may use, study, modify and redistribute the app, commercially too, as long as you follow the license terms. Distributed modified versions, and certain forms of network availability, require access to the corresponding source code.

- The OCR models `por.traineddata` and `eng.traineddata` come from [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast), under Apache-2.0 (`resources/tessdata/LICENSE`).
- The Fraunces and Inter fonts are in `assets/fonts`, under the SIL Open Font License 1.1 (`Fraunces-OFL.txt` and `Inter-OFL.txt`).
- The other libraries in `requirements.txt` keep their own licenses.

The EPUBs you create do not receive the code's license. Rights over texts and images remain subject to the licenses and permissions of the source material.
