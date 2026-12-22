# Review Protocol

**Working title:** Deep Learning for Urban Heat Island Detection Using Satellite Remote Sensing: A Critical Review of Methods, Datasets, and Cross-Regional Generalization.

**Protocol status:** Draft for author approval; freeze only after pilot searches and final decisions are recorded.

## 1. Review design
A systematic, critical evidence review reported with a PRISMA 2020-style flow diagram. The synthesis will be narrative and evidence-mapped. Quantitative pooling will be attempted only where studies share sufficiently comparable outcomes, definitions, spatial/temporal scales, and validation designs.

## 2. Aim
Critically evaluate how satellite remote sensing, machine learning, and deep learning have been used to detect, map, estimate, or explain urban heat island patterns, with particular attention to UHI definitions, data sources, validation, uncertainty, explainability, and cross-region generalization.

## 3. Review questions
1. How do included studies operationally define and quantify surface UHI (SUHI), canopy-layer UHI, and related urban thermal patterns?
2. Which satellite sensors, derived products, ancillary geospatial/climate datasets, and spatial/temporal resolutions are used?
3. Which statistical, machine-learning, and deep-learning methods are applied, and for what tasks?
4. How are models validated, especially under spatial separation, temporal transfer, and cross-city/domain shift?
5. What evidence is reported for interpretability, uncertainty, robustness, reproducibility, and climate-planning relevance?
6. Which geographic, methodological, and reporting gaps remain?

## 4. Scope and key definitions
- **Surface UHI (SUHI):** urban–rural contrast in land-surface temperature, with the reference area and calculation method recorded.
- **Canopy-layer UHI:** urban–rural contrast in near-surface air temperature within the urban canopy layer.
- **Land Surface Temperature (LST):** radiometric/derived surface skin temperature; it is not equivalent to near-surface air temperature.
- **Urban thermal pattern/heat exposure:** include only when the study explicitly connects the outcome to an urban heat/UHI construct or provides a clearly extractable urban thermal metric.
- Record daytime/night-time, season, overpass/time, urban boundary, rural reference, and metric separately.

## 5. Information sources
Primary databases planned: Scopus and Web of Science Core Collection. Supplementary discovery/verification: Crossref, OpenAlex, Google Scholar (forward/backward citation discovery only), publisher websites, and reference lists of included papers. Record platform, collection/index, exact search date, query, filters, and export count for every search. Do not describe supplementary discovery as equivalent to a comprehensive database search.

## 6. Time and language limits
Proposed publication window: 1 January 2000 through the final search date in 2026. English-language full texts will be included in the primary synthesis because reliable screening and extraction require a common language. Record this as a limitation and report any non-English records excluded at screening. Do not silently apply database filters; document each filter.

## 7. Eligibility
Apply the criteria in `Eligibility_Criteria.md`. Include peer-reviewed journal articles and full peer-reviewed conference papers with original empirical or methodological contributions. Reviews may be used for background and citation chasing, but will be tagged separately and will not be counted as primary empirical evidence. Patents, reports, theses, preprints, and datasets are separate evidence categories and will not be mixed with peer-reviewed studies in the main synthesis.

## 8. Screening process
1. Export complete bibliographic metadata and abstracts where licensed.
2. Merge exports and deduplicate using DOI, then normalized title/author/year; manually resolve uncertain matches.
3. Screen titles/abstracts against eligibility criteria.
4. Retrieve and assess full texts for potentially eligible records.
5. Record one primary exclusion reason at full-text stage.
6. Maintain counts at each stage for the PRISMA flow.
7. If only one reviewer is available, disclose this and conduct a documented second-pass consistency check on a sample; do not claim independent dual screening unless performed.

## 9. Data extraction
Use a versioned extraction sheet. Extract bibliographic identity/DOI; country, city and climate zone; UHI construct and metric; urban/rural definition; sensor/product; acquisition period and resolution; ancillary variables; sample size/unit; preprocessing; task; model and baseline; train/test split; spatial/temporal/cross-region validation; metrics and uncertainty; interpretability; code/data availability; limitations; and reviewer notes. Mark unavailable information as NR (not reported), not as zero.

## 10. Risk-of-bias and evidence appraisal
Assess (where applicable): representativeness of study area and seasons; leakage risk; independence of train/test spatial units; temporal leakage; suitability of rural reference; ground/independent validation; baseline adequacy; metric appropriateness; uncertainty reporting; and reproducibility. Use task-specific appraisal rather than a single unvalidated numerical quality score.

## 11. Synthesis plan
- Map studies by UHI construct, sensor, task, method family, region, and year.
- Separate LST retrieval/downscaling, SUHI quantification, spatial mapping, forecasting, and air-temperature/UHI estimation.
- Compare performance only within compatible task/data/validation groups.
- Distinguish random pixel splits from spatially independent, temporally independent, and cross-city evaluation.
- Summarize contradictory findings, negative results, limitations, and evidence gaps.
- Keep patent analysis separate from peer-reviewed evidence.
- Generate study-distribution maps and quantitative charts only from verified extracted records.

## 12. Reproducibility and transparency
Archive search logs, raw database exports where redistribution is permitted, deduplication decisions, screening decisions, extraction data, analysis scripts, software/package versions, and figure source files. Do not upload copyrighted publisher PDFs, restricted datasets, credentials, or licensed imagery to this public repository. Use DOI/official dataset links and metadata.

## 13. Amendments
Every change after protocol approval must be logged with date, old wording, new wording, reason, and whether it occurred before or after screening/extraction. The final paper must report material deviations.

## 14. Current status
This is a draft protocol. No search yield, included-study count, performance result, or conclusion is asserted until database searches and screening are actually completed.
