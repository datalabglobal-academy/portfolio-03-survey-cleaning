# Project 3: Can this survey be trusted?

Clean a household survey, record every decision, and measure how many errors you found.

**Data Lab Global · Data Literacy Academy · Portfolio track**

> **The data are synthetic.** They imitate Gambian patterns, but no real household is in them. They are not official statistics and must not be quoted as such.

## Try it first: 45 minutes, Excel only

New to data work? Start here. Find five errors in a table of 20 interviews. The sheet keeps your score as you go. You need no coding.

1. Click **`try_it_first.xlsx`** in the list of files above.
2. Click the **download** button (the arrow pointing down) at the top right of the page that opens.
3. Open the file in Excel on a computer. If a yellow bar appears at the top, click **Enable Editing**.

The answers are on the last sheet. If you enjoy it, the full project is below. It needs Python or R.

**Want to learn this with a teacher?** Write to [datalabglobal2023@gmail.com](mailto:datalabglobal2023@gmail.com) and ask about our courses.

## The situation

A household survey has just come back from the field. Your manager wants to publish poverty figures from it and asks one question: *can we trust this survey, and what must be fixed first?*

The files contain **1,733 errors planted on purpose**. Your trainer holds the answer key.

## The data

| File | One row is | Rows | Identifier |
| --- | --- | --- | --- |
| `data/raw/household_dirty.csv` | a household | 1,971 | `hh_id` |
| `data/raw/roster_dirty.csv` | a person | 15,569 | `hh_id` + `pid` |
| `data/raw/consumption_dirty.csv` | an item bought by a household | 36,555 | `hh_id` + `item_code` |

`data/codebook.csv` explains every variable and code, including who should be asked each question. Fieldwork ran from 2 February to 2 April 2026.

## How to start

1. Click **Use this template → Create a new repository** to make your own copy.
2. Download your copy to your computer.
3. Open one starter notebook from the `notebooks` folder:
   - **Python:** `starter_python.ipynb` (run `pip install -r requirements.txt` first)
   - **R:** `starter_R.ipynb` (needs only base R and the R kernel for Jupyter)

## Your tasks

1. **Profile** each file: rows, types, missing values and unique identifiers.
2. **Write at least ten validation rules**, covering ranges, codes, consistency and links between files.
3. **Standardise** the spelling variants in text fields.
4. **Flag outliers** in amounts within each item, not across the whole file.
5. **Record every problem** in an error log, with your action and reason.
6. **Produce clean files** without overwriting the raw ones.

## The error log

Save it as `outputs/error_log.csv`, with one row for each problem and these columns:

| Column | What to write |
| --- | --- |
| `file` | `household`, `roster` or `consumption` |
| `record_id` | See the next table |
| `variable` | The column that is wrong |
| `problem` | Your short name for the problem |
| `action` | `corrected`, `set to missing`, `removed` or `kept and flagged` |
| `reason` | Why you chose that action |

| The problem concerns | `record_id` | Example |
| --- | --- | --- |
| a household, or a household's roster as a whole | `hh_id` | `0001234` |
| one person | `hh_id-pid` | `0001234-3` |
| one item | `hh_id-item_code` | `0001234-104` |

Three rules keep the marking fair:

- **Repeated record:** log it once. Use `hh_id` as the variable in the household file and `item_code` in the consumption file.
- **Two files disagree about household size:** log it in the household file, under `hh_size`.
- **One mistake, one row.** If a wrong value makes other checks fail too, log only the cause.

Read identifiers as text. `0001234` must not become `1234`.

## What to hand in

- [ ] Your notebook, which runs from top to bottom without errors
- [ ] `outputs/error_log.csv`
- [ ] The clean files, in `data/clean/`
- [ ] `outputs/data_quality_summary.md`, one page

## How it is marked

| Criterion | Marks |
| --- | --- |
| Correct results | 30 |
| Data quality | 20 |
| Reproducibility | 20 |
| Communication | 20 |
| Your own question | 10 |

Correct results are scored on two things: how many errors you found **in each type of problem**, and how many of your flags were real errors. Flagging everything will not help you, and neither will finding only the easy ones.

## Before you publish your copy

- Rewrite this README in your own words: question, data, method, findings and limits.
- Keep the note that the data are synthetic.
- Say where you used AI tools, and be ready to explain every line of code.

## Licence

© 2026 Lamin L. Dibba, Data Lab Global. Free to use and adapt with credit, but not for commercial purposes, under [CC BY-NC 4.0](LICENSE.md). Keep the licence file and the credit in your copy. The work you add is your own.

Questions: [datalabglobal2023@gmail.com](mailto:datalabglobal2023@gmail.com)
