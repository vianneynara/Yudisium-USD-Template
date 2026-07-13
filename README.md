# Sanata Dharma University — Journal Manuscript Template (LaTeX)

This repository is a LaTeX conversion of the official Sanata Dharma University
student-manuscript Word template. It reproduces the required formatting
(A4, 3 cm margins, single spacing, Arial 10pt, IEEE-style numeric references)
using LaTeX so the document can be version-controlled, scripted, and built
reproducibly instead of hand-formatted in Word.

## Repository structure

```
.
├── manuscript.tex          # Main document — all content lives here
├── references/
│   └── references.bib      # BibLaTeX bibliography (IEEE numeric style)
└── attachments/             # Images, figures, and CSV data used in tables
```

- **`manuscript.tex`** — the single-file manuscript. Title block, abstract,
  sections (Introduction, Research Method, Results and Analysis, Conclusion),
  tables, figures, and the bibliography command all live here.
- **`references/references.bib`** — every `\cite{...}` key in `manuscript.tex`
  must have a matching BibTeX entry here. Loaded via
  `\addbibresource{references/references.bib}`.
- **`attachments/`** — put every image (`.png`, `.jpg`, `.pdf`, etc.) and every
  CSV file referenced by `\includegraphics` or `\csvreader` in this folder.
  Keep paths relative, e.g. `attachments/sample-image.png`.

## Requirements

This template uses `fontspec` (for real Arial rendering) and modern
bibliography/table packages, so it **cannot** be compiled with plain
`pdflatex`. You need one of:

- **LuaLaTeX** (recommended) — via **`latexmk -lualatex`**
- **XeLaTeX** — via `latexmk -xelatex` or `xelatex` directly

Other required packages (install via TeX Live / MacTeX / MiKTeX, all are
in a full TeX Live install): `geometry`, `fontspec`, `setspace`,
`indentfirst`, `titlesec`, `graphicx`, `tabularx`, `caption`, `enumitem`,
`ragged2e`, `longtable`, `csvsimple-l3`, `hyperref`, `biblatex` (with the
`biber` backend — make sure `biber` is installed alongside your TeX
distribution).

**Font note:** the template calls `\setmainfont{Arial}`. If Arial isn't
installed on your machine, edit that line in the preamble to a
metric-compatible substitute:
```tex
\setmainfont{Liberation Sans} % or "Helvetica"
```

## How to compile

### Recommended: `latexmk` with LuaLaTeX
```bash
latexmk -lualatex manuscript.tex
```
`latexmk` automatically re-runs LaTeX and `biber` as many times as needed to
resolve citations, the table of contents, and cross-references. This is the
safest option and the one this template is built around.

To clean up auxiliary files afterward:
```bash
latexmk -c        # remove aux files, keep the PDF
latexmk -C        # remove aux files AND the PDF
```

### Alternative: XeLaTeX
```bash
latexmk -xelatex manuscript.tex
```

### Manual compilation (if `latexmk` isn't available)
Because the document uses `biblatex` + `biber`, a single `lualatex` pass is
**not** enough — references will show up as `[?]`. Run the full sequence:
```bash
lualatex manuscript.tex
biber manuscript
lualatex manuscript.tex
lualatex manuscript.tex
```
(swap `lualatex` for `xelatex` if you prefer that engine)

## Editing the manuscript

### Title block
Near the top of `manuscript.tex`, edit these macros:
```tex
\newcommand{\ArticleTitle}{...}
\newcommand{\StudentName}{...}
\newcommand{\AdvisorName}{...}
\newcommand{\AuthorEmail}{...}
```

### Abstract & keywords
Replace the placeholder italic paragraph inside the `Abstract` block, and
update the `Keywords:` line (max 5 keywords, comma-separated).

### Adding a citation
1. Add a BibTeX entry to `references/references.bib`.
2. Cite it anywhere in the text with `\cite{yourkey}` (multiple keys can be
   comma-separated inside one `\cite{}`).
3. Recompile using the full `lualatex → biber → lualatex → lualatex`
   sequence above (or just `latexmk`, which handles this automatically).

References render in IEEE numeric style, numbered in order of first
appearance, and are listed automatically at `\printbibliography` at the end
of the document — no manual numbering needed.

### Adding a figure
Drop the image file into `attachments/`, then:
```tex
\includegraphics[width=\linewidth]{attachments/your-image.png}
```
(see the `Research Method` section for a full figure+table side-by-side
example using `minipage`)

### Adding a table from a CSV
Put the `.csv` file in `attachments/`, then use `longtable` + `csvsimple-l3`
as demonstrated in the `Sub-section 1` example:
```tex
\csvreader[no head, late after line=\\\hline, respect percent=true]
  {attachments/your-data.csv}{}
  {\csvcoli & \csvcolii & \csvcoliii}
```
Note the template deliberately uses **`csvsimple-l3`**, not the legacy
`csvsimple` — the legacy package throws errors with this table layout.

### Section structure
The template follows the standard flow:
`Introduction → Research Method → (optional Proposed Method/Algorithm) →
Results and Analysis → Conclusion → References`
Add a dedicated method/algorithm section between Introduction and Research
Method only if you're introducing a genuinely new method — otherwise fold it
into Research Method.

## Formatting rules already baked in (don't need manual tweaking)

- A4 paper, 3 cm margins on all sides (`geometry`)
- Arial 10pt body text, single-spaced, justified, first-line indent
- Section headings: bold 10pt, auto-numbered `1.`, `1.1.` style
- Max length guideline: 12 pages including references (per SDU requirements —
  double-check your program's current guideline, since it's set
  independently of any target journal's own requirements)
- Hyphenation disabled (`hyphenpenalty=10000`) to avoid awkward word breaks
- Figure/table captions centered, numbered, period-separated label

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Citations show as `[?]` | You ran `lualatex` without `biber`, or only once. Run the full 4-step sequence, or just use `latexmk`. |
| "Font Arial not found" | Arial isn't installed; switch to `Liberation Sans` or `Helvetica` in `\setmainfont{}`. |
| CSV table errors | Make sure you're using `csvsimple-l3`, not the old `csvsimple` package. |
| `\includegraphics` file not found | Check the path is relative to `manuscript.tex` and the file actually lives under `attachments/`. |

# Acknowledgements

Claude AI helping format and creating the `README.md`, I then adjusted the formats. 
Let me know if there's any problem with it.

# Example Journal

You can check an example in the `example` directory. Remove it when you write your own.

Do note that the example provided has been submitted and is a property of
the repository's owner.