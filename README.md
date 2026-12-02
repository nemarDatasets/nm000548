[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000548-blue)](https://doi.org/10.82901/nemar.nm000548)

# Towards comprehensive multimodal neuromonitoring of surrogates of cerebral autoregulation in traumatic brain injury: insights from a hyperventilation protocol

Source: doi:10.5281/zenodo.22133950 (CC-BY-4.0). Authors as listed by the source: Susanna Tagliabue, Turgut Durduran.
References: https://doi.org/10.1117/1.nph.13.3.035010

Two neurocritical-care patients: tissue oxygen saturation (time-resolved NIRS), blood flow index (diffuse correlation spectroscopy), ICP, MABP and CPP in 5-s bins.

This BIDS-NIRS conversion holds 2 recording(s) from 2 participant label(s). Dataset type: derivative.

## What the data are
- Data channels: StO2 left/right (label StO2). Aux channels: BFI_left, BFI_right, ICP, MABP, CPP as given.
- Time: the 'LCtimebin' column shifted to start at 0. Events: segments of the upstream 'Protocol' column.
- participants.tsv age and sex come from the source's subject_by_subject_demographic_info.csv.

## What was changed in conversion
- CSV converted to SNIRF; values unchanged; NaN stays NaN.

## Not stated by the source (left n/a, NaN or nominal)
- Units of each column.
- Wavelengths: probe/wavelengths is [0, 0], a placeholder.
- Optode positions (NaN).

## Reading the files
StO2 has no channel type in released MNE (1.13.2), which cannot open these files; mne-python PR #14608 reads them as misc.

## Ethics
Ethics statement, verbatim from pmc_html:PMC13585468 (doi:10.1117/1.nph.13.3.035010):

> The clinical research ethics committee of the hospital (ACU-AT-203/2012-3531) has reviewed and approved the study protocol, which complied with the Declaration of Helsinki. World Medical Association, “World Medical Association Declaration of Helsinki: ethical principles for medical research involving human subjects,” JAMA 310(20), 2191–2194 (2013).

## Citation and contact

Susanna Tagliabue, Turgut Durduran. "Towards comprehensive multimodal neuromonitoring of surrogates of cerebral autoregulation in traumatic brain injury: insights from a hyperventilation protocol". https://zenodo.org/records/22133950. This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0. (verified open license matching the upstream source record).
- Ethics approvals recorded in dataset_description.json: The clinical research ethics committee of the hospital (ACU-AT-203/2012-3531) has reviewed and approved the study protocol, which complied with the Declaration of Helsinki. World Medical Association, “World Medical Association Declaration of Helsinki: ethical principles for medical research involving human subjects,” JAMA 310(20), 2191–2194 (2013).

## At a glance

- 2 participant(s); 2 SNIRF recording(s); task(s): monitoring; device (sidecar): n/a; sampling 0.2 Hz (signal-identical BIDS conversion).
