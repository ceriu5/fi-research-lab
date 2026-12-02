# Project brief: astrology prediction research

## Objective

Design and evaluate testable astrology-based prediction methods, with an emphasis on whether they provide measurable predictive value beyond chance, simple heuristics, and relevant non-astrological baselines.

## Experimental design

1. **Pre-specify the question:** define the outcome, prediction horizon, sample, hypothesis, and success metric before evaluating holdout data.
2. **Define the data:** document source, collection date, sampling, inclusion/exclusion criteria, missingness, and consent/privacy status.
3. **Prevent leakage:** separate development from holdout data; do not use future information in features or labels.
4. **Specify the method:** document chart/feature calculations, conventions, parameters, and human interpretation rules.
5. **Choose baselines:** include a suitable chance or prevalence baseline and at least one reasonable alternative model.
6. **Evaluate fairly:** use appropriate metrics, uncertainty intervals where feasible, and repeated or out-of-sample validation.
7. **Report all outcomes:** include null findings, failures, sensitivity analyses, and deviations from the original protocol.

## Interpretation

A result on one small sample is not proof of a general predictive effect. Distinguish exploratory pattern-finding from confirmatory testing. Avoid changing rules after seeing holdout results; if rules change, treat the next evaluation as a new experiment.

## Public-repository privacy

Do not commit identifiable birth data (including exact birth date, time, and location), names, or personal case histories. Use synthetic data or anonymized aggregates that cannot reasonably be linked back to individuals.

## Deliverables

- Experiment specification and protocol.
- Reproducible code or calculation steps.
- Data dictionary and safe sample data, if needed.
- Results with baselines and limitations.
- A concise research report using the shared template.
