# nhanes_exposome

Exposome analyses of NHANES, the public US health survey, by the OMNIA Lab (PUC Chile).
The work starts from the lab's 2024 paper: González Zarzar et al., *Sci Rep* 14:21453,
[doi:10.1038/s41598-024-72180-x](https://doi.org/10.1038/s41598-024-72180-x).
Analyses are in Python, with CLARITE (Hall Lab) for survey-weighted analyses.

## Projects

- **Tobacco exposure types**: subgroups built from the smoking questionnaires and serum
  cotinine, NHANES 1999–2018, and their sex differences.
- **Exposome and cognition**: exposome-wide association with the Digit Symbol
  Substitution Test (DSST) in adults aged 60 and over, in 1999–2002 and 2011–2014, then
  differences between women and men.

Each project gets its own top-level directory, created in its first milestone.

## Layout

```
.
├── reference/          # shared inputs: NHANES exposure and weight tables (see reference/README.md)
├── <project>/          # one self-contained directory per project, e.g. tobacco_types/
│   ├── README.md       # how to rebuild every table and figure from a clean clone
│   ├── pyproject.toml  # the project's own environment, with uv.lock
│   ├── data/           # downloaded by the project's own script (never committed)
│   └── results/        # outputs (never committed)
├── AGENTS.md           # the rules in full, for students and AI agents
├── LICENSE
└── README.md
```

## Rules in short

The full rules are in [`AGENTS.md`](AGENTS.md).

- One self-contained directory per project, named after its question, with its own
  README and environment (default: `pyproject.toml` and `uv.lock`). It runs on a laptop;
  nothing requires Nix.
- Each project downloads its own data with a script into its `data/`. Where a script
  cannot (for example a MyNHANES export), its README lists the manual steps exactly and
  the code checks the file's checksum. `data/` and `results/` are never committed.
- Shared inputs are read only from `reference/`. A project does not read another
  project's `data/` or `results/`.
- One branch per milestone, merged by the student through a pull request. Branch and tag
  names start with the directory name. The analysis freeze is tagged.
- Code is not reviewed line by line: each analysis plan has a positive control, and that
  is the check. Analysis plans are kept outside this repository.
- Every analysis uses the NHANES survey weights and design variables (`SDMVSTRA`,
  `SDMVPSU`).
- No credentials, and no individual-level data from controlled-access studies, ever.
- Each project's README says how to rebuild every table and figure from a clean clone.

## Links

- Lab site: <https://omnia-lab-uc.github.io>
- Lab wiki: <https://omnia-lab-uc.github.io/lab_wiki/>
