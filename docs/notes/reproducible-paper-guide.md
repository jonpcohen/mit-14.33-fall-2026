# Build your paper from your Google Docs draft and research outputs

You already have a draft in Google Docs and analysis in your project repo. This guide shows how to connect them so that when your analysis changes, you can rebuild the PDF with the latest numbers, tables, and figures.

Keep writing and revising your prose in Google Docs, as required by the [course writing policy](../syllabus/syllabus.pdf). The copy in your repo is for building the PDF.

Use Quarto if you have no preference. The walkthrough uses a `paper.qmd` file, which holds your prose in Markdown and builds a PDF. If you already prefer writing in LaTeX, use the [LaTeX option](#latex-option) with the same result files.

## Try the example first (optional)

Use a separate copy of the [project template](https://github.com/jonpcohen/mit-14.33-project-template). Open a terminal in that copy, in the folder containing `run_all.sh`.

1. Install [Quarto](https://quarto.org/docs/get-started/) and [uv](https://docs.astral.sh/uv/getting-started/installation/). If you need a TeX distribution for Quarto's PDF build, run `quarto install tinytex`.
2. Run `uv sync --locked`, then `bash run_all.sh`. On Windows, run the shell script from Git Bash or WSL. The example generates its own data, so there are no data files to download.
3. Open `paper/paper.pdf` and find the **$5.98** mean posted price. Search for `mean-price` in `paper/paper.qmd` and see which file its command reads. Open `output/mean-price.txt` to check the value.
4. In `code/analyze.py`, change the format for `mean-price` from `.2f` to `.1f`. Predict how the price will print, then run `bash run_all.sh` again and reopen the PDF. Check your prediction against the output file and the PDF. Restore `.2f` when you finish.

<details>
<summary>Check your prediction</summary>

The output file should say `6.0`, and the rebuilt PDF should say **$6.0**. The calculation and paper source are the same. The code saved the result with one decimal place, and the paper read that file again.

</details>

## Link your first result in your existing project

Install [Quarto](https://quarto.org/docs/get-started/) if you skipped the example. If you need a TeX distribution for PDF output, run `quarto install tinytex`. Keep using the analysis software and environment already set up for your project.

### 1. Put a copy of your draft in `paper/`

In Google Docs, choose **File → Download → Plain text (.txt)**. If you need a starter, copy only the template's `paper/paper.qmd` into your existing project's `paper/` directory. If you already have a Quarto paper, add the [result commands](#result-commands-for-an-existing-paper) to it.

Set your title and author, then replace the sample text below the closing `---` with your own draft. Keep a blank line between paragraphs and start section headings with `#`. If your bibliography is ready, put it in `paper/references.bib`. Otherwise, remove the `bibliography:` line until you are ready to add it.

### 2. Connect a number you already report

Pick one number in your draft, such as the mean age in your analysis sample. In the code that already computes that number, add an export that writes the formatted value to `output/mean-age.txt`. If the file contains `20.4`, this sentence in your paper will print “The mean age is 20.4 years.”

~~~markdown
The mean age is \stat{mean-age} years.
~~~

Run your analysis as usual. Open the result file to check the value, then build the paper from the project root (the folder containing `code/`, `output/`, and `paper/`).

~~~sh
(cd paper && quarto render paper.qmd)
~~~

Open `paper/paper.pdf` and check the sentence. Once the first link works, repeat for other results. Keep their units and captions in the paper so you can edit them alongside the surrounding text.

| To insert | Write in the paper | File in your existing `output/` |
| --- | --- | --- |
| A number | `\stat{mean-age}` | `mean-age.txt`, containing only the formatted number |
| A figure | `\fig{income-hist}{Household income.}` | `income-hist.pdf`, with labeled axes |
| A table | `\tbl{regression}{Regression estimates.}` | `regression.tex`, containing a LaTeX `tabular` without a caption |
| A figure or table number | `Figure \ref{fig:income-hist}` or `Table \ref{tbl:regression}` | Uses the label from the command above |

Use matching filenames without extensions inside the braces. Give each figure or table command its own paragraph. For a caption containing a percent sign, write `\%` inside the braces.

### 3. Add the paper build to the way you already run your project

**If you already have a master script**, add the paper build after the last successful analysis step. The command above assumes the script is at the project root when it reaches the paper step. If an earlier step fails, the script should stop before it builds the paper.

**If you run scripts by hand**, copy `run_all.sh` from the template into your project root. Replace everything inside `run_analysis() { ... }` with the commands you already run, in order. For example, if those commands are `Rscript code/clean.R` and `Rscript code/analyze.R`, put those two lines in the function. Use your project's existing software environment. The template's Python analysis, `pyproject.toml`, and `uv.lock` are for the exercise.

Run `bash run_all.sh` from your project root. Make sure each successful analysis run overwrites every result the paper reads. If a step fails, fix it and rerun the script before using the PDF.

## Formatting and citations

- Use `# Heading` and `## Subheading` in Quarto. The starter numbers sections, so remove numbers you typed into headings in Google Docs.
- Check equations and footnotes against the Google Doc. Restore inline math with `$\beta_1$`, display math with `$$` blocks, and footnotes with `text.^[Footnote text.]`.
- If you use a reference manager, export your sources as BibTeX to `paper/references.bib`. Replace the citations in the text with their matching keys, such as `[@stigler1961economics]` for a parenthetical citation or `@stigler1961economics` for a citation in the sentence. Quarto builds the bibliography from the cited entries. End the paper with `# References` to give it a heading.
- In ordinary Quarto prose, write `%` and `&` normally. Use `\$5` for money. Captions inside `\fig` and `\tbl` use LaTeX syntax, so use `\%`, `\&`, and `\_` there. For italics in those captions, use `\emph{word}`.

If you use a coding agent for the conversion, ask it to apply formatting and link results while preserving your wording. Check each link against the analysis output and compare the PDF with your draft.

## Result commands for an existing paper

If you use the supplied starter, these commands are already defined. For your own Quarto file, add the following to the YAML header. If you already have an `include-in-header` section, add the lines under its existing header setup.

~~~yaml
include-in-header:
  text: |
    \usepackage{graphicx,booktabs,amsmath}
    \makeatletter\def\input@path{{../output/}}\makeatother
    \graphicspath{{../output/}}
    \newcommand{\stat}[1]{\input{#1.txt}\unskip}
    \newcommand{\fig}[2]{\begin{figure}[htbp]\centering
      \includegraphics[width=0.8\textwidth]{#1.pdf}\caption{#2}\label{fig:#1}\end{figure}}
    \newcommand{\tbl}[2]{\begin{table}[htbp]\centering
      \caption{#2}\label{tbl:#1}\input{#1.tex}\end{table}}
~~~

These paths assume the paper is built from `paper/`. If a result is missing, check the filename in `output/` and check that the analysis wrote it before building. If a reference prints as `??`, check the label, including the `fig:` or `tbl:` prefix.

## LaTeX option {#latex-option}

If you prefer LaTeX, copy `paper/paper-latex.tex` into your project's `paper/` directory as a starter. Change the title and author, then replace the sample body between `\maketitle` and `\bibliographystyle{plainnat}` with your draft. Keep the preamble, which defines the same result commands and reads from the same `output/` directory. If you already have a LaTeX paper, copy the LaTeX lines from the YAML example above into your preamble, adding any packages your paper does not already load.

Use a TeX distribution with `latexmk`, `pdflatex`, and `bibtex` on your terminal's path. MacTeX includes them. On Debian or Ubuntu, install `latexmk texlive-latex-extra texlive-fonts-recommended`. On Windows with MiKTeX, install the `latexmk` package and [Perl](https://miktex.org/kb/fix-script-engine-not-found).

Set `PIPELINE="latex"` if you are using the template's `run_all.sh`. If you are adding the paper step to an existing master script, run this from the project root.

~~~sh
(cd paper && latexmk -pdf -interaction=nonstopmode -halt-on-error -jobname=paper paper-latex.tex)
~~~

The PDF is `paper/paper.pdf`. Keep the name `paper-latex.tex` if you keep both sources, since Quarto uses `paper.tex` while building `paper.qmd`.

In LaTeX prose, use `\section{Heading}`, `\emph{word}`, and `\footnote{Footnote text.}`. Escape characters such as `%`, `&`, and `_` with a backslash when they appear as ordinary text. The starter uses `\citep{key}` for parenthetical citations and `\citet{key}` for citations in the sentence. Use `paper/references.bib` for your bibliography, or remove the two bibliography commands until the file is ready.
