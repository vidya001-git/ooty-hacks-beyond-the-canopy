# Beyond the Canopy: Open-Set Acoustic Species Recognition with Unknown Detection

**Ooty Hacks 2026, Mission 02 (The Summit Expedition)**

## Summary
Conventional biodiversity monitoring forces every sound into a known species category, so unfamiliar animals get mislabelled. This project is an open-set audio pipeline that recognises known species, rejects environmental noise, and flags unfamiliar sounds as "unknown" or "ambiguous" instead of guessing.

## Method
- **Data:** The public ESC-50 dataset is used as a proxy for forest recordings. Known classes: cow, crow, frog, hen, rooster. One class (sheep) is held out entirely during training to simulate a never-seen animal. Rain, wind and thunderstorm clips form a noise class.
- **Features:** MFCC (mean and standard deviation), spectral centroid and zero-crossing rate for each clip.
- **Classifier:** Standardised logistic regression.
- **Open-set decision:** A confidence threshold (0.603, set from the 10th percentile of cross-validated training confidence) separates known from unknown. A small margin between the top two classes marks a clip as ambiguous.
- **Output states:** known species, unknown, ambiguous, noise.
- **Visualisation:** PCA map of known species vs the held-out unknown species (`map.png`).

## Results (held-out test data)
| Metric | Value |
|---|---|
| Known-species accuracy | 0.717 |
| Macro F1 (closed set) | 0.803 |
| Unknown recall (held-out species) | 0.525 |
| Known false-reject rate | 0.133 |
| Open-set AUROC | 0.846 |
| Noise detection accuracy | 0.944 |
| Confidence threshold | 0.603 |

Full numbers are in `metrics.csv`.

## Mapping to the evaluation criteria
- **Known species recognition:** accuracy and F1 above.
- **Unknown species detection:** held-out species test, AUROC 0.846, recall 0.525.
- **Noise resilience and uncertainty handling:** noise class (0.944) plus explicit "unknown" and "ambiguous" states.
- **Explainability:** per-clip confidence score and the PCA map showing where unknown clips fall relative to known species.
- **Multimodal integration:** not implemented (see limitations).

## Use of Adaption
- Signed in to the Adaption platform and confirmed the credits.
- Prepared a species knowledge table (`species_info.csv`: call description, habitat, active time, similar sounds) intended for Adaptive Data cleaning and enrichment.
- Uploading the table to the platform was attempted but not completed within the time limit because of file-picker issues. The planned use was to enrich this table and generate evidence-based explanations for each prediction.

## Files
- `metrics.csv`: evaluation results
- `map.png`: known vs unknown PCA map
- `species_info.csv`: species knowledge table
- notebook (`.ipynb`): full code to reproduce the results

## Limitations
- ESC-50 is a proxy dataset, not real Nilgiri forest recordings.
- Audio only. Camera-trap imagery and multimodal fusion were designed but not implemented.
- Handcrafted features and a simple classifier; a pretrained bioacoustic model (e.g. BirdNET or Perch) would improve accuracy.
- Unknown recall of 0.525 shows that the threshold and features need improvement; about half of the unseen-species clips are still assigned to a known class.
- Clustering of unknown clips and habitat-based plausibility scoring were not completed.

## Future work
Real Nilgiri species recordings, pretrained audio embeddings, camera-trap fusion, clustering of unknown calls, habitat plausibility scoring and a Streamlit dashboard.
