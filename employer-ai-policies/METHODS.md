# Dataset methods: what employers tell job candidates about using generative AI in hiring

Files in this folder:

- `employer-ai-policy-dataset-2026-11-30.csv` is the main dataset. It is UTF-8 without a byte-order mark, with one row per employer and the 20 columns specified in the study protocol, in that order.
- `employer-ai-policy-secondary-only-2026-11-30.csv` lists claims about employers that are reported only in the press (employer, claim, press_source_url, date).
- `DATASET-METHODS.md` is this file.

## 1. Summary

| Item | Value |
|---|---|
| Employers identified as candidates | 251 (31 from our own seed pages, the rest from lead lists and searches) |
| Included in the main dataset | **79** |
| Excluded or not coded | 172 (reasons in §4 and the appendix) |
| Secondary-only (press) entries | 6 |
| Collection and verification date | 2026-11-30, for all rows (`accessed_date`) |
| Rows with a date shown on the page (`source_date`) | 13 of 79, ranging from 2023-09-08 to 2026-11-10 |
| Search queries recorded | 155, of which 132 were executed (the rest are listed as not run because the search quota ran out) |

The target was about 50–70 employers. The final count of 79 is higher because the sector searches ran in parallel and each one filled close to its cap. I kept every row that passed verification rather than dropping verified rows arbitrarily. If you need a smaller sample, apply a documented filter (for example, large employers only; see §7) instead of deleting rows by hand.

## 2. Search strategy

**Seed set.** I took every employer and official source from our own pages: `blog/companies-that-allow-ai-in-interviews.html` (13 employers plus Karat, last checked 14 Oct 2026), `blog/companies-that-ban-ai-in-interviews.html` and the 20 `blog/does-*-allow-ai-in-interviews.html` pages. Together they name 31 employers. The `does-*` pages describe their sources in prose but don't link them, so every official URL was located again and re-read on 2026-11-30. None of our pages' wording was trusted as evidence.

**Extension.** Searches were run by sector: financial services; professional services and law; government and the public sector; retail, consumer, healthcare, pharma, telecom and other sectors; and technology outside the seed set. Each sector began from a lead list of large employers in the US, UK, Europe, Asia-Pacific and Canada. Query patterns followed the study protocol:

- `"use of AI" candidates site:careers.*`
- `"AI in our hiring process" candidates`
- `"can I use AI" interview careers FAQ`
- `"generative AI" "application process" candidates guidance`
- variants such as `<employer> careers AI application guidance`, `"using AI in your application" graduate scheme`, and site-restricted queries on government domains (`site:gov.au`, `site:canada.ca`, `site:gov.uk`, `site:nhs.uk`, `site:publicjobs.ie`, `site:usajobs.gov`, `site:opm.gov`)

Where a query surfaced nothing, employers' careers sites and FAQs were also checked directly. The full query list is in Appendix B.

**Tools.**

- **Search:** a web search tool that returns US-region results.
- **Scripted fetch:** a Python script (`fetch.py`, urllib with a browser user-agent) saved the raw HTML and the visible text of each page.
- **WebFetch:** a model-assisted page reader, used when the script was blocked.
- **Wayback Machine:** `web.archive.org` snapshots, used when a live page was blocked.
- **Chrome:** Claude in Chrome, in a separate tab group of its own, used for pages that blocked both automated readers, for image-only content, and to confirm the live version of every row first coded from WebFetch or Wayback.
- **PDF and DOCX extraction:** pypdf and PyMuPDF for PDFs, and the DOCX XML for Word files.

No forms were submitted and no accounts were created. Cookie banners were only ever declined (on one EY page), never accepted.

## 3. Inclusion rule

A row is included only when:

1. the guidance is published by the employer itself on its own domain (careers page, candidate FAQ or guide, official engineering or HR blog, newsroom post, or an official PDF or DOCX), or on a government employer's official site; and
2. the guidance tells **candidates** something about their own use of AI or generative AI in that employer's hiring process.

The following were excluded:

- pages that only describe the employer's *own* use of AI to screen candidates
- employee or client AI material
- vendor or job-board pages
- guidance addressed to hiring managers or employing organisations rather than candidates
- pages that could not be read live or in the Wayback Machine

Press-only claims go in the secondary file, and only press URLs that were actually fetched and support the claim are listed there.

There is one row per employer. When a multinational publishes country-specific guidance, the row is labelled with the member firm or country, for example `Deloitte (UK)` and `Deloitte (US)`, and `hq_country` is that member firm's country. When an employer has several official pages, the fullest candidate-facing page is `source_url`, and the other pages used are named in `coder_notes`.

## 4. Screening counts (flow)

| Step | n |
|---|---:|
| Candidate employers identified | 251 |
| Not screened or only partly screened because the shared search quota ran out | 53 |
| Screened | 198 |
| Excluded after screening (reasons below; includes 18 eligible employers left uncoded because of the per-sector cap) | 119 |
| **Included** | **79** |

| Screening outcome | n |
|---|---:|
| Included | 79 |
| No candidate AI guidance found on official site | 58 |
| Not (fully) screened: shared web-search budget exhausted | 53 |
| Only employer's own AI use / employee or client AI material | 20 |
| Eligible, not coded (per-batch sample cap) | 18 |
| Duplicate of / covered by an included source | 11 |
| Guidance addressed to employers/managers, not candidates | 5 |
| Vendor / third-party / general advice, not the employer's own rules | 4 |
| Scope decision (not employer-level guidance / not codable) | 2 |
| Could not be verified (page gone, blocked or timed out) | 1 |


Notes on the screening groups:

- **Eligible, not coded (18).** These employers have official candidate-AI pages that qualify, but each sector batch had a hard cap of 8 to 12 rows. They are Legal & General, Monzo, St. James's Place, T. Rowe Price, TrueLayer, Thames Valley Police, NHS Resolution, Nokia, Aldi UK, MSD (Merck & Co.), Roche, Johnson & Johnson, IQVIA, Red Hat, Bumble, Greenhouse, Avature and 8x8. Their pages were read, but they were not coded or put through the final verification. Johnson & Johnson was readable only through WebFetch, and 8x8 only in the Wayback Machine. Adding them would raise the dataset to about 97 rows; their absence is a sampling choice, not a finding.
- **Not (fully) screened (53).** The 200-call web-search quota, shared across the parallel research agents, ran out. The banks (RBC, TD, Scotiabank, BMO, OCBC, Visa, PayPal) got one shared search and a careers-home-page check. The rest were not searched at all, among them BCG, Oliver Wyman, Kearney, Capgemini, Grant Thornton, BDO, several large law firms, Walmart, Target, IKEA, L'Oréal, Shell, BP, Siemens, BAE Systems, Airbus, DHL, BBC and Sky. Absence from the dataset says nothing about whether these employers publish guidance.
- **Seed re-verification.** Of the 31 seed employers, 26 are included. Apple, Netflix and Stripe were excluded because their careers sites have no candidate AI guidance. Karat was excluded as an interviewing vendor. Shopify was excluded as a scope decision: its only evidence is a single job posting describing an AI pair-programming interview.

The full exclusion list with recorded reasons is in Appendix A.

## 5. Coding rules as applied

**Stages.**

- `application_materials`: CV or résumé, cover letter, application-form and written questions.
- `assessments`: online ability, psychometric, SJT and game tests; coding tests; take-homes; written case studies; assessment-centre exercises.
- `live_interviews`: interviews of any format, including **one-way pre-recorded video interviews**. Rows note in `coder_notes` when the text names only pre-recorded interviews.
- `preparation`: research, practice and mock interviews before any stage.

**Codes.**

- `EXPECTED`: candidates are told to use AI in that stage, or there is a named AI-based round.
- `ALLOWED_IN_PROVIDED_TOOL`: AI is available only through the employer's built-in assistant.
- `ALLOWED_WITH_DISCLOSURE`: use is allowed on condition that the candidate discloses or cites it.
- `ALLOWED`: allowed or encouraged with no disclosure condition.
- `PROHIBITED_UNLESS_PERMITTED`: no AI unless the recruiter or the instructions say otherwise.
- `PROHIBITED`: banned with no stated exception.
- `NOT_ADDRESSED`: the stage is not mentioned. Nothing was inferred.

**Decision rules applied consistently across rows** (each application is explained in `coder_notes`):

1. **Code only what the text says.** If a stage is not mentioned, it is `NOT_ADDRESSED`. A statement about "the interview" or "the interview process" is applied to `live_interviews` only. A statement covering "the recruitment/application process" is applied only to the stages it plainly covers, and never to `preparation`.
2. **Mixed rules within a stage** take the permissive code, with the limits recorded in the notes. For example, "polish your CV with AI but don't let it write the CV" is coded `ALLOWED`.
3. **Role- or round-specific exceptions do not change the stage code.** Examples include AI-assisted coding rounds for some roles at Datadog, Sonar, Booking.com, BlackRock, American Express, Mastercard and Match Group, Uber's engineering guides, Canva engineering, and PwC US case interviews. The general default is coded and the exception is described in the notes. The exception is the employer-level code itself only where the page states the AI round as the rule for that stage (Meta, Coinbase, Shoosmiths).
4. **Exceptions that exist only as a disability accommodation or reasonable adjustment** do not count as "unless permitted", so those stages are coded `PROHIBITED` (Baker McKenzie, Nomura, Match Group, Foundry). A general "unless your recruiter says otherwise" is coded `PROHIBITED_UNLESS_PERMITTED`.
5. **Soft discouragement of a whole stage** ("we strongly recommend you do not", "isn't advisable", "unwise") has no code of its own. It is coded `PROHIBITED`, or `PROHIBITED_UNLESS_PERMITTED` when an exception is stated, and is flagged in the notes (Deutsche Bank, Macquarie, A&O Shearman, Booking.com). Listing specific "poor uses" inside an explicitly permissive principle is coded `ALLOWED` (Cisco).
6. **`disclosure_required = Y`** only when the page tells candidates to disclose, cite, tell, or "be transparent" about their AI use. Disclosure only on request ("be ready to explain", "if asked") and disclosure that is merely "encouraged" are coded `N`. Following this rule, Canva, IBM, LinkedIn, Taylor Wessing, A&O Shearman and Booking.com are `N`.
7. **`mentions_detection_or_monitoring = Y`** when the page says the employer detects, monitors or proctors, uses AI-detection, reviews for signs of AI use, re-tests or verifies, or claims its recruiters can recognise AI-generated or non-genuine answers. Purely conditional wording ("if we find…", "where we believe…") is coded `N`.
8. **`mentions_deepfake_or_impersonation = Y`** for deepfakes, voice cloning or changers, avatars, identity masking, or someone else posing as the candidate. Help from another person (collusion) does not count.
9. **`encourages_ai_for_prep = Y`** when the page encourages, invites or explicitly approves AI for preparation.
10. **Quotes** are verbatim excerpts of 40 words or fewer. "..." marks an omission and joins only fragments that each appear verbatim. A script re-checked every quote against the saved text of the page it came from, normalising only whitespace, curly quotes and dashes. The EY (Australia) quotes come from an image table and were checked visually in Chrome. The PwC (US), PwC (UK) and OPM quotes were checked against text captured from the live page in Chrome.
11. **`source_date`** holds only a published or updated date **visibly shown on the page** (13 rows). Where the only date was in page, PDF or DOCX metadata, `source_date` is blank and the metadata date is recorded in `coder_notes` "for reference only". This affects 24 rows. One case is borderline: OPM shows "Updated 4 months ago", and the exact date comes from the page's own time element.
12. **`fetch_method`**:
    - `live`: the live page was read by the scripted fetch, or for Uber by curl, or for the PDF and DOCX files from their live URLs.
    - `chrome`: the live page was confirmed in Chrome because automated readers were blocked, or because a row first coded from WebFetch or Wayback had to be checked against the live page.
    - `wayback`: one row, Northern Care Alliance NHS FT. The live site showed a Cloudflare bot check that was not bypassed, so the row is coded from the 2026-07-13 snapshot.

## 6. Distribution of the included rows

**Codes by stage (n = 79)**

| Code | application_materials | assessments | live_interviews | preparation |
|---|---:|---:|---:|---:|
| EXPECTED | 0 | 2 | 2 | 0 |
| ALLOWED_IN_PROVIDED_TOOL | 0 | 2 | 0 | 0 |
| ALLOWED_WITH_DISCLOSURE | 6 | 8 | 0 | 0 |
| ALLOWED | 52 | 8 | 3 | 59 |
| PROHIBITED_UNLESS_PERMITTED | 0 | 18 | 16 | 0 |
| PROHIBITED | 2 | 26 | 46 | 0 |
| NOT_ADDRESSED | 19 | 15 | 12 | 20 |
| **Total** | 79 | 79 | 79 | 79 |


**Flags**

| Flag | Y | N |
|---|---:|---:|
| disclosure_required | 13 | 66 |
| mentions_detection_or_monitoring | 28 | 51 |
| mentions_deepfake_or_impersonation | 11 | 68 |
| encourages_ai_for_prep | 59 | 20 |
| consequence_stated (non-blank) | 45 | 34 |


**Sector**

| Sector | n |
|---|---:|
| Technology | 27 |
| Financial services | 13 |
| Government & public sector | 13 |
| Professional services | 9 |
| Legal | 5 |
| Retail & consumer | 4 |
| Healthcare & pharma | 3 |
| Telecommunications | 3 |
| Energy & industrials | 1 |
| Media & entertainment | 1 |


**HQ country**

| HQ country | n |
|---|---:|
| United States | 35 |
| United Kingdom | 27 |
| Australia | 4 |
| Netherlands | 2 |
| Germany | 2 |
| Switzerland | 2 |
| Ireland | 2 |
| Hong Kong | 1 |
| Canada | 1 |
| Japan | 1 |
| Sweden | 1 |
| New Zealand | 1 |


**Fetch method**

| fetch_method | n |
|---|---:|
| live | 64 |
| chrome | 14 |
| wayback | 1 |


## 7. Fetch failures and verification notes

- **Blocked to scripts, verified in Chrome (14 rows):** Meta, Canva, Ericsson, SAP, ServiceNow, UBS, McKinsey & Company, Coinbase, PwC (US), PwC (UK), U.S. Department of State, Shoosmiths, EY (Australia) and OPM (USA Hire).
  - SAP's and Ericsson's old URLs now redirect, and the rows use the current URLs.
  - PwC (US) moved from `candidate-GenAI.html` to `candidate-AI.html`. The wording changed from "GenAI" to "AI", but the rules are the same, and the row is coded from the current page.
  - The SAP consequence sentence ("remove candidates from the recruitment process") was confirmed on the live page.
- **Wayback only:** Northern Care Alliance NHS FT, because the live site showed a Cloudflare bot check that was not bypassed.
- **Removed or unreachable sources:**
  - EY (US): the early-careers assessment FAQ returns 404. It was excluded and not coded from the archive.
  - Tesco: its own careers site returned "Access Denied", and the text was found only on a job board, so it was excluded.
  - Several Australian agency pages (Services Australia, DEWR, Infrastructure) timed out and have no Wayback copy. The Australian Public Service Commission's APS-wide principles PDF stands in for them.
  - The KPMG UK "integrity guidance" referred to on its page could not be found, since guessed URLs returned 404.
  - Microsoft has no standalone Candidate Code of Conduct URL, and none was located.
- **Image and script content:**
  - EY (Australia) publishes its rules only as an image, checked visually.
  - Coinbase's per-stage table is an image, checked visually on the live page.
  - Google's careers pages embed their text in script. The saved HTML was decoded with no rewording.
  - Uber's and Meta's FAQ answers sit in collapsed accordions, so they are present in the page DOM but not visible until expanded.
- **Pages that changed since our 14 October and 16 November 2026 blog checks:**
  - Amazon's resume-article URL now serves a different article, the 22 January 2026 SDE-assessment post.
  - Match Group's policy moved to `/careers/ai-tools-policy/`.
  - A Zapier jobs page ("AI at Zapier") now gives fuller stage rules than the blog post we cited.
  - Meta's `swe-prep-onsite` page no longer carries AI wording; the rules are on `/hiring-process/`.
  - Cisco's page lists "Poor uses" rather than prohibitions, which is softer than our ban page's "not permitted" summary.

## 8. Known limitations

- **One coder, no inter-rater reliability.** All coding was done by one coder: Claude, an AI model. It worked through parallel research sub-agents that applied a shared written codebook, and then reviewed and harmonised every row itself. No second human coder was used and no inter-rater reliability was measured. Borderline calls and their alternatives are written into `coder_notes`. A second-coder pass on the stage codes is recommended before publication.
- **English only, with a US/UK skew.** The search tool returns US-region results and all queries were in English. The included rows are 35 US and 27 UK out of 79. Non-English guidance (for example German, French, Japanese or Chinese careers sites) is under-represented. Some pages exist in other languages (UBS, Elsevier) and only the English text was coded.
- **Large employers and sampling.** The lead lists were large, well-known employers. A few smaller organisations were still included because their pages qualified: Goodnotes, Sonar, Foundry, the Office of Rail and Road and Saffery. Headcounts were not verified; filter these out for a "large employers only" sample.
- **Selection on publishing.** Employers are included because they published something, so the dataset describes *published* guidance and is not a random sample of employers. It cannot estimate how common such guidance is. Search exhaustion (53 leads) and the per-sector caps (18 eligible employers not coded) add further selection bias.
- **One primary page per employer.** Rules sent in recruiter emails, assessment-platform instructions, job ads or interview invitations are not captured. Where other official pages were consulted, they are named in `coder_notes`.
- **Point in time.** Pages change often; several changed between our October and November checks. All codes describe the pages as read on 2026-11-30. Only 13 rows show a visible date.
- **Codes describe policy, not practice.** The dataset records what employers *tell* candidates, not what interviewers enforce. Detection and consequence flags record only what is claimed on the page.
- **Codebook granularity.** There is no "discouraged" or "varies by round" code, so soft wording and format-dependent rules are mapped to the nearest code (rules 2, 3 and 5) and flagged.
- **Secondary file.** It holds only 6 press-only claims: Google's 2026 Gemini interview pilot, Amazon's 2025 internal interview guideline, Goldman Sachs' 2025 campus email, and McKinsey's Lilli-based AI interview step. It is not a systematic press review.

## Appendix A: Employers not included, with recorded reasons

The reasons are as recorded during screening, lightly cleaned.

| Employer | Outcome group | Reason (as recorded) | URL checked |
|---|---|---|---|
| EY (US) | Could not be verified (page gone, blocked or timed out) | early-careers assessment FAQ no longer live (HTTP 404 on 2026-11-30); last archived 2025-09-18, so not current guidance | https://www.ey.com/en_us/careers/early-careers-assessment-faqs (Wayback 2025-09-18) |
| Australian Taxation Office | Duplicate of / covered by an included source | APS agency page; APSC row used; not fetched | https://www.ato.gov.au/careers/how-to-apply/guidelines-for-candidate-use-of-ai-in-recruitment-processes |
| Department for the Economy NI - Public Appointments Unit | Duplicate of / covered by an included source | duplicate of UK Civil Service guide (near-verbatim text; public appointments) | https://www.economy-ni.gov.uk/sites/default/files/2026-04/ai-candidate-guidance%20PAU%202026.pdf |
| Department of Education (Australia) | Duplicate of / covered by an included source | APS agency page pointing candidates to APSC principles (search snippet); APSC row used; not fetched | https://www.education.gov.au/about-department/work-us/use-ai-recruitment |
| Department of Employment and Workplace Relations (Australia) | Duplicate of / covered by an included source | APS agency page implementing APS candidate principles; APSC row used; live fetch timed out, not verified | https://www.dewr.gov.au/about-department/work-us/guidelines-candidate-use-al-recruitment-processes |
| Department of Infrastructure, Transport, Regional Development, Communications (Australia) | Duplicate of / covered by an included source | APS agency page; APSC row used; live fetch timed out, not verified | https://www.infrastructure.gov.au/careers/candidate-use-artificial-intelligence-ai-recruitment-processes |
| Department of Veterans' Affairs (Australia) | Duplicate of / covered by an included source | APS agency page; APSC row used; not fetched | https://www.dva.gov.au/about-us/careers/jobs/guidelines-for-candidate-use-of-ai-in-recruitment-processes |
| EY (New Zealand) | Duplicate of / covered by an included source | duplicate of EY (Australia) - same AU/NZ guidance image and text | https://www.ey.com/en_nz/careers/early-careers-recruitment-hub |
| Food Standards Australia New Zealand | Duplicate of / covered by an included source | APS agency page (snippet: application form asks where AI was used); APSC row used; not fetched | https://www.foodstandards.gov.au/about-us/careers/use-of-ai |
| Natural Resources Wales | Duplicate of / covered by an included source | largely reuses UK Civil Service guide wording (Welsh Government sponsored body); no materially different rule; batch cap | https://www.naturalresourceswales.gov.uk/about-us/jobs-apprenticeships-and-placements/appropriate-use-of-ai-tools-when-applying-for-roles-at |
| SAP LeanIX | Duplicate of / covered by an included source | duplicate of SAP (leanix.net careers page mirrors SAP guidance); not fetched |  |
| Services Australia | Duplicate of / covered by an included source | APS agency page; APS-wide APSC principles used instead; live fetch timed out and no Wayback capture, so not verified (search snippet suggests disclosure when asked, no AI in interviews/assessments) | https://www.servicesaustralia.gov.au/artificial-intelligence-guidelines-when-applying-for-job-with-us |
| 8x8 | Eligible, not coded (per-batch sample cap) | QUALIFIES on Wayback 2026-08-08 copy ('How You Can Use AI'; ChatGPT not allowed in coding tests or interviews -> disqualification); live returns HTTP 429 to script and WebFetch; not coded: batch hard cap of 10 reached | https://web.archive.org/web/20260808213952/https://www.8x8.com/careers/ai-and-hiring |
| Aldi UK | Eligible, not coded (per-batch sample cap) | QUALIFIES but thin (graduate-scheme FAQ: AI welcome for interview preparation; 'present your genuine self'; no explicit rule for application/interview) - omitted due to 12-row cap; | https://www.aldirecruitment.co.uk/early-careers/graduate-area-manager-programme |
| Avature | Eligible, not coded (per-batch sample cap) | QUALIFIES (careers 'How We Recruit' page with AI usage guidelines for candidates; verified live) but not coded: batch hard cap of 10 reached; HR-tech vendor | https://careers.avature.net/en_US/main/HowWeRecruit |
| Bumble | Eligible, not coded (per-batch sample cap) | QUALIFIES (official 'Using AI in Our Interview Process', last updated 07.24.2026; verified live) but not coded: batch hard cap of 10 reached | https://team.bumble.com/en/ai-interview-process |
| Greenhouse | Eligible, not coded (per-batch sample cap) | QUALIFIES (Greenhouse's guidelines for its OWN hiring, verified live) but not coded: batch hard cap of 10 reached; HR-tech vendor, check vendor-exclusion rule before adding | https://www.greenhouse.com/guidelines-for-using-ai-in-our-interviewing-process |
| IQVIA | Eligible, not coded (per-batch sample cap) | QUALIFIES (official careers blog: AI for resume grammar/audit, research, mock interviews; no assessment/interview rules) - omitted due to 12-row cap; | https://jobs.iqvia.com/en/blog/use-ai-to-get-hired |
| Johnson & Johnson | Eligible, not coded (per-batch sample cap) | QUALIFIES (official career-tips article dated May 21, 2026: AI for prep; 'Rely on AI during live interviews. We can tell.') but script 403, read via WebFetch only, no Wayback copy; companion resume article available via Wayback 2026-01-01  - omitted due to 12-row cap | https://www.careers.jnj.com/en/employee-stories/career-tips/ai-for-job-interviews-in-healthcare/ |
| Legal & General | Eligible, not coded (per-batch sample cap) | QUALIFIES (official candidate-AI guidance, page saved) but held back: batch hard cap of 10 rows reached; chose the 10 for regional spread - can be added as a row  UK insurer/asset manager; very detailed: assessments allowed for structure/polish, no live AI, no AI impersonation/recording) | https://careers.legalandgeneral.com/ai-use-in-recruitment |
| Monzo | Eligible, not coded (per-batch sample cap) | QUALIFIES (official candidate-AI guidance, page saved) but held back: batch hard cap of 10 rows reached; chose the 10 for regional spread - can be added as a row  official Monzo blog 2024-07-30: refine-not-replace, no AI live in interview) | https://monzo.com/blog/the-ultimate-guide-on-using-ai-to-ace-an-interview-at-monzo |
| MSD (Merck & Co.) | Eligible, not coded (per-batch sample cap) | QUALIFIES (official How We Hire page: 'you may not use AI tools in real time to generate, refine, or suggest your answers' in interviews; prep 'in whatever way works best') - omitted only due to 12-row cap; | https://jobs.msd.com/how-we-hire |
| NHS Resolution | Eligible, not coded (per-batch sample cap) | verified and qualifies (no AI to complete SJT/ability tests or in interviews) but omitted for batch cap; Northern Care Alliance NHS FT used for NHS | https://jobs.resolution.nhs.uk/CMS/CMSPage/23 |
| Nokia | Eligible, not coded (per-batch sample cap) | QUALIFIES (official 'How can AI help you prepare?' section: AI fully acceptable for applications and interview prep; interview only softly discouraged) - omitted only because batch hit the 12-row cap; | https://www.nokia.com/careers/ |
| Red Hat | Eligible, not coded (per-batch sample cap) | QUALIFIES (official candidate AI usage guidelines, last-publish-date meta 2025-09-24; verified live) but not coded: batch hard cap of 10 reached; also IBM subsidiary (IBM covered elsewhere) - candidate for a later batch | https://www.redhat.com/en/jobs/ai-usage-guidelines |
| Roche | Eligible, not coded (per-batch sample cap) | QUALIFIES (official recruiter-tips page encouraging AI for CV tailoring, cover letters and interview prep; no rules for assessments/interviews) - omitted due to 12-row cap; | https://careers.roche.com/global/en/use-ai-job-search-tips |
| St. James's Place | Eligible, not coded (per-batch sample cap) | QUALIFIES (official candidate-AI guidance, page saved) but held back: batch hard cap of 10 rows reached; chose the 10 for regional spread - can be added as a row  'Using AI in your application' section, application stage only) | https://www.sjp.co.uk/careers/students-and-graduates/application-process |
| T. Rowe Price | Eligible, not coded (per-batch sample cap) | QUALIFIES (official candidate-AI guidance, page saved) but held back: batch hard cap of 10 rows reached; chose the 10 for regional spread - can be added as a row  identical Canada page at /en/ca/careers/ai-guidelines-for-candidates, | https://www.troweprice.com/en/us/careers/ai-guidelines-for-candidates |
| Thames Valley Police | Eligible, not coded (per-batch sample cap) | verified and qualifies (AI banned in live online interviews/assessments, incl. another person giving answers) but omitted for batch cap / UK balance; Police Scotland used for policing | https://tvpcareers.co.uk/thames-valley-police-a-career-to-be-proud-of/ai-guidance-for-applicants/ |
| TrueLayer | Eligible, not coded (per-batch sample cap) | official blog Q&A (2025-11) with general advice ('AI can help with applications'); low specificity and batch cap reached | https://truelayer.com/blog/culture/hiring-in-the-time-of-ai/ |
| Kentucky Personnel Cabinet | Guidance addressed to employers/managers, not candidates | HR-staff use of AI memo (search snippet), not candidate guidance; not fetched | https://extranet.personnel.ky.gov/Personnel%20Memos/2026-09.pdf |
| NHS Employers | Guidance addressed to employers/managers, not candidates | guidance addressed to NHS employing organisations, not to candidates | https://www.nhsemployers.org/articles/guidance-use-artificial-intelligence-candidate-applications |
| NSW Public Service Commission | Guidance addressed to employers/managers, not candidates | agency-facing guidance on employer use of AI (search snippets); no candidate guidance found; not fetched | https://www.nsw.gov.au/departments-and-agencies/premiers-department/office-of-public-service-commissioner/resources/commissioners-spotlight- |
| Public Service Commission of Canada | Guidance addressed to employers/managers, not candidates | hiring-manager guidance (managers may allow or prohibit candidate AI; sample statements only), no fixed candidate rule; read via WebFetch (fetch.py timed out) | https://www.canada.ca/en/public-service-commission/services/appointment-framework/guides-tools-appointment-framework/ai-hiring-process.html |
| US Office of Personnel Management / USAJOBS (general) | Guidance addressed to employers/managers, not candidates | memo covers agency use of AI in hiring (search snippet); no general USAJOBS candidate guidance found (USA Hire assessment FAQ listed in needs_chrome); not fetched | https://www.opm.gov/chcoc/latest-memos/use-of-artificial-intelligence-in-the-federal-hiring-process.pdf |
| AbbVie | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search; careers site not fetched |  |
| ANZ | No candidate AI guidance found on official site | no candidate AI guidance found via search; graduates page 404 | https://www.anz.com.au/about-us/careers/programs/graduates/ |
| Apple | No candidate AI guidance found on official site | no candidate AI guidance found on careers site; jobs.apple.com FAQ redirects to Apple ID sign-in; re-search not possible (shared WebSearch budget exhausted) | https://www.apple.com/careers/us/ ; https://jobs.apple.com/en-us/faq |
| AT&T | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search; careers site not fetched |  |
| Atlassian | No candidate AI guidance found on official site | no candidate AI guidance found on careers interview guides; AI-assisted coding interviews reported only on Glassdoor/third-party prep sites | https://www.atlassian.com/company/careers/resources/interviewing/engineering |
| Aviva | No candidate AI guidance found on official site | live 403; Wayback 2026-11-01 graduates page has no candidate AI guidance; search found none | https://careers.aviva.co.uk/early-careers/graduates/ |
| Bain & Company | No candidate AI guidance found on official site | interviewing page (read via WebFetch; fetch.py 403) has no candidate AI guidance | https://www.bain.com/careers/hiring-process/interviewing/ |
| Bank of America | No candidate AI guidance found on official site | hiring-process page has no AI mentions; other results third-party | https://careers.bankofamerica.com/en-us/hiring-process |
| Barclays | No candidate AI guidance found on official site | no candidate AI guidance found via search or on internships application page | https://search.jobs.barclays/internships-technology |
| Bayer | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search; careers site not fetched |  |
| Capital One | No candidate AI guidance found on official site | interview guide has no candidate AI guidance; Learn & Grow AI article is employer-side advice | https://www.capitalonecareers.com/en/what-to-expect-during-your-capital-one-interview-students-101 |
| Citi | No candidate AI guidance found on official site | no candidate AI guidance found (search returned third-party prep sites only) |  |
| Cloudflare | No candidate AI guidance found on official site | no official candidate AI guidance found in search (candidate privacy notice/job posts only; AI-assisted round reported by third-party blog) |  |
| Commonwealth Bank of Australia | No candidate AI guidance found on official site | careers FAQ and how-to-apply/support pages fetched: no AI mentions | https://www.commbank.com.au/about-us/careers/faqs.html |
| Deloitte (Australia) | No candidate AI guidance found on official site | graduate application tips page has no candidate AI guidance (AI only in site navigation) | https://www.deloitte.com/au/en/careers/deloitte-life/blogs/top-application-tips-graduate.html |
| Deloitte (Canada) | No candidate AI guidance found on official site | search returned nothing for Deloitte Canada candidate-AI guidance |  |
| Deloitte (China) | No candidate AI guidance found on official site | only says interviewers may discuss views on Generative AI; nothing on candidates using AI | https://www.deloitte.com/cn/en/careers/explore-your-fit/find-your-possible/our-recruitment-process.html |
| Deloitte (Ireland) | No candidate AI guidance found on official site | graduate application process page has no candidate AI guidance | https://www.deloitte.com/ie/en/careers/explore-your-fit/early-careers/application-process.html |
| Deutsche Telekom | No candidate AI guidance found on official site | search showed only generic application tips (careers.telekom.com) without AI guidance; page not fetched |  |
| Diageo | No candidate AI guidance found on official site | nothing surfaced in combined consumer-goods search; careers site not fetched |  |
| EPSO (EU Careers) | No candidate AI guidance found on official site | no explicit candidate AI rule found in search (online-testing instructions per snippet list permitted tools, no AI mention); not fetched | https://eu-careers.europa.eu/system/files/2026-09/EN_Instructions%20for%20online%20Testing%20%28TAO%29%20428%20AUG%202026.pdf |
| EY (Canada) | No candidate AI guidance found on official site | no candidate AI guidance found on student FAQ page | https://www.ey.com/en_ca/careers/student-programs/frequently-asked-questions |
| EY (UK) | No candidate AI guidance found on official site | no candidate AI guidance found on student FAQ page | https://www.ey.com/en_uk/careers/students/faqs |
| Fidelity Investments | No candidate AI guidance found on official site | no candidate AI guidance found (search) |  |
| Freshfields | No candidate AI guidance found on official site | guessed URL 404; searches surfaced no Freshfields candidate-AI guidance | https://www.freshfields.com/en/careers/early-careers/ |
| HCLTech | No candidate AI guidance found on official site | no official candidate AI guidance found in search |  |
| Hogan Lovells | No candidate AI guidance found on official site | search returned nothing relevant |  |
| Infosys | No candidate AI guidance found on official site | no official candidate AI guidance found in search |  |
| Intuit | No candidate AI guidance found on official site | no official candidate AI guidance found in search; only Glassdoor/forum reports |  |
| John Lewis Partnership | No candidate AI guidance found on official site | no candidate AI guidance on careers FAQ (0 AI mentions) | https://www.jlpjobs.com/how-to-apply/faqs/ |
| Klarna | No candidate AI guidance found on official site | no candidate AI guidance found (search + careers home page) | https://www.klarna.com/international/careers/ |
| KPMG (Australia) | No candidate AI guidance found on official site | search found no KPMG Australia candidate-AI guidance (only KPMG AI insights / ISO 42001 pages) |  |
| KPMG (US) | No candidate AI guidance found on official site | site:kpmg.com search found no candidate-AI guidance; only press reports about the Big Four generally (not fetched) |  |
| Linklaters | No candidate AI guidance found on official site | early-careers application page has no AI mentions | https://www.linklaters.com/en/careers/early-careers/your-application |
| Mars | No candidate AI guidance found on official site | nothing surfaced in combined consumer-goods search; careers site not fetched |  |
| Nationwide Building Society | No candidate AI guidance found on official site | no candidate AI guidance found; search summary mentioned a job ad linking to an AI-in-recruitment page but no URL surfaced (unverified lead) |  |
| Nestle | No candidate AI guidance found on official site | nothing surfaced in combined consumer-goods search; careers site not fetched |  |
| Netflix | No candidate AI guidance found on official site | no candidate AI guidance found on careers site / candidate privacy page; re-search not possible (shared WebSearch budget exhausted) | https://jobs.netflix.com/ ; https://explore.jobs.netflix.net/careers ; https://jobs.netflix.com/candidate-privacy |
| New Zealand Public Service Commission (Te Kawa Mataaho) | No candidate AI guidance found on official site | no candidate AI guidance found in search (MSD used for NZ) |  |
| Novartis | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search (only Glassdoor); careers site not fetched |  |
| Novo Nordisk | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search; careers site not fetched |  |
| Orange | No candidate AI guidance found on official site | nothing surfaced in combined telecom search; careers site not fetched |  |
| PepsiCo | No candidate AI guidance found on official site | only trade-press about PepsiCo AI hiring surfaced; no candidate guidance; careers site not fetched |  |
| Rippling | No candidate AI guidance found on official site | search found only Rippling product/blog pages about its own interview-AI tooling and forum posts; no candidate guidance |  |
| Sanofi | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search; careers site not fetched |  |
| Santander UK | No candidate AI guidance found on official site | tips-advice and FAQ pages fetched: no candidate AI guidance | https://www.santander.com/en/careers/uk-careers/the-application-process/tips-advice |
| Singapore Public Service (Careers@Gov / PSD) | No candidate AI guidance found on official site | no candidate AI guidance found in search |  |
| Stripe | No candidate AI guidance found on official site | no candidate AI guidance found on careers site/FAQ (FAQ describes process with no AI rule); re-search not possible (shared WebSearch budget exhausted) | https://stripe.com/careers ; https://stripe.com/careers/compatibility ; https://stripe.com/careers/emerging-talent |
| T-Mobile | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search (only Glassdoor); careers site not fetched |  |
| TCS | No candidate AI guidance found on official site | no official candidate AI guidance found; claims only from third-party prep vendor |  |
| Telstra | No candidate AI guidance found on official site | search snippet of telstra.com.au/careers/how-we-hire showed no candidate AI guidance; page not fetched |  |
| Vanguard | No candidate AI guidance found on official site | no candidate AI guidance found (search; third-party says none published) |  |
| Verizon | No candidate AI guidance found on official site | no official candidate AI guidance surfaced in search (only Glassdoor/press); careers site not fetched |  |
| Victorian Public Sector Commission / Careers.vic | No candidate AI guidance found on official site | no candidate AI guidance found in search |  |
| Wells Fargo | No candidate AI guidance found on official site | no candidate AI guidance found (search returned AI job ads) |  |
| Westpac | No candidate AI guidance found on official site | graduate how-to-apply page: no candidate AI guidance | https://www.westpac.com.au/about-westpac/careers/pathways/grad-program/how-to-apply/ |
| White & Case | No candidate AI guidance found on official site | only a press mention in search results (partner comment on AI-inflated CVs); no official candidate guidance found; press not fetched |  |
| Zalando | No candidate AI guidance found on official site | no candidate AI guidance found (jobs.zalando.com interview blog posts in search do not address AI) |  |
| ABN AMRO | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED BY SEARCH (budget exhausted); careers home page shows no AI-guidance link - lead largely unchecked | https://www.abnamro.com/en/careers |
| Airbus | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Allianz | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED (budget exhausted; careers page SSL error) - lead unchecked | https://careers.allianz.com/en.html |
| Ashurst | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| AXA | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED (search budget exhausted) - lead unchecked |  |
| BAE Systems | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Baringa | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| BBC | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| BCG | Not (fully) screened: shared web-search budget exhausted | guessed URL 404; not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked | https://careers.bcg.com/global/en/interview-prep |
| BDO | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| Bell Canada | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| BMO | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (combined search); careers URL tried 404; not deeply screened | https://jobs.bmo.com/global/en |
| BNP Paribas | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED BY SEARCH (shared search budget exhausted); careers page 403 - lead unchecked | https://group.bnpparibas/en/careers |
| BP | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Capgemini | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| CMS | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| DHL | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| DLA Piper | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| Forvis Mazars | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| Grant Thornton | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| H&M | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| IKEA | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| ING | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED BY SEARCH (budget exhausted); careers home page shows no AI-guidance link - lead largely unchecked | https://careers.ing.com/en |
| JLR | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Kaiser Permanente | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| Kearney | Not (fully) screened: shared web-search budget exhausted | guessed URL 404; not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked | https://www.kearney.com/careers/how-we-hire |
| Kirkland & Ellis | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| KPMG (Ireland) | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| L'Oreal | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| Latham & Watkins | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| Maersk | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Mayo Clinic | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| McDonald's | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| National Grid | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Network Rail | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Norton Rose Fulbright | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| OCBC | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (search); careers URL tried 404; not deeply screened |  |
| Oliver Wyman | Not (fully) screened: shared web-search budget exhausted | guessed URL 404; not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked | https://www.oliverwyman.com/careers/how-we-hire.html |
| PayPal | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (search); careers page 403 - not deeply screened | https://careers.pypl.com/home/ |
| RBC | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (combined search + careers home page); not deeply screened | https://jobs.rbc.com/ca/en |
| Rolls-Royce | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| RSM | Not (fully) screened: shared web-search budget exhausted | not screened in depth: no candidate-AI guidance surfaced in the searches run, and the shared web-search budget was exhausted before a targeted search; no page checked |  |
| Scotiabank | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (combined search + careers home page); not deeply screened | https://jobs.scotiabank.com/ |
| Shell | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Siemens | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Sky | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted (query not executed) |  |
| Starbucks | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| Target | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| TD Bank Group | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (combined search + careers home page); not deeply screened | https://careers.td.com/ |
| Virgin Media O2 | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| Visa | Not (fully) screened: shared web-search budget exhausted | no candidate AI guidance found (search); jobs page is a JS Workday shell - not deeply screened | https://corporate.visa.com/en/jobs/ |
| Walmart | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED - shared web-search budget exhausted before this lead |  |
| Zurich Insurance | Not (fully) screened: shared web-search budget exhausted | NOT SCREENED BY SEARCH (budget exhausted); careers page links only to corporate 'AI at Zurich' - lead largely unchecked | https://www.zurich.com/careers |
| AstraZeneca | Only employer's own AI use / employee or client AI material | two searches found only employee AI-upskilling articles and job ads; no candidate AI guidance surfaced; careers site not fetched |  |
| British Transport Police | Only employer's own AI use / employee or client AI material | FOI response about the force's own AI use (search snippet); not fetched | https://www.btp.police.uk/SysSiteAssets/foi-media/british-transport-police/foi-requests/foi-response-01-foi-24-2605-use-of-ai-in-recruitment |
| DBS Bank | Only employer's own AI use / employee or client AI material | only DBS's own AI recruiter ('Jim') in results; careers page no candidate AI guidance | https://www.dbs.com/careers/default.page |
| Herbert Smith Freehills Kramer | Only employer's own AI use / employee or client AI material | search surfaced only client/internal AI material, no candidate guidance |  |
| HubSpot | Only employer's own AI use / employee or client AI material | page only covers employer's own AI use in hiring (plus vague note that assessments may show 'how you use AI'); no rule on candidates' own AI use | https://www.hubspot.com/careers/hiring-ai |
| KPMG (Canada) | Only employer's own AI use / employee or client AI material | page is about careers in AI roles; no guidance on candidates' AI use in hiring | https://kpmg.com/ca/en/careers/experienced-hires/ai.html |
| Morgan Stanley | Only employer's own AI use / employee or client AI material | no candidate AI guidance found; only the Eightfold bias audit (employer's own AI use) |  |
| NAB | Only employer's own AI use / employee or client AI material | graduate page: AI only as a career stream, no candidate AI guidance | https://www.nab.com.au/about-us/careers/early-careers/graduate-careers/digital-data-ai |
| NatWest Group | Only employer's own AI use / employee or client AI material | no candidate AI guidance found (search only; results were job ads/internal AI upskilling) |  |
| Ocado Technology | Only employer's own AI use / employee or client AI material | no candidate AI guidance found; only case study on Ocado's own AI screening |  |
| Okta | Only employer's own AI use / employee or client AI material | search found only NYC AEDT / automated-processing notices about Okta's own AI use |  |
| Revolut | Only employer's own AI use / employee or client AI material | search found only Revolut's own AI interviewer/privacy notice (employer's own AI use); careers page 403 | https://www.revolut.com/careers/ |
| Sainsbury's | Only employer's own AI use / employee or client AI material | search found only Sainsbury's own AI use / graduate-programme press, no candidate AI guidance; careers site not fetched |  |
| Slaughter and May | Only employer's own AI use / employee or client AI material | search surfaced only client-facing GenAI material, no candidate guidance |  |
| Spotify | Only employer's own AI use / employee or client AI material | page only covers employer's own AI use | https://lifeatspotify.com/ai-notice |
| Standard Chartered | Only employer's own AI use / employee or client AI material | hiring-process page has no candidate AI guidance; sc.com 'AI and careers' page is about the bank's own AI use | https://www.sc.com/en/global-careers/experienced-hire/hiring-process/want-to-join-us/ |
| Unilever | Only employer's own AI use / employee or client AI material | two searches found only secondary coverage of Unilever's own AI screening; no official candidate AI guidance surfaced; careers site not fetched |  |
| Welsh Government | Only employer's own AI use / employee or client AI material | candidate guidance page has no AI content; an AI section exists only in an internal HR recruitment policy released under FOI (not candidate-facing, not fetched) | https://www.gov.wales/welsh-government-jobs-candidate-guidance |
| Wipro | Only employer's own AI use / employee or client AI material | only employee responsible-AI policy found; no candidate guidance |  |
| Workday | Only employer's own AI use / employee or client AI material | search returned only Workday product/vendor pages and blog on its recruiting AI; no guidance to its own candidates |  |
| Shopify | Scope decision (not employer-level guidance / not codable) | only evidence is one role's job posting (Engineering Manager) naming an AI pair-programming interview; not employer-level candidate guidance (scope decision) | https://www.shopify.com/careers/engineering-manager_227e8512-a274-4253-a0a1-825df6bbc0b9 |
| The PSC (The Public Service Consultants) | Scope decision (not employer-level guidance / not codable) | official 2025 AI policy PDF exists, but it is written for 'this assessment' as a whole; its rules (refining/grammar/research/interview prep OK; ability/SJT tests, inflating skills, AI answers to situation-based questions not OK; unclear clause on live/pre-recorded interviews) cannot be split into stages without inference; candidates sign a compliance declaration. Left out for ambiguity - coordinator may add | https://thepsc.co.uk/downloads/AI_policy_for_Early_Career_Consultant_Recruitment.pdf |
| Foot Anstey | Vendor / third-party / general advice, not the employer's own rules | general advice on applying to any law firm (research, polishing, interview practice); does not state Foot Anstey's own rules for its hiring process | https://www.footanstey.com/our-insights/articles-news/how-to-use-ai-authentically-when-applying-to-law-firms/ |
| Karat | Vendor / third-party / general advice, not the employer's own rules | vendor page (interviewing-as-a-service product page), not an employer's own candidate guidance | https://karat.com/nextgen |
| Tahatu (NZ government careers service) | Vendor / third-party / general advice, not the employer's own rules | general job-seeker advice from a careers service, not an employer's hiring guidance; not fetched | https://tahatu.govt.nz/work/applying-for-a-job/using-ai-to-create-a-cv-or-cover-letter/ |
| Tesco | Vendor / third-party / general advice, not the employer's own rules | Tesco-authored 'Our Stance on AI' text found only on a third-party job board (Gradcracker); tesco.com careers returned 'Access Denied' in Chrome; no equivalent page on Tesco's own domain verified | https://www.gradcracker.com/hub/848/tesco/additional-content/5189/our-stance-on-ai |


## Appendix B: Search queries recorded

Batch names: `seed-*` covers re-verification of our seed pages; `ext-*` covers the sector extension searches. Entries marked NOT RUN, NOT EXECUTED or NOT PERFORMED were planned but not run because the search quota ran out.

- [ext-finance] bank careers "use of AI" in your application candidates guidance graduate
- [ext-finance] Barclays early careers using AI in your application
- [ext-finance] HSBC careers candidates use of generative AI application assessment guidance
- [ext-finance] Lloyds Banking Group careers "AI" application tips candidates ChatGPT
- [ext-finance] Monzo blog dos and don'ts using AI job application
- [ext-finance] NatWest Group careers using AI in your application guidance candidates
- [ext-finance] Standard Chartered careers candidates use of AI tools application interview guidance
- [ext-finance] Santander UK early careers "AI" application guidance candidates
- [ext-finance] Nationwide Building Society careers using AI in your application
- [ext-finance] Morgan Stanley careers candidates "AI" tools interview policy applicants
- [ext-finance] Citi careers candidate guidance use of AI generative AI during interview assessment
- [ext-finance] Capital One careers "use of AI" candidates interview guidance
- [ext-finance] "using AI in our recruitment process" Nationwide careers
- [ext-finance] Wells Fargo careers "AI" candidate interview policy "generative AI" applicants
- [ext-finance] Bank of America campus careers use of AI during virtual interview assessment candidates
- [ext-finance] American Express careers candidates generative AI interview guidance
- [ext-finance] BlackRock careers candidates use of AI application interview
- [ext-finance] Deutsche Bank careers students graduates "AI" use in application online assessment guidance
- [ext-finance] UBS careers candidates "artificial intelligence" use during application interview guidance
- [ext-finance] Commonwealth Bank careers using AI in your application candidates
- [ext-finance] ANZ OR Westpac OR NAB graduate program "AI" application guidance candidates generative AI
- [ext-finance] Aviva careers "AI" in your application candidates guidance early careers
- [ext-finance] Legal & General careers using AI application guidance graduates
- [ext-finance] Revolut OR Wise OR Klarna careers candidates using AI during interviews policy
- [ext-finance] RBC OR "TD Bank" OR Scotiabank OR BMO careers candidates use of AI tools application interview guidance
- [ext-finance] DBS OR OCBC careers candidates "AI" use during interview assessment guidance Singapore bank
- [ext-finance] Nomura careers graduates use of generative AI application guidance
- [ext-finance] Vanguard OR Fidelity careers "AI" guidelines for candidates interview
- [ext-finance] Visa OR Mastercard OR PayPal careers "use of AI" candidates interview guidance
- [ext-finance] [NOT EXECUTED - shared web-search budget exhausted] BNP Paribas OR ING OR "ABN AMRO" careers candidates use of AI ChatGPT application assessment guidance
- [ext-finance] [NOT EXECUTED - budget] Allianz OR AXA OR "Zurich Insurance" careers candidates generative AI use in application interview guidance
- [ext-finance] [NOT EXECUTED - budget] RBC careers "AI" candidates guidance application interview "Royal Bank of Canada" use of AI tools
- [ext-finance] [NOT EXECUTED - budget] PayPal OR Visa OR Klarna careers "candidates" "AI tools" interview guidelines integrity
- [ext-government] "use of AI" "job application" applicants site:gov.au
- [ext-government] generative AI applicants guidance job application site:canada.ca
- [ext-government] "using AI" job application candidates guidance site:nhs.uk
- [ext-government] "artificial intelligence" applying for a job candidates site:publicjobs.ie
- [ext-government] Australian Public Service Commission candidates use of generative AI in recruitment guidance apsc.gov.au
- [ext-government] "AI tools" applicants usajobs help OR opm.gov using artificial intelligence application assessment
- [ext-government] New Zealand public service applying for jobs use of AI applicants guidance govt.nz
- [ext-government] Careers@Gov Singapore public service applicants use of generative AI application interview
- [ext-government] EPSO candidates use of artificial intelligence tools selection procedure tests rules
- [ext-government] police recruitment "use of AI" application candidates guidance Metropolitan Police OR police.uk OR joiningthepolice
- [ext-government] NSW Public Service Commission OR "I work for NSW" candidates using generative AI job application guidance
- [ext-government] Victorian public sector careers.vic.gov.au using AI in your job application candidates
- [ext-government] Ontario Public Service OR "BC Public Service" job applicants use of AI tools application guidance
- [ext-government] state government jobs "artificial intelligence" applicants guidance "job seekers" use of AI resume interview site:.gov -pa.gov
- [ext-government] Welsh Government OR "Northern Ireland Civil Service" recruitment candidates use of AI guidance applications
- [ext-government] "Bank of England" OR "World Bank" OR "United Nations" careers candidates use of generative AI application assessment guidance (NOT RUN - shared web search budget exhausted)
- [ext-professional] PwC UK careers "use of AI" application students guidance
- [ext-professional] EY careers "generative AI" application assessment candidates guidance
- [ext-professional] law firm training contract application "use of AI" "ChatGPT" graduate careers statement
- [ext-professional] KPMG Australia careers "AI" application tips candidates generative AI use
- [ext-professional] pwc.co.uk "assessment responses" AI "explicitly" early careers
- [ext-professional] EY "early careers assessment" FAQ "generative AI tools" prohibited
- [ext-professional] KPMG careers "use of AI" OR "generative AI" candidates application assessment guidance site:kpmg.com
- [ext-professional] Deloitte Australia OR Ireland OR Canada careers "AI" candidates application guidance "generative AI" graduate
- [ext-professional] "use of AI" OR "use of generative AI" in your application trainee solicitor graduate careers law firm site:co.uk OR site:com careers page
- [ext-professional] Clifford Chance OR Linklaters OR Freshfields graduate careers "AI" "application" candidates guidance use of AI tools
- [ext-professional] Herbert Smith Freehills OR Hogan Lovells OR "Slaughter and May" "generative AI" application early talent guidance candidates
- [ext-professional] Baker McKenzie careers "AI" application "withdrawn from the recruitment process" candidates
- [ext-professional] A&O Shearman early careers "AI" guidance applications training contract "use of AI"
- [ext-professional] (NOT RUN - shared search budget exhausted) BCG careers "AI" candidates interview case "use of generative AI" applicants guidance
- [ext-professional] (NOT RUN - shared search budget exhausted) Bain careers interviewing "AI" candidates "generative AI" case interview policy applicants
- [ext-professional] (NOT RUN - shared search budget exhausted) Grant Thornton OR BDO OR "Forvis Mazars" OR RSM early careers "AI" application guidance candidates use of AI tools
- [ext-sectors] Unilever careers "using AI" application candidates guidance
- [ext-sectors] AstraZeneca careers "AI" "application" candidates "generative AI" guidance
- [ext-sectors] BT Group careers "use of AI" in your application graduate
- [ext-sectors] Vodafone careers "AI" candidates application guidance "ChatGPT"
- [ext-sectors] Tesco careers "AI" application "online assessment" candidates guidance using AI
- [ext-sectors] Sainsbury's careers "using AI" application candidates
- [ext-sectors] Aldi UK graduate area manager "AI" application "ChatGPT" guidance
- [ext-sectors] "Lidl" careers "use of AI" application candidates
- [ext-sectors] aldirecruitment.co.uk "AI" "prepare for your interview" genuine self
- [ext-sectors] tesco-careers.com "AI" application "your own voice" stance on AI
- [ext-sectors] John Lewis Partnership careers "AI" application guidance candidates
- [ext-sectors] Unilever careers FAQ "Can I use AI" OR "use of AI" application assessment
- [ext-sectors] GSK careers "AI" candidates application "online assessment" guidance "generative AI" early talent
- [ext-sectors] pharmaceutical company careers "using AI in your application" candidates
- [ext-sectors] Novartis OR Roche OR Sanofi careers "candidates" "use of AI" "interview" guidance applicants generative AI
- [ext-sectors] Bupa careers "AI" "application" candidates guidance "using AI"
- [ext-sectors] careers.jnj.com "AI" job interviews healthcare career tips candidates
- [ext-sectors] AstraZeneca careers "how we hire" "AI" candidates "interview" use of AI tools
- [ext-sectors] Novo Nordisk OR Bayer OR AbbVie OR MSD careers "use AI" candidates application interview guidance page
- [ext-sectors] Verizon OR AT&T OR T-Mobile careers candidates "AI" "interview" guidance "use of AI tools" during interview
- [ext-sectors] careers.jnj.com hiring FAQs "AI" candidates "interview" use AI tools
- [ext-sectors] "Procter & Gamble" OR "P&G" careers "AI" candidates "assessment" "do not use" OR "may use" generative AI application FAQ
- [ext-sectors] Diageo OR Nestle OR PepsiCo OR Mars OR Reckitt careers "use of AI" candidates application interview guidance
- [ext-sectors] Telstra OR "Deutsche Telekom" OR Orange OR Ericsson OR Nokia careers candidates "generative AI" application "interview" guidance applicants
- [ext-sectors] nokia.com careers "AI" candidates "mock interview" "researching the role" guidance
- [ext-sectors] Nokia careers "AI" "inflating or misrepresenting" OR "embraces the strategic use of Artificial Intelligence" candidates
- [ext-sectors] [NOT EXECUTED - shared web-search budget exhausted] Shell OR BP OR "National Grid" careers graduate "use of AI" OR "using AI" in your application assessment guidance candidates
- [ext-sectors] [NOT EXECUTED - shared web-search budget exhausted] Rolls-Royce OR "BAE Systems" OR Airbus OR Siemens early careers "AI" application "online assessment" candidates guidance using AI tools
- [ext-sectors] [NOT EXECUTED - shared web-search budget exhausted] "Network Rail" OR "Jaguar Land Rover" OR DHL OR Maersk careers "AI" candidates application guidance "use AI"
- [ext-sectors] [NOT EXECUTED - shared web-search budget exhausted] BBC careers OR Sky careers "AI" in your application candidates guidance "generative AI"
- [ext-tech] Atlassian careers candidates use of AI in interviews guidance
- [ext-tech] Intuit "AI-assisted" coding interview candidates
- [ext-tech] Rippling AI-assisted interview candidates blog
- [ext-tech] Cloudflare careers "use of AI" candidates interview policy
- [ext-tech] Workday careers candidates "AI" application guidance "use AI tools" job seekers
- [ext-tech] "AI in interviews" OR "AI usage guidelines" careers candidates software company interview policy page
- [ext-tech] Datadog careers candidates AI tools interview policy "AI"
- [ext-tech] HubSpot careers blog candidates using AI in interview "HubSpot" job application AI guidance
- [ext-tech] Spotify "Life at Spotify" candidates use of AI in application interview
- [ext-tech] Booking.com careers candidates AI usage interview guidance
- [ext-tech] team.bumble.com AI interview process candidates
- [ext-tech] Greenhouse "guidelines for using AI in our interviewing process"
- [ext-tech] New Relic interview process AI candidates "AI" transparent guide
- [ext-tech] Zalando jobs candidates use of AI tools application interview guidance
- [ext-tech] Okta OR Twilio careers "use of AI" candidates interview "AI tools" policy
- [ext-tech] SAP careers candidates "use of AI" application interview guidance generative AI
- [ext-tech] Infosys OR TCS OR Wipro OR HCLTech careers candidates "AI tools" during interview not allowed advisory
- [ext-tech] Ocado Technology careers candidates using AI application interview guidance
- [ext-tech] "AI in our hiring process" candidates guidance Europe tech company careers "using AI" interview JetBrains OR Miro OR Personio OR "Delivery Hero"
- [ext-tech] Atlassian careers "AI" candidate "interview" guidelines site:atlassian.com
- [ext-tech] [NOT PERFORMED - search budget exhausted] Airbnb OR DoorDash careers candidates "use AI" interview policy official guidance
- [ext-tech] [NOT PERFORMED - search budget exhausted] Duolingo OR Grammarly OR Figma OR Notion careers "AI" candidates interview policy can I use AI
- [ext-tech] [NOT PERFORMED - search budget exhausted] Vercel OR Replit OR Sourcegraph OR Linear hiring "AI" interview candidates allowed to use AI blog
- [ext-tech] [NOT PERFORMED - search budget exhausted] Palantir OR Snowflake OR Databricks OR Elastic careers candidate AI use interview guidelines
- [ext-tech] [NOT PERFORMED - search budget exhausted] Adobe OR Oracle OR Dell OR Intel careers "candidates" "AI" use during interviews guidelines FAQ
- [ext-tech] [NOT PERFORMED - search budget exhausted] Automattic OR Yelp OR Cognizant OR Samsung hiring candidates AI tools application guidance official
- [seed-other] NVIDIA careers "How we hire" ChatGPT interview disqualification
- [seed-other] Uber careers interview guide AI tools candidates site:uber.com
- [seed-other] "4 Actionable Tips for a Successful Salesforce Interview"
- [seed-other] Coinbase blog "Interviewing Engineers in the AI Era" Lessons from a Year of Rebuilding
- [seed-other] jobs.uber.com uber-interview-guide engineering "ChatGPT" OR "AI tools" external assistance
- [seed-other] coinbase.com/blog interviewing engineers AI era rebuilding AI fluency interview loop
- [seed-other] [NOT EXECUTED - shared search budget exhausted] Apple careers candidates use of AI tools interview policy site:apple.com
- [seed-other] [NOT EXECUTED - shared search budget exhausted] Netflix jobs hiring process candidates AI tools interview guidance site:netflix.net OR site:jobs.netflix.com OR site:netflixtechblog.com
- [seed-other] [NOT EXECUTED - shared search budget exhausted] Shopify careers interview candidates use AI tools "pair programming" AI allowed interview
- [seed-other] [NOT EXECUTED - shared search budget exhausted] Stripe jobs interview candidates AI tools policy "use of AI" site:stripe.com
- [seed-other] [not a search: direct fetches] Wayback CDX lookup for coinbase.com/blog/interviewing*; apple.com/careers/us, jobs.apple.com/en-us/faq, jobs.netflix.com (+candidate-privacy), explore.jobs.netflix.net/careers, shopify.com/careers (+/extraordinary +8 job postings), stripe.com/careers (+compatibility, emerging-talent), mtch.com/careers/interview-process, salesforce.com/company/careers/culture/how-we-hire
- [seed-pfg] Deloitte careers "using AI tools in the recruitment process"
- [seed-pfg] Deloitte UK early careers "without AI assistance" assessments interviews
- [seed-pfg] KPMG UK graduate application process online assessments AI "help from others"
- [seed-pfg] Civil Service Careers "Candidate's guide to AI in recruitment"
- [seed-pfg] kpmgcareers.co.uk integrity guidance responsible use of AI candidates
- [seed-pfg] "kpmgcareers.co.uk" "integrity" AI candidates guidance page student recruitment
- [seed-pfg] JPMorgan Chase early careers PDF "ChatGPT and other AI tools that are not expressly approved are strictly prohibited"
- [seed-pfg] Goldman Sachs careers students prepare interview AI tools candidates policy
- [seed-pfg] McKinsey careers interviewing FAQ use of AI tools candidates Solve assessment generative AI
- [seed-pfg] jpmorganchase.com careers candidates use of AI interview "expressly approved"
- [seed-pfg] goldmansachs.com careers HackerRank assessment guide AI assistant candidates
- [seed-pfg] site:goldmansachs.com careers students prepare interview "AI"
- [seed-pfg] site:goldmansachs.com careers "external sources" OR "generative AI" candidates interview process FAQ
- [seed-tech] Google careers interview tips "AI tools" candidates interview prep
- [seed-tech] metacareers "No outside AI tools or assistance are authorized" CoderPad AI assistant
- [seed-tech] OpenAI interview guide candidates AI use openai.com careers
- [seed-tech] Cisco careers "GenAI practices" candidates
- [seed-tech] amazon.jobs interview "AI tools" candidates "during the interview" not permitted generative AI guidance
- [seed-tech] Amazon internal guideline job applicants generative AI interviews disqualified Business Insider February 2025
- [seed-tech] site:amazon.jobs "AI" interview prep online assessment "generative AI" candidates
- [seed-tech] lifeatcanva.com "how we hire" AI candidates interview
- [seed-tech] Zapier jobs candidates "use AI" application skills test hiring process guidance zapier.com/jobs
- [seed-tech] Microsoft careers "Candidate Code of Conduct" "Responsible use of AI" candidates  [NOT EXECUTED - session web-search budget exhausted]

