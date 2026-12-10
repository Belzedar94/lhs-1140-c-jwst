# LHS 1140 c | Two-transit limits on methane and carbon dioxide bands


[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25066706.svg)](https://doi.org/10.5281/zenodo.25066706) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
**Zenodo Archive (v1.0.0):** https://doi.org/10.5281/zenodo.25066706 (Concept DOI: https://doi.org/10.5281/zenodo.25066705)
**JWST GO 7073 and DD 6543 · Mission BIO-3 · P2 calibrated null · v1.0.0**

Two independent G395M transmission spectra of this rocky super-Earth (1.27 Earth radii, equilibrium temperature 422 K) agree over 22 repeated wavelengths. The common-spectrum fit gives **χ² = 28.7 for 21 degrees of freedom, p = 0.122**. The pre-specified 3.3 and 4.3 µm peaks are consistent with zero.

| G395M result | CH₄ at 3.3 µm | CO₂ at 4.3 µm |
| --- | ---: | ---: |
| Joint signed peak | −17 ± 19 ppm | +8 ± 20 ppm |
| Conditional one-sided 95% upper limit | **32 ppm** | **41 ppm** |
| Recovered at 100 ppm | 65,118 / 65,536 (99.36%) | 64,548 / 65,536 (98.49%) |
| Independently refitted injections at 100 ppm | 16 / 16 | 16 / 16 |

The two-band blank test yielded **0 false positives in 65,536 trials** at a positive 3.5σ detection threshold. The SOSS repeat test finds strong disagreement (p = 5.45 × 10⁻¹¹). The full-spectrum odd/even shape control also flags structure (empirical p = 1.53 × 10⁻⁵). The bounds apply to these template peaks under the measured correlated-noise model. Surface pressure, composition and whether the planet has an atmosphere remain open.

![LHS 1140 c transit curves, noise, repeat spectra and injection recovery](referee_bundle/ADVERSARIAL_REFEREE_TESTS.png)

## Reproduce the numbers offline

From an extracted copy of this directory, run the command below with Python 3.10 or later. It uses only the standard library, reads the bundled data and exits with status 0 after every comparison passes.

~~~sh
python scripts/reproduce_all_numbers.py
~~~

The verifier checks SHA-256 receipts, refits the differential time series, recomputes the repeat-visit χ² and p-values, projects template amplitudes and recalculates both upper limits from the held-out residuals. It counts injections and paired false positives at the published threshold. It scores all four models for each joint, visit, leave-one-out and restricted-passband fit from the released covariance and predictions. The nonlinear model optimization and telescope extraction precede these compact inputs. MAST URIs, lengths and hashes identify the original telescope products.

## Observations and priority scope

GO 7073 observation 033 recorded a G395M transit in November 2025 and observation 032 recorded another in August 2026. Both use NRS1. NIRISS/SOSS observations 06543/002 and 07073/031 supply two independent shorter-wavelength epochs. A joint model of planets b and c handles the double transit in 06543/002.

The 10 December 2026 literature check found no earlier public broadband transmission analysis combining these two G395M transits of c with both SOSS visits. Prior work published the serendipitous SOSS spectrum of c and analyzed both SOSS visits near the helium line. [GO 7073](https://www.stsci.edu/jwst-program-info/download/jwst/pdf/7073/) · [Published SOSS spectrum](https://arxiv.org/abs/2406.15136) · [Two-epoch SOSS helium study](https://doi.org/10.3847/2041-8213/aebf65)

Skydex also has a same-host entry by Rhys Sullivan on the 15 µm thermal eclipses of planet b. It independently records the transit of c in observation 06543/002. The primary limits in this release use the two G395M observations of c. [Earlier Skydex entry](https://github.com/macrogrants/skydex/blob/main/findings/lhs-1140-b-miri-eclipse3.md)

## Release contents

| File in data/ | Contents |
| --- | --- |
| transmission_spectra.csv | 89 measurements in original target-row order. Depths, parity, mock fits and errors are in ppm. H0–H3 columns are joint-fit predictions. |
| white_light.csv | Integration IDs, BJD_TDB, inclusion and out-of-transit flags, observed and fitted flux in ppm for four visits. |
| differential_light_curves.csv.gz | Same-detector band minus continuum, transit response, per-integration error and baseline columns for an independent time-domain fit. |
| spectral_covariance.csv.gz | Nonzero entries of the depth, mock and odd-minus-even covariance matrices in ppm². Both triangles preserve original floating-point values. Indices start at zero in the spectral CSV. |
| blank_projections.csv.gz | One row per held-out trial with signed CH₄ and CO₂ projections, plus CH₄ parity and mock projections. Columns share trial identities. |
| control_inputs.json | Row-indexed template weights, injected-signal responses and empirical control distributions. Histograms use 0.01-unit bins with full-precision samples in the measured threshold bin, so each reported tail count is exact. Per-visit injection masks store one bit per trial. |
| lhs1140c_summary.json | Complete full-precision target record from the verified Mission BIO-3 summary. Includes atmospheric fits, control results, all 16 nonlinear refit amplitudes per gas and injected level, and bootstrap settings. |
| archive_shortlist.csv, mast_manifest.json, SHA256SUMS | Target-only selection, archive receipts, catalog astrometry, dated literature query and file-integrity checks. |

Histogram counts are little-endian unsigned 32-bit integers. Trial masks pack the first trial in the most-significant bit. Both use zlib compression and base64 encoding inside the JSON.

The paper gives the limit construction, fit statistics and caveats. Regenerate the four-panel referee figure and Skydex thumbnail with bundled D3 and a local Chrome, Chromium or Edge browser. The HTML option also works with a local browser that supports SVG and Canvas. [Manuscript source](MANUSCRIPT_RNAAS_DRAFT.md) · [Paginated manuscript](MANUSCRIPT_RNAAS_DRAFT.pdf)

~~~sh
python scripts/render_figures.py
python scripts/render_figures.py --html figures.html
python scripts/render_manuscript.py
~~~

## Citation and credit

Credit the DD 6543 and GO 7073 observers, NASA/ESA/CSA JWST and STScI/MAST for the observations. Cite David Jimenez Alba, *Two-transit limits on the 3.3 and 4.3 µm bands of LHS 1140 c*, v1.0.0, for this analysis. The MIT license covers the author's release materials. The bundled plotting library carries its own license. [Citation metadata](CITATION.cff) · [MIT license](LICENSE) · [D3 license](scripts/vendor/D3-LICENSE.txt)

The intended GitHub release is Belzedar94/lhs-1140-c-jwst at tag v1.0.0. For the Skydex submission, the finding goes in findings/ and the accompanying thumbnail in findings/assets/lhs-1140-c-jwst/. The local staging pair is distributed alongside the Zenodo ZIP.
