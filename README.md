# e4_pa
Repository for Empirical Energy and Environmental Economics, by Pello Aspuru


The course website, <https://pelloaspuru.github.io/e4_pa/>, is built as a [Quarto](https://quarto.org/) book and served by GitHub Pages from the `docs/` folder.

## Layout

- `_quarto.yml`: site configuration, page order, and the list of PDFs copied to the site
- `index.qmd`: "Course description" landing page
- `chapters/`: one `.qmd` page per topic
- `00_syllabus/`, `0_introduction/`, `1_fossil_fuels/`, `2_electricity/`, `3_transportation/`, `4_land/`: course materials (LaTeX sources and compiled PDFs)
- `docs/`: the rendered site (generated, do not edit by hand)

## Update the site

1. Edit `index.qmd` or the pages in `chapters/`, or recompile a slide deck. To publish a new PDF, link to it from a page and add it to `resources` in `_quarto.yml`.
2. Render: `quarto render` (or `quarto preview` to check it in the browser first).
3. Commit everything, including `docs/`, and push.
