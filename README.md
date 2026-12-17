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
  compiled for CIS156. Accessed 2025-11-24. See `data/README.md` for full
  documentation, ethics, and limitations.

## Setup
```bash
git clone https://github.com/Staktere/skills-lab-12a.git
cd skills-lab-12a
pip install -r requirements.txt
jupyter lab notebooks/skills-lab-12a.ipynb
