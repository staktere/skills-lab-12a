# Personal Library Analysis — Skills Lab 12A

A data analysis of my personal book collection (134 books, 9 columns) to test
whether the collection's genre, fiction/non-fiction split, and publication-decade
distribution align with my stated reading preferences. Built with pandas and
matplotlib in Jupyter Lab.

## Analysis Question
To what extent does the collection's genre, fiction/non-fiction split, and
publication-decade distribution align with the owner's stated reading preferences
(fantasy/horror/sci-fi dominant, 1960s–1980s physical books, 300–400 page sweet
spot, desire for more housekeeping titles)?

## Data Source
- `data/raw/library.csv` — self-collected personal collection, originally
  compiled for CIS156. Accessed 2025-11-24. 
- See `data/README.md` for full
  documentation, ethics, and limitations.

## Setup
```bash
git clone https://github.com/Staktere/skills-lab-12a.git
cd skills-lab-12a
pip install -r requirements.txt
jupyter lab notebooks/skills-lab-12a.ipynb

## Key Findings

- **Fantasy dominates** (23 of 134 books, 17%), followed by Reference (9), Religion (8), and Horror (8) — confirming the fantasy hypothesis. Horror and sci-fi are present but not "close by" as hypothesized (5 sci-fi books).
- **Publication decades cluster in the 1990s–2010s** (22, 26, 30 books respectively); the 1960s (10) and 1980s (10) are secondary peaks — partially confirming the 1960s/1980s hypothesis.
- **Page counts center on 300–400** (median 307.5, IQR 200–458), confirming the 300–400 sweet spot. Welch's t-test found no significant page-count difference between fiction and non-fiction (t = 1.799, p = 0.0747), suggesting the preference is a personal acquisition habit that cuts across genre rather than a fiction/non-fiction split.
- **Fiction outnumbers non-fiction** 66% / 34% (89 vs 45 books) after correcting the cookbook classification.
- **Housekeeping is severely under-represented** (1 book) — a clear collection gap matching the owner's stated desire for more Marie Kondo titles.

## Limitations

See `data/README.md` and the notebook's "Limitations and Bias Considerations" section. Key gaps:

- Borrowed library books, e-books, and audiobooks are not captured — the dataset measures owned physical books only.
- My wife's books are mixed in without a tag distinguishing them (household bias).
- Genre labels are free-text and self-applied; synonyms are not merged to a controlled vocabulary.
- Publication year reflects the edition owned, not the original work.
- `pages` conflates content length with physical dimensions (trim size, paper weight, binding).
- Two complete manga series (Tokyo Ghoul, Rosario Vampire) were excluded due to the effort of counting unnumbered volumes; Spanish-language workbooks were excluded as disposable.

## Future Work

- Log the books and media types not included in this dataset (DVDs, CDs, magazines, etc.).
- Develop concrete acquisition guidelines from this analysis and the ALA weeding methodology (currently referenced but not applied quantitatively).

## Author

Felix DeLay — 2025-12-17
