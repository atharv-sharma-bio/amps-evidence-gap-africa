# Data folder

- `queries.md`: every PubMed search I run, with the date and the number of results. This is what makes the project repeatable.
- `processed/`: cleaned tables of paper details (IDs, titles, years, tags) that I create myself.
- `raw/` and `interim/`: downloaded PubMed records. These are ignored by Git, because abstracts can be copyrighted. Anyone can recreate them by running the queries in `queries.md`.

All data come from published papers. No patient or personal data are collected.
