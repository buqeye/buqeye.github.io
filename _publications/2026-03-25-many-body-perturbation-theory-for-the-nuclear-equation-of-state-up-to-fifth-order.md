---
title: "Many-body perturbation theory for the nuclear equation of state up to fifth order"
author: Christian Drischler, Kenneth McElvain, and Pierre Arthuis
doi: "10.1103/8fr2-cyf5"
arxiv: "2603.24532"
pub: "Phys. Rev. C 114, 034326"
link: "https://journals.aps.org/prc/abstract/10.1103/8fr2-cyf5"
notebook_link: ""
---

We present an automated, GPU-accelerated framework for many-body perturbation theory (MBPT) calculations of the zero-temperature nuclear equation of state (EOS) based on chiral nucleon-nucleon (NN) and three-nucleon (3N) interactions. Automated diagram generation and evaluation enable the computation of all diagrams up to fifth order in the MBPT expansion at the normal-ordered two-body level in infinite matter, with residual three-body contributions explicitly included up to third order. Multi-GPU acceleration of 3N normal ordering, a novel Monte Carlo integrator (called PVegas), and further advances in high-performance computing enable us to evaluate all 840 fifth-order diagrams with controlled numerical uncertainties. We investigate the MBPT convergence up to fifth order in pure neutron matter (PNM) and symmetric nuclear matter (SNM) for two sets of chiral interactions, study neutron star matter, and present fourth-order results for asymmetric matter including normal-ordered 3N forces. The framework enables systematic MBPT studies with harder interactions and benchmarks against nonperturbative methods. It can be further extended to finite-temperature EOS calculations and to improved uncertainty quantification using emulation and resummation techniques.
