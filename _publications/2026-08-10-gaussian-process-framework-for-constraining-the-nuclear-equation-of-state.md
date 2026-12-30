---
title: "Gaussian process framework for constraining the nuclear equation of state from microscopic calculations with correlated uncertainties"
author: Yoon Gyu Lee, Jane Kim, Tianqi Zhao, and Christian Drischler
doi: "https://doi.org/10.1103/zrv1-zb5b"
arxiv: "2608.09678"
pub: "Phys. Rev. C 114, 064322"
link: "https://journals.aps.org/prc/abstract/10.1103/zrv1-zb5b"
notebook_link: "https://github.com/ohiou-inpp-ntg/GPDiff"
---

We present constraints on the nuclear equation of state (EOS) from microscopic asymmetric matter calculations at zero temperature based on chiral nucleon-nucleon and three-nucleon interactions. The constraints include the saturation point, the isospin dependence of the incompressibility, and the symmetry energy, as well as the crust-core transition density of neutron-star matter. To quantify and propagate correlated uncertainties from noisy many-body calculations to derived observables, we introduce GPDiff, an efficient JAX-based Python package for multivariate Gaussian process (GP) regression with automatic differentiation. After training, GPDiff enables joint predictions of the EOS and derivatives of arbitrary order with respect to the input variables, including mixed partial derivatives. In this initial application, we analyze recent high-order many-body perturbation theory calculations of asymmetric matter up to about twice saturation density and explore nonstationary change-surface kernels, a class of input-dependent kernels, for modeling the EOS. GPDiff is broadly applicable to microscopic nuclear EOS calculations at zero and finite temperature and provides a versatile package for GP-based uncertainty quantification and inference of the nuclear EOS.
