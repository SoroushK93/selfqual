# SelfQual — Self-Qualification of Laser-Shock-Peened Parts

Calibrated accept, re-process or defer decisions for laser-peened parts measured in place without contact.

![SelfQual concept](figures/01_selfqual_concept.png)

## Overview

SelfQual (self-qualification) is the concept of a robotic cell in which one robot treats a part by laser shock peening and a second robot measures it in place without contact. A calibrated three-way rule then accepts the part, returns it for re-processing or defers it to a reference measurement. This repository presents figures and animations from the study *Measurement Targets for the Self-Qualification of Laser-Shock-Peened Parts by Calibrated Accept, Re-process or Defer Decisions*. The study develops the decision framework and derives the measurement precision that such a cell requires for an AA7075-T651 aluminum coupon, using a physics-based computational testbed constrained by measured residual-stress profiles.

## What the study shows

All results come from the computational testbed. In this testbed, split-conformal calibration held the false-accept rate of a screen for under-treated parts near its target of 0.05 for parts drawn from the same population as the calibration parts, and the three-way rule deferred parts with too little evidence at an expected cost within 0.01 per part, in units of the cost of a deferral, of that of a Bayes cost-minimizing rule on the same predictors. Cold work and the depth of compression form the bottleneck, because both change the measured signals in nearly the same way as the residual stress 0.5 mm below the treated face. Vibration, static distortion and guided waves together meet the limit fixed in advance for detecting an under-treated part whose stress at this depth is 130 MPa less compressive, under stated calibration conditions. At the reported wave precision, the best machine-learning estimators match the optimal estimator of the linearized model, so the information in the sensing rather than the algorithm limits the accuracy. These results set quantified targets, sample sizes and a stop criterion for the first experiments.

## Animations

All animations are computed with the models of the study and do not show measurements or photographs. Details and parameters are given in [media/README.md](media/README.md).

| Vibration modes, unpeened and peened | Guided-wave propagation | Residual stress through the thickness |
|---|---|---|
| ![Vibration modes](media/simulated_vibration_modes_unpeened_vs_peened.gif) | ![Guided waves](media/simulated_guided_wave_propagation.gif) | ![Residual stress](media/simulated_residual_stress_through_thickness.gif) |
| [MP4 video](media/simulated_vibration_modes_unpeened_vs_peened.mp4) | [MP4 video](media/simulated_guided_wave_propagation.mp4) | [MP4 video](media/simulated_residual_stress_through_thickness.mp4) |

## Figures

| | |
|---|---|
| **Calibrated three-way decision rule** ![Decision rule](figures/02_three_way_decision_rule.png) | **Computational testbed** ![Testbed](figures/03_testbed.png) |
| **Measured and candidate residual-stress profiles** ![Profiles](figures/04_residual_stress_profiles.png) | **Vibration modes and peening layouts** ![Modes](figures/05_vibration_modes_and_layouts.png) |
| **Combined vibration, distortion and guided-wave sensing** ![Combined sensing](figures/06_combined_sensing.png) | **Screening of under-treated parts** ![Screening](figures/07_screening.png) |
| **Measurement targets for in-place sensing** ![Targets](figures/08_measurement_targets.png) | |

## Citation

If you refer to this work, please cite the paper.

```bibtex
@article{selfqual2026,
  author = {Soroush Korivand},
  title  = {Measurement Targets for the Self-Qualification of Laser-Shock-Peened Parts by Calibrated Accept, Re-process or Defer Decisions},
  year   = {2026},
  note   = {Preprint, link to follow}
}
```

## Code and data

The code of the testbed and of the analyses is available from the authors on reasonable request. The measured residual-stress profiles that constrain the testbed come from the public dataset of Sanchez Araujo et al., University of Southampton, doi [10.5258/SOTON/D1949](https://doi.org/10.5258/SOTON/D1949), released under CC BY 4.0.

## License

The figures and animations in this repository are © 2026 Soroush Korivand and are licensed under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE).

## Contact

Soroush Korivand, Mississippi State University — skorivand@me.msstate.edu
