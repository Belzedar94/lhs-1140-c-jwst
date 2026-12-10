# Two-transit limits on the 3.3 and 4.3 µm bands of LHS 1140 c

**David Jimenez Alba** · Independent Researcher, Spain  
Research Note draft · Mission BIO-3 · 10 December 2026 · v1.0.0

## Abstract

Two JWST/NIRSpec G395M transmission spectra of LHS 1140 c agree after allowing a constant offset between transits (χ² = 28.7 for 21 degrees of freedom, p = 0.122). Their joint localized amplitudes are −17 ± 19 ppm for the 3.3 µm CH₄ template and +8 ± 20 ppm for the 4.3 µm CO₂ template. Conditional one-sided 95% upper limits on the peaks are 32 and 41 ppm. Injection experiments recover 99.36% and 98.49% of 100 ppm peaks. Two NIRISS/SOSS transits disagree, and the alternating-integration test finds wavelength-dependent structure. The calibrated null constrains two specified band shapes under the measured noise model. Atmospheric pressure and the presence of a thin or spectrally muted atmosphere remain open.

## Target, visits and prior work

The inner transiting planet in the LHS 1140 system has a catalog radius of 1.272 Earth radii, mass of 1.91 Earth masses and equilibrium temperature of 422 K. These properties motivate a search for infrared absorption on a rocky super-Earth. The adopted temperature describes irradiation under the catalog assumptions. A possible Spitzer–TESS difference had already drawn attention to the region near 4.5 µm. [System parameters and Spitzer comparison](https://arxiv.org/abs/2310.15490) · [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/overview/LHS%201140%20c)

| Visit | Transit month | MAST public date | Mode | Integrations used / total |
| --- | --- | --- | --- | --- |
| 06543/002 | Dec 2023 | 2024-04-08 | NIRISS/SOSS | 935 / 949 |
| 07073/031 | Jul 2025 | 2025-07-26 | NIRISS/SOSS | 440 / 450 |
| 07073/033 | Nov 2025 | 2025-11-13 | NIRSpec/G395M | 2,012 / 2,054 |
| 07073/032 | Aug 2026 | 2026-08-04 | NIRSpec/G395M | 2,012 / 2,054 |

The older SOSS visit contains a serendipitous transit of c during the observation of b. A broadband spectrum of c from that visit was published in 2024. A later helium study analyzed both SOSS transits of c. Our search through 10 December 2026 located no earlier public broadband transmission analysis combining these two G395M transits of c with both SOSS epochs. The first-analysis claim is limited to this combination. [Earlier broadband SOSS spectrum](https://arxiv.org/abs/2406.15136) · [Prior two-visit SOSS helium study](https://doi.org/10.3847/2041-8213/aebf65) · [JWST GO 7073](https://www.stsci.edu/jwst-program-info/download/jwst/pdf/7073/)

Sullivan's 9 December Skydex analysis of planet b's 15 µm eclipses also records the overlapping transit of c in 06543/002. The primary bands measured here lie in the two G395M transits of c. [Same-host Skydex entry](https://github.com/macrogrants/skydex/blob/main/findings/lhs-1140-b-miri-eclipse3.md)

<!-- page -->

## Extraction and repeatability

The reduction starts with public per-integration spectra. It rejects flagged or unstable pixels, aligns integration identifiers and constructs fixed-weight 0.10 µm light curves. Exposure-integrated transits include quadratic limb darkening. Each detector’s white fit supplies the geometry for the wavelength fits. Both planets have free depths in 06543/002. Baseline selection uses the out-of-transit data. Residual time averaging inflates formal errors. Resampling contiguous eight-minute blocks of whole wavelength vectors preserves time and wavelength correlations. A separate 2,048 draws estimate covariance with 20% diagonal shrinkage. Different visits enter independent covariance blocks. [JWST data products](https://jwst-pipeline.readthedocs.io/en/stable/jwst/data_products/science_products.html) · [Transit model](https://doi.org/10.1086/683602)

For each instrument we test a common spectrum with a free grey level per visit. There are 22 repeated wavelengths in each comparison. The NRS1 G395M pair gives χ² = 28.7/21 (p = 0.122). The SOSS pair gives 92.7/21 (p = 5.45 × 10⁻¹¹). Combining both comparisons yields 121.4/42 (p = 1.21 × 10⁻⁹). Only G395M covers the pre-specified CH₄ and CO₂ wavelengths.

| Localized peak | G395M 033 (ppm) | G395M 032 (ppm) | Joint (ppm) | One-sided 95% upper limit |
| --- | ---: | ---: | ---: | ---: |
| 3.3 µm CH₄ | −24 ± 28 | −12 ± 27 | −17 ± 19 | 32 ppm |
| 4.3 µm CO₂ | +7 ± 30 | +9 ± 27 | +8 ± 20 | 41 ppm |

The generalized least-squares estimator projects out visit levels and stellar color terms. Templates are normalized to unit peak. For a fitted amplitude A and formal correlated error σ, the upper limit is max(0, A) + max(1.644854σ, −q₀.₀₅), where q₀.₀₅ is the fifth percentile of held-out blank amplitudes. Applying the formula before rounding gives 31.74152 and 40.66541 ppm. This convention prevents a negative fitted amplitude from tightening the bound. [Exo-Transmit opacity models](https://doi.org/10.1088/1538-3873/aa61ef)

| Fixed-covariance G395M fit | χ² / dof | BIC | ΔBIC vs flat H0 |
| --- | ---: | ---: | ---: |
| H0, free visit levels | 68.7 / 43 | 76.36 | 0.00 |
| H1, H0 with stellar spots and faculae | 42.4 / 37 | 72.83 | −3.53 |
| H2, H1 plus seven gases | 41.2 / 29 | 102.16 | +25.79 |
| H3, H1 plus H₂O, CO₂ and CH₄ | 42.3 / 33 | 87.98 | +11.62 |

H1 has the lowest G395M BIC. Fitting additional gas opacities does little to improve χ². Band amplitude in ppm is a differential transit depth. Translating it into abundance or pressure would require a temperature profile, cloud and reference-radius assumptions.

<!-- page -->

## Detection efficiency and limitations

![White light, residual noise, repeat spectra and injection recovery](referee_bundle/ADVERSARIAL_REFEREE_TESTS.png)

*Figure 1.* A shows white transits in three-minute means. B shows normalized Allan variance for adjacent blocks within continuous out-of-transit data. The legend gives the separate time-averaging error inflation β. C plots both G395M visits with grey levels subtracted and marginal 1σ bars. Small horizontal offsets separate overlapping points. D shows the fraction recovered at each injected peak. The lines connect the four tested amplitudes.

A recovery requires a *positive* peak of at least 3.5 correlated standard errors. At 100 ppm the methane template crosses this threshold in 65,118 of 65,536 held-out trials. The carbon dioxide template crosses it in 64,548. Neither band triggers in any of the paired blanks (0/65,536, 95% Wilson upper false-positive rate 0.0059%). At 50 ppm the corresponding recoveries drop to 9.27% and 8.06%. The upper limits and the injection detection threshold answer different questions. A smaller experiment that reruns the white and spectral fits recovers 16/16 injections for each gas at 100 ppm.

The full-spectrum odd-minus-even shape control gives χ² = 130.9/85 and empirical p = 1.53 × 10⁻⁵. In the 3.3 µm band, odd and even fits give +28 and −63 ppm (p = 0.048). A mock transit placed in the baseline gives +10.1 ppm (p = 0.638). The 4.3 µm parity and mock p-values are 0.891 and 0.377. These residuals and the SOSS disagreement limit generalization. Baseline resampling cannot represent every effect synchronized with transit. A comparison of stellar contamination and reduction choices between the SOSS epochs would address the largest inconsistency.

## Data and reproduction

The release supplies the single-target light curves, spectra, covariance, fitted predictions, trial projections and MAST product hashes. Standard Python replays the derived measurements and trial counts with the command below. We credit the DD 6543 and GO 7073 observers and the NASA/ESA/CSA JWST mission, with data archived at STScI. [MAST](https://mast.stsci.edu/) · [DD 6543](https://www.stsci.edu/jwst-program-info/download/jwst/pdf/6543/)

~~~text
python scripts/reproduce_all_numbers.py
~~~
