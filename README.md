# The Cost of Shuffling One Bit per Increment in a Gaussian Time Series

[Zhonghan Wang](https://orcid.org/0009-0005-0318-3804) · Preprint 1.0.0 · 28 December 2026

[Paper](one-bit-pairings.pdf) · [Source](src/main.tex) · [Research page](https://wangzhonghan311.github.io/research/one-bit-pairings/)

For a fixed whitened encoder of a stationary bivariate Gaussian autoregression, pairing each signed increment with one randomized bit yields an inverse-error frame rate for testing linear recoverability. Retaining only the count can require an inverse-square rate, depending on the spectrum. The lower bound allows a bounded alphabet of histogram bins.

The literal theoretical thresholds detected none of 3,200 alternatives in each of 12 settings. After calibration, the primary comparison detected 817 of 3,200 with pairings and 367 with counts. The synthetic study does not establish performance in deployed systems. The design was fixed privately.

## Reproduction

Use a clean checkout. Run the manifest check before building. The supplement README distinguishes finite checks from full simulations. The reference environment uses Python 3.12 and NumPy 2.3.5.

```sh
shasum -a 256 -c SHA256SUMS
unzip supplement.zip -d supplement
cd supplement
python3 -B verify.py
```

To rebuild the manuscript, run `tectonic --untrusted main.tex` in `src/` with standard TeX dependencies available. The finite checks complement the mathematical proofs. See the paper for the use of AI in this work.

## License

Copyright 2026 Zhonghan Wang. The paper, original data and documentation are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Original programs are licensed under [Apache 2.0](LICENSE). Third-party TeX files retain their own notices and terms.
