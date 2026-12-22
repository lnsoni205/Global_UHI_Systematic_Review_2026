# Global_UHI_Systematic_Review_2026

**Working title:** Deep Learning for Urban Heat Island Detection Using Satellite Remote Sensing: A Critical Review of Methods, Datasets, and Cross-Regional Generalization.

## Aim
A rigorous, reproducible review of satellite-based Urban Heat Island (UHI) research, with emphasis on deep learning, datasets, validation strategies, explainability, and cross-region transferability. The review will connect computational methods to climatological interpretation.

## Core scientific distinction
Urban Heat Island (UHI) is not synonymous with Land Surface Temperature (LST). The review will distinguish surface UHI (SUHI) from canopy-layer/near-surface air-temperature UHI, document the operational definition used by each study, and avoid comparing results that use incompatible reference areas, seasons, times, or temperature measures.

## Planned review questions
1. How have satellite remote-sensing and deep-learning methods been used to detect, map, or estimate UHI?
2. Which satellite and ancillary datasets are used, at what spatial/temporal resolutions and geographic coverage?
3. How are models validated, especially under spatial, temporal, and cross-city/domain shifts?
4. What evidence exists for explainability, uncertainty quantification, and operational climate relevance?
5. Which methodological and geographic gaps should guide future research?

## Evidence workflow
1. Freeze protocol, databases, search strings, date limits, and eligibility criteria before screening.
2. Export records from Scopus and Web of Science (plus supplementary sources where appropriate).
3. Deduplicate records; screen titles/abstracts and then full texts with recorded exclusion reasons.
4. Extract study characteristics, UHI definition, study region, sensors, input variables, methods, validation design, metrics, limitations, and DOI.
5. Synthesize evidence by task and evaluation design; do not pool incomparable metrics.
6. Maintain a PRISMA-style flow record, search log, extraction table, and reproducible analysis scripts.
7. Verify every citation and DOI against publisher or trusted bibliographic records. Never invent references or results.

## Planned visual presentation
The manuscript will use clear, publication-quality, full-colour scientific figures where they improve understanding—not decorative graphics. Planned figure concepts include:
- **Figure 1:** Review scope and conceptual distinction between SUHI, canopy-layer UHI, and LST.
- **Figure 2:** PRISMA-style study identification, screening, eligibility, and inclusion flow.
- **Figure 3:** Satellite/data-source and modelling workflow (e.g., Landsat, MODIS, Sentinel and relevant ancillary data).
- **Figure 4:** Taxonomy of traditional ML, CNN-based, segmentation, transformer, transfer-learning, and explainable-AI approaches.
- **Figure 5:** Geographic distribution of included studies, based only on extracted study locations.
- **Figure 6:** Evidence map of validation strategies (random, spatial, temporal, cross-city/domain).
- **Figure 7:** Research-gap framework linking data, methods, validation, uncertainty, and climate applications.

### Figure design standards
- Use colour-blind-conscious palettes, high contrast, readable labels, consistent legends, and vector formats (SVG/PDF) where possible.
- Use colour scales with a meaningful physical or categorical interpretation; state units and reference periods.
- Maps must include a scale bar, north arrow when useful, projection/source information, and a clear legend.
- Every figure must be original or properly licensed, traceable to its data/source, and cited in the caption where required.
- Do not fabricate maps, sample locations, results, performance values, or visual evidence. Figures summarising the literature will be generated only after extraction is complete.
- Keep editable source files and scripts alongside final figure exports.

## Repository layout
```
01_Research_Protocol/       Protocol, research questions, search strategy, eligibility rules
02_Literature_Database/     Scopus, Web of Science, supplementary exports, master references
03_Full_Text_Papers/        Local working references only; do not publish copyrighted PDFs
04_Screening/               Deduplication, title/abstract and full-text decisions
05_Data_Extraction/         Structured study-level extraction sheets
06_Datasets/                Dataset metadata, official links, checksums; avoid redistributing restricted data
07_Patent_Analysis/         Separate patent search and analysis
08_Bibliometric_Analysis/   Bibliometric scripts and outputs
09_Statistical_Analysis/    Evidence synthesis and analysis
10_Figures_Tables/          Editable figure sources, scripts, tables, and final exports
11_Manuscript/              Drafts, references, and graphical abstract
12_Reproducibility/         Python scripts, environment files, logs, and instructions
```

## Data and copyright safeguards
Do not upload publisher PDFs, copyrighted figures, licensed imagery, personal data, API keys, or credentials to this public repository. Prefer DOI links, citation metadata, official dataset landing pages, metadata, checksums, and original code. Confirm redistribution terms before sharing any dataset or derived asset.

## Initial target
Aim for a substantial and balanced evidence base (approximately 70–100 relevant scholarly studies as a planning target), but include studies only when they meet the protocol. Patents, if analysed, will be reported separately and will not replace peer-reviewed studies.

## Status
- [x] Public GitHub repository created
- [x] Initial README created
- [ ] Protocol and eligibility criteria finalised
- [ ] Search strategy piloted and frozen
- [ ] Bibliographic exports imported and deduplicated
- [ ] Screening and extraction completed
- [ ] Figures and evidence synthesis generated
- [ ] Manuscript prepared against the current journal author guidelines

## Important
The target journal's current author instructions must be checked again before submission. This repository is a working research record, not evidence that the review is complete or that any results have been obtained.
