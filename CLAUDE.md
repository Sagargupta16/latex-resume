# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Public LaTeX resume: nine role variants under `variants/` built from shared files in `common/`. The general variant is released as `resume.pdf`; the other eight are committed to `builds/`.

`docs/FACTS.md` is the source of truth for every title, date, number and wording. Read it before changing content; the facts in it come from Sagar.

## Run and check

```
./build.sh                  # all nine variants (Git Bash; MiKTeX is installed)
pdflatex resume.tex         # one variant, from inside variants/general (others: resume-<slug>.tex)
```

A variant compiles only from inside its own directory. `build.sh` overwrites `resume.pdf` and `builds/*.pdf`, which are tracked and committed by CI, so leave them out of your commit. Keep every variant at two pages; the spacing has little room left.

## Not visible in the code

- A push to `main` that touches `common/*.tex` or `variants/**/*.tex` compiles everything, commits the PDFs back and releases a new version. Pull afterwards. Other pushes release nothing; "Run workflow" forces a build.
- The version bump comes from the head commit message: `[major]`, `[minor]`, otherwise a patch.
- The release job owns `VERSION` and `CHANGELOG.md`. Never edit them by hand. This is the exception to the global rule that a PR adds its own changelog entry.
- The profile README and the portfolio link `releases/latest/download/resume.pdf`, so keep that asset name.
- The portfolio's web CV parses the `.tex` sources of the release tag (`scripts/resume-tex.js` in `portfolio-react`): the general variant and the `common/` files, with a small set of macros. Renaming or moving one of those files, or adding a new macro, needs a matching change there. It hides the phone number only where `\faPhone` marks it.
- The portfolio data files (`experience.json`, `projects.json`, `achievements.json`, `skills.json`) carry the same facts; check them when the resume changes, and the other way round.
- Real cover letters (`cover-letters/*.tex`) are gitignored, so CI never sees them; compile them locally.
- Applicant tracking systems read the text layer, which `common/preamble.tex` protects. Check a change there with `pdftotext -raw` (the "Text layer" section of `docs/FACTS.md`).

## Rules here

- Customer confidentiality (Amazon/AWS rules): never name a customer anywhere, comments, docs and cover letters included. Use only `Enterprise customer`, `Global financial services customer` and `Financial market infrastructure customer`. No customer environment, architecture, programme, timeline, process, satisfaction score or metric, no claim that customer work used AI tools (Kiro, Claude Code and Amazon Q may stay in skills lists), and no unpublished or internal-only item beyond the exact strings `docs/FACTS.md` allows.
- His role title, wherever the resume states it, is exactly `ProServe (Cloud Consultant) - DevOps/MLOps`.
- Open Source lists the top five merged fixes with one line of impact each, then an `Also merged` line. Never list an open PR.
- Publications holds only confirmed, publicly checkable items. No college contests or hackathons.
- Bullets in experience are `\item[\textbullet]`, not `$\diamond$`, which extracts as a math symbol.