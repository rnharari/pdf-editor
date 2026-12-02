# PDF Editor

A free PDF editor that runs entirely in your browser. Open a PDF, change it, and download the result. Nothing is uploaded anywhere: your files never leave your computer.

**Use it here:** https://rnharari.github.io/pdf-editor/

## What it does

- **Edit existing text**: choose the "edit text" tool (or press `E`) and click any line to rewrite it. Clear a line completely to delete it.
- **Add content**: text, freehand drawing, highlights, whiteout, rectangles, ellipses, lines, arrows, images and a drawn signature.
- **Arrange pages**: rotate, duplicate, insert blank pages, reorder (drag the thumbnails), delete, and add pages from other PDFs.
- **Undo and redo**, zoom, keyboard shortcuts, and a layout that works on phones.

## Keyboard shortcuts

| Key | Tool |
| --- | --- |
| `V` | Select and move |
| `E` | Edit existing text |
| `T` | Add text |
| `D` | Draw |
| `H` | Highlight |
| `W` | Whiteout |
| `R` / `O` | Rectangle / ellipse |
| `L` / `A` | Line / arrow |
| `Delete` | Remove the selected item |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo |

## Good to know

- Edited text is placed over the original line, which is covered up. The original words are still inside the file, so whiteout is **not** a secure way to remove sensitive information.
- New text uses the standard PDF fonts (Helvetica, Times, Courier). Characters these fonts don't include, such as emoji or non-Latin scripts, are saved as `?`.
- Scanned pages are images, so their text can't be edited.
- Password-protected PDFs need the password removed first.

## How it works

It's a single `index.html` file with no build step. It uses [PDF.js](https://mozilla.github.io/pdf.js/) to display pages and [pdf-lib](https://pdf-lib.js.org/) to write the edited PDF, both loaded from cdnjs.
