---
title: "Uncertainty Quantification in Patient-Specific Vascular Biomechanics: A Review"
weight: 7
thumb: "/projects/uq-review/thumb.jpg"
images: ["/projects/uq-review/sources-of-uncertainty.png"]   # picture used when the page is shared as a link
summary: "A review of where uncertainty enters patient-specific vascular models and the methods used to quantify it, from Monte Carlo and polynomial chaos to machine learning emulators."
hero: "/projects/uq-review/sources-of-uncertainty.png"
heroAlt: "Diagram of the sources of uncertainty in a patient-specific coronary artery model"
heroCaption: "Sources of uncertainty in patient-specific vascular modeling. A marks aleatoric uncertainty (inherent variability) and E marks epistemic uncertainty (limited knowledge)."
pub: 'N. Arefin, A. Merrill, M. Usman, S. Al-Kindi, A. Narayan, L. Timmins. Uncertainty Quantification in Patient-Specific Vascular Biomechanics Modeling: Methodological Advances and Practical Considerations. <em>Journal of Biomechanics</em> (under review).'
---

Patient-specific simulations are now used to support diagnosis, treatment planning, and device evaluation, with FFR-CT as the best known example. Yet most models are still deterministic. One reconstructed geometry and one set of inputs give one answer, and that answer is reported with no estimate of how reliable it is.

This review, written with colleagues at Texas A&M and the University of Utah, brings together how uncertainty enters these models and how it can be measured. It covers the main sources: vessel geometry from imaging and segmentation, tissue material models, boundary conditions set from sparse clinical data, and numerical and modeling choices. It also separates what is inherent variability from what is limited knowledge.

It then compares the methods used to propagate uncertainty, including Monte Carlo sampling, polynomial chaos, machine learning emulators, sensitivity analysis, and Bayesian inference, with practical guidance on choosing between them and on the software that makes these studies feasible. The aim is to help the field move from single-number predictions to predictions that come with a confidence range.
