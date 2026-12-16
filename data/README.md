# Data Documentation

## Source
- **File:** `library.csv` (134 rows × 9 columns)
- **Origin:** Personal book collection, originally compiled for CIS156 (Trivia Library System proof-of-concept)
- **Collector:** Felix DeLay (self-collected)
- **Accessed:** 2025-11-24
- **License:** Self-authored personal data; permission granted by owner for coursework use

## Columns
| Column | Type | Description |
|---|---|---|
| serial | int | Row ID |
| work_title | str | Book title |
| author | str | Author name(s) |
| published | int | Year of publication |
| publisher | str | Publisher |
| language | str | Language of text |
| genre | str | Genre label (free-text, inconsistent casing) |
| isbn | str | ISBN-10 or ISBN-13 |
| pages | int | Page count |

## Known Limits & Quality Issues
- 3 missing authors, 1 missing publisher, 10 missing ISBNs.
- Genre labels are free-text and inconsistently cased (`Fantasy` vs `fantasy`, `Sci-fi` vs `sci-fi` vs `Science Fiction`).
- `published` has outlier years (1562, 1600) — likely reprints/anthologies.
- One language typo: `Englsih`.
- No acquisition date, cost, or reading-status column.

## Ethics
- **Personal information?** No — book metadata only. No names, addresses, or PII beyond public author/publisher names.
- **Consent?** Self-collected by the owner; owner consents to use.
- **Missing/undercounted groups?** Yes:
  - Borrowed library books are not represented (only owned books).
  - Books belonging to the owner's spouse are included but not distinguished.
  - Non-English and non-Western literature are likely undercounted.
  - Books read and then donated are absent (survivorship bias).
  - Two complete collections of manga were excluded to meet proof of concept deadlines (Tokyo Ghoul, Rosario Vampire)
