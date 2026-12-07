---
title: "Guide to a Reproducible and Auditable Paper Draft"
subtitle: "MIT 14.33, Fall 2026"
format:
  html:
    toc: true
    toc-depth: 2
    include-in-header:
      text: |
        <style>
        section.level1 > h1 { font-size: 1.15rem; margin-top: 1.2rem; }
        section.level2 > h2 { font-size: 1rem; margin-top: 1rem; }
        section.level3 > h3 { font-size: 0.95rem; }
        </style>
  typst:
    papersize: us-letter
    fontsize: 10.5pt
    margin:
      top: 0.5in
      bottom: 0.5in
      left: 0.75in
      right: 0.75in
    include-in-header:
      text: |
        #set page(numbering: "1")
        #set block(spacing: 0.55em)
        #set par(justify: false, leading: 0.47em, spacing: 0.72em)
        #show link: set text(fill: rgb("#8a2133"))
        #show heading.where(level: 1): set text(size: 16pt, fill: rgb("#8a2133"))
        #show heading.where(level: 2): set text(size: 11pt)
        #show heading.where(level: 3): set text(size: 9.5pt)
---

# What makes a result reproducible?

A reader should be able to start with the project inputs and code, run the analysis, and get the results reported in the paper. Think of the paper as the last step in that process. The analysis computes and saves each result. The paper source points to those saved results, and the build pulls them into the PDF.

Suppose you currently copy a regression table into your draft and type its sample size into a sentence. If you change the sample, the table and the sentence can get out of sync. If both come from the analysis, they update with the next build. A reader can also trace the reported number back through the output file to the code that computed it.

You still decide what each number means. “Sample size” could mean all rows in the raw data, the observations in the main regression, or the number of distinct people in that regression. Those counts can all be correct and answer different questions. Choose the one that supports the sentence, label it precisely, and check which data or model produced it. You had to make that choice when typing numbers by hand too. Saving and linking the result in code makes the choice visible to anyone reviewing your work.

# Implementation

This guide covers **Quarto** and **LaTeX**, two options for building your paper from a script. If you have no preference, use Quarto for the steps below. If you prefer LaTeX, see the [LaTeX option](#latex-option) for installation, draft formatting, and the build command. Both options use the same result files.

Both sample papers and the code that generates their results are in the [MIT 14.33 project template on GitHub](https://github.com/jonpcohen/mit-14.33-project-template). Use it as a reference while continuing in your existing project repository.

## 1. Install the paper tools {#set-up-quarto}

Treat the paper tools as project dependencies, just as you do Python or an R package. Your analysis needs its own tools to produce results, and the paper build needs its tools to turn those results and your draft into a PDF.

Install [Quarto](https://quarto.org/docs/get-started/). The Quarto template also uses a TeX distribution to make PDFs. Run `quarto check install` and look under **Checking LaTeX**. If it shows `Using:` and a path, you already have the TeX tool Quarto found. If it shows `Tex: (not detected)`, install [TinyTeX](https://quarto.org/docs/output-formats/pdf-engine.html#installing-tex) with `quarto install tinytex`, then repeat the check. On Windows, use Git Bash for the shell commands in this guide.

## 2. Have the analysis save the paper's results

Start with the numbers, tables, and figures in your draft. For each one, find the script that computes it. Add the save command there so the file is written whenever the analysis runs. Have the script create `output/` if it needs to, and give each result a name that identifies what it measures, such as `main-model-n.txt`.

- **Numbers in sentences** go in text files. For example, in R, if `fit` is your main regression, `writeLines(as.character(nobs(fit)), "output/main-model-n.txt")` saves the number of observations used by that model. If the sentence reports distinct people, count people in the analysis sample instead and use a different filename.
- **Tables** should be exported by the code that builds the table, using the same model or summary objects. The template reads a `.tex` file with a LaTeX `tabular` inside. Put the title and notes in the paper source.
- **Figures** should be saved by the code that draws them. Export each as a PDF with labeled axes and put the title and notes in the paper source.

Check that the master script runs the code that writes these files. The [example analysis script](https://github.com/jonpcohen/mit-14.33-project-template/blob/main/code/analyze.py) shows all three kinds of export together.

## 3. Prepare your draft

Open your project root, the folder that contains `code/`, `output/`, and `paper/`. To copy a template file, open its link, click **Raw** on GitHub, and save it to the indicated folder in your project.

In Google Docs, choose **File → Download → Plain text (.txt)**. If you need a starter, copy [paper.qmd](https://github.com/jonpcohen/mit-14.33-project-template/blob/main/paper/paper.qmd) into your existing project's `paper/` directory. If you already have a Quarto paper, use the result commands from the template's `include-in-header` block.

Set your title and author. Put your abstract under `abstract: |` in the header, with each line indented two spaces. Replace the sample body between the closing `---` and the References heading with your draft. Keep a blank line between paragraphs.

For the Quarto draft, use these conventions.

- Use `# Heading` and `## Subheading` in Quarto. The starter numbers sections, so remove numbers you typed into headings in Google Docs.
- To refer to a numbered section or subsection, label its heading, for example `## Retail panel {#sec-retail-panel}`, then write `@sec-retail-panel` in the text. To number and refer to a display equation, put a label such as `{#eq-price-quantity}` after the closing `$$` and write `@eq-price-quantity` in the text.
- Check equations and footnotes against the Google Doc. Restore inline math with `$\beta_1$`, display math with `$$` blocks, and footnotes with `text.^[Footnote text.]`.
- Replace the sample appendix after `\appendix` with your own material, or remove it if you have none. The sample shows how to refer to Appendix A from the paper and include a table generated by the analysis.
- In ordinary Quarto prose, write `%` and `&` normally. Use `\$5` for money. Titles and notes in `\fig` and `\tbl` use LaTeX syntax, so write `\%`, `\&`, and `\_` there. Use `\emph{word}` for italics.

Do not use a coding agent to write or edit any prose in your paper. You may use it to apply formatting and help your scripts save and insert tables, figures, and statistics. Check each link against the analysis output and compare the PDF with your draft to confirm that your wording is intact.

### Create your bibliography {#create-your-bibliography}

If your references are already in Zotero, select the items for this paper, right-click, choose **Export Items**, and select **BibTeX**. Save the export as `paper/references.bib`. [Zotero export instructions](https://www.zotero.org/support/kb/exporting)

If your reference list is typed in Google Docs, copy just that list as plain text, with one entry per paragraph. Include any DOIs or links you already have. You can paste the list into a coding agent with this request:

> Convert these existing references to BibTeX in `paper/references.bib`. Use the details I supplied. List the key for each entry and flag missing or ambiguous details for me to check. Do not invent details, add sources, or edit my paper.

Compare each entry with the article, book, or dataset you used. Check the author, title, year, and DOI or URL, and confirm the release for datasets. Fix flagged entries using the original source. If you prefer Zotero, use **Add Item by Identifier** for a DOI or ISBN, or save the item from its source page, then export as above. [Zotero's guide to existing reference lists](https://www.zotero.org/support/kb/importing_formatted_bibliographies#plain-text_citations_and_bibliographies)

Replace the typed citations in your Quarto draft with keys from the file. For example, the key in `@article{stigler1961economics,` is `stigler1961economics`. Write `@stigler1961economics` for “Stigler (1961)” or `[@stigler1961economics]` for “(Stigler 1961).” Keep `bibliography: references.bib` and the template's References heading. Remove the copied reference list, rebuild, and check for missing or mismatched citations. Commit `references.bib` with the paper source. [Quarto citation examples](https://quarto.org/docs/authoring/citations.html)

## 4. Link the saved results

Start with one number. If the analysis writes `output/main-model-n.txt`, add a sentence like this where you describe the main regression.

~~~markdown
The main regression uses \stat{main-model-n} observations.
~~~

| To insert | Write in the paper | File in your existing `output/` |
| --- | --- | --- |
| A number | `\stat{main-model-n}` | `main-model-n.txt`, containing only the formatted number |
| A figure | `\fig{income-hist}{Household income.}` | `income-hist.pdf`, with labeled axes |
| A table | `\tbl{regression}{Regression estimates.}` | `regression.tex`, containing a LaTeX `tabular` without a caption |
| A figure or table number | `Figure \ref{fig:income-hist}` or `Table \ref{tbl:regression}` | Uses the label from the command above |

Use filenames without extensions inside the braces. Give each figure or table command its own paragraph.

The last pair of braces gives the title. Put any note in square brackets first.

~~~markdown
\fig[Bars count households in each income bracket.]{income-hist}{Household Income}
~~~

## 5. Build and check the paper

Add this command to your master script after the analysis. The script should be in the project root when it reaches this command and should stop if any earlier step fails.

~~~sh
(cd paper && quarto render paper.qmd)
~~~

Run your master script. Check that the number in the PDF matches the saved file and that the file comes from the model you describe. Apply the same check to the rest of the results you link.

Each run should overwrite every result the paper reads. If a step fails, fix it and rerun the script before using the PDF.

# LaTeX option {#latex-option}

If you prefer LaTeX, copy [paper-latex.tex](https://github.com/jonpcohen/mit-14.33-project-template/blob/main/paper/paper-latex.tex) into your project's `paper/` directory as a starter. Change the title and author, then replace the sample body between `\end{abstract}` and `\bibliographystyle{plainnat}` with your draft. Keep the preamble, which defines the same result commands and reads from the same `output/` directory. If you already have a LaTeX paper, use the result commands from the template's preamble, adding any packages your paper does not already load.

For this route, add a TeX distribution and the `latexmk` build tool to your project setup. MacTeX includes `latexmk`, `pdflatex`, and `bibtex`. On Debian or Ubuntu, install `latexmk texlive-latex-extra texlive-fonts-recommended`. On Windows with MiKTeX, install the `latexmk` package and [Perl](https://miktex.org/kb/fix-script-engine-not-found). Run `latexmk --version` in your terminal to confirm it is available.

For LaTeX, add this build command to your master script after the analysis. The script should be in the project root when it reaches the command.

~~~sh
(cd paper && latexmk -pdf -interaction=nonstopmode -halt-on-error -jobname=paper paper-latex.tex)
~~~

The PDF is `paper/paper.pdf`. Keep the name `paper-latex.tex` if you keep both sources, since Quarto uses `paper.tex` while building `paper.qmd`.

Put your abstract in the template's `abstract` environment and any appendix material below `\appendix`. In LaTeX prose, use `\section{Heading}`, `\emph{word}`, and `\footnote{Footnote text.}`. Escape characters such as `%`, `&`, and `_` with a backslash when they appear as ordinary text. Create the same [bibliography file](#create-your-bibliography) and keep the template's bibliography commands. Use `\citep{key}` for parenthetical citations and `\citet{key}` for citations in the sentence.

```{=typst}
#pagebreak(weak: true)
```

# Make the project reproducible on another computer

A master script tells someone what to run. Your repository also needs to tell them what to install and which inputs to use. This applies whether Quarto or LaTeX builds the paper. Imagine a classmate starting with a fresh clone and no access to your computer.

In your README, give them three things in the order they need them.

1. **Software setup.** Record the Python or R version you tested, how to install the project's packages, and the paper tools you tested. For Quarto, list Quarto and the TeX distribution you used. For LaTeX, list the TeX distribution and `latexmk`. The analysis package files below do not install those paper tools.
2. **Inputs.** Say where to get the data, which release or extract you used, and where the files belong in the project. For restricted data, explain how an authorized reader can get access. Keep any random seed the analysis uses in the code.
3. **Build command.** Give the command that runs your master script from the project root and tell the reader where to find the PDF. Use paths relative to the project so the script works in a different folder.

## Package requirements and lockfiles

A requirements file tells your package manager which packages the project needs. A lockfile records the versions selected for those packages, including the packages they depend on. Commit the files your package manager needs to rebuild the environment. Each reader can install their own copy of the packages from those files.

In the Python template, `pyproject.toml` says the project needs Python 3.11 or later and a compatible version of Matplotlib. `uv.lock` records the package versions that uv selected. From the project root, `uv sync --locked` installs the versions applicable to that computer and reports an error if the requirements and lockfile disagree. Commit both files. Keep the installed `.venv/` directory out of Git. [uv project files](https://docs.astral.sh/uv/concepts/projects/layout/) and [installation from a lockfile](https://docs.astral.sh/uv/concepts/projects/sync/).

For an R project that uses renv, `renv::snapshot()` records the package versions in `renv.lock`. A reader opens the project with the documented version of R and runs `renv::restore()` to install those packages. Commit the lockfile and the project setup files renv creates. If you already manage your environment with a tool such as Pixi, document how to restore from that tool's lockfile. [Introduction to renv](https://rstudio.github.io/renv/articles/renv.html)

Before you hand off your project, try your README instructions from a fresh clone in another folder, or ask a classmate to try them on their computer. Start with the documented inputs and rebuild without reusing your existing output files. Check that the PDF is produced and that a key result, such as the main regression's observation count, matches your draft.

The template's [research reproducibility audit](https://github.com/jonpcohen/mit-14.33-project-template/tree/main/tools/research-audit) can also review your code and README for gaps in the setup instructions, data documentation, and master script. It reviews the repository without running the analysis, so use the fresh-clone build to check that the project actually runs.

# Practice with the sample project (optional)

Use a separate copy of the [project template](https://github.com/jonpcohen/mit-14.33-project-template). Open your terminal in the folder containing `run_all.sh`.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) for the example's Python environment. Run `uv sync --locked` to install its packages, then run `bash run_all.sh`. The example generates its own data.
2. Find the **$5.98** mean posted price in `paper/paper.pdf`. Find `\stat{mean-price}` in `paper/paper.qmd`, then open `output/mean-price.txt` to see the value that command inserts.
3. In `code/analyze.py`, change the format for `mean-price` from `.2f` to `.1f`. Run `bash run_all.sh` again and compare the text file with the rebuilt PDF. Restore `.2f` when you finish.
