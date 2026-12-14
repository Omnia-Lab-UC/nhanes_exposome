# AGENTS.md

Rules for students and for AI coding agents working in this repository. This file is the
single source of truth; tool-specific files (e.g. `CLAUDE.md`) only reference it.

The repository holds the OMNIA Lab's exposome analyses of NHANES. Analyses are in Python,
with CLARITE (Hall Lab) for survey-weighted analyses.

## The repository is public

- No student names, hours, personal details or unpublished results, in files, commit
  messages, branch names or pull requests. Refer to projects by topic.
- No credentials, ever: no passwords, tokens or keys in any file or commit.
- No individual-level data from controlled-access studies, ever.

## Project directories

- Each project is a self-contained top-level directory named after its question (for
  example `tobacco_types/`, `exposome_cognition/`), with its own `README.md` and its own
  environment. The student creates it in their first milestone.
- The default environment is `pyproject.toml` and `uv.lock`, managed with uv. Nothing may
  require Nix: every project has to run on a laptop.
- Each project downloads its own data with a script, into `data/` inside its directory.
  `data/` and `results/` are never committed. NHANES is public, but data files still stay
  out of git.
- If a source cannot be downloaded by a script (for example a MyNHANES export), the
  project's README lists the manual steps exactly (tool version, tables and query
  chosen), and the code checks the exported file's checksum before using it. The file
  still goes in `data/`.
- A project reads shared inputs only from `reference/`. It does not read from or write to
  another project, including that project's `data/` and `results/`. Choices shared
  between projects (e.g. which weight to use) are agreed in their analysis plans, and
  each builds its own files.
- Each directory's README says how to rebuild every table and figure from a clean clone.

## Branches, pull requests and checks

- Students work on one branch per milestone and merge their own pull requests; the
  analysis freeze is tagged. Branch and tag names start with the directory name (e.g.
  branch `tobacco_types/milestone-1`, tag `tobacco_types/freeze`).
- The PI does not review code line by line. Each analysis plan has a positive control (a
  known result the analysis must recover), and that is the check.
- Analysis plans are kept outside this repository.

## Survey design

- Every analysis uses the NHANES survey weights and design variables: strata `SDMVSTRA`
  and sampling units `SDMVPSU`.
- For the exposure tables, the weight to use for each exposure and the rule behind it are
  in [`reference/README.md`](reference/README.md).

## For AI agents

- Work inside the directory of the project you were asked to work on. Do not create
  another project's directory or edit files in it.
- Before a commit, check that nothing from `data/` or `results/`, no `.xpt` file and no
  credential is staged.
