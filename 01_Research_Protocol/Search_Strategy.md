# Search Strategy

**Status:** Draft search strings for piloting. Validate syntax in each database and save the exact executed query and result count before freezing.

## 1. Search concepts
The search combines three concept blocks:
- Urban heat/UHI concepts
- Satellite and remote-sensing concepts
- Machine-learning/deep-learning concepts

A broad UHI + satellite search should also be run without the AI block so that relevant conventional-method studies and climate/remote-sensing context are not missed.

## 2. Scopus draft query (AI-focused)
```text
TITLE-ABS-KEY(
  ("urban heat island*" OR "surface urban heat island*" OR SUHI
   OR "urban thermal environment" OR "urban land surface temperature"
   OR "urban-rural temperature")
  AND
  (satellite* OR "remote sensing" OR Landsat OR MODIS OR "Sentinel-2"
   OR "Sentinel-3" OR ASTER OR "thermal infrared" OR "land surface temperature")
  AND
  ("deep learning" OR "machine learning" OR "neural network*"
   OR CNN OR "convolutional neural network*" OR "U-Net"
   OR transformer* OR "random forest" OR "support vector machine"
   OR XGBoost OR "explainable AI" OR "transfer learning")
)
AND PUBYEAR > 1999
```

## 3. Scopus draft query (broad satellite-UHI coverage)
```text
TITLE-ABS-KEY(
  ("urban heat island*" OR "surface urban heat island*" OR SUHI
   OR "urban thermal environment" OR "urban land surface temperature"
   OR "urban-rural temperature")
  AND
  (satellite* OR "remote sensing" OR Landsat OR MODIS OR ASTER
   OR "thermal infrared" OR "land surface temperature")
)
AND PUBYEAR > 1999
```

## 4. Web of Science Core Collection draft query (AI-focused)
```text
TS=(
  ("urban heat island*" OR "surface urban heat island*" OR SUHI
   OR "urban thermal environment" OR "urban land surface temperature"
   OR "urban-rural temperature")
  AND
  (satellite* OR "remote sensing" OR Landsat OR MODIS OR "Sentinel-2"
   OR "Sentinel-3" OR ASTER OR "thermal infrared" OR "land surface temperature")
  AND
  ("deep learning" OR "machine learning" OR "neural network*" OR CNN
   OR "convolutional neural network*" OR "U-Net" OR transformer*
   OR "random forest" OR "support vector machine" OR XGBoost
   OR "explainable AI" OR "transfer learning")
)
```

## 5. Web of Science Core Collection draft query (broad)
```text
TS=(
  ("urban heat island*" OR "surface urban heat island*" OR SUHI
   OR "urban thermal environment" OR "urban land surface temperature"
   OR "urban-rural temperature")
  AND
  (satellite* OR "remote sensing" OR Landsat OR MODIS OR ASTER
   OR "thermal infrared" OR "land surface temperature")
)
```

## 6. Supplementary search
- Search reference lists of all included full-text studies and relevant review papers.
- Conduct forward citation searching for key included studies in Google Scholar or another documented citation index.
- Use Crossref/OpenAlex to verify DOI and bibliographic metadata; these are not substitutes for the primary database search.
- Search patents separately using terms for satellite urban heat mapping, thermal remote sensing, and AI-based urban temperature estimation. Report patent databases, query, date, and results separately.

## 7. Search log fields
For each run, record: database/platform; index/collection; date and time; exact query as executed; date/language/document-type filters; number of results; export format; exported record count; export filename; and any platform limitations.

## 8. Pilot and refinement checklist
- Check whether known relevant UHI/LST remote-sensing papers are retrieved.
- Inspect a sample of relevant and irrelevant results.
- Add synonyms only when justified by missed relevant records.
- Avoid overly narrow AI terms that exclude traditional ML or papers using different terminology.
- Test database field syntax and wildcard behavior; do not assume Scopus and Web of Science syntax is interchangeable.
- Freeze final queries before formal screening and retain every version.

## 9. Important interpretation safeguard
Search results may include LST retrieval, urban thermal mapping, heat exposure, and UHI estimation as distinct tasks. Screening and extraction must classify the actual outcome; keyword overlap alone does not make a paper an eligible UHI-detection study.
