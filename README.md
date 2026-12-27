# Is the Heart-Rate-Tremor Link Present in Everyday Life?

Bachelor's thesis in Computing Science, Radboud University, August 2026
Mart Brennenraedts

**[Read the thesis (PDF)](Brennenraedts_2026_Bachelor_Thesis.pdf)**

## Summary

In clinical experiments, tremor in Parkinson's disease gets stronger as heart rate rises. This thesis tests whether that link also holds in everyday life, using two weeks of smartwatch data from the Personalized Parkinson Project at Radboudumc.

**Method**
- A Python pipeline cleans and synchronizes the heart rate and tremor time series, then selects tremor episodes that directly follow or precede a period of rest.
- Linear mixed-effects models in R compare heart rate during tremor with heart rate during the adjacent rest. The main sample has 666 episodes from 258 patients.
- Bootstrapping checks the results where model assumptions were in doubt.

**Results**
- Heart rate was higher during tremor than during the surrounding rest, by up to 1.29 BPM (p < 0.001).
- The increase was larger for stronger tremor: 0.184 BPM per doubling of tremor amplitude (p < 0.001).

**Limitations**
- The analysis can't show whether a higher heart rate causes tremor or the other way round.
- Heart rate data was missing more often during strong tremor, so the results may not hold for severe tremor.

## Supervision

- First supervisor: dr. ir. Gabriel Bucur
- Daily supervisor: Nienke Timmermans, MSc
- Second assessor: prof. dr. Marco Loog

The patient data is not public and is not included here.
