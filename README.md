# Generative AI in job interviews: open research data

Two open datasets on how generative AI meets the job interview: what employers tell candidates about using AI, and what people search for about AI in interviews. Both are preprints with full methods, reliability checks and data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Project page with summaries, charts and downloads: **https://copilotinterview.com/research**

| Study | DOI | Folder |
|---|---|---|
| What Employers Tell Job Candidates About Using Generative AI: A Document Analysis of 79 Published Hiring Policies | [10.5281/zenodo.24707029](https://doi.org/10.5281/zenodo.24707029) | [`employer-ai-policies/`](employer-ai-policies/) |
| What People Ask Search Engines About AI in Job Interviews: A Query Analysis (September–December 2026) | [10.5281/zenodo.24874685](https://doi.org/10.5281/zenodo.24874685) | [`search-queries/`](search-queries/) |

## 1. Employer AI rules for candidates (79 employers, read 30 November 2026)

One row per employer that publishes candidate-facing guidance on generative AI, with the official source URL, codes for four hiring stages (application materials, assessments, live interviews, preparation), five document-level flags and short verbatim excerpts.

Key findings:

- **Live interviews:** 78% prohibit AI (46 outright, 16 unless the employer says otherwise). Five permit or expect it: Canva, Cisco and OpenAI allow it; Meta and Coinbase expect candidates to use a built-in assistant.
- **Application materials:** 73% allow AI.
- **Preparation:** 75% allow or encourage AI; none prohibit it.
- **Online assessments** are the most contested stage: 56% prohibit AI, 25% permit it in some form.
- 57% of documents state a consequence for misuse, 35% mention detection or monitoring, 14% mention deepfakes or impersonation, and 16% require disclosure.
- Second coding of a random 20-employer subsample: 97.5% agreement, Cohen's κ = 0.97.

## 2. Search queries about AI in job interviews (2,787 queries, 5 September–3 December 2026)

Distinct Google queries that combined an AI term with an interview term and for which one interview-preparation website appeared in results, coded into seven themes. Absolute impression and click counts are withheld; each query carries an impression-rank bucket instead.

Key findings:

- Employers' AI interviewers were the second-largest identifiable theme (11% of theme-coded impressions). Half of those impressions came from people asking which companies use AI interviews, and searchers named 47 employers.
- Searches about passing AI-led interviews often asked how to fail or game them.
- Practice with AI made up 15% of distinct queries but only 4% of impressions.
- Rules, legality and detection drew under 1% of impressions.
- Hiring-side searches were 17% of queries and were long and question-like.
- Blind second coding of a 20% random sample agreed on 91% of queries (Cohen's κ = 0.89).
- **Caveat:** the data reflect what one product website ranks for, so the shares describe visible demand at that site, not all searchers. See `search-queries/METHODS.md`.

## How to cite

Ha, M. (2026). *What employers tell job candidates about using generative AI: A document analysis of 79 published hiring policies* (Version 1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.24707029

Ha, M. (2026). *What people ask search engines about AI in job interviews: A query analysis (September–December 2026)* (Version 1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.24874685

```bibtex
@misc{ha2026employerai,
  author    = {Ha, Mike},
  title     = {What Employers Tell Job Candidates About Using Generative AI: A Document Analysis of 79 Published Hiring Policies},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24707029},
  note      = {Preprint, version 1}
}

@misc{ha2026searchqueries,
  author    = {Ha, Mike},
  title     = {What People Ask Search Engines About AI in Job Interviews: A Query Analysis (September--December 2026)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24874685},
  note      = {Preprint, version 1}
}
```

## Declarations

**Conflict of interest:** the author founded [CoPilot Interview](https://copilotinterview.com/) (NeuraSense AI LLC), which sells an AI interview practice and real-time assistance application. The search-query data come from that company's website.

**Use of AI:** an AI model (Claude, Anthropic) retrieved and coded the data, ran the analyses and drafted the text under the author's direction; a separate instance of the same model performed the blind second coding. Details are in each study's methods file.

**Versions:** the Zenodo records are the archival versions. If a file here and on Zenodo ever differ, the Zenodo version is authoritative.

Corrections and questions: mike@copilotinterview.com or open an issue.

## License

Data and text: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE.md](LICENSE.md).
