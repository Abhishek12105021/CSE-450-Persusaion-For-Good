# Audit revision change log (November 2026, branch `report-fix`, uncommitted)

Each row maps one supervisor audit item to the new section number, the file, and what changed.
`\pending{...}` = red `[PENDING: ...]` text in the PDF: facts only the team can supply. Search for `\pending` to find them all.
Old section numbers are the pre-revision PDF (`Report_G10.pdf`); new ones are the rebuilt `template.pdf`.

## Structure (G2)

| Old | New | Note |
|---|---|---|
| 4.2 Strategy Annotation ... 4.7 Architectural Evolution | 4.1.2-4.1.6 (subsections of 4.1); Evolution -> 4.2.1 | Template 4.2-4.5 restored |
| 4.8 Design Refinement | 4.2 | New intro paragraph |
| 4.9 Tools / 4.10 Implementation / 4.11 Deployment | 4.3 / 4.4 / 4.5 | |
| 4.12 User Interface | 4.6 | |
| 5.2-5.7 (EDA, intention, strategy, transfer, skew, forensics) | 5.1.4-5.1.9 (subsections of 5.1) | |
| 5.8 Performance Evaluation Against Requirements | 5.2 Performance Evaluation | Rewritten, no longer one sentence |
| 5.9 Deviations | 5.3 | |

Old subsections became unnumbered subsubsections; old subsubsections became `\paragraph`s.

## Item-by-item

| Audit item | Where (file) | What changed | Pending left |
|---|---|---|---|
| 1.1 Background | 1.1 (problem.tex) | Unsourced "multi-million-dollar"/"thousands" replaced by cited figures: e-CAB market US$7.5bn (2024), 200k-350k Facebook sellers, >90% COD, 58,720 DNCRP complaints. Cost of status quo described; states no per-seller time study exists. | - |
| 2.2 Existing solutions | 2.2 (research.tex) | New Table 2.2: Salesforce Einstein, HubSpot, Gong, Meta Business Agent, Intercom Fin, LazyChat. New subsection on Pathao's current tools (Courier merchant panel, COD, Shopify app, delivery-success history). | - |
| 2.3 Market/user research | 2.3 (research.tex) | States no surveys/interviews were run. New Market Size subsection. Personas relabelled as assumptions anchored to cited facts. Pathao consultation: informal, no minutes; 6 Aug update cited as the written record. | Pathao meeting dates/attendees; any Pathao reply |
| 2.4 Feasibility | 2.4 (research.tex) | Assumptions A1-A5 added. Claude annotation costed: ~1.6M in / 1.6M out tokens per pass, ~US$19 at Sonnet 5 list price ($2/$10 per MTok), US$20-60 API-equivalent; was run on a subscription. | Subscription plan and payer |
| 3.2 Standards | 3.2 (requirements.tex) | Model card/datasheet now provided (new Appendix E; the 41-strategy table moved from Appendix E to F). ISO 25010 table added (Table 5.14). Havn registration data listed (name, username, scrypt hash, messages, scores; Tokyo DB) against the Personal Data Protection Act 2026 (ordinances replaced by Acts in Apr 2026). WCAG 2.2 and OWASP Top 10:2025 items added. | Check 2026 Act's cross-border clause |
| 4.1 Architecture | 4.1 (design.tex), Fig 4.1 (system_architecture.tikz) | Havn added as 6th subsystem, Table 4.1 row, Fig 4.1 lane 5. New 4.1.1 "Design Constraints from Standards and HSE" with Table 4.2. | - |
| 4.3 Tools | 4.3 (design.tex) | List replaced by Table 4.4: tool, alternative, justification, limitation met; includes React/Vite, FastAPI, Vercel, Modal, Supabase, Qwen. | - |
| 4.4 Dev process | 4.4 (design.tex) | Version control / code review / CI subsection (no CI exists; stated). New 4.4.3 Havn implementation: stack, model integration, isolation, 301 tests, AI-assistance note. Appendix B adds Table B.2 mapping the Havn repository (appendix.tex). | How code was reviewed; whether a coding assistant was used |
| 4.5 Deployment | 4.5 (design.tex) | New: hosting and where inference runs (Modal CPU, not Vercel), release/config process, monitoring and backup, operator (Nawriz), boundaries. | Supabase plan/backup; post-course maintainer and shutdown date |
| 5.2 Eval vs requirements | 5.2 (evaluation.tex) | Table 5.13 rewritten with criterion, method, evidence, status for FR1-6, NFR1-5, H1-H3. FR3 verified by code inspection (v17 `use_annotator_feature=False`). Post-hoc criteria labelled. FR1 "1 of 3 backbones"; FR6/NFR1 PARTLY MET; NFR4 NOT MET for Havn. New 5.2.1 acceptance testing (none done), 5.2.2 ISO 25010 table. | Any recorded showcase/supervisor feedback |
| 6.1.1 Plan & risks | 6.1.1 (management_impact.tex) | Gantt (Fig 6.1) adds Havn bar. Table 6.1 of members per phase (from the ORIGINAL contribution text, not git). Plan-vs-actual Table 6.2 using the 6 Aug Pathao update as baseline. Two risk rows added. | Gaps in phase table; date conflict (see below) |
| 6.1.2 Budget | 6.1.2 | "Zero budget" box replaced by itemised Table 6.4 incl. Claude annotation and Havn hosting. | Subscription cost, plan tiers, printing, total |
| 6.1.3 Economics | 6.1.3 | 60% and $0.00002/$0.02 removed. Market size, unit-cost Table 6.5 (~$0.00005 vs ~$0.002 per score), subscription revenue scenario, break-even (~118 sellers), value formula. All assumptions labelled. | Paid-tier prices |
| 6.1.4 Commercialisation | 6.1.4 | States no agreement exists; 4-step Pathao pilot path; Apache-2.0 fallback; no maintainer named. | Owner/date; maintainer |
| 6.2.1 Contribution | 6.2.1 | Original manual text kept verbatim (git authorship not used). Overlap flagged with a pending note. Havn credited to Nawriz. Decisions Table 6.6 added. | Split of shared strategy work; decision participation and timeliness |
| 6.2.3 Leadership | 6.2.3 | Expanded: supervisor direction points, how members were heard, motivation. | Team lead name; example objection; motivation |
| 6.2.4 Multidisciplinary | 6.2.4 | Table 6.7: discipline, what was done, gap. States no expert/end-user/other-department engagement after initial Pathao meetings. | Any further contact |
| 6.3 Society | 6.3 | New Health/Safety/Cultural/Legal subsection; new "Covert Scoring and Consent" subsection with minimum notice/opt-out requirements. 4.6.1 UI text points to it. | Whether to add a notice to the demo |
| 6.4 Environment | 6.4 | Added third-party API usage (token volumes; not convertible to kWh), operation estimate, retirement plan for system and data, mitigations. | Retirement date and owner |
| 6.5.1 Equity | 6.5.1 | Exclusions Table 6.9 with actions; fairness section (none run; P4G demographics test proposed); axe-core WCAG A/AA scan of 4 live pages, new Table 6.10 (sign-in, fundraiser overview, fundraiser inbox, merchant inbox): colour-contrast failures on every page (4/16/26/23 elements); chat thread not keyboard-scrollable in both inboxes. Also updated 3.2 WCAG item and the ISO 25010 usability row (now "Partly"). | - |
| 6.5.2 Accountability | 6.5.2 | Named responsibility for Havn availability/data, model behaviour, decisions, overall. | Contact address and data-deletion route |
| 6.5.3 IP | 6.5.3 | Per-asset licence Table 6.11 (PyTorch, XGBoost, scikit-learn, OPUS-MT incl. en-de CC-BY-4.0, TOD-BERT BSD-2, Qwen2.5 7B/32B Apache, 72B Qwen licence, Gemini terms). Qwen use disclosed. AI-use disclosure covers report writing, including this revision. | Licence for own data; tools used for original drafts |
| 6.5.4 Ethics codes | 6.5.4 | Table 6.12 mapping decisions to ACM 1.2/1.3/1.4/1.5/1.6/2.5/2.9/3.1 and IEEE items 1/5/6/10, with one shortfall. | - |
| 7.1 Conclusion | 7.1 (conclusion.tex) | O3 restored to Ch.1 wording, marked PARTIALLY ACHIEVED with per-backbone numbers. O1/O4 wording fixed. Limitations add LLM labels, O3, no UAT. | - |
| G2 LLM labels called human/gold | design.tex 4.1.2, conclusion, evaluation, requirements NFR3, appendix C4, abstract | Strategy labels now described as Claude agent output with one human sign-off per run; "annotator" ceiling renamed cross-segment ceiling. | Name of member who ran the sessions |

## Other corrections found while fixing (not on the audit list)

- **92.21% agreement** is one annotator labelling 154 dialogues twice (per the 6 Aug Pathao update), not inter-annotator agreement. Fixed in 1.4 O1, 4.1.3, Table 7.1, Appendix D C14.
- **Taxonomy provenance:** 11-cat/41-strategy structure reconstructed from Petrova et al. (per `Strategy/Dataset/taxonomy_multilabel.json`). Credited in 2.1, 4.1.2, Table 2.1, 6.5.3.
- **references.bib:** `petrova2026revisiting` had wrong authors/title; corrected against arXiv 2604.19783 (Petrova, Sokol, State, 2026). `saha2021towards`, `tian2020towards`, `chen2021persuasion`, `chen2025tactics` did not match the papers the team cited in the Pathao update; replaced with those versions and the 2.1 sentences rewritten. ~35 new @misc entries added. **Please spot-check these five entries.**
- **Served model:** Havn serves the pass-2 DeBERTa checkpoint (0.860), not the pass-3 RoBERTa 0.8446 "shipped" model. Stated in 4.2.1 Stage 4; reason left pending.
- **Abstract** updated (0.86/0.84, LLM labels, Havn).
- **Signatures:** extracted from `Report_G10.pdf` into `figures/sign/clean/` (that folder is gitignored, which is why the build failed from a fresh clone).

## Open conflict for the team

The 6 Aug 2026 Pathao update says only 204 of ~1,000 dialogues were labelled, while the Gantt chart (Fig 6.1) shows Phase 2 ending 19 July. A `\pending` note sits under Table 6.2 (plan vs actual).

## Build

`latexmk -pdf template.tex` in `Final-Report/` builds `template.pdf` (95 pages, no errors, no undefined references). `Report_G10.pdf` is unchanged. The PDF shows 48 red `[PENDING: ...]` markers; resolve them before submission.
