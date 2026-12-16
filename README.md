![Selected optical design portfolio](figures/preview.svg)

# Optical Design Portfolio

## Project overview

This portfolio documents how I approach an optical design problem: set measurable requirements, model the system, compare complementary analyses and record what remains unverified. It currently contains one detailed optical case study, supported by my undergraduate laboratory experience. It does not list planned work as finished projects.

## Featured case: Ritchey–Chrétien Cassegrain telescope

| Design question | Evidence |
|---|---|
| Can a folded system meet the focal-length and f-number targets? | The recorded nominal sequential model reached 1,500 mm EFL and f/15. |
| What do the image-quality outputs measure? | Geometric spots describe ray intercepts; MTF and PSF address contrast transfer and point-image response; OPD and RMS wavefront error describe wavefront behaviour. |
| Where did the design miss a target? | Maximum F–tan(θ) distortion was 1.3226%, above the 1% target. |
| How would the detector sample the model? | A proposed 3.76 µm pixel pitch gives about 0.517 arcsec/pixel at 1,500 mm EFL. This is analytical, not measured. |

Read the [full telescope case study](https://github.com/canguulsen/ritchey-chretien-telescope) for methodology, plots and results.

## Laboratory perspective

At Gaziantep University I set up and calibrated optical equipment and guided undergraduate optics sessions. In a separate teaching responsibility, I taught the Zemax component of Optical Instrumentation and Design-I. These activities are laboratory and instructional experience, not prototype validation for the telescope.

## Next technical work

The strongest extension is a reproducible imaging model with documented tests and known limits. Bench, as-built and tolerancing results are not reported for the current case study.

## References

- [How to read the evidence](documentation/evidence-guide.md)
- [Source and tool notes](references/sources.md)
