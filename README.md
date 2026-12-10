# Statistical Methods in Climate Change — Seminar WS 2026/27

Read the current version of the [book](https://henrifnk.github.io/Seminar_ClimateNStatistics2627/).

The seminar presents and discusses current statistical analyses of climate
change-related scientific studies, around three focal points: **Climate
Extremes**, **Urban Areas and Traffic**, and **Nutrition and Food Systems**.
Students engage intensively with the scientific literature, present the
statistical methodology of their topic and/or replicate results from the
literature. Meetings, presentations and the final report are in English. The
seminar is connected to the LMU Sustainability Week in November 2026.
Good skills in git and GitHub are recommended.

## Topics

| Part | Chapter file | Student | Topic |
| --- | --- | --- | --- |
| Climate Extremes | `01-compound-hot-dry.Rmd` | Cosima | Distributional Random Forests for Compound Hot–Dry Extremes |
| Climate Extremes | `02-crop-yield-tails.Rmd` | Michael | Extreme Quantile Regression Neural Networks versus Classical Tail Models for the Conditional Lower Tail of European Crop Yields |
| Urban Areas and Traffic | `03-highway-air-quality.Rmd` | Max | Short-term Effects of a Highway Expansion on Air Quality and Traffic Volumes |
| Urban Areas and Traffic | `04-climate-migration.Rmd` | Antonia | The Effect of Climate Change on Migration Patterns – a Meta-Analysis |
| Nutrition and Food Systems | `05-diet-causality.Rmd` | Leo | Prospective Study Designs and Causality – Quantifying the Health Impacts of Diets |
| Nutrition and Food Systems | `06-crop-diversity.Rmd` | Eva | Using Satellite Imaging to Guide Agricultural Policies – Crop Diversity in the European Union |

Each chapter `NN-slug.Rmd` has its code and data in `work/NN-slug/` and its
references in `bib/NN-slug.bib`. Work on your own chapter in a branch and open a
pull request against `main`.

## Structure

```
index.Rmd            preface, book metadata, YAML header
NN-slug.Rmd          one file per chapter, order set in _bookdown.yml
partN-*.Rmd          part headings (the three focal points)
99-references.Rmd    bibliography, generates packages.bib
bib/NN-slug.bib      one bibliography per chapter, add entries here
_bookdown.yml        book filename, output dir, repo link
_output.yml          gitbook / pdf_book / epub_book settings
Makefile             `make` builds html, pdf and epub
css/, latex/         styling for html and pdf output
krantz.cls           LaTeX document class used by pdf_book
work/NN-slug/        per-chapter R, data, figures, results
.github/workflows/   renders on push to master and deploys to gh-pages
```

Chapters are matched to their working directory and bibliography by name: the
code behind `03-highway-air-quality.Rmd` lives in `work/03-highway-air-quality/R/`,
its data in `work/03-highway-air-quality/data/`, and its references in
`bib/03-highway-air-quality.bib`. Do not rename these files; if a rename is
unavoidable, update `_bookdown.yml` and the `bibliography:` list in `index.Rmd`.

## Style guide for students

- One chapter per student, in the file assigned to them. Do not edit other
  chapters.
- Give the chapter heading an anchor: `# My Topic {#mytopic}`. Cross-reference
  it with `\@ref(mytopic)`.
- Keep every path relative to the repository root, so the book builds on the CI
  runner as well as locally.
- Cite via `[@key]` with the entry added to your own `bib/NN-slug.bib` — the
  one matching your chapter. Do not add entries to another chapter's file.
- Figures belong in a code chunk, not as a committed image, whenever they are
  produced by R.

## Building the book

Prerequisites: git, R, and a LaTeX installation (`tinytex::install_tinytex()`)
for the PDF.

```
git clone git@github.com:henrifnk/Seminar_ClimateNStatistics2627.git
```

Start R in the project folder and install the dependencies:

```r
install.packages("devtools")
devtools::install_dev_deps()
```

Render:

```r
bookdown::render_book('./', 'bookdown::gitbook')   # HTML
bookdown::render_book('./', 'bookdown::pdf_book')  # PDF
```

or build all three formats with `make`.

## Deployment

`.github/workflows/deploy-bookdown.yaml` renders the book on every push to
`master`/`main` and force-pushes `_book/` to the `gh-pages` branch using the
built-in `GITHUB_TOKEN` — no personal access token required.

Before the first run:

1. Create an empty `gh-pages` branch.
2. Settings → Pages → serve from branch `gh-pages`, folder `/`.
3. Settings → Actions → General → Workflow permissions → read **and write**.
4. If a ruleset protects `gh-pages`, add GitHub Actions to its bypass list and
   allow force pushes on that branch.
