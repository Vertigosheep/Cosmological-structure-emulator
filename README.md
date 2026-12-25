# Generative AI Emulator for Cosmological Structure Formation

A 3D generative model that learns the cosmic web from N-body simulations and produces new realisations for chosen cosmological parameters.

> **Status: ongoing research.** No trained model or results have been released yet. The accuracy figures below are targets, not measurements.

## Why build this

Matter in the Universe is arranged in a web of clusters, filaments and voids. Surveys such as Euclid and Rubin/LSST map this web over large areas of sky. To turn those maps into constraints on cosmology, we need many simulated universes: some to predict the signal for each cosmology, and many more to estimate how much it varies by chance.

N-body simulations provide them, but each run is expensive. This project trains a generative model on a fixed set of simulations, so that new realisations can be drawn quickly afterwards.

## How it works

```mermaid
flowchart TD
    A["Cosmological parameters<br/>Ωm, σ8, w0, wa"] --> B["Training set<br/>1,000+ GPU particle-mesh runs<br/>256³ particles each"]
    A --> C["Reference set<br/>fewer, high-accuracy GADGET-4 runs"]
    C -. "accuracy check" .-> B
    B --> D["3D generative model<br/>diffusion / flow matching"]
    A -- "conditioning" --> D
    D --> E["New realisations<br/>of the cosmic web"]
    E --> F["Tests against<br/>independent simulations"]
    E --> G["Mock catalogues and<br/>parameter inference"]
```

1. **Simulate.** Run a large set of fast particle-mesh simulations across a range of cosmologies.
2. **Check.** Compare them with a smaller set of GADGET-4 runs. Particle-mesh codes lose accuracy on scales near the mesh size, so this shows which scales the training data can be trusted on.
3. **Train.** Fit a 3D diffusion or flow-matching model, conditioned on the cosmological parameters.
4. **Test.** Compare generated volumes with simulations the model has not seen.

### Parameters

| Symbol | Meaning |
| --- | --- |
| $\Omega_m$ | Fraction of the Universe's energy density in matter today |
| $\sigma_8$ | Strength of matter clustering today, on scales of 8 $h^{-1}$ Mpc |
| $w_0$ | Dark energy equation of state today |
| $w_a$ | How that equation of state changes with time, $w(a) = w_0 + w_a(1 - a)$ |

## Accuracy targets

| Statistic | Target | Compared with |
| --- | --- | --- |
| Matter power spectrum | within about 2% | independent simulations |
| Covariance | within about 10% | independent simulations |

The range of scales and redshifts each figure applies to will be stated with the results.

## Roadmap

- [ ] Particle-mesh training set (1,000+ runs)
- [ ] GADGET-4 reference runs and accuracy check
- [ ] Conditional 3D diffusion / flow-matching model
- [ ] Training at IIT Kanpur
- [ ] Power spectrum and covariance tests
- [ ] Mock catalogues
- [ ] Simulation-based parameter inference

## Code and data

Setup and usage instructions will be added with the code. Simulation outputs and model checkpoints are too large for Git and are not stored in this repository.

## People

- **Vagisha Yadav**, B.Tech Computer Science Engineering (AI), J.K. Institute of Applied Physics and Engineering, University of Allahabad. [GitHub](https://github.com/Vertigosheep) · [LinkedIn](https://www.linkedin.com/in/vagisha-yadav-930335348)
- **Prof. Varun Kumar**, Department of Electrical Engineering, KNIT Sultanpur

## References

- V. Springel, R. Pakmor, O. Zier, M. Reinecke, *Simulating cosmic structure formation with the GADGET-4 code*, MNRAS 506, 2871 (2021). [arXiv:2010.03567](https://arxiv.org/abs/2010.03567)
- J. Ho, A. Jain, P. Abbeel, *Denoising Diffusion Probabilistic Models*, NeurIPS (2020). [arXiv:2006.11239](https://arxiv.org/abs/2006.11239)
- Y. Lipman, R. T. Q. Chen, H. Ben-Hamu, M. Nickel, M. Le, *Flow Matching for Generative Modeling*, ICLR (2023). [arXiv:2210.02747](https://arxiv.org/abs/2210.02747)

## Licence

No licence has been chosen yet. Please ask before reusing anything from this repository.
