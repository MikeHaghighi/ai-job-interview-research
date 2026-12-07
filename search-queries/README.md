# Search queries about AI in job interviews: coded dataset (2,787 queries, 5 September–3 December 2026)

This dataset accompanies the preprint:

> Ha, M. (2026). *What people ask search engines about AI in job interviews: A query analysis (September–December 2026)* (Version 1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.24874685

It is a companion to: Ha, M. (2026). *What employers tell job candidates about using generative AI: A document analysis of 79 published hiring policies* (Version 1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.24707029

## Files

| File | Contents |
|---|---|
| `Ha-2026-ai-job-interview-search-queries.pdf` | The preprint. |
| `queries_coded.csv` | One row per analysed query (n = 2,787). Columns: `query`, `theme`, `theme_label`, `language`, `impression_rank_bucket`, `words`, and six 0/1 flags (`free`, `realtime`, `platform`, `technical`, `conceal`, `general_llm`). Rows are sorted by impressions, from most to least. UTF-8. |
| `CODEBOOK.md` | Definitions, examples and tie-break rules for the nine codes. |
| `METHODS.md` | The full methods log: search frame regular expressions, partitioned retrieval and verification, cleaning rules, coding procedure, reliability, analysis definitions and limitations. |
| `reliability-sample-blind.csv` | The seeded 20% random sample (n = 557) given to the second coder: id and query only. |
| `reliability-second-coder.csv` | The second coder's blind codes. |
| `reliability-first-vs-second.csv` | For each sampled query: the first coder's code before adjudication, the second coder's code, and the final code. |
| `results.json` | All shares reported in the paper (no absolute counts). |
| `scripts.zip` | The coding, reliability and analysis scripts (Python 3, standard library). They need the raw exports, which are withheld. |

## Codes

| Code | Theme |
|---|---|
| T1 | Employer use of AI interviewers |
| T2 | Passing or preparing for an AI-led interview |
| T3 | Candidate-side live AI help during the interview |
| T4 | Practice and preparation with AI |
| T5 | Rules, ethics, legality, detection and AI-permitted formats |
| T6 | Organization or hiring-side tools |
| T7 | Generic or unclear intent |
| NAV | Navigation to the source website's own brand (not part of theme shares) |
| OOS | Out of scope (not about AI in job interviews) |

## Important caveats

- **One website's view.** A query appears in this dataset only if Google showed the source website (copilotinterview.com) for it. That site offers AI interview practice and real-time assistance and ranks for live-assistance terms, so the theme mix is biased toward that theme. The shares describe visible demand at this site, not all searchers.
- **No absolute volumes.** The data owner's impression and click counts are confidential. The `impression_rank_bucket` column (1–10, 11–25, 26–100, 101–300, 301–1000, 1001+) shows each query's relative frequency.
- **Rare queries are missing.** Search Console omits rare queries to protect privacy.
- **Automated searches.** Some long, question-like queries probably come from AI assistants or automated tools, not from people typing.
- **Removed queries.** Queries over 15 words (104), machine-generated or pasted strings (2) and one query containing a personal name were removed and are not included.
- **Conflict of interest.** The author's company, CoPilot Interview (NeuraSense AI LLC), sells an AI interview practice and real-time assistance application, and the data come from its website.
- **Use of AI.** An AI model (Claude, Anthropic) retrieved and coded the data, ran the analyses and drafted the paper under the author's direction. A separate instance of the same model did the blind second coding (agreement 91.2%, Cohen's κ = 0.89).

## License

CC BY 4.0. You may reuse and adapt the material with attribution.

## How to cite

Ha, M. (2026). *What people ask search engines about AI in job interviews: A query analysis (September–December 2026)* (Version 1) [Preprint and data set]. Zenodo. https://doi.org/10.5281/zenodo.24874685
