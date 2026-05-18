---
title: ASTRO 2026 — Longitudinal CBCT Radiomics Line
last_updated: 2026-05-18
status: active
---

# ASTRO 2026 — Longitudinal CBCT Radiomics Line

The Varian-funded lung-cancer CBCT radiomics research line. This page is the durable project context for any post / slide / manuscript that touches this study.

## ASTRO 2026 Abstract #75557 (FROZEN)

> **Title:** Early Adaptive Interventions in Lung Cancer: Leveraging Fusion of Longitudinal CBCT Trajectories and Clinical Variables for Robust Survival Prediction
>
> **Selected for** Oral Scientific Session **SS 19 — BEST of Physics**, ASTRO 2026 Annual Meeting, September 28 · 10:45 AM – 12:00 PM, Thomas M. Menino Convention & Exhibition Center, Boston, MA. 1 of 300 oral talks selected from ~2,700 submitted abstracts.
>
> **Format:** 7-min oral + 3-min Q&A. **Publication:** Red Journal supplement.

**Author order (locked at submission, no changes permitted per ASTRO policy):**

Wookjin Choi (1st) · Pradeep Bhetwal (2nd) · Michael Dichmann · Yingcui Jia · Wenchao Cao · Danfu Liang · Yingxuan Chen · Adam Dicker · Yevgeniy Vinogradskiy.

*Department of Radiation Oncology, Sidney Kimmel Medical College at Thomas Jefferson University.*

## Funding

**Varian Medical Systems, Inc.** — research grant 080-34000-N39801, "Computational development for MRI-Linac" + the CBCT radiomics line: "Longitudinal CBCT radiomics analysis for lung cancer radiotherapy response and prognosis prediction" ($230K, 2 years, started Feb 2023; first Varian grant to the Jefferson Radiation Oncology department).

Website announcement post: [`/posts/2023-02-10-longitudinal-cbct-radiomics-in-lung-cancer-supported-by-varian-medical-systems-inc/`](https://www.qradiomics.com/posts/2023-02-10-longitudinal-cbct-radiomics-in-lung-cancer-supported-by-varian-medical-systems-inc/).

**ACCME note:** ASTRO may strip vendor names from the official abstract publication. The Varian acknowledgement remains appropriate on the website, journal manuscript, and oral acknowledgments slide — expect the printed Red Journal supplement to be sanitized.

## Author roles

### Dr. Pradeep Bhetwal — foundational contributor (departed before submission)
- Led original data collection: 189 patients, 225 treatment courses, 5,067 CBCTs.
- Built the first CBCT radiomics extraction pipeline.
- Initial survival model development.
- First-author on the two 2025 conference abstracts that established this research line (see Prior work).
- **Acknowledge proactively** in every public artifact about this study; the author-block position alone understates his contribution.

### Wookjin Choi — current lead
- Took over as 1st author after Pradeep's departure.
- Drove hierarchical aggregation refinement, cumulative temporal integration, week-by-week stability analysis, baseline comparisons, p-value simulation audit.

## Prior work (cite as antecedents in journal manuscript + oral talk)

1. **Bhetwal P**, Dichmann M, Ghimire R, Chen Y, Vinogradskiy Y, Werner-Wasik M, Dicker A, **Choi W**. *Development and Validation of a Scalable Radiomics Pipeline for Lung Cancer Research Using Clinical and Public Datasets* (SU-1015-202-4). **Medical Physics** 52(10):e700597, AAPM 2025. — radiomics pipeline paper. Scholar: `iHgsGLUAAAAJ:q-HalDI95KYC`.

2. **Bhetwal P**, Dichmann M, Ghimire R, Chen Y, Vinogradskiy Y, Werner-Wasik M, Dicker AP, **Choi W**. *Integrating Clinical and Radiomic Features for Enhanced Prognostic Modeling for Lung Cancer Survival*. **IJROBP** 123(1):e719, ASTRO 2025. https://www.redjournal.org/article/S0360-3016(25)03724-1/abstract — initial clinical+radiomics survival model. Scholar: `iHgsGLUAAAAJ:yxmsSjX2EkcC`.

The 2026 work refines this line into the cumulative-longitudinal framework.

## Website posts on this line
- [2023-02-10 — Longitudinal CBCT radiomics supported by Varian](https://www.qradiomics.com/posts/2023-02-10-longitudinal-cbct-radiomics-in-lung-cancer-supported-by-varian-medical-systems-inc/) — funding announcement.
- [2026-05-18 — Selected for ASTRO 2026 BEST of Physics](https://www.qradiomics.com/posts/2026-05-18-astro-2026-best-of-physics-oral-acceptance/) — acceptance announcement.

Cross-link policy: every post in this line links the others. When adding a new post (journal acceptance, slide deck, etc.), update *all* prior posts with a back-reference.

## Boilerplate snippets

### Acknowledgement (use verbatim in posts / talks)
> This work would not exist without **Dr. Pradeep Bhetwal**, who led the original data collection across the 189-patient cohort and built the first CBCT radiomics extraction pipeline and initial survival model during his time in the lab. The cumulative-longitudinal framework presented here was developed on the foundation of his earlier work — published as two first-author abstracts (AAPM 2025; ASTRO 2025).

### Funding statement (use verbatim)
> This research was supported by a research grant from **Varian Medical Systems, Inc.**

## Off-site sources of truth
- `~/gitRepos/JeffLungRadiomics/publications/2026_ASTRO_Abstract/abstract_FROZEN.md` — FROZEN as-submitted text + acceptance details.
- `~/gitRepos/JeffLungRadiomics/wiki/reports/ASTRO-2026-Reproducibility-Audit.md` — row-level source audit, including p-value simulation finding.
- `~/gitRepos/JeffLungRadiomics/wiki/reports/ASTRO-2026-Journal-Errata.md` — corrections to carry into the full journal manuscript.
- `~/gitRepos/JeffLungRadiomics/wiki/guides/ASTRO-2026-Oral-Plan.md` — 7-min oral timing + Q&A prep.
