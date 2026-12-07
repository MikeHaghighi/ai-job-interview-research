# Methods log: search queries about AI in job interviews (paper 2)

Companion to: Ha, M. (2026). *What people ask search engines about AI in job interviews: A query analysis (September–December 2026)* (Version 1) [Preprint]. Zenodo. DOI to be assigned.

Data retrieved 4 December 2026. This log records every step so that the analysis can be checked or repeated. It reports shares, counts of distinct queries and ranks only. Absolute impression and click counts are confidential to the data owner and are kept in private working files that are not released.

## 1. Data source

- **Property:** Google Search Console, domain property `sc-domain:copilotinterview.com`. This is the website of CoPilot Interview (NeuraSense AI LLC), the author's company, which sells an AI interview practice and real-time assistance application.
- **Window:** 5 September 2026 to 3 December 2026 (90 days, final data at retrieval).
- **Search type:** Google web search, the default. Google's current documentation points to a separate generative AI report for AI features such as AI Overviews and AI Mode, so we cannot say how fully those appearances are counted in this data.
- **Dimension:** query. Metrics: impressions, clicks and average position.
- **Retrieval:** Search Console API (`searchanalytics.query`) through a read-only MCP connector (GSC Magic), called by an AI agent. No browser was used.
- **Anonymized queries:** Search Console never returns queries it treats as rare, to protect searchers' privacy. The frame is therefore the visible, more frequent part of demand.

## 2. Search frame

A query entered the frame if it matched all three filters (RE2 syntax, case-insensitive as served):

1. **AI term** (includingRegex):
   `(\bai\b|\bia\b|\bki\b|a\.i\.|aiinterview|interviewai|artificial intelligence|inteligencia artificial|inteligência artificial|intelligence artificielle|intelligenza artificiale|künstliche intelligenz|copilot|co-pilot|co pilot|chatgpt|chat gpt|gpt|\bgemini\b|claude|hirevue|paradox|olivia|\bbots?\b|chatbot|人工智能|人工知能|인공지능|एआई|ذكاء)`
2. **Interview term** (includingRegex):
   `(interview|entrevista|entretien|entrevue|vorstellungsgespr|bewerbungsgespr|colloquio|sollicitatiegesprek|mülakat|собеседован|wawancara|phỏng vấn|面接|면접|面试|面談|インタビュー|इंटरव्यू|साक्षात्कार|مقابلة)`
3. **Length** (excludingRegex, main pull): `^\S+(\s+\S+){15}`, which removes queries of 16 or more words. Long queries were pulled separately with the same pattern as an includingRegex, so that they could be counted and then excluded.

`\bgemini\b` is bounded so that it does not match "capgemini". In RE2, `\b` is ASCII-only; the Python re-check uses `re.ASCII` to match.

## 3. Retrieval and verification

- The API returns a limited number of rows per request, so the frame was split into **34 disjoint partitions** by leading characters (P01–P34, for example `^ai interview [d-h]`, `^b`, `^w`), plus **2 partitions of long queries** (LONGa, LONGb). The partition filters were added to the three frame filters.
- No partition reached the row limit (largest: 280 rows; limit 400), so no partition was truncated.
- For each partition, the click and impression totals of the saved rows were compared with the totals that the server reported for the same request (`scripts/verify_tsv.py`). All 36 matched exactly, with no malformed lines and no duplicates.
- After merging (`scripts/merge_raw.py`): no query appeared in two partitions, and every saved query was re-checked against the frame filters in Python with no failures.
- This verification shows that every row the API returned was saved. It cannot show that the API returned every query, because anonymized queries are never returned.

**Result:** 2,894 distinct queries (2,790 of 15 words or fewer; 104 of more than 15 words).

## 4. Cleaning (pre-specified rules)

| Rule | Distinct queries removed | Share of frame impressions |
|---|---|---|
| More than 15 words (mostly pasted instructions or test items; none clicked) | 104 | 2.6% |
| Machine-generated or pasted strings: a spreadsheet row and a bare URL | 2 | <0.1% |
| Contains personal data: a person's full name | 1 | <0.1% |
| **Analysed** | **2,787** | |

- The personal-data screen looked for email addresses, phone numbers, runs of seven or more digits and common first names. Matches were reviewed by hand. Names of AI interviewer personas (for example Olivia, Alex and Zara) and of companies were kept.
- Removed queries are not included in any released file.

## 5. Coding

- **Codebook:** `CODEBOOK.md`. It defines 7 themes (T1–T7), 2 exclusion codes (NAV, OOS) and a tie-break order.
- **First pass:** a rule-based coder (`scripts/code_queries.py`, function `code_rule`) assigned provisional codes from keyword patterns.
- **Full review:** the AI model (Claude, Anthropic) read every query, theme by theme. Where the wording pointed elsewhere, it recorded an override in `scripts/overrides.tsv` (query, code, note). In total, 535 of the 2,787 analysed queries (19%) were recoded this way. This count includes 19 queries recoded after the reliability check and 3 recoded for consistency with them (see section 6).
- **Generic heads:** queries whose purpose cannot be read from the words (for example *ai interview*, *ai interviewer*, *free ai interview*, *chatgpt interview*) were coded T7 rather than guessed.
- **Own brand:** "copilot interview", "copilotinterview.com" and similar were coded NAV. The generic category term "interview copilot" was coded T3; a sensitivity analysis removes every query containing "copilot".
- **Language** was detected by rule (`language()` in `scripts/code_queries.py`): first by script (Korean, Japanese, Chinese, Hindi, Arabic, Cyrillic, Thai), then by function words for Spanish, Portuguese, French, German, Italian, Dutch, Turkish, Indonesian, Vietnamese and Polish. Everything else was coded English. 面接 was treated as Japanese.
- **Flags** (descriptive keyword patterns):
  - free / price
  - real-time
  - meeting platform
  - technical interview
  - concealment
  - general-purpose chatbot

  The patterns are listed in `FLAGS` in `scripts/code_queries.py`.

## 6. Reliability

- **Sample:** a seeded random 20% of the analysed queries (`random.Random(20261204).sample`, n = 557 of 2,787), saved as `data/reliability-sample-blind.csv` (id and query only).
- **Second coder:** a separate instance of the same AI model. It was told to read only `CODEBOOK.md` and the blind sample, and it had no access to the first codes, the rule output, the volumes or the working files. It coded each query by reading it, without a keyword script. Its output is `data/reliability-second-coder.csv`.
- **First-coder codes for comparison:** the codes as they stood before adjudication. These are reproduced by `scripts/reliability.py`, which ignores the overrides noted "adjudicated after second coding" and "consistency after adjudication".
- **Results** (`data/reliability-results.json`):
  - Agreement 91.2%, Cohen's κ = 0.894, 49 disagreements.
  - 40 of the 49 disagreements involved T7.
  - Positive agreement by code ranged from 0.80 (T7) to 0.98 (T5).
- **Adjudication:**
  - All 49 disagreements were reviewed. 19 were resolved in favour of the second coder; the other 30 kept the first code.
  - 3 queries outside the sample that were similar to adjudicated ones were recoded for consistency: *ai interview scoring*, *interview scoring ai* and *ai job interview fail*.
  - `data/reliability-first-vs-second.csv` lists all three codes for every sampled query.
- **Caveat:** both coders are instances of the same model applying the same codebook. This may inflate agreement compared with independent human coders.

## 7. Analysis (`scripts/analyze.py`)

- **Theme shares:**
  - Share of distinct theme-coded queries, and share of theme-coded impressions.
  - Share of impressions among T1–T6 only, which leaves out generic queries.
  - NAV and OOS are reported separately and are not part of any theme share.
- **Question form:** the query starts with a question word (what, how, which, can, is, should and so on) or ends with "?".
- **Sub-intents:** descriptive keyword patterns applied within a theme (listed in `SUB` in the script). They can overlap.
- **Named employers and vendors:** counted with fixed pattern lists (`EMP`, `VEN`) over T1, T2 and T5 queries. Result: 47 employers and 20 vendors or platforms.
- **Country:** a separate frame-level pull with dimension `country` (186 countries). Shares are of frame impressions.
- **Months:**
  - The 300 queries with the most impressions over the 90 days (80.5% of analysed impressions) were each pulled again, using exact-match chunks, for three 30-day periods: 5 Sep–4 Oct, 5 Oct–3 Nov and 4 Nov–3 Dec.
  - Every chunk total was verified against the server totals.
  - Theme shares per period are of top-300 theme-coded impressions.
  - The frame index and the top-300 coverage use private period totals (`data/raw/month_frame_totals.json`).
- **Sensitivity:**
  - (a) Remove every theme-coded query containing "copilot" (233 queries).
  - (b) Recode T7 queries with price words as T4.
  - (c) Drop the five largest theme-coded queries.
  - (d) Weight each distinct query equally.

## 8. Reproduction

From the `paper2` folder (Python 3, standard library only; Microsoft Edge for the PDF):

```
py -3 -I scripts/code_queries.py
py -3 -I scripts/reliability.py
py -3 -I scripts/analyze.py
py -3 -I build.py
```

The first three scripts need the private raw exports in `data/raw/`, which are not released. The released `data/queries_coded.csv` contains the final code, language, flags and an impression-rank bucket for every analysed query:
- 1–10
- 11–25
- 26–100
- 101–300
- 301–1000
- 1001+

## 9. Privacy and confidentiality

- No absolute impression or click counts are released. Fine-grained per-query shares would let readers recover the totals, so the public file uses rank buckets instead.
- Queries over 15 words, machine-generated strings and the query containing a personal name are not released.
- Query text is published as Search Console returned it, lower-cased and with spelling errors.

## 10. Limitations (summary)

- **Single site.** The data show one website's view of demand, which is biased toward the live-assistance terms that site ranks for.
- **Missing rare queries.** Anonymized queries are omitted. Impressions count appearances, not people.
- **Automated searches.** Some long, question-like queries appear to come from AI assistants, fan-out searches or rank-tracking tools.
- **Same-model coding.** Both coders are instances of the same AI model.
- **Language coverage.** The language list in the frame is limited.
- **Site changes.** The site's own content changed during the window, so the monthly series is not a trend.

## 11. Use of generative AI

An AI model (Claude, Anthropic) did the following under the author's direction:
- retrieved the data through the API connector
- wrote and ran the scripts
- coded every query
- drafted the paper

A separate instance of the same model did the blind second coding. The author directed the study and is responsible for its content.
