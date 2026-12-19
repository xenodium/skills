---
name: miniscan
description: 'Use when the user asks to scan paper or documents (e.g. "scan this", "scan the pages in the feeder", "/miniscan"). Runs the miniscan CLI to scan everything in a ScanSnap document feeder into a single cropped, upright, searchable PDF, then shows the PDF inline.'
tools: Bash
---

# Scan documents with miniscan

Scan everything in the ScanSnap's document feeder into one searchable PDF using the [miniscan](https://github.com/xenodium/miniscan) CLI, then show the result as a markdown image so it renders as a preview.

## How to invoke

Run via the Bash tool with a long timeout (e.g. 600000ms), since scanning and OCR can take a few minutes for larger batches:

```sh
miniscan
```

## Output

Progress is printed to stderr (`miniscan: ...`). On success, the only line on stdout is the absolute path of the PDF, e.g.:

```
/Users/me/Scans/2026-12-11_194512.pdf
```

## Render the result

On success, output exactly this template and nothing else, where `N` is the page count from the `miniscan: scanned N page(s)` log line, `NAME.pdf` is the file name without its directory, and `PATH` is the full path:

```
Scanned [NAME.pdf](<PATH>)

![Scan](<PATH>)

N page(s)
```

Use "page" when `N` is 1 and "pages" otherwise. For example:

```
Scanned [2026-12-11_194512 Acme Energy electricity bill.pdf](</Users/me/Scans/2026-12-11_194512 Acme Energy electricity bill.pdf>)

![Scan](</Users/me/Scans/2026-12-11_194512 Acme Energy electricity bill.pdf>)

2 pages
```

## Rules

- Always run `miniscan` with no options. Its defaults are the user's preferences.
- Always wrap paths in `<...>` inside links: file names usually contain spaces.
- Always render the PDF with `![...](<path>)` (note the leading `!`) on its own line, never a plain `[...](path)` link or a bare path.
- Use the template verbatim. Don't reword it, add a preamble or mention that the PDF is searchable. End with the page count.
- If miniscan exits non-zero, surface its error message:
  - "no pages scanned": ask the user to load paper into the feeder.
  - "no ScanSnap found": ask the user to check it's on and plugged in, and suggest quitting ScanSnap Home (and NAPS2), which can hold on to the scanner.
  - "OCR failed": the scan was kept without text as `NAME.no-ocr.pdf` (path in the error). Render it the same way: a sentence naming the file, then `![...](path)` on its own line.
  - "missing: ...": suggest running `miniscan --setup`. Don't run it unless asked.
- If `miniscan` isn't found, tell the user to install it from https://github.com/xenodium/miniscan (`make install`, then `miniscan --setup`).
