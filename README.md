# GNBG Numerical Global Optimization Competition

The GECCO 2024 competition comprises 24 continuous numerical optimization problems generated using the Generalized Numerical Benchmark Generator (GNBG). The suite examines optimizer responses to modality, ruggedness, asymmetry, conditioning, variable interactions, basin linearity and deceptiveness.

Each problem is evaluated over 31 independent runs. Performance is assessed using average absolute error, function evaluations to an absolute error below 10^-8, and success rate. Algorithm settings remain consistent across problems, and the supplied instances must be treated as black boxes.

## Benchmark functions

| Functions | Category | Maximum evaluations per run |
| --- | --- | --- |
| F1–F6 | Unimodal instances | 500,000 |
| F7–F15 | Single-component multimodal instances | 500,000 |
| F16–F24 | Multi-component multimodal instances | 1,000,000 |

## Benchmark implementations

MATLAB: https://github.com/Danial-Yazdani/GNBG_Instances.MATLAB

Python: https://github.com/Danial-Yazdani/GNBG_Instances.Python

C++: https://github.com/VladimirStanovov/GNBG-Instance-C

The implementations provide the function definitions and supplied instance parameters.

## Reference

Please cite the following paper when using the benchmark:

Amir H Gandomi; Mohammad Nabi Omidvar; Rohit Salgotra; Kalyanmoy Deb. 2023. A Generalized and Configurable Benchmark Generator for Continuous Unconstrained Numerical Optimization. arXiv preprint arXiv:2312.07083.

```bibtex
@article{gandomi2023generalized,
  title={A Generalized and Configurable Benchmark Generator for Continuous Unconstrained Numerical Optimization},
  author={Gandomi, Amir H and Omidvar, Mohammad Nabi and Salgotra, Rohit and Deb, Kalyanmoy},
  journal={arXiv preprint arXiv:2312.07083},
  year={2023}
}
```

Citation downloads are available in BibTeX, RIS, EndNote tagged, CSL JSON and plain text.

Contact: nicresearchgroup@gmail.com
