# Course notes and exercises

| Note | Formats |
| --- | --- |
| The breadth of economics research | [HTML](breadth-of-economics/breadth-of-economics.html) · [PDF](breadth-of-economics/breadth-of-economics.pdf) |
| Git and AI coding agents on Engaging | [HTML](engaging-agents-memo/engaging-agents-memo.html) |
| GitHub setup and course workflow | [HTML](github-memo/github-memo.html) · [PDF](github-memo/github-memo.pdf) |
| Guide to a reproducible and auditable paper draft | [HTML](reproducible-paper-guide/reproducible-paper-guide.html) · [PDF](reproducible-paper-guide/reproducible-paper-guide.pdf) |
| Pre-class Git practice | [HTML](git-preclass-practice/git-preclass-practice.html) · [PDF](git-preclass-practice/git-preclass-practice.pdf) |
| Quarto and Python notebooks | [HTML](notebooks-memo/notebooks-memo.html) · [PDF](notebooks-memo/notebooks-memo.pdf) |
| Suggested computational setup | [HTML](computational-setup-memo/computational-setup-memo.html) · [PDF](computational-setup-memo/computational-setup-memo.pdf) |
| Title, abstract, and conclusion | [HTML](paper-structure-finishing-touches/paper-structure-finishing-touches.html) · [PDF](paper-structure-finishing-touches/paper-structure-finishing-touches.pdf) |

## Editing and rendering

Keep each note’s source, exports, and supporting files together in a folder
named for the source. From the repository root, rebuild both published formats
of the GitHub memo with this command.

```bash
uv run --directory docs/notes/github-memo quarto render github-memo.qmd --to all
```
