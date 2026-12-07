# Employer guidance to job candidates on generative-AI use: coded dataset (79 employers, 30 November 2026)

This dataset accompanies the preprint:

> Ha, M. (2026). *What employers tell job candidates about using generative AI: A document analysis of 79 published hiring policies* (Version 1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.24707029

## Files

| File | Contents |
|---|---|
| `employer-ai-policy-dataset-2026-11-30.csv` | One row per employer (n = 79). Each row has the source URL, the access date, codes for four hiring stages, five document-level flags, verbatim supporting excerpts (40 words or fewer) and coder notes. UTF-8. |
| `employer-ai-policy-secondary-only-2026-11-30.csv` | Claims about employers that appear only in the press. These were not coded and are not in the main dataset. |
| `reliability-second-coder.csv` | Independent second coding of a random 20-employer subsample, used to compute inter-coder agreement. |
| `METHODS.md` | The full methods log: search strategy and queries, screening counts and exclusion reasons, coding rules as applied, and limitations. |
| `Ha-2026-employer-generative-AI-candidate-policies.pdf` | The preprint. |

## Codebook (summary)

The **stages** are:
- `application_materials`
- `assessments`
- `live_interviews` (includes one-way recorded video)
- `preparation`

Each stage gets one **code**:

| Code | Meaning |
|---|---|
| `EXPECTED` | The candidate is told to use AI, or there is a named AI-based round. |
| `ALLOWED_IN_PROVIDED_TOOL` | AI is allowed only through the employer's built-in assistant. |
| `ALLOWED_WITH_DISCLOSURE` | AI is allowed if the candidate discloses or cites it. |
| `ALLOWED` | AI is allowed or encouraged, with no disclosure condition. |
| `PROHIBITED_UNLESS_PERMITTED` | No AI unless the recruiter or the instructions say otherwise. |
| `PROHIBITED` | AI is banned with no stated exception. |
| `NOT_ADDRESSED` | The stage is not mentioned. Nothing was inferred. |

Each row also has these **flags**:
- `disclosure_required`
- `mentions_detection_or_monitoring`
- `mentions_deepfake_or_impersonation`
- `encourages_ai_for_prep`
- `consequence_stated` (free text)

The decision rules are in `METHODS.md`, section 5.

## Important caveats

- All sources were read on **30 November 2026**. Employer policies change, so check the live source before relying on any row.
- The sample is **purposive**. It covers employers that publish candidate guidance, mostly large and English-language. Proportions describe published policies, not employers in general.
- Absence from the dataset says nothing about an employer's policy.
- **Conflict of interest:** the author's company, CoPilot Interview (NeuraSense AI LLC), sells an AI interview practice and assistance application.
- **Use of AI:** generative AI tools assisted with retrieving, coding and checking the documents. Every code is backed by a verbatim excerpt and a note so it can be verified.

## License

CC BY 4.0. You may reuse and adapt the material with attribution.

## How to cite

Ha, M. (2026). *What employers tell job candidates about using generative AI: A document analysis of 79 published hiring policies* (Version 1) [Preprint and data set]. Zenodo. https://doi.org/10.5281/zenodo.24707029
