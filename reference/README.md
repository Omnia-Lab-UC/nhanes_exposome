# reference

Shared inputs. A project reads shared inputs only from this directory.

## Source

The tables describe the exposure columns of two files in the PI's OSF project
([osf.io/7d5k9](https://osf.io/7d5k9/)):

- `dementia project 1.csv`: every NHANES participant of 1999–2000 and 2001–2002. DSST is
  `CFDRIGHT`.
- `dementia project 2.csv`: 2011–2012 and 2013–2014. DSST is `CFDDS`.

In both, `sample` is the participant ID (`SEQN` in the CDC tables). Neither file holds
survey weights or design variables.

## How they were built

On 14 Dec 2026, from the CDC laboratory variable list and the public CDC data files. Each
exposure column was matched to its CDC table by participant ID and value.

Status: drafts under review by the PI. Anything that looks wrong goes in an issue.

## `nhanes_exposure_crosswalk.csv` (472 rows)

One row per exposure column name across both files. Pairs were matched by description and
curated by hand; not fully checked.

| Column | Meaning |
|---|---|
| `variable` | Exposure column name |
| `status` | Same name in both periods, renamed, in one period only, lipid-adjusted copy, measured in pooled samples later, or comment code |
| `counterpart` | The same analyte's name in the other period |
| `description_<period>` | Description |
| `cdc_table_<period>` | CDC tables that hold that variable name |
| `n_with_dsst_<period>` | Participants with a DSST score and a value |

## `nhanes_exposure_weights.csv` (537 rows)

One row per exposure column and period. "First" and "second" cycle mean 1999–2000 and
2001–2002, or 2011–2012 and 2013–2014.

| Column | Meaning |
|---|---|
| `variable`, `period`, `description` | Exposure column, period and description |
| `role` | Exposure; lipid-adjusted version (tested); whole-weight version (not tested); "check" (hematocrit, urinary creatinine); comment code |
| `cycles_with_scored_values` | Cycles where participants with a DSST score have a value |
| `source_table_<first\|second>_cycle` | CDC table the values come from |
| `weight_<first\|second>_cycle`, `weight_table_<first\|second>_cycle` | The weight variable and the CDC table to take it from |
| `factor` | Multiply the weight by this (0.5 when the two cycles of 2011–2014 are combined) |
| `weight_to_use` | The rule in words |
| `n_dsst_with_value`, `n_dsst_with_value_and_weight`, `n_dsst_weighted_<first\|second>_cycle` | Participants with a DSST score and a value, and those who also have a positive weight |
| `special_sample_<first\|second>_cycle` | Special-sample table and its weight, where the source file also holds its values |
| `n_dsst_special_sample_only` | Scored participants with a value only through that sample |
| `n_dsst_if_special_sample_weights` | N if the special-sample weights were used instead |
| `strata_with_one_psu` | Strata with a single sampling unit among those participants |
| `note` | Note |

## `nhanes_weight_tables.csv` (25 rows)

The CDC tables to download for weights and design variables. Columns: `cycle`, `table`,
`holds`, `columns_to_keep`, `n_exposures`, `url`.

## Weight rule

Following the CDC analytic guidelines:

- 1999–2002: the CDC's 4-year weights, as provided.
- 2011–2014: half of each cycle's 2-year weight.
- Scored participants in one cycle only: that cycle's 2-year weight.
- A participant without a positive weight for an exposure is left out of that exposure's
  analysis.
- A weight has the same values in every table of a cycle that carries it, so one table
  per weight and cycle is listed. Exception: `SSNO3P_B` carries its own `WTUIO2YR`.
- Persistent pollutants of 1999–2002: the lipid-adjusted version is tested.

Open point: in 2011–2014, 148 exposure columns also hold values from a CDC special sample
that over-samples adult smokers. Those participants have no regular subsample weight and
are currently left out.
