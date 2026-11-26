# mangadl-Python

A small Python 3 desktop app with a Tkinter GUI that downloads manga chapters from Manganelo as numbered JPG images.

## Requirements

- Python 3
- `requests`
- `beautifulsoup4`
- Tkinter (included with standard CPython installations)

## Usage

Run `mangadl.py` and fill in three fields:

1. **Enter Url** — the manga's chapter-list URL from the supported site.
2. **Enter Manga Title** — used as the destination folder name; avoid special characters.
3. **Offset** — the number of most recent chapters to skip. Downloads run from the newest chapter toward the first, so `0` downloads everything and `5` skips the latest five.

Click **Download**. A status label shows the title being fetched and then "Download Completed".

## How it works

The script requests the manga URL, parses the `<h1>` for the title and the `.row-content-chapter` element for chapter links. For each chapter after the offset it requests the chapter page, finds every `<img>` inside `.container-chapter-reader`, and saves each image as `downloads/<title>/<chapter-slug>/<n>.jpg`. It pauses two seconds between chapters.

Only one site and one set of HTML selectors are supported; if the site changes its markup, the selectors need updating.

## Links

- Repository: https://github.com/lazean214/mangadl-Python
