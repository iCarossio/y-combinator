<p align="center">
  <img src="assets/y-combinator-logo-vector.svg" alt="Y Combinator" width="360">
</p>

<h1 align="center">How to Get Into Y Combinator</h1>

<p align="center"><em>A methodical, reverse-engineered guide to the application and the interview.</em></p>

<p align="center">
  <a href="https://github.com/iCarossio/y-combinator/releases/latest/download/How-to-Get-Into-Y-Combinator.pdf"><img src="https://img.shields.io/badge/Download_the_book-Free_PDF-FF6600?style=for-the-badge&labelColor=1a1a1a" alt="Download the book (free PDF)" height="48"></a>
</p>

<p align="center">
  <strong>⭐ The book is free. The only thing I ask in return is a star.</strong><br>
  Click <strong>Star</strong> at the top right of this page: it takes a second and helps other founders find the guide.
</p>

<p align="center">
  <a href="https://github.com/iCarossio/y-combinator/releases/latest/download/How-to-Get-Into-Y-Combinator.pdf">
    <img src="assets/cover-preview.png" alt="Book cover: download the PDF" width="360">
  </a>
</p>

<p align="center"><sub>Free to read, share, and adapt for non-commercial use (<a href="LICENSE">CC BY-NC-SA 4.0</a>).</sub></p>

---

## About

A short, opinionated book on getting into Y Combinator, written by [Antoine Carossio](https://caross.io), co-founder & CTO of [Escape](https://escape.tech) (YC W23), Forbes 30 Under 30, ex-Apple AI researcher, and a speaker on AI & cybersecurity at RSA, Black Hat, and DEF CON. It treats YC selection the way you'd treat any competitive entrance exam: a process you can reverse-engineer and prepare for. It covers the written application, the PMF framework behind answering any question, specificity, recommendations, and the interview.

The prose lives in plain Markdown and is typeset into a polished, book-style PDF automatically.

## Read it

- **PDF:** [`dist/How-to-Get-Into-Y-Combinator.pdf`](dist/How-to-Get-Into-Y-Combinator.pdf), the typeset book.
- **Source:** [`book/content.md`](book/content.md), the same text in Markdown.

## Build it yourself

One command, from a clean checkout (requires [Node.js](https://nodejs.org) 18+):

```bash
./build.sh
```

That installs dependencies, fetches the fonts, and renders the PDF to `dist/`.

To rebuild after editing the text:

```bash
npm run build
```

## How the pipeline works

```
book/content.md   ──▶  book/build.mjs  ──▶  build/book.html  ──▶  pagedjs-cli  ──▶  dist/*.pdf
   (your prose)        (assemble +           (paginated,          (headless
                        markdown-it)          styled HTML)         Chromium)
```

| File | Role |
| --- | --- |
| `book/content.md` | The single source of truth for the text. Chapters and parts are marked with simple `<!-- chapter: … -->` / `<!-- part: … -->` comments. |
| `book/book.config.json` | Title, subtitle, author, blurbs, and cover/back-cover copy. |
| `book/style.css` | The book design: trade-paperback page geometry, EB Garamond / Inter, drop caps, small-caps chapter heads, running heads, auto table of contents. |
| `book/build.mjs` | Parses the content, renders Markdown, assembles the full HTML, and drives Paged.js to produce the PDF. |
| `book/fetch-fonts.mjs` | Copies the exact font files used into `book/fonts/` for reproducible, offline builds. |
| `.github/workflows/build-book.yml` | CI: rebuilds the PDF on every change and commits it back, so the download link is always current. |

### Editing the book

- **Change the text:** edit `book/content.md`.
- **Add a chapter:** add a `<!-- chapter: My Title -->` marker followed by Markdown.
- **Add a part:** add a `<!-- part: My Part -->` marker.
- **Change titles / cover copy:** edit `book/book.config.json`.
- **Tweak the design:** edit `book/style.css`.

Then run `npm run build`.

## Corrections

If something is unclear, wrong, or out of date, open an issue or a pull request.

## License

- **The book** (the text in `book/content.md` and `book/book.config.json`, the cover, and the PDF): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), full text in [LICENSE](LICENSE). You can share, translate, and adapt it for non-commercial purposes, as long as you credit Antoine Carossio, indicate your changes, and keep the same license. For commercial use, [ask me](https://caross.io/contact/).
- **The build code** (`book/*.mjs`, `book/style.css`, `build.sh`, and the CI workflow): [MIT](LICENSE-CODE).

Neither license covers the author's photo, the Y Combinator and Escape names and logos, or passages quoted from other authors. The bundled fonts (EB Garamond, Inter) are under the SIL Open Font License.

---

<sub>This guide reflects the author's personal observations and experience. It is not affiliated with, endorsed by, or representative of Y Combinator. The Y Combinator name and logo are property of their respective owner and used here for reference only.</sub>
