# UCAPS: Beyond Aggregate Metrics: A Multi-Perspective Analysis of Attack-Family Detection Failures in Binary Network Intrusion Detection

**Research Paper – Paper 2 of the UCAPS Research Programme**

## Author

**Dr. Srinivasa Rao Angajala**  
Independent Researcher  
Guntur, Andhra Pradesh, India  

- Email: rao1966@gmail.com
- ORCID: [0009-0003-9944-0283](https://orcid.org/0009-0003-9944-0283)

## Manuscript

**Full paper:**  
[UCAPS – Beyond Aggregate Metrics: A Multi-Perspective Analysis of Attack-Family Detection Failures in Binary Network Intrusion Detection (PDF)](./UCAPS%20-%20Beyond%20Aggregate%20Metrics_A%20Multi-Perspective%20Analysis%20of%20Attack-Family%20Detection%20Failures%20in%20Binary%20Network%20Intrusion%20Detection.pdf)

## Abstract

Aggregate performance metrics can conceal substantial differences in the ability of binary network intrusion detection models to detect individual attack families. This study presents a multi-perspective empirical analysis of attack-family detection failures using the original CICIDS2017 MachineLearningCVE dataset.

A Random Forest binary classifier was trained on a stratified sample of 100,000 records drawn from Monday–Thursday traffic and evaluated on Friday traffic. Two preprocessing strategies were examined: exclusion of records containing nonfinite feature values and median imputation. The analysis included aggregate and attack-family-specific detection metrics, validation-derived decision thresholds, repeated-seed and feature-configuration experiments, prediction-score reliability measures, and complementary feature-space diagnostics.

At the default threshold, the models achieved approximately 70.46% accuracy and 99.8% precision, while attack recall was approximately 28.2%. Detection varied substantially across attack families: Bot recall was zero, PortScan recall was approximately 0.1%, and DDoS recall was approximately 63.5%. Validation-derived thresholds increased aggregate recall to approximately 44.5% for Strategy A and 30.1% for Strategy B, but did not resolve the very weak Bot and PortScan detection. Score-reliability analysis showed substantial calibration deficiencies, with negative Brier Skill Scores for all six repeated-seed strategy–configuration combinations relative to the retrospective Friday-prevalence reference. Feature-space diagnostics further identified limitations involving rare-class support, exact feature-vector collisions, zero-interquartile-range features and nearest-neighbour composition.

The findings demonstrate that aggregate binary metrics alone do not adequately characterize the distribution of detection failures across attack families. The study is a retrospective within-dataset analysis; it does not establish causal explanations, independent-network generalization, zero-day detection or production readiness.

## Research Objectives

The study investigates four research questions:

1. How does a binary intrusion detector trained on a bounded, stratified sample of Monday–Thursday CICIDS2017 traffic perform when evaluated on Friday traffic?
2. To what extent do aggregate binary detection metrics conceal attack-family-specific detection failures and differences in missed-attack composition?
3. How consistent are the observed failure patterns across model seeds, preprocessing strategies and feature configurations?
4. What additional characteristics of the observed failures are revealed by prediction-score reliability and feature-space diagnostics?

## Experimental Scope

The empirical investigation includes:

- Original CICIDS2017 MachineLearningCVE flow records.
- Binary classification: BENIGN versus ATTACK.
- Random Forest classification.
- Monday–Thursday training sample and Friday evaluation population.
- Two preprocessing strategies:
  - **Strategy A:** Exclusion of records containing nonfinite feature values.
  - **Strategy B:** Median imputation.
- Validation-derived decision thresholds subject to a validation false-positive-rate constraint.
- Attack-family-specific analysis using original labels.
- Repeated-seed experiments using five model seeds: 42, 7, 21, 123 and 2026.
- Feature configurations M0, G3 and G5.
- Prediction-score reliability and calibration diagnostics.
- Feature-space, collision, feature-variability and nearest-neighbour diagnostics.

The study evaluates binary attack detection. It does not implement a multiclass attack-family identification system.

## Principal Findings

The experiments identify several important observations:

1. **Aggregate metrics conceal detection imbalance.** High precision and approximately 70.46% baseline accuracy coexisted with attack recall of only approximately 28.2%.

2. **Attack-family detection differs substantially.** At the default threshold, Bot recall was zero, PortScan recall was approximately 0.1%, and DDoS recall was approximately 63.5%.

3. **Threshold adjustment does not solve all family-level failures.** The corrected validation-derived thresholds increased Strategy A aggregate recall to approximately 44.5% and Strategy B recall to approximately 30.1%. However, PortScan recall remained very low and Bot detection remained extremely limited.

4. **Missed-attack composition matters.** PortScan contributed the largest number of false negatives under both corrected-threshold strategies.

5. **Prediction-score reliability requires separate examination.** All six repeated-seed strategy–configuration combinations produced negative Brier Skill Scores relative to the retrospective Friday-prevalence reference.

6. **Feature-space diagnostics provide complementary evidence.** The investigation examined rare-class support, exact feature-vector collisions, zero-IQR features, feature representations and nearest-neighbour composition.

These findings are specific to the evaluated dataset, sampling procedures, model configurations and experimental conditions.

## Methodological Limitations and Interpretation

The following limitations are important when interpreting or reusing the results:

- The evaluation uses the original CICIDS2017 MachineLearningCVE collection, whose data-generation, flow-construction, feature-extraction and labelling limitations have been discussed in prior research.
- Friday traffic had already been examined in earlier experiments. Therefore, the evaluation is retrospective and should not be described as an untouched independent test.
- The classifier performs binary BENIGN-versus-ATTACK classification. Original attack-family labels are used for post-evaluation analysis, not multiclass prediction.
- Absence of an exact attack-family label from the bounded training sample does not establish zero-day or behavioural novelty detection.
- The validation-derived thresholds are selected under the specified experimental procedure. Strategy B's imputation medians were calculated before the validation split, so validation observations contributed to preprocessing statistics.
- Feature configurations were informed by earlier Friday diagnostics. Their results are exploratory retrospective feature-sensitivity analyses, not prospective independent feature discovery.
- The Friday-prevalence reference used for Brier Skill Score calculations is retrospective and is not a deployable prediction baseline.
- The nearest-neighbour analyses are bounded feature-space diagnostics; neighbour labels are not classifier predictions.
- One zero-IQR contribution and ranking-stability analysis is retained as exploratory output-level evidence because the available original script has a syntax/indentation problem and its original calculation provenance could not be independently verified.

Accordingly, the paper does not claim causal explanations, independent-network generalization, zero-day detection, operational effectiveness or production readiness.

## Relationship to the UCAPS Research Programme

This paper is a complementary empirical investigation within the broader **Universal Cyber Attack Prediction System (UCAPS)** research programme.

The broader UCAPS framework explores predictive cyber defence using threat intelligence, knowledge graphs, attack graph analytics and artificial intelligence.

This Paper 2 study has a narrower purpose: to examine the limitations of binary network intrusion detection through attack-family-specific error analysis, prediction-score reliability and feature-space diagnostics.

It should not be interpreted as a complete implementation or validation of the proposed UCAPS framework.

## Keywords

Network intrusion detection; CICIDS2017; binary classification; attack-family detection; false-negative analysis; Random Forest; prediction-score reliability; probability calibration; feature-space diagnostics; nearest-neighbour analysis.

## Citation

**Suggested citation (preprint):**

Angajala, S. R. (2026). *UCAPS: Beyond Aggregate Metrics: A Multi-Perspective Analysis of Attack-Family Detection Failures in Binary Network Intrusion Detection* (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24683638

**DOI:** https://doi.org/10.5281/zenodo.24683638
**Version:** 1.0.0
**Resource type:** Preprint

1. GitHub → Zenodo
Your PAPER-2/README.md already contains the Zenodo DOI. Add this immediately below the citation section:
Related Research Resources
- Zenodo preprint: https://doi.org/10.5281/zenodo.24683638
- UCAPS GitHub repository: https://github.com/rao1966/UCAPS
- Paper 2 folder: https://github.com/rao1966/UCAPS/tree/main/PAPER-2
## Repository Structure

```text
UCAPS
├── LICENSE
├── README.md
└── PAPER-2
    ├── README.md
    └── UCAPS - Beyond Aggregate Metrics_A Multi-Perspective Analysis of Attack-Family Detection Failures in Binary Network Intrusion Detection.pdf
```

## Research Integrity

The manuscript reports the experimental procedures, observed results and stated limitations of the study. Interpretations are restricted to the evaluated dataset and experimental design. The author takes responsibility for the manuscript's research content and its presentation.

## Contact

For academic correspondence or research discussion:

**Dr. Srinivasa Rao Angajala**  
Independent Researcher  
Guntur, Andhra Pradesh, India  
Email: rao1966@gmail.com  
ORCID: https://orcid.org/0009-0003-9944-0283

